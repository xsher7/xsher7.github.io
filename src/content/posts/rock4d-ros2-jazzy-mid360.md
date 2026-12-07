---
title: 'ROCK 4D 部署记录：Ubuntu 24.04、ROS2 Jazzy 与农机版 MID360'
published: 2026-12-07
description: '在 ROCK 4D 上部署农机版 MID360 驱动与 Point-LIO，记录系统安装、网络配置、ARM64 编译及运行排查。'
image: ''
tags: [ROCK 4D, ROS2, MID360, Point-LIO, ARM64]
category: Notes
draft: false
lang: zh-CN
---

前面已经在电脑上跑通了农机版 MID360 的驱动和点云显示，这次把驱动与 Point-LIO 搬到 ROCK 4D 上，使用雷达内置 IMU，先完成基本的里程计和点云配准。

硬件是 **ROCK 4D 6 GB + 64 GB TF 卡**，系统使用 **基于 Ubuntu 24.04 的 Armbian Noble 镜像**，搭配 ROS2 Jazzy。

## ① 刷系统和首次启动

选择明确支持 ROCK 4D 的 ARM64 镜像，使用刷写工具写入 TF 卡，完成校验后安全弹出，再将卡插入板子的 TF 卡槽。

这里一开始就踩了个很基础的问题：卡没有正确装进板子，只接在读卡器上，通电后灯亮，但显示器一直无信号。重新插好后正常启动。

首次开机连接 HDMI、键鼠，完成用户创建和联网。系统桌面带 Armbian 壁纸和主题，底层仍然可以是 Ubuntu，版本以命令输出为准：

```bash
cat /etc/os-release
uname -m
```

本次对应 `noble` 和 `aarch64`。桌面外观、终端图标和 Ubuntu 版本没有直接关系。

## ② 安装 ROS2 和依赖

ROS2 软件源按 Jazzy 的 Ubuntu 安装流程配置。软件源就绪后，安装基础环境、编译工具和 Point-LIO 所需依赖：

```bash
sudo apt update

sudo apt install \
  ros-jazzy-ros-base \
  ros-jazzy-rviz2 \
  python3-colcon-common-extensions \
  libpcl-dev \
  ros-jazzy-pcl-conversions
```

加载 ROS 环境：

```bash
source /opt/ros/jazzy/setup.bash
```

另外检查一下 locale：

```bash
locale
```

ROS 使用 UTF-8 环境即可，不必先把桌面改成中文。本次首次初始化时出现过时区检测结果为 `null`、语言生成卡住的情况，后面单独整理了全局 UTF-8 配置。

## ③ 配置雷达网口

板子通过 Wi-Fi 联网，有线网口单独接雷达。

本次板端有线网卡叫 `end0`，可以先确认：

```bash
ip -br link
```

雷达地址为 `192.168.1.10`，接收端地址为 `192.168.1.20`。由于 Wi-Fi 也可能使用 `192.168.1.x` 网段，这里给雷达添加单独的主机路由：

```bash
sudo nmcli connection add type ethernet \
  ifname end0 \
  con-name rock4d-agras-mid360 \
  ipv4.method manual \
  ipv4.addresses 192.168.1.20/32 \
  ipv4.routes "192.168.1.10/32" \
  ipv4.never-default yes \
  ipv4.ignore-auto-dns yes \
  ipv6.method disabled

sudo nmcli connection up rock4d-agras-mid360
```

检查实际选路：

```bash
ip route get 192.168.1.10
```

输出应包含：

```text
dev end0 src 192.168.1.20
```

这一项比只看网线是否接通更有用。路由选错时，发往雷达的数据可能走 Wi-Fi，而有线连接仍显示正常。

## ④ 同步源码，在板子上重新编译

这次使用的是此前整理的 ROS2 Jazzy 适配工程，包含两个包：

- `test8916_sensor`：农机版 MID360 接收驱动。
- `point_lio`：接入该驱动数据的 Point-LIO。

驱动基于 [mid360-agras-ros](https://gitee.com/xiaobai0818/mid360-agras-ros)，算法来自 [Point-LIO](https://github.com/hku-mars/Point-LIO)。下面的启动脚本属于本次整理的适配工程。

电脑是 x86_64，板子是 ARM64，**同步源码和配置，两端分别编译**。不要把电脑上的 `build`、`install` 直接搬过去使用。

板端工程放在：

```text
~/Projects/test8916
```

加载环境并编译：

```bash
source /opt/ros/jazzy/setup.bash
cd ~/Projects/test8916/ws

MAKEFLAGS=-j1 colcon build \
  --symlink-install \
  --executor sequential \
  --cmake-args -DCMAKE_BUILD_TYPE=Release
```

板子只有 6 GB 内存，这里使用单任务编译。接入算法时还需要统一三项数据约定：**逐点时间、点云与 IMU 的共享时钟、加速度单位**。本工程保留农机版逐点时间解析，并将 IMU 加速度从 g 转换为 m/s² 后交给算法。

## ⑤ 启动驱动和 Point-LIO

板端入口：

```bash
bash ~/Projects/test8916/启动-ROCK4D.sh
```

同时启动雷达驱动、Point-LIO 和 RViz。

不需要图形显示时：

```bash
bash ~/Projects/test8916/启动-ROCK4D.sh rviz:=false
```

默认流程会初始化雷达、请求目标状态 1 并开启采样。正常退出时，在启动终端按 `Ctrl+C`，驱动关闭采样并请求状态 2。

本次观察到状态切换伴随高速、低速转动变化。只关闭 RViz 窗口，其他节点仍会继续运行。

## ⑥ 实际遇到的几个问题

### 只接收模式不会初始化雷达

最初的演示工程使用 `receive_only=true`，只接收设备已经发送的数据。后来将默认行为调整为主动初始化：

```ini
receive_only=false
auto_sampling=true
standby_on_exit=true
```

这样启动、采样和退出待机形成完整流程。需要被动接收时，仍可通过 `receive_only:=true` 切回。

### 初始化期间的数据积压导致首帧过长

接收线程在设备发现、配置期间已经开始缓存数据。初始化完成后直接发布，第一帧可能混入较长时间的数据，触发 Point-LIO 的时间检查。

处理方式是在初始化结束后清理积压的点云和 IMU，再开始正常发布。共享时钟映射保持不变，也没有放宽算法的时间戳检查。

### 重启后进入命令行

桌面是否启动，与默认启动目标和显示管理器有关。排查时分别查看：

```bash
systemctl get-default
systemctl status gdm3 --no-pager
```

本次出现过默认目标已经是 `graphical.target`，但 GDM 没有运行的情况。桌面组件已安装时，可以先尝试启动它：

```bash
sudo systemctl start gdm3
```

后续通过 SSH 跑驱动和算法时，也可以保留命令行启动，把资源留给实际任务。

目前已经在 ROCK 4D 上跑通驱动、内置 IMU、Point-LIO 和 RViz。这里完成的是实时里程计与在线点云配准，地图保存、重新加载和回环优化还需要继续补。后续采用电脑开发、板端增量编译验证的方式推进。
