.. SPDX-License-Identifier: CC-BY-SA-2.0-UK

****************************************
贡献与其他信息
****************************************

.. _resources-intro:

简介
============

Yocto Project 团队欢迎大家尝试使用 Yocto Project。
如果遇到困难或发现缺陷，可以通过多种渠道寻求帮助。
本章介绍如何为 Yocto Project 做出贡献并参与项目。

.. _resources-contributions:

贡献
=============

Yocto Project 欢迎贡献。可以通过创建并发送拉取请求，
或通过电子邮件提交补丁，向项目提交修改。
有关这两种方式以及如何找到各代码领域维护者的信息，
请参阅 :doc:`/contributor-guide/index`。

.. _resources-bugtracker:

Yocto Project Bugzilla
======================

Yocto Project 使用自己部署的 :yocto_bugs:`Bugzilla <>` 跟踪缺陷。
Bugzilla 适合团队开发：它可以跟踪缺陷和代码变更，
用于与开发者交流修改和问题、提交及审查补丁，以及管理质量保证工作。

有时需要针对 Yocto Project 本身提交、调查或跟踪缺陷，
例如发现构建系统的某个组件表现与文档或预期不符时。

有关使用 Bugzilla 提交 Yocto Project 缺陷的一般步骤和指导，
请参阅以下资源：

-  《Yocto Project 与 OpenEmbedded 贡献者指南》中的
   “:doc:`/contributor-guide/report-defect`”一节。

-  Yocto Project 的
   :yocto_wiki:`Bugzilla Wiki 页面 </Bugzilla_Configuration_and_Bug_Tracking>`。

有关 Bugzilla 的一般信息，请参阅 https://www.bugzilla.org/about/。

.. _resources-mailinglist:

邮件列表
=============

Yocto Project 维护了多个邮件列表，另有相关的 OpenEmbedded 邮件列表，
用于讨论、提交补丁以及发布公告。要订阅以下某个邮件列表，
请点击相应链接并按照说明操作：

-  :yocto_lists:`/g/yocto` --- Yocto Project 综合讨论邮件列表。

-  :yocto_lists:`/g/yocto-patches` --- 为没有独立邮件列表的
   Yocto Project 相关层提交补丁的邮件列表。

-  :oe_lists:`/g/openembedded-core` --- 关于 OpenEmbedded-Core
   （核心元数据）的讨论邮件列表。

-  :oe_lists:`/g/openembedded-devel` --- 关于 OpenEmbedded 的讨论邮件列表。

-  :oe_lists:`/g/bitbake-devel` --- 关于 :term:`BitBake` 构建工具的讨论邮件列表。

-  :yocto_lists:`/g/poky` --- 关于 :term:`Poky` 的讨论邮件列表。

-  :yocto_lists:`/g/yocto-announce` --- 接收 Yocto Project 官方版本发布
   和里程碑公告的邮件列表。

-  :yocto_lists:`/g/docs` --- 关于 Yocto Project 文档的讨论邮件列表。

另请参阅 :yocto_home:`所有邮件列表的说明 </community/mailing-lists/>`。

.. _resources-irc:

互联网中继聊天（IRC）
=========================

`Libera Chat <https://libera.chat/>`__ 上提供了两个 IRC 频道，
分别用于讨论 Yocto Project 和 OpenEmbedded：

-  ``#yocto``

-  ``#oe``

.. _resources-links-and-related-documentation:

链接与相关文档
===============================

以下资源可能对你有所帮助：

-  :yocto_home:`Yocto Project 网站 <>`：Yocto Project 的官方网站。

-  :yocto_wiki:`Yocto Project Wiki 主页 <>`：Yocto Project 的 Wiki 主页。
   页面包含项目规划、版本发布工程、质量保证与自动化、网站导航，
   以及与 Yocto Project 相关的其他资源。

-  :oe_home:`OpenEmbedded <>`：Yocto Project 使用的构建系统。
   该项目是上游的通用嵌入式发行版，Yocto Project 从中派生自己的
   构建系统（Poky），并向其贡献修改。

-  :oe_wiki:`BitBake </BitBake>`：用于处理元数据的工具。

-  :doc:`BitBake 用户手册 <bitbake:index>`：BitBake 工具的完整指南。
   如需了解 BitBake，请参阅此手册。

-  :doc:`/brief-yoctoprojectqs/index`：这份简短文档让你无需预先理解任何概念
   或细节，就能体验使用 Yocto Project 构建镜像。

-  :doc:`/overview-manual/index`：介绍 Yocto Project 的概况和相关概念。

-  :doc:`/dev-manual/index`：操作指南，介绍对使用 Yocto Project 的
   应用开发者和系统开发者都有帮助的操作步骤。

-  :doc:`/sdk-manual/index`：介绍如何开始使用标准 SDK 或可扩展 SDK。
   SDK 及其中的交叉开发工具链，使你可以在 Yocto Project 环境内部
   或外部开发项目。

-  :doc:`/bsp-manual/bsp`：定义 BSP 组件的结构。
   对结构达成共同理解有助于实现标准化。

-  :doc:`/kernel-dev/index`：介绍如何使用 Linux Yocto 内核，
   并提供关于 Yocto Linux 内核树构成的概念性信息。

-  :doc:`/ref-manual/index`：提供变量、任务和类的说明等参考资料。

-  :yocto_docs:`Yocto Project 综合手册 </singleindex.html>`：将大部分
   Yocto Project 手册合并为单个 HTML 文件，便于搜索文档集中使用的
   短语和术语。

-  :doc:`/profile-manual/index`：介绍一组常用且普遍适用的跟踪和性能分析方案，
   并在适当情况下说明如何将这些方案应用于各个工具。

-  :doc:`/toaster-manual/index`：介绍 Toaster，以及如何配置和使用它。
   Toaster 为使用 BitBake 的 :term:`OpenEmbedded Build System`
   提供应用程序编程接口（API）和 Web 界面，用于报告构建信息。

-  `用于 VSCode 的 Yocto Project BitBake 扩展
   <https://marketplace.visualstudio.com/items?itemName=yocto-project.yocto-bitbake>`__：
   在 Visual Studio Code IDE 中处理 BitBake 配方时，
   此扩展提供了丰富的功能。

-  :yocto_wiki:`常见问题 </FAQ>`：常见问题及其答案。

-  :doc:`版本发布信息 </migration-guides/index>`：Yocto Project 当前版本
   和历史版本的迁移指南、发行说明、新功能、更新内容及已知问题。

-  :yocto_bugs:`Bugzilla <>`：Yocto Project 使用的缺陷跟踪应用。
   如果发现 Yocto Project 存在问题，应使用此应用报告。

-  :yocto_wiki:`Bugzilla 配置与缺陷跟踪 Wiki 页面
   </Bugzilla_Configuration_and_Bug_Tracking>`：介绍如何配置并使用
   Yocto Project 的 Bugzilla 来记录和跟踪 Yocto Project 缺陷。

-  互联网中继聊天（IRC）：`Libera Chat <https://libera.chat/>`__ 上提供了
   两个 IRC 频道，分别用于讨论 Yocto Project 和 OpenEmbedded：
   ``#yocto`` 和 ``#oe``。

-  `Quick EMUlator（QEMU） <https://wiki.qemu.org/Index.html>`__：
   开源机器模拟器和虚拟化工具。
