.. SPDX-License-Identifier: CC-BY-SA-2.0-UK

*****************************************
Yocto Project 开发环境
*****************************************

本章介绍开发环境的概念，帮助理解与封闭专有开发不同的开源协作方式，重点涉及
开源理念、源码仓库、工作流程、Git 和许可证。

开源理念
======================

开源开发以活跃社区中的同行协作和共同生产为特点。传统商业软件公司则通常
采用集中模式，由有限开发者按既定流程生产销售产品，最终架构和源码不向公众
开放。

开源项目可能同时存在不同目标、方法和产出，任何对项目有兴趣的社区成员都能
参与。其版权、许可、领域和用户问题与传统环境不同，最终产品、源码和文档
均免费向公众提供。

典型例子是芬兰计算机专业学生 Linus Torvalds 在 1991 年构思并创建的 Linux
内核；相对的非开源例子是微软 Windows 操作系统系列。

Wikipedia 提供 :wikipedia:`开源理念历史 <Open_source>`，参与 Linux 社区的
指导见 `内核文档 <https://www.kernel.org/doc/html/latest/process/index.html>`__。

开发主机
====================

开发主机，即 :term:`Build Host`，是使用 Yocto Project 的关键。项目目标
是生成运行在嵌入式硬件上的镜像和应用，而开发通常在并非目标运行平台的主机
上进行。

主机需要预先设置。原生 Linux 通常最佳，但也可在 Mac 或 Windows 上使用
:wikipedia:`OCI 容器 <Open_Container_Initiative>`，例如
`Docker <https://www.docker.com/>`__ 或 `Podman <https://podman.io/>`__。
容器准备好后，可获得类似 Linux 主机的 Shell 环境。

原生 Linux 也需确认发行版受支持，并安装正确主机软件包。步骤见
“:ref:`dev-manual/start:setting up a native linux host`”。

环境就绪后，可采用以下工作方式：

-  *命令行、BitBake 和 Shell：* 传统流程从主机 Shell 使用基于 BitBake 的
   :term:`OpenEmbedded Build System`。原生 Linux 和容器均可，利用发行版
   和项目工具创建、修改及构建镜像和应用。

   构建流程见 “:ref:`dev-manual/building:building a simple image`”。

-  *BSP 开发：* 创建和测试面向特定硬件的层，使镜像和应用开发更方便。这
   需要在一般主机准备之外再执行一些步骤。

   参阅 :doc:`/bsp-manual/index`，主机准备详见
   “:ref:`bsp-manual/bsp:preparing your build host to work with bsp layers`”。

-  *内核开发：* 通常使用 devtool 缩短迭代周期。参阅 :doc:`/kernel-dev/index`，
   主机准备详见
   “:ref:`kernel-dev/common:preparing the build host to work on the kernel`”。

-  *Toaster：* 通过界面操作构建系统，将底层过程置于后台。可配置并启动构建，
   将构建信息保存在数据库，也可管理多个远程服务器。

   设置和使用见 :doc:`/toaster-manual/index`。

-  *VSCode 扩展：* 用
   `Yocto Project BitBake <https://marketplace.visualstudio.com/items?itemName=yocto-project.yocto-bitbake>`__
   通过图形界面启动构建，详情见
   `扩展市场页面 <https://marketplace.visualstudio.com/items?itemName=yocto-project.yocto-bitbake>`__。

Yocto Project 源码仓库
=================================

团队在 :yocto_git:`/` 维护完整源码，Web 浏览器按 IDE 插件、Matchbox、Poky、
Yocto Linux Kernel 等功能分类。点击 Name 列条目，可在页面底部找到克隆 URL。
本地 Git 副本允许修改、贡献历史，改进工具和 BSP 等。

也可从 :yocto_home:`Yocto Project 网站 <>` 的 Development 菜单进入 Releases，
下载受支持版本、BSP 或工具归档。解包后得到该发行版本的文件快照。

.. note::

   -  推荐通过 :ref:`overview-manual/development-environment:git` 克隆上游。

   -  BSP、:term:`OpenEmbedded-Core (OE-Core)` 和 :term:`BitBake` 应始终
      使用匹配分支。例如 OE-Core 为 &DISTRO_NAME_NO_CAP;，meta-intel 也应
      检出同名分支。

开发所需文件来源包括：

-  :yocto_git:`源码仓库 <>`：提供 BitBake、OE-Core、文档及其他元数据层，
   可分别创建本地 Git 副本。

   .. image:: figures/source-repos.png
      :width: 100%

-  :yocto_home:`发行页面 </development/releases/>`：通过网站 Development
   菜单进入，下载发行版、工具及 BSP 归档。链接指向
   :yocto_dl:`/releases/yocto/`。

   .. image:: figures/yp-download.png
      :width: 100%

Git 工作流程与 Yocto Project
===================================

项目开发通常需要 :ref:`overview-manual/development-environment:git`，它是
免费开源分布式版本控制系统，广泛用于协作。本节介绍团队角色及基本操作。

.. note::

   熟悉这种开发环境的读者可以跳过。

项目使用 Git 分支维护文件，历史记录每次变化，分支承载不同功能。虽然开源
开发并非必须使用 Git，许多项目都采用它。

“维护者”负责仓库开发分支的完整性。这是用于最终或最新构建的上游来源。
维护者接收他人变更，并组织分支以反映发行策略。

.. note::

   查找代码领域维护者，见 “:doc:`/contributor-guide/identify-component`”。

项目也可能提供以 -contrib 结尾的贡献仓库，其分支可通过
:yocto_git:`源码仓库 <>` 界面查看。它们保存团队和社区提交的变更，由维护者
决定哪些可以进入主仓库 master。

开发者在自己的平台克隆上游分支并本地开发，满意后推送到合适的贡献仓库。
他们负责与上游同步，并解决多人同时修改文件产生的冲突；这些工作都应在推送
并由维护者审查之前本地完成。

提交、推送并请求维护者纳入上游，有一套较正式的流程，称为提交补丁或变更。
详见 “:doc:`/contributor-guide/submit-changes`”。

因此，开发分支只有维护者控制的单一入口。各开发者独立开发、测试并提交到
贡献区域，维护者决定哪些永久纳入项目。

.. image:: svg/git-workflow.*
   :width: 100%

虽然环境各异，以下实践有助于协作，更多工作流程见
`Git Community Book <https://book.git-scm.com>`__：

-  *小改动：* 避免将许多无关变更塞进一次提交，便于管理及选择接受或拒绝。

-  *完整改动：* 每次提交都应从可构建状态过渡到另一个可构建状态，不要先
   提交半个功能，再另提交剩余部分。

-  *充分使用分支：* 本地分支创建和删除都很简单，可按功能命名。完成并合并
   后，丢弃临时分支。

-  *合并变更：* git merge 将一个分支的修改并入另一个，适合多人开发同一
   功能的不同部分，也会识别相同行被不同开发者修改的冲突。

-  *管理分支：* 可用 work、test、stage 等分支表示不同成熟度，随着代码
   稳定，在它们之间合并。

-  *推送和拉取：* 将本地提交推到远程贡献仓库，从上游拉取已知状态及他人
   修改，保持开发基础最新。项目在 OE-Core scripts 中提供
   create-pull-request 和 send-pull-request。用法见
   “:ref:`contributor-guide/submit-changes:using scripts to push a change upstream and request a pull`”。

-  *补丁流程：* 通过邮件请求维护者考虑变更。用 git format-patch 生成，
   git send-email 发送，详见 “:doc:`/contributor-guide/submit-changes`”。

Git
===

项目广泛使用 Git，它支持分布式、非线性开发及大型项目。了解其基本跟踪方式
和用法有助于开发。本节简述原理和必要命令。

.. note::

   -  更多文档见 https://git-scm.com/docs。

   -  推荐通过发行版软件商店安装 Git，例如 Ubuntu Software。下载页为
      https://git-scm.com/download。

仓库、标签和分支
--------------------------------

如前文及 “:ref:`overview-manual/development-environment:git workflows and the yocto project`”
所述，:yocto_git:`/` 界面中的每个条目是独立 Git 仓库。

Git 跟踪内容变化，而非仅跟踪文件，通过分支组织新功能、文档等开发。树形
结构保存完整历史，也便于在本地大量试验。

仓库代表项目的全部开发。例如 :yocto_git:`yocto-docs </yocto-docs>` 包含
整个生命周期的修改，覆盖全部发行版。

git clone 创建与远程相同的本地副本，此后可本地开发。

Git 使用分支组织不同开发方向。yocto-docs 包含当前 &DISTRO_NAME_NO_CAP;、
master 及历史版本分支，可在 :yocto_git:`yocto-docs </yocto-docs/>` 的
Branch 标题下点击 ``[...]`` 查看。

master 代表当前或最新开发，其他分支是从它派生的方向。

克隆后可访问相同分支集合，并创建跟踪任一上游分支的本地工作分支。例如::

   $ cd ~
   $ git clone https://git.yoctoproject.org/yocto-docs -b &DISTRO_NAME_NO_CAP;


进入主目录后，clone 创建本地 yocto-docs，并检出跟踪
origin/&DISTRO_NAME_NO_CAP; 的 &DISTRO_NAME_NO_CAP; 分支。这里的修改最终
针对上游同名分支。

按分支名创建本地分支时，工作区匹配创建时该分支的 tip，可能不同于 master。
因此，检出 &DISTRO_NAME_NO_CAP; 与检出 master 并不相同。下面介绍如何得到
具体发行版快照。

Git 标签标记分支历史中的特定提交，通常用于发布前的最终提交等重要节点。
在 :yocto_git:`/yocto-docs/` 的 Tag 下点击 ``[...]`` 查看。

重要标签包括 kirkstone-4.0.30、scarthgap-5.0.1 和
&DISTRO_NAME_NO_CAP;-&DISTRO;，均代表发行版本。

本地克隆也可访问全部上游标签，并基于标签创建工作分支，得到该时刻的快照。
常用于检出特定版本，例如::

   $ cd ~
   $ git clone https://git.yoctoproject.org/yocto-docs
   $ cd yocto-docs
   $ git fetch --tags
   $ git checkout tags/&DISTRO_NAME_NO_CAP;-&DISTRO; -b my_&DISTRO_NAME_NO_CAP;-&DISTRO;


本地顶层目录为 yocto-docs。进入后，fetch 获取上游标签，checkout 创建并
检出 my_&DISTRO_NAME_NO_CAP;-&DISTRO;，指向
&DISTRO_NAME_NO_CAP;-&DISTRO; 标签对应提交。文件精确匹配该发行版。基于标签
检出的是特定时间点，而非持续跟进开发分支 tip。

基本命令
--------------

Git 命令很多，但理解理念后，只需少量基本操作就能工作，无需成为专家。
入门参考见 `Git 文档 <https://git-scm.com/docs>`__。

以下通常只列基本命令，不展开所有参数，完整用法见官方文档：

-  *git init：* 初始化空仓库。没有 .git 仓库就无法使用相关 Git 操作。

-  *git clone：* 创建与同事或上游仓库地位相等的本地副本。

-  *git add：* 将更新内容暂存到索引，提交前需暂存相应修改。

-  *git commit：* 为已暂存变化创建本地提交，记录历史，供维护者评估并最终
   推送到上游。

-  *git status：* 显示可能需暂存的修改，以及本地提交相对于上游的状态。

-  *git checkout branch-name：* 切换到已有本地分支，作用类似切换目录。

-  *git checkout -b working-branch upstream-branch：* 创建并检出跟踪上游的
   本地工作分支。用独立分支开发功能，便于失败时移除。

-  *git branch：* 列出本地分支，当前分支带星号。

-  *git branch -D branch-name：* 删除本地分支，不能删除当前所在分支。

-  *git pull \-\-rebase：* 获取并整合上游内容，保持同步，例如与
   &DISTRO_NAME_NO_CAP; 分支同步。--rebase 将本地提交保留在更新后历史顶部。

-  *git push repo-name local-branch:upstream-branch：* 将已提交本地变更推到
   跟踪的上游或贡献仓库，维护者再从中合并到主项目适当分支。

-  *git merge：* 合并本地分支。典型流程是在 main 基础上建临时分支，完成
   修改并提交，切回 main 后合并，完成后删除临时分支。

-  *git cherry-pick commits：* 从另一分支选择特定提交应用，适合不能整体
   合并但需要其中部分变更的情况。

-  *gitk：* 图形显示本地分支和变化，便于观察分歧。

   .. note::

      需要安装 gitk 软件包。

-  *git log：* 显示提交历史，无论是否已经推送。

-  *git grep：* 在已跟踪工作树文件、工作树登记的 blob 或指定树对象中
   搜索模式。

-  *git diff：* 逐行比较工作文件与 Git 已知版本，查看修改。

-  *git clean：* 从当前目录递归移除未受版本控制的文件，清理工作树。

-  *git reset：* 将当前 HEAD 重置到指定状态。

许可证
=========

开源项目面向公众，许可证结构各异。开源与自由软件许可证的演变历史可参考：

-  :wikipedia:`开源许可证历史 <Open-source_license>`

-  :wikipedia:`自由软件许可证历史 <Free_software_license>`

总体上，Yocto Project 广泛使用 MIT 许可证，允许在专有软件中复用，只需
随软件提供许可证。项目补丁遵循上游许可方案，MIT 详情见
:wikipedia:`此处 <MIT_License>`。

构建镜像时，系统使用已知许可证列表辅助合规，位于 OE-Core 的
:oe_git:`meta/files/common-licenses </openembedded-core/tree/meta/files/common-licenses>`。
构建完成后，所发现和使用的全部许可证列表保存在构建目录 tmp/deploy/licenses。

模块需要列表之外的许可证时，构建会警告。这些工具帮助开发者识别交付产品
必须遵守的许可，但潜在问题仍需开发者解决。

基础列表结合 SPDX 和 OSI 项目。
`SPDX Group <https://spdx.org>`__ 是 Linux Foundation 工作组，维护描述软件
包组件、许可证和版权的标准格式规范。
`OSI <https://opensource.org>`__ 致力于开源定义，并审查批准符合 OSD 的许可证。

组合后的许可证列表见 :term:`OpenEmbedded-Core (OE-Core)` 的
:oe_git:`meta/files/common-licenses </openembedded-core/tree/meta/files/common-licenses>`。

产品生命周期中的合规方法见
“:ref:`dev-manual/licenses:maintaining open source license compliance during your product's lifecycle`”。
