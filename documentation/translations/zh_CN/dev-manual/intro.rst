.. SPDX-License-Identifier: CC-BY-SA-2.0-UK

******************************************
Yocto Project 开发任务手册
******************************************

欢迎
========

欢迎阅读 Yocto Project 开发任务手册。本手册介绍在 Yocto Project 环境中
开发所需的相关流程，即开发嵌入式 Linux 镜像以及在目标设备上运行的用户空间
应用程序。本手册按主题将相关流程归入不同章节。根据主题的不同，流程可能介绍
总体步骤，也可能提供具体操作。

本手册包含以下内容：

-  帮助你开始使用 Yocto Project 的流程，例如设置构建主机和使用 Yocto Project
   源码仓库。

-  向 Yocto Project 提交变更的流程，包括改进、新功能和缺陷修复。

-  使用 Yocto Project 开发镜像和应用程序时的日常任务流程，例如创建新层、
   定制镜像、编写新配方等。

本手册不包含以下内容：

-  重复的逐步说明。例如，:doc:`/sdk-manual/index` 已详细介绍如何安装用于
   开发目标硬件应用程序的 SDK。

-  参考资料或概念性材料。这类内容位于相应参考手册中，例如系统变量的说明
   位于 :doc:`/ref-manual/index`。

-  与 Yocto Project 无关的详细公共资料。例如，要全面了解 Git 版本控制系统
   的用法，搜索互联网和查阅 Git 官方文档比阅读 Yocto Project 文档更合适。

其他信息
=================

本手册涉及许多不同主题，建议结合补充资料以充分理解。Yocto Project 的
入门信息见 :yocto_home:`Yocto Project 网站 <>`。如果尚不了解 Yocto Project，
想通过构建镜像快速试用，请参阅 :doc:`/brief-yoctoprojectqs/index`。

完整的链接与其他文档列表，见 Yocto Project 参考手册的
“:ref:`ref-manual/resources:links and related documentation`” 一节。
