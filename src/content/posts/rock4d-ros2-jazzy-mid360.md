---
title: 'ROCK 4D 部署记录：Ubuntu 24.04、ROS2 Jazzy 与 MID360-agras'
published: 2026-12-07
description: '在 ROCK 4D 上部署 MID360-agras 驱动与 Point-LIO，记录系统安装、网络配置、ARM64 编译及运行排查。'
image: './rock4d-assets/cover.jpg'
tags: [ROCK 4D, ROS2, MID360, Point-LIO, ARM64]
category: Notes
draft: false
lang: zh-CN
---

前面已经在电脑上跑通了驱动和点云显示，这次把驱动与 Point-LIO 搬到 ROCK 4D 上，使用雷达内置 IMU，先完成基本的里程计和点云配准。

硬件是 **ROCK 4D 6 GB + 64 GB TF 卡**，系统使用 **基于 Ubuntu 24.04 的 Armbian Noble 镜像**，搭配 ROS2 Jazzy。

## ① 刷系统和首次启动

选择明确支持 ROCK 4D 的 ARM64 镜像，使用刷写工具写入 TF 卡，完成校验后安全弹出，再将卡插入板子的 TF 卡槽。


首次开机连接 HDMI、键鼠，完成用户创建和联网。版本以命令输出为准：

```bash
cat /etc/os-release
uname -m
```

这里对应 `noble` 和 `aarch64`。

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

ROS 单独使用 UTF-8 环境即可。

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

路由选错时，发往雷达的数据可能走 Wi-Fi，而有线连接仍显示正常。

## ④ 同步源码，在板子上重新编译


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

板子只有 6 GB 内存，这里使用单任务编译。接入算法时还需要统一三项数据约定：**逐点时间、点云与 IMU 的共享时钟、加速度单位**。本工程保留逐点时间解析，并将 IMU 加速度从 g 转换为 m/s² 后交给算法。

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

## ⑥ 测试/问题记录

### 初始化期间的数据积压导致首帧过长

接收线程在设备发现、配置期间已经开始缓存数据。初始化完成后直接发布，第一帧可能混入较长时间的数据，触发 Point-LIO 的时间检查，启动算法失败。

处理方式是在初始化结束后清理积压的点云和 IMU，再开始正常发布。共享时钟映射保持不变，也没有放宽算法的时间戳检查。


### 短时运行与资源占用记录

![ROCK 4D、MID360-agras 与 RViz 点云显示的测试现场](./rock4d-assets/test-setup.jpg)

<video controls playsinline preload="metadata" style="width:100%;border-radius:0.75rem" aria-label="ROCK 4D 与 MID360 测试视频">
  <source src="/videos/rock4d-mid360-test.mp4" type="video/mp4" />
  Your browser does not support embedded video.
</video>

**运行负载快照**

板子同时运行驱动、Point-LIO 和 RViz 时，保存的进程资源占用如下：

| 进程 | CPU | 内存 RSS |
| --- | --- | --- |
| 雷达驱动 | 24.6% | 约 29 MiB |
| Point-LIO | 55.6% | 约 166 MiB |
| RViz | 54.6% | 约 304 MiB |

CPU 百分比按一个逻辑核为100%计算，后续通过 SSH 跑驱动和算法时，可以保留命令行仅启动核心算法，把资源留给实际任务。


目前已经在 ROCK 4D 上跑通雷达驱动、Point-LIO 和 RViz。这里完成的是实时里程计与在线点云配准，地图保存、重新加载和回环优化还需要继续补。后续计划采用个人pc开发、板端增量编译验证的方式推进。
