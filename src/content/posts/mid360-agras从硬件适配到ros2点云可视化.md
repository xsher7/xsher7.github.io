---
title: 'MID360-agras 从接线到点云可视化'
published: 2026-11-28T10:00:00+08:00
description: '记录 MID360-agras 的接线、网络配置、ROS2 Jazzy 驱动与点云、IMU 可视化，以及启动和数据排查中的实际问题。'
image: './mid360-agras-assets/cover.jpg'
tags: [MID360, ROS2, LiDAR, IMU]
category: Notes
draft: false
lang: zh-CN
---

拾取了两台大疆 MID360-agras，完成了接线、网络配置、ROS2 驱动和点云、IMU 可视化。这里记录实际配置过程，以及几个的问题。

环境为 **Ubuntu 24.04 + ROS2 Jazzy**。本文使用 [mid360-agras-ros](https://gitee.com/xiaobai0818/mid360-agras-ros) 驱动，接线参考 [MID360 Agras T100 项目](https://github.com/AkiyamaYukina/mid360_agras_t100_lidar_driver)。

农机版与零售版 MID360 的接口和协议存在区别，本文只记录这次设备上的实践。

## ① 接线
外形是 Type-C，实际走电源和以太网

雷达的 Type-C 接口不能直接插电脑 USB，也不能按普通 USB 转接板上的 `VCC`、`D+`、`D-` 接线，以实际引脚对应关系为准。
![alt text](./mid360-agras-assets/image.png)

这里使用 Type-C 公头引脚转接板，引出独立供电和两对以太网线。按参考项目的 **A 面引脚编号**接线：

| 雷达端引脚 | 连接 |
| --- | --- |
| A6、A7 | 电源正极，两脚都接 |
| A1、A12 | 电源负极，两脚都接 |
| A10 | 网线 1，橙白 |
| A11 | 网线 2，橙 |
| A2 | 网线 3，绿白 |
| A3 | 网线 6，绿 |

![MID360 Type-C 转接板实际接线](./mid360-agras-assets/wiring.jpg)

网线颜色按 T568B 排列，其余网线不接；本次没有使用pps等引脚。

转接板主要看**实际引脚对应关系和通断**，尤其注意插头、母座的观察方向，以及板上是否提前并接了 A/B 面或其他引脚。断电后用万用表核对，再接电源。

本次实际使用 **11 V 独立供电**，2A限流。

## ② 网络

雷达默认地址为 `192.168.1.10`，默认向电脑的 `192.168.1.20` 发数据。

先确认网卡名称：

```bash
ip -br link
```

本机有线网卡为 `eno1`。首次创建 NetworkManager 配置：

```bash
sudo nmcli connection add type ethernet \
  ifname eno1 con-name agras-mid360-eno1 \
  ipv4.method manual \
  ipv4.addresses 192.168.1.20/24 \
  ipv4.never-default yes \
  ipv4.route-metric 2000 \
  ipv4.routes "192.168.1.10/32" \
  ipv6.method disabled

sudo nmcli connection up agras-mid360-eno1
```

配置后检查：

```bash
ip -br address show eno1
ip route get 192.168.1.10
```

雷达路由应包含：

```text
dev eno1 src 192.168.1.20
```

**有线和无线可以同时使用。** 本机 Wi-Fi 恰好也在 `192.168.1.0/24`，因此增加了雷达专用的 `/32` 路由，并让有线连接不抢默认路由，根据实际情况配置即可。


## ③ 编译 ROS2 驱动

安装 ROS2 Jazzy 和编译工具后，加载环境：

```bash
source /opt/ros/jazzy/setup.bash
```

以下以 `~/agras_ws2` 为工作空间示例：

```bash
mkdir -p ~/Projects
cd ~/Projects
git clone https://gitee.com/xiaobai0818/mid360-agras-ros.git

mkdir -p ~/agras_ws2/src
ln -s ~/Projects/mid360-agras-ros/ros2/mid360_agras_driver \
  ~/agras_ws2/src/mid360_agras_driver

cd ~/agras_ws2
colcon build --symlink-install \
  --packages-select mid360_agras_driver \
  --cmake-args -DCMAKE_BUILD_TYPE=Release

source install/setup.bash
```

只把仓库中的 **ROS2 包**放入工作空间，避免同时扫描到同名 ROS1 包。

配置文件为：

```text
~/Projects/mid360-agras-ros/ros2/mid360_agras_driver/config/MID360_agras.yaml
```
实际配置时遇到过 YAML 格式问题，ROS2 参数需要放在 `ros__parameters` 下。关键配置如下：

```yaml
/**:
  ros__parameters:
    host_ip: "192.168.1.20"
    lidar_ip: "192.168.1.10"
    xfer_format: 0
    publish_freq: 10.0
    frame_id: "livox_frame"
    fov_start: 0
    fov_stop: 360
    auto_sampling: true
    configure_dest: false
```

### 启动驱动和 RViz

编译完成后，可以使用仓库原有的启动入口，同时启动驱动和 RViz：

```bash
source /opt/ros/jazzy/setup.bash
source ~/agras_ws2/install/setup.bash

ros2 launch mid360_agras_driver rviz_MID360_launch.py
```

这套驱动默认会设置全周扫描、请求目标状态 1，再开启采样使能。不要同时运行另一个雷达驱动或独立查看器，避免争用 UDP 接收端口。

### 单独读取或切换目标状态

这部分使用另一个开源项目 [mid360_agras_t100_lidar_driver](https://github.com/AkiyamaYukina/mid360_agras_t100_lidar_driver) 中的工具。先进入克隆后的仓库根目录（按实际克隆位置调整路径）：

```bash
cd mid360_agras_t100_lidar_driver
```

原工具没有独立的 `--state` 命令行参数，可以直接调用它提供的 Python 接口。

读取目标状态：

```bash
python3 -c 'from tools.mid360_fov import Lidar; d=Lidar("192.168.1.10"); print(d.read_state()); d.close()'
```

单独设置目标状态 `1`：

```bash
python3 -c 'from tools.mid360_fov import Lidar; d=Lidar("192.168.1.10"); print(d.set_state(1)); d.close()'
```

单独设置目标状态 `2`：

```bash
python3 -c 'from tools.mid360_fov import Lidar; d=Lidar("192.168.1.10"); print(d.set_state(2)); d.close()'
```

1/2状态分别为高/低转速状态

### 正常停止驱动

在驱动终端按 `Ctrl+C`。默认配置会依次请求关闭采样使能、设置目标状态 `2`，随后退出驱动。

## ④ 点云和 IMU 可视化

当前配置输出：

| 话题 | 消息类型 | 本机观察频率 |
| --- | --- | --- |
| `/livox/lidar` | `sensor_msgs/msg/PointCloud2` | 约 10 Hz |
| `/livox/imu` | `sensor_msgs/msg/Imu` | 约 200 Hz |

新开终端并加载 ROS 环境，检查话题：

```bash
source /opt/ros/jazzy/setup.bash
ros2 topic list
ros2 topic hz /livox/lidar
```

如果使用前面的 launch 入口，RViz 已随驱动打开；如果只启动了驱动节点，可以另开终端运行：

```bash
rviz2
```

将 `Fixed Frame` 设置为 `livox_frame`，添加 `PointCloud2`，选择 `/livox/lidar`，即可查看实时点云。

![RViz 中的 MID360 实时点云可视化效果](./mid360-agras-assets/rviz-pointcloud.png)

这里显示的是雷达原始点云。建图需要另外启动算法，做好接口处理。

IMU 曲线使用 PyQtGraph

![IMU 三轴角速度曲线可视化](./mid360-agras-assets/imu-visualization.png)

当前这套驱动的角速度按协议标注为 `rad/s`，加速度直接保留为 **g**

## ⑤ 实际遇到的问题

### 雷达不正常扫描

两台设备都出现过内部不转，但仍持续发送点云和 IMU 的情况。RViz 中能看到线条，点数也正常，实际却没有正常扫描周围环境，经测试发现是限流的问题，启动功率峰值正常在16w以上，但是当时给了1A限流，导致内部电机没启动成功（但是后面根据多次软件重启也能解决这个问题，后续正常用2A就没出现过这个问题）

此时读到实际状态 `4（ERROR）`

### 启动峰值与稳态功率

本次在相同 11 V、限流 2～3 A 的条件下，观察到异常启动峰值约 7 W（正常启动峰值约 16 W）陀螺仪y轴零偏可以高达0.5rad/s，16w下就是正常零偏0.03以内（虽然不知道这俩有啥关系）

目前还没有确定因果关系：可能存在启动过程异常，也可能涉及供电瞬态。


### 全角度 ROI 和点云包率冲突

配置过程中还发现一个现象：通过驱动正常启动后，**点云 UDP 包率**约为 **2100 包/秒**；保持驱动运行，仅将雷达断电重新上电，包率才会升到约 **3100 包/秒**。再次单独执行全角度 ROI 配置后，包率又降回约 2100 包/秒。

逐项排查后，这个变化定位到了开源方案的**全角度 ROI 配置步骤**，具体是配置命令的实现问题，还是设备切换扫描方式后的响应，仍需进一步确认。
（这里统计的是 UDP 包率，与 ROS 点云的 10 Hz 发布频率不同）

本次已经跑通接线、网络、ROS2 数据输出和可视化。后续重点是继续验证启动稳定性和 IMU 一致性，再考虑接入建图算法。

## 引用

- <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="18" height="18" style="display:inline-block;vertical-align:-0.2em;margin-right:0.35em" aria-hidden="true"><path fill="currentColor" d="M5.348 0A5.344 5.344 0 0 0 0 5.348v13.304A5.344 5.344 0 0 0 5.348 24h13.304A5.344 5.344 0 0 0 24 18.652V5.348A5.344 5.344 0 0 0 18.652 0Zm12.827 5.324a.5.5 0 0 1 .5.5v1.301a.5.5 0 0 1-.5.5H9.95a2.325 2.325 0 0 0-2.325 2.326v8.224a.5.5 0 0 1-.5.5H5.824a.5.5 0 0 1-.5-.5V9.95A4.627 4.627 0 0 1 9.95 5.324Zm0 5.026a.5.5 0 0 1 .5.5v5.2a2.625 2.625 0 0 1-2.625 2.625h-5.2a.5.5 0 0 1-.5-.5v-1.3a.5.5 0 0 1 .5-.5h5.2a.325.325 0 0 0 .325-.325v-2.9h-5.525a.5.5 0 0 1-.5-.5v-1.3a.5.5 0 0 1 .5-.5Z"/></svg> [MID360 Agras ROS 驱动](https://gitee.com/xiaobai0818/mid360-agras-ros)
- <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 496 512" width="18" height="18" style="display:inline-block;vertical-align:-0.2em;margin-right:0.35em" aria-hidden="true"><path fill="currentColor" d="M165.9 397.4c0 2-2.3 3.6-5.2 3.6c-3.3.3-5.6-1.3-5.6-3.6c0-2 2.3-3.6 5.2-3.6c3-.3 5.6 1.3 5.6 3.6m-31.1-4.5c-.7 2 1.3 4.3 4.3 4.9c2.6 1 5.6 0 6.2-2s-1.3-4.3-4.3-5.2c-2.6-.7-5.5.3-6.2 2.3m44.2-1.7c-2.9.7-4.9 2.6-4.6 4.9c.3 2 2.9 3.3 5.9 2.6c2.9-.7 4.9-2.6 4.6-4.6c-.3-1.9-3-3.2-5.9-2.9M244.8 8C106.1 8 0 113.3 0 252c0 110.9 69.8 205.8 169.5 239.2c12.8 2.3 17.3-5.6 17.3-12.1c0-6.2-.3-40.4-.3-61.4c0 0-70 15-84.7-29.8c0 0-11.4-29.1-27.8-36.6c0 0-22.9-15.7 1.6-15.4c0 0 24.9 2 38.6 25.8c21.9 38.6 58.6 27.5 72.9 20.9c2.3-16 8.8-27.1 16-33.7c-55.9-6.2-112.3-14.3-112.3-110.5c0-27.5 7.6-41.3 23.6-58.9c-2.6-6.5-11.1-33.3 2.6-67.9c20.9-6.5 69 27 69 27c20-5.6 41.5-8.5 62.8-8.5s42.8 2.9 62.8 8.5c0 0 48.1-33.6 69-27c13.7 34.7 5.2 61.4 2.6 67.9c16 17.7 25.8 31.5 25.8 58.9c0 96.5-58.9 104.2-114.8 110.5c9.2 7.9 17 22.9 17 46.4c0 33.7-.3 75.4-.3 83.6c0 6.5 4.6 14.4 17.3 12.1C428.2 457.8 496 362.9 496 252C496 113.3 383.5 8 244.8 8M97.2 352.9c-1.3 1-1 3.3.7 5.2c1.6 1.6 3.9 2.3 5.2 1c1.3-1 1-3.3-.7-5.2c-1.6-1.6-3.9-2.3-5.2-1m-10.8-8.1c-.7 1.3.3 2.9 2.3 3.9c1.6 1 3.6.7 4.3-.7c.7-1.3-.3-2.9-2.3-3.9c-2-.6-3.6-.3-4.3.7m32.4 35.6c-1.6 1.3-1 4.3 1.3 6.2c2.3 2.3 5.2 2.6 6.5 1c1.3-1.3.7-4.3-1.3-6.2c-2.2-2.3-5.2-2.6-6.5-1m-11.4-14.7c-1.6 1-1.6 3.6 0 5.9s4.3 3.3 5.6 2.3c1.6-1.3 1.6-3.9 0-6.2c-1.4-2.3-4-3.3-5.6-2"/></svg> [MID360 Agras T100](https://github.com/AkiyamaYukina/mid360_agras_t100_lidar_driver)
