.. SPDX-License-Identifier: CC-BY-SA-2.0-UK

*******************
系统要求
*******************

欢迎阅读《Yocto Project 参考手册》。本手册提供当前 Yocto Project
版本的参考信息。在掌握 Yocto Project 基础知识后使用本手册，效果最好。
它不是入门读物，也不需要从头到尾通读。使用 Yocto Project 期间，
可以按需查阅本手册中的变量定义、类说明等内容。

有关 Yocto Project 的入门信息，请参阅 :yocto_home:`Yocto Project 网站 <>`
和《Yocto Project 概览与概念手册》的
“:ref:`overview-manual/development-environment:the yocto project development environment`”章。

如果希望不先学习相关概念，直接使用 Yocto Project 快速构建镜像，
请按照 :doc:`/brief-yoctoprojectqs/index` 操作。
具体操作方法见 :doc:`/dev-manual/index`，
概览和概念性信息见 :doc:`/overview-manual/index`。

.. note::

   有关 Yocto Project 文档集的更多信息，请参阅
   :ref:`ref-manual/resources:links and related documentation` 一节。

最低可用磁盘空间
=======================

为 ``qemux86-64`` 机器构建 ``core-image-sato`` 之类的镜像，
系统至少需要 &MIN_DISK_SPACE; Gbytes 可用磁盘空间。
构建更复杂的镜像、同时运行多个构建，以及缓存构建产物以提高效率，
都需要更多磁盘空间。

如果磁盘空间不足，请参阅《开发任务手册》的
“:doc:`/dev-manual/disk-space`”一节。

.. _system-requirements-minimum-ram:

最低系统内存
==================

在具有 4 个 CPU 核心的旧系统上，只需 &MIN_RAM; Gbytes 内存，
就能为 ``qemux86-64`` 机器构建 ``core-image-sato`` 之类的镜像。
不过，尽可能增加内存和 CPU 核心数，可以显著加快构建。

.. _system-requirements-supported-distros:

受支持的 Linux 发行版
=============================

当前，Yocto Project 的 &DISTRO;（“&DISTRO_NAME;”）版本
支持以下发行版：

..
   Can be generated with yocto-autobuilder-helper's scripts/yocto-supported-distros.
   yocto-supported-distros --release master --config yocto-autobuilder2/config.py --output-format docs --check-worker-statuses

-  AlmaLinux 8
-  AlmaLinux 9
-  AlmaLinux 10
-  CentOS Stream 9
-  CentOS Stream 10
-  Debian 11
-  Debian 12
-  Debian 13
-  Fedora 42
-  Fedora 43
-  Fedora 44
-  openSUSE Leap 15.6
-  openSUSE Leap 16.0
-  Rocky Linux 8
-  Rocky Linux 9
-  Rocky Linux 10
-  Ubuntu 22.04 (LTS)
-  Ubuntu 24.04 (LTS)
-  Ubuntu 25.04
-  Ubuntu 25.10
-  Ubuntu 26.04 (LTS)

以下发行版版本仍在测试范围内，尽管发行组织已不再公开提供更新：

..
   This list contains EOL distros that are still tested on the Autobuilder
   (meaning there are running workers).
   See https://endoflife.date for information of EOL releases.

-  Fedora 42
-  openSUSE Leap 15.5
-  Ubuntu 25.04
-  Ubuntu 25.10

请注意，Yocto Project 无法获得这些版本可能提供的非公开更新。
因此，如果你使用此类更新，我们的测试参考价值有限。
此外，在较旧的发行版上可能需要使用 :term:`buildtools`，
以获得足够新的 Python 等工具。

最后，以下发行版版本曾在“&DISTRO_NAME;”的早期修订版中测试，
但现在已不再测试：

..
   On the master branch it does not really make sense to fill this list. We
   should maintain the list below on stable branches once we drop support for
   distributions.
   The list can be generated with yocto-autobuilder-helper's scripts/yocto-supported-distros:
   yocto-supported-distros --release <release> --config yocto-autobuilder2/config.py --output-format docs --old-distros

*此列表目前为空*

.. note::

   -  Yocto Project 团队尽力确保所有版本与每个正式支持的 Linux 发行版
      完全兼容，但仍可能遇到只发生在特定发行版上的问题。

   -  Yocto Project 版本针对上表中的稳定 Linux 发行版进行测试。
      其他发行版也应能使用，但未经过验证。

   -  尤其是滚动发行版和开发中的发行版，由于它们不断变化，
      Yocto Project 不支持它们，目前也没有支持计划。
      欢迎提交补丁和缺陷报告，但我们的优先级仍是上表中的受支持平台。

   -  如果你的 Linux 发行版不在上表中，建议获取 :term:`buildtools`
      或 :term:`buildtools-extended` 压缩包，其中包含相应 Yocto Project
      版本所需的主机工具。通常按照
      “:ref:`system-requirements-buildtools`”一节运行
      ``scripts/install-buildtools`` 即可。

   -  可以在 Windows 10 或更高版本、Windows Server 2019 或更高版本上，
      使用 Windows Subsystem For Linux v2 建立构建主机，
      但使用 WSL 2 的构建主机不在验证范围内。

      更多信息请参阅《Yocto Project 开发任务手册》的
      :ref:`dev-manual/start:setting up to use windows subsystem for linux (wsl 2)`
      一节。

   -  如果遇到问题，请到 :yocto_bugs:`Yocto Project Bugzilla <>`
      提交缺陷。我们希望了解你的使用体验。有关如何提交缺陷的信息，
      请参阅 Yocto Project 的
      :yocto_wiki:`Bugzilla Wiki 页面 </Bugzilla_Configuration_and_Bug_Tracking>`，
      以及《Yocto Project 与 OpenEmbedded 贡献者指南》的
      “:doc:`/contributor-guide/report-defect`”一节。

构建主机所需的软件包
====================================

若覆盖使用 Yocto Project 的全部构建场景，开发主机需要的软件包可能很多。
本节按 Linux 发行版和用途说明所需软件包。

.. _ubuntu-packages:

Ubuntu 和 Debian
-----------------

.. include:: ubuntu-debian-host-packages-nodocs.rst

此外，在 Debian 11 和 Ubuntu 22.04 之外的发行版上，安装以下软件包。
这两个版本请参阅下面的说明：

.. code-block:: console

   $ sudo apt-get install python3-websockets

.. note::

   Debian 11 和 Ubuntu 22.04 提供的 ``python3-websockets``
   不满足最低版本要求。此软件包用于从上游 Yocto Project 服务器获取
   预构建的 :ref:`共享状态 <overview-manual/concepts:shared state>` 产物。
   更多信息见 :ref:`ref-fragments-core-yocto-sstate-mirror-cdn`。

   要使用此功能，可以通过以下任一种方式获得正确版本的
   ``python3-websockets``：

   -  按照下文的 :ref:`system-requirements-buildtools` 一节，
      使用 :term:`buildtools` 压缩包。

   -  在虚拟环境中使用 `Pip <https://pip.pypa.io/en/stable/>`__
      安装 ``python3-websockets``，例如：

      .. code-block:: console

         $ python3 -m venv --clear ./yocto-docs-venv
         $ . ./yocto-docs-venv/bin/activate
         $ pip install websockets

构建项目文档手册需要以下软件包：

.. literalinclude:: ../tools/host_packages_scripts/ubuntu_docs.sh
   :language: shell

.. literalinclude:: ../tools/host_packages_scripts/pip3_docs.sh
   :language: shell

除了上述软件包，构建 PDF 格式文档还需要以下软件包：

.. literalinclude:: ../tools/host_packages_scripts/ubuntu_docs_pdf.sh
   :language: shell

Fedora 软件包
---------------

在运行受支持的 Fedora 发行版的无图形界面系统上，构建镜像需要以下软件包：

.. literalinclude:: ../tools/host_packages_scripts/fedora_essential.sh
   :language: shell

构建项目文档手册需要以下软件包：

.. literalinclude:: ../tools/host_packages_scripts/fedora_docs.sh
   :language: shell

.. literalinclude:: ../tools/host_packages_scripts/pip3_docs.sh
   :language: shell

除了上述软件包，构建 PDF 格式文档还需要以下软件包：

.. literalinclude:: ../tools/host_packages_scripts/fedora_docs_pdf.sh
   :language: shell

openSUSE Leap 软件包
----------------------

openSUSE Leap 15.6 软件包
~~~~~~~~~~~~~~~~~~~~~~~~~~~

在运行受支持的 openSUSE Leap 15.6 发行版的无图形界面系统上，构建镜像需要以下软件包：

.. literalinclude:: ../tools/host_packages_scripts/opensuse_essential_15.6.sh
   :language: shell

此外，openSUSE Leap 15.6 还需要安装并设置 :term:`buildtools` 压缩包，
因为该发行版提供的 Python 对 :term:`BitBake` 而言过旧。
更多信息见下文的 :ref:`system-requirements-buildtools` 一节。

构建项目文档手册需要以下软件包：

.. literalinclude:: ../tools/host_packages_scripts/opensuse_docs.sh
   :language: shell

.. literalinclude:: ../tools/host_packages_scripts/pip3_docs.sh
   :language: shell

除了上述软件包，构建 PDF 格式文档还需要以下软件包：

.. literalinclude:: ../tools/host_packages_scripts/opensuse_docs_pdf.sh
   :language: shell

openSUSE Leap 16.0 软件包
~~~~~~~~~~~~~~~~~~~~~~~~~~~

在运行受支持的 openSUSE Leap 16.0 发行版的无图形界面系统上，构建镜像需要以下软件包：

.. literalinclude:: ../tools/host_packages_scripts/opensuse_essential_16.0.sh
   :language: shell

构建项目文档手册需要以下软件包：

.. literalinclude:: ../tools/host_packages_scripts/opensuse_docs.sh
   :language: shell

.. literalinclude:: ../tools/host_packages_scripts/pip3_docs.sh
   :language: shell

除了上述软件包，构建 PDF 格式文档还需要以下软件包：

.. literalinclude:: ../tools/host_packages_scripts/opensuse_docs_pdf.sh
   :language: shell

AlmaLinux 软件包
------------------

在运行受支持的 AlmaLinux 发行版的无图形界面系统上，构建镜像需要以下软件包：

.. literalinclude:: ../tools/host_packages_scripts/almalinux_essential.sh
   :language: shell

.. include:: buildtools-alma-centos-rocky-9.rst

.. note::

   -  Extra Packages for Enterprise Linux（即 ``epel-release``）
      是一组在 RHEL/CentOS 上构建的 Fedora 软件包，
      便于安装企业级 Linux 默认不包含的软件包。
      需要单独安装这些软件包。

   -  ``PowerTools/CRB`` 仓库提供 ``rpcgen`` 和 ``texinfo`` 等额外软件包。

   -  ``makecache`` 命令会使用 ``epel-release`` 提供的额外元数据。

构建项目文档手册需要以下软件包：

.. literalinclude:: ../tools/host_packages_scripts/almalinux_docs.sh
   :language: shell

.. literalinclude:: ../tools/host_packages_scripts/pip3_docs.sh
   :language: shell

除了上述软件包，构建 PDF 格式文档还需要以下 TeX Live 软件包，
可使用 `TeX Live 软件包管理器 <https://tug.org/texlive/tlmgr.html>`__ 安装：

.. literalinclude:: ../tools/host_packages_scripts/tlmgr_docs_pdf.sh
   :language: shell

.. warning::

   上述 TeX Live 安装方式仅适用于 `x86_64` 主机。

构建 PDF 文档之前，设置 ``PATH`` 以使用已安装的软件包。
其中 ``${textooldir}`` 指向上一步的 TeX Live 安装位置：

.. code-block:: console

   $ export PATH="${PATH}:${textooldir}/tl/bin/x86_64-linux"

CentOS Stream 软件包
----------------------

在运行受支持的 CentOS Stream 发行版的无图形界面系统上，构建镜像需要以下软件包：

.. literalinclude:: ../tools/host_packages_scripts/centosstream_essential.sh
   :language: shell

.. include:: buildtools-alma-centos-rocky-9.rst

构建项目文档手册需要以下软件包：

.. literalinclude:: ../tools/host_packages_scripts/centosstream_docs.sh
   :language: shell

.. literalinclude:: ../tools/host_packages_scripts/pip3_docs.sh
   :language: shell

除了上述软件包，构建 PDF 格式文档还需要以下 TeX Live 软件包，
可使用 `TeX Live 软件包管理器 <https://tug.org/texlive/tlmgr.html>`__ 安装：

.. literalinclude:: ../tools/host_packages_scripts/tlmgr_docs_pdf.sh
   :language: shell

.. warning::

   上述 TeX Live 安装方式仅适用于 `x86_64` 主机。

构建 PDF 文档之前，设置 ``PATH`` 以使用已安装的软件包。
其中 ``${textooldir}`` 指向上一步的 TeX Live 安装位置：

.. code-block:: console

   $ export PATH="${PATH}:${textooldir}/tl/bin/x86_64-linux"

RockyLinux 软件包
-------------------

在运行受支持的 RockyLinux 发行版的无图形界面系统上，构建镜像需要以下软件包：

.. literalinclude:: ../tools/host_packages_scripts/rockylinux_essential.sh
   :language: shell

.. include:: buildtools-alma-centos-rocky-9.rst

.. note::

   -  Extra Packages for Enterprise Linux（即 ``epel-release``）
      是一组在 RHEL/CentOS 上构建的 Fedora 软件包，
      便于安装企业级 Linux 默认不包含的软件包。
      需要单独安装这些软件包。

   -  ``PowerTools/CRB`` 仓库提供 ``rpcgen`` 和 ``texinfo`` 等额外软件包。

   -  ``makecache`` 命令会使用 ``epel-release`` 提供的额外元数据。

构建项目文档手册需要以下软件包：

.. literalinclude:: ../tools/host_packages_scripts/rockylinux_docs.sh
   :language: shell

.. literalinclude:: ../tools/host_packages_scripts/pip3_docs.sh
   :language: shell

除了上述软件包，构建 PDF 格式文档还需要以下 TeX Live 软件包，
可使用 `TeX Live 软件包管理器 <https://tug.org/texlive/tlmgr.html>`__ 安装：

.. literalinclude:: ../tools/host_packages_scripts/tlmgr_docs_pdf.sh
   :language: shell

.. warning::

   上述 TeX Live 安装方式仅适用于 `x86_64` 主机。

构建 PDF 文档之前，设置 ``PATH`` 以使用已安装的软件包。
其中 ``${textooldir}`` 指向上一步的 TeX Live 安装位置：

.. code-block:: console

   $ export PATH="${PATH}:${textooldir}/tl/bin/x86_64-linux"

.. _system-requirements-buildtools:

所需的 Git、tar、Python、make 和 gcc 版本
================================================

要使用构建系统，开发主机上的工具必须满足以下版本要求：

-  Git &MIN_GIT_VERSION; 或更高版本

-  tar &MIN_TAR_VERSION; 或更高版本

-  Python &MIN_PYTHON_VERSION; 或更高版本

-  GNU make &MIN_MAKE_VERSION; 或更高版本

如果开发主机未满足所有要求，可以安装包含这些工具的
:term:`buildtools` 压缩包。既可以下载预构建的压缩包，
也可以使用 BitBake 自行构建。

此外，开发主机上的 gcc 必须满足以下版本要求：

-  gcc &MIN_GCC_VERSION; 或更高版本

如果开发主机不满足此要求，可以安装 :term:`buildtools-extended`
压缩包，其中包含额外工具，相当于 Debian/Ubuntu 的 ``build-essential`` 包。

如果系统的 make 版本存在问题（例如没有打补丁的 make 4.2.1），
而其他主机工具可用，则可以改用 :term:`buildtools-make` 压缩包。

以下各节介绍安装 :term:`buildtools`、:term:`buildtools-extended`
或 :term:`buildtools-make` 工具集的三种方式。

使用 ``install-buildtools`` 脚本安装预构建的 ``buildtools`` 压缩包
--------------------------------------------------------------------------------

使用 ``install-buildtools`` 脚本是三种方式中最简单的。
它会下载预构建的 :term:`buildtools` 安装程序，并自动安装工具：

#. 执行 ``install-buildtools`` 脚本。例如::

      $ cd /path/to/bitbake-builds
      $ ./layers/openembedded-core/scripts/install-buildtools \
        --without-extended-buildtools \
        --base-url &YOCTO_DL_URL;/releases/yocto \
        --release yocto-&DISTRO; \
        --installer-version &DISTRO;

   执行期间会下载 :term:`buildtools` 压缩包，验证下载文件的校验和，
   运行安装程序，并执行基本检查，确保安装后可以正常工作。

   为避免需要 ``sudo`` 权限，``install-buildtools`` 脚本默认让安装程序
   安装到以下位置::

      /path/to/bitbake-builds/buildtools

   如果开发主机需要 :term:`buildtools-extended` 压缩包提供的额外工具，
   可以改为使用默认参数执行 ``install-buildtools`` 脚本::

      $ cd /path/to/bitbake-builds
      $ ./layers/openembedded-core/scripts/install-buildtools

   如果开发主机的 ``make`` 版本存在问题，只需要一个已知正常的
   ``make`` 版本，可以使用 ``--make-only`` 选项::

      $ cd /path/to/bitbake-builds
      $ ./layers/openembedded-core/scripts/install-buildtools --make-only

#. 使用如下命令加载工具环境设置脚本::

      $ source /path/to/bitbake-builds/buildtools/environment-setup-x86_64-pokysdk-linux

   加载设置脚本后，工具会加入 ``PATH``，运行工具所需的其他环境变量
   也会初始化。此时即可使用正常工作的 Git、tar、Python 和 ``chrpath``。
   对于 :term:`buildtools-extended` 压缩包，还可使用 ``gcc``、``make``，
   以及 ``packagegroup-core-buildessential`` 包含的其他工具。

下载预构建的 ``buildtools`` 压缩包
----------------------------------------------

如果不想使用 ``install-buildtools`` 脚本，
可以按照以下步骤自行下载并运行预构建的 :term:`buildtools` 安装程序：

#. 访问 :yocto_dl:`/releases/yocto/&DISTRO_REL_LATEST_TAG;/buildtools/`，
   找到并下载对应主机架构和所需工具集的 ``.sh`` 文件；工具集可选
   :term:`buildtools`、:term:`buildtools-extended` 或 :term:`buildtools-make`。

#. 执行安装脚本。以下是传统安装程序的示例::

      $ sh ~/Downloads/x86_64-buildtools-nativesdk-standalone-&DISTRO;.sh

   以下是扩展安装程序的示例::

      $ sh ~/Downloads/x86_64-buildtools-extended-nativesdk-standalone-&DISTRO;.sh

   仅安装 make 的安装程序示例::

      $ sh ~/Downloads/x86_64-buildtools-make-nativesdk-standalone-&DISTRO;.sh

   执行过程中会提示选择安装目录，
   例如可以选择 ``/home/your-username/buildtools``。

#. 按照安装脚本的提示，加载工具环境设置脚本::

      $ source /home/your_username/buildtools/environment-setup-x86_64-pokysdk-linux

   加载设置脚本后，工具会加入 ``PATH``，运行工具所需的其他环境变量
   也会初始化。此时即可使用正常工作的 Git、tar、Python 和 ``chrpath``。
   对于 :term:`buildtools-extended` 压缩包，还可使用 ``gcc``、``make``，
   以及 ``packagegroup-core-buildessential`` 包含的其他工具。

自行构建 ``buildtools`` 压缩包
----------------------------------------

只有在已有能够运行 BitBake 的构建主机时，
才适合自行构建并运行 :term:`buildtools` 安装程序。
使用该机器构建 ``.sh`` 文件，然后将它传输到不满足 Git、tar、Python
（或 gcc）最低要求的机器上运行。

以下是自行构建并运行 :term:`buildtools` 安装程序的步骤：

#. 在能够运行 BitBake 的机器上，确保已通过设置脚本
   （:ref:`structure-core-script`）设置构建环境。

#. 运行 BitBake 命令构建压缩包::

      $ bitbake buildtools-tarball

   或者构建扩展压缩包::

      $ bitbake buildtools-extended-tarball

   或者构建仅包含 make 的压缩包::

      $ bitbake buildtools-make-tarball

   .. note::

       :term:`SDKMACHINE` 变量决定构建用于 32 位还是 64 位系统的工具。

   构建完成后，可以在 :term:`Build Directory` 的 ``tmp/deploy/sdk``
   子目录中找到用于安装工具的 ``.sh`` 文件。
   安装程序的文件名包含“buildtools”或“buildtools-extended”。

#. 将 ``.sh`` 文件从构建主机传输到不满足 Git、tar、Python
   （或 gcc）要求的机器。

#. 在该机器上运行 ``.sh`` 文件安装工具。
   以下是传统安装程序的示例::

      $ sh ~/Downloads/x86_64-buildtools-nativesdk-standalone-&DISTRO;.sh

   对于扩展安装程序::

      $ sh ~/Downloads/x86_64-buildtools-extended-nativesdk-standalone-&DISTRO;.sh

   对于仅安装 make 的安装程序::

      $ sh ~/Downloads/x86_64-buildtools-make-nativesdk-standalone-&DISTRO;.sh

   执行过程中会提示选择安装目录，
   例如可以选择 ``/home/your_username/buildtools``。

#. 使用如下命令加载工具环境设置脚本::

      $ source /home/your_username/buildtools/environment-setup-x86_64-poky-linux

   加载设置脚本后，工具会加入 ``PATH``，运行工具所需的其他环境变量
   也会初始化。此时即可使用正常工作的 Git、tar、Python 和 ``chrpath``。
   对于 :term:`buildtools-extended` 压缩包，还可使用 ``gcc``、``make``，
   以及 ``packagegroup-core-buildessential`` 包含的其他工具。
