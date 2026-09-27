.. SPDX-License-Identifier: CC-BY-SA-2.0-UK

==========================================
Yocto Project 概述与概念手册
==========================================

欢迎阅读 Yocto Project 概述与概念手册！本手册通过概念、软件概览、已知最佳
方法（BKM）及其他适合新用户的入门信息介绍 Yocto Project。

本手册包含以下内容：

-  :ref:`overview-manual/yp-intro:introducing the yocto project`\ *：*
   本章介绍 Yocto Project，包括项目的功能与挑战、层模型、组件与工具、开发
   方法、:term:`Poky` 参考发行版、:term:`OpenEmbedded Build System` 工作流程
   以及基本术语。

-  :ref:`overview-manual/development-environment:the yocto project development environment`\ *：*
   本章帮助你初步理解 Yocto Project 开发环境，包括开源、开发主机、源码仓库、
   使用 Git 和 Yocto Project 的流程、Git 入门以及许可证信息。

-  :doc:`/overview-manual/concepts` *：* 本章介绍 Yocto Project 的各种概念，
   涵盖组件、开发、交叉工具链等方面。

本手册不包含以下内容：

-  *开发任务的逐步操作说明：* 这些流程位于其他 Yocto Project 手册中。例如，
   :doc:`/dev-manual/index` 提供执行各类开发任务的示例；
   :doc:`/sdk-manual/index` 则详细介绍如何安装用于目标硬件应用开发的 SDK。

-  *参考资料：* 此类内容位于相应参考手册中。例如，系统变量的说明位于
   :doc:`/ref-manual/index`，BSP 参考信息位于 :doc:`/bsp-manual/index`。

-  *与 Yocto Project 无关的详细公共资料：* 例如，要全面了解 Git 版本控制
   系统的用法，搜索互联网和阅读 Git 官方文档比查阅 Yocto Project 文档更合适。

.. toctree::
   :caption: 目录
   :numbered:

   yp-intro
   development-environment
   concepts

本手册涉及许多不同主题，建议结合补充资料以充分理解。更多入门信息见
:yocto_home:`Yocto Project 网站 <>`。如果尚不了解 Yocto Project，想通过
构建镜像快速试用，请参阅 :doc:`/brief-yoctoprojectqs/index`。
完整链接及其他文档列表见 Yocto Project 参考手册的
“:ref:`链接与相关文档 <resources-links-and-related-documentation>`” 一节。

.. include:: /boilerplate.rst
