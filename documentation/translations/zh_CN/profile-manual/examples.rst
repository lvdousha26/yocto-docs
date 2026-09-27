.. SPDX-License-Identifier: CC-BY-SA-2.0-UK

********
实际案例
********

|

本章介绍实际遇到的问题及其分析案例。

Live 镜像的写入速度缓慢
=======================

在较早的 denzil 版本中，用户发现从 Live 镜像启动后，磁盘写入速度明显降低。
启动过程本身也受影响，首次启动尤其明显，因为某些安装后脚本会执行大量写操作。

借助 Yocto 的跟踪工具，我们定位并解决了问题。
这个案例使用的工具是 ``perf stat``、``perf script``、``perf record`` 和 ``perf report``。

完整的诊断与修复过程见 Yocto Bug #3049。
