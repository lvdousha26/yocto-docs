.. SPDX-License-Identifier: CC-BY-SA-2.0-UK

版本 2.1 (krogoth)
=====================

本节介绍如何从上一版本迁移到 Yocto Project 2.1 版本（代号“krogoth”）。

.. _migration-2.1-variable-expansion-in-python-functions:

Python 函数中的变量展开
--------------------------------------

``${VARNAME}`` 等变量表达式不再在 Python 函数中自动展开。
这样 Python 函数可生成 shell 脚本或其他代码，而不意外展开其中的表达式。
依赖旧行为的代码应通过 ``d.getVar()`` 展开单个变量，
更复杂的表达式则使用 ``d.expand()``。

.. _migration-2.1-overrides-must-now-be-lower-case:

覆盖项必须使用小写
--------------------------------

覆盖项一直约定使用小写，现在这一点成为强制要求。
BitBake 数据存储假定字符为小写，以略微提升解析性能。
实际上，所有进入 :term:`OVERRIDES` 的值现在都必须为小写，例如
:term:`MACHINE`、:term:`TARGET_ARCH`、:term:`DISTRO`，
以及要使 ``_pn-``\ recipename 覆盖生效时的配方名称。

.. _migration-2.1-expand-parameter-to-getvar-and-getvarflag-now-mandatory:

``getVar()`` 和 ``getVarFlag()`` 必须提供 expand 参数
----------------------------------------------------------------------

过去未指定 expand 时默认 False，现在不再有默认值，必须明确指定。
所有省略最后一个 expand 参数的调用都需要更新。
可在层的根目录运行以下 ``sed`` 命令::

   $ sed -e 's:\(\.getVar([^,()]*\)):\1, False):g' -i `grep -ril getVar *`
   $ sed -e 's:\(\.getVarFlag([^,()]*,[^,()]*\)):\1, False):g' -i `grep -ril getVarFlag *`

.. note::

   这为将来将默认值改为更合理的 True 做准备。
   需要逐步迁移，因为突然改变默认值可能产生难以发现的副作用。

.. _migration-2.1-makefile-environment-changes:

Makefile 环境变更
----------------------------

:term:`EXTRA_OEMAKE` 默认值从 "-e MAKEFLAGS=" 改为 ""。
旧默认值源于历史偶然，导致许多类（如 :ref:`ref-classes-autotools` 和 ``module``）
及配方必须覆盖它，才能与合理的构建系统配合。升级时，依赖旧默认值的配方必须
将 :term:`EXTRA_OEMAKE` 设回 "-e MAKEFLAGS="，或通过该变量显式覆盖所需值。
通常仅当 Makefile 使用 "=" 而非 "?=" 为变量设置不适合交叉编译的默认值时，
才需要这样做。

.. _migration-2.1-libexecdir-reverted-to-prefix-libexec:

``libexecdir`` 恢复为 ``${prefix}/libexec``
------------------------------------------------

将 ``${libdir}/${BPN}`` 用作 ``libexecdir`` 与主流发行版不同，
后者使用 ``${prefix}/libexec`` 或 ``${libdir}``。
这也不符合 GNU 编码规范
（https://www.gnu.org/prep/standards/html_node/Directory-Variables.html）：
规范建议使用 ``${prefix}/libexec``，由软件包自身处理包专属的嵌套目录。
此外，各配方的 ``libexecdir`` 不同，使配方间调用安装在该目录的程序十分困难。
文件系统层次标准
（https://refspecs.linuxfoundation.org/FHS_3.0/fhs/ch04s07.html）
现在认可 ``${prefix}/libexec/``，允许发行版在 ``${prefix}/lib`` 和
``${prefix}/libexec`` 之间选择而不违反 FHS。

.. _migration-2.1-ac-cv-sizeof-off-t-no-longer-cached-in-site-files:

不再在 site 文件中缓存 ``ac_cv_sizeof_off_t``
--------------------------------------------------------

对于继承 :ref:`ref-classes-autotools` 的配方，不再在 ``autoconf`` 的 site 文件中
缓存 ``ac_cv_sizeof_off_t``。该值并非过去假定的每架构固定值，
而会随大文件支持是否启用而变化。大多数使用 ``autoconf`` 的软件不受影响。
但如果配方绕过了 :ref:`ref-classes-autotools` 的标准 :ref:`ref-tasks-configure`，
且软件使用非常旧的 ``autoconf``，配置时可能无法判断正确的 ``off_t`` 大小。

最佳做法是按需为软件打补丁，使类的默认实现正常工作，
让 ``autoreconf`` 成功生成有效的配置脚本，并移除自定义覆盖的
:ref:`ref-tasks-configure`，使用默认实现。

.. _migration-2.1-image-generation-split-out-from-filesystem-generation:

镜像生成与文件系统生成分离
------------------------------------------------------------

过去镜像配方的 :ref:`ref-tasks-rootfs` 先组装文件系统，再生成镜像。
本版本将镜像生成拆分为独立的 :ref:`ref-tasks-image` 任务，使操作和代码更清晰。

通常不会出现问题，但直接修改或引用 :ref:`ref-tasks-rootfs` 的定制可能需要更新。
尤其是原来添加在 :ref:`ref-tasks-rootfs` 后的任务，应改为置于
:ref:`ref-tasks-image-complete` 后，确保执行时机正确。

重构还将后处理定义和函数从 :ref:`ref-classes-image` 移至
:ref:`rootfs-postcommands <ref-classes-rootfs*>`，但功能保持不变。

.. _migration-2.1-removed-recipes:

已移除的配方
---------------

2.1 移除了以下配方：

-  ``gcc`` 4.8：保留 4.9 和 5.3。

-  ``qt4``：上游不再支持 Qt 4，全部 Qt 4.x 支持移至独立的 ``meta-qt4`` 层。

-  ``x11vnc``：移至 ``meta-oe``。

-  ``linux-yocto-3.14``：不再支持。

-  ``linux-yocto-3.19``：不再支持。

-  ``libjpeg``：由 ``libjpeg-turbo`` 取代。

-  ``pth``：已过时。

-  ``liboil``：不再需要，移至 ``meta-multimedia``。

-  ``gtk-theme-torturer``：不再需要，移至 ``meta-gnome``。

-  ``gnome-mime-data``：不再需要，移至 ``meta-gnome``。

-  ``udev``：由 ``eudev`` 取代，以便 ``sysvinit`` 与新内核兼容。

-  ``python-pygtk``：已过时。

-  ``adt-installer``：已过时，详情见“:ref:`migration-guides/migration-2.1:adt removed`”。

.. _migration-2.1-class-changes:

类变更
-------------

以下类有变化：

-  ``autotools_stage``：功能已由 :ref:`ref-classes-autotools` 提供，予以移除。
   继承旧类的配方应改为继承 :ref:`ref-classes-autotools`。

-  ``boot-directdisk``：并入 ``image-vm``。很少直接使用旧类，通常不会有问题。

-  ``bootimg``：并入 :ref:`ref-classes-image-live`。很少直接使用旧类，通常不会有问题。

-  ``packageinfo``：用途仅限于现已移除的 Hob 界面，因此移除。

.. _migration-2.1-build-system-ui-changes:

构建系统用户界面变更
-----------------------------------

构建系统用户界面有以下变更：

-  *基于 GTK+ 的 Hob*：无人维护，且基于过时的 GTK+ 2，因而移除。
   Toaster Web 界面功能更强且仍积极维护，详情见 Toaster 用户手册的
   “:ref:`toaster-manual/setup-and-use:using the toaster web interface`”。

-  *BitBake 的 "puccho" 界面*：无人维护且不再实用，予以移除。

.. _migration-2.1-adt-removed:

移除 ADT
-----------

应用开发工具包（ADT）已移除，因为其功能几乎完全与
:ref:`标准 SDK <sdk-manual/using:using the standard sdk>` 和
:ref:`可扩展 SDK <sdk-manual/extensible:using the extensible sdk>` 重叠。
这些 SDK 的构建和使用方法见 :doc:`/sdk-manual/index`。

.. note::

   Yocto Project Eclipse IDE 插件仍受支持，不受此变更影响。

.. _migration-2.1-poky-reference-distribution-changes:

Poky 参考发行版变更
-----------------------------------

Poky 发行版有以下变更：

-  ``meta-yocto`` 重命名为 ``meta-poky``，更准确地反映其提供 Poky 参考发行版的用途。
   ``meta-yocto-bsp`` 保持原名，因为它为 Yocto Project 提供参考机器，与 Poky 本身无关。
   :ref:`structure-build-conf-bblayers.conf` 中的引用应自动更新，
   除非其他位置依赖该名称，否则无需修改。

-  Poky 默认启用 :ref:`ref-classes-uninative`，隔离构建系统与主机发行版的 C 库，
   使不同主机发行版之间复用 native 共享状态产物成为可能。
   启用后，构建开始时会下载包含预构建 C 库的压缩包。

   该功能由 ``meta/conf/distro/include/yocto-uninative.inc`` 启用。
   非 Poky 发行版也可包含此文件，以启用相同功能。

   如需自建 ``uninative`` 压缩包，可构建 ``uninative-tarball`` 配方，
   通过 HTTP/HTTPS 等方式向构建机器提供它，并设置类似 ``yocto-uninative.inc`` 的配置。

-  Poky 现在默认在多数情况下禁用静态库生成，节省构建时间和产物空间。

   通过 ``meta/conf/distro/include/no-static-libs.inc`` 实现，
   非 Poky 发行版也可包含此文件启用相同功能。

   如果配置脚本不支持 ``--disable-static``，或确实需要静态库，
   配方可以设置以下变量，避免向配置命令行传入此选项::

      DISABLE_STATIC = ""

-  独立的 ``poky-tiny`` 发行版现在使用 musl C 库，而非大幅精简的 ``glibc``。
   musl 专为小体积设计，使发行版更小且更易维护。

   如果此前为 ``poky-tiny`` 定制了 ``glibc``，升级时需要针对 musl 重做这些定制。

.. _migration-2.1-packaging-changes:

打包变更
-----------------

打包有以下变更：

-  主 ``util-linux`` 包中的 ``runuser`` 和 ``mountpoint``，
   分别拆分到 ``util-linux-runuser`` 和 ``util-linux-mountpoint``。

-  ``python-elementtree`` 并入 ``python-xml``。

.. _migration-2.1-tuning-file-changes:

调优文件变更
-------------------

调优文件有以下变更：

-  ARM 调优包含文件移除 "no-thumb-interwork" 功能。
   ARM EABI 要求互操作，因此尝试通过调优禁用它已无意义。

   .. note::

      gcc 4.7 已弃用 ARM OABI 支持。

-  ``tune-cortexm*.inc`` 和 ``tune-cortexr4.inc`` 因测试不足而移除。
   在 OpenEmbedded 正式支持无 MMU 的 CPU 之前，若需要，最好在独立层维护这些文件。

.. _migration-2.1-supporting-gobject-introspection:

支持 GObject 自省
--------------------------------

本版本支持通过 GObject 自省生成 GLib Introspective Repository（GIR）文件，
这是从运行时环境访问基于 GObject 软件的标准机制。
可以启用、禁用并测试此数据的生成，详情见 Yocto Project 开发任务手册的
“:ref:`dev-manual/gobject-introspection:enabling gobject introspection support`”。

.. _migration-2.1-miscellaneous-changes:

其他变更
---------------------

其他变更如下：

-  最低 Git 版本提升到 1.8.3.1。主机发行版若没有足够新的版本，
   可以安装提供它的 :term:`buildtools`。更多信息见
   :ref:`ref-manual/system-requirements:required git, tar, python, make and gcc versions`。

-  移除存在错误且不完整的 RPM 4 包管理器支持，保留经过充分测试和维护的 RPM 5 支持。

-  过去，:term:`IMAGE_FEATURES` 不含 package-management 时，
   不论依赖如何都会移除以下软件包::

      update-rc.d
      base-passwd
      shadow
      update-alternatives
      run-postinsts

   2.1 起仅在 :term:`IMAGE_FEATURES` 包含 "read-only-rootfs" 时移除它们，
   因为即使没有包管理器，读写镜像也可能需要它们，
   例如运行时添加、修改或删除用户。

-  :ref:`devtool modify <dev-manual/devtool:use \`\`devtool modify\`\` to modify the source of an existing component>`
   现在默认提取源码，这是最常见的预期行为。``-x`` 和 ``--extract`` 不再产生操作。
   如需使用已有源码树，运行 ``devtool modify`` 时必须指定 ``-n`` 或 ``--no-extract``。

-  如果机器未提供 formfactor，或未声明是否连接键盘，默认假定连接了键盘，
   而不是没有键盘。这主要影响 Sato 界面。

-  ``.debug`` 目录现在自动打包。软件向非标准目录安装二进制文件时，
   无需再设置 ``FILES_${PN}-dbg`` 捕获相应 ``.debug`` 目录，系统会自动发现并添加。

-  :ref:`ref-classes-buildstats` 输出移除了不准确的磁盘和 CPU 百分比数据，
   改用 ``getrusage()`` 数据及修正的 IO 统计。读取该输出的自定义代码可能需要更新。

-  ``meta/conf/distro/include/package_regex.inc`` 已弃用，内容移至各个配方。

   .. note::

      此文件很可能在后续版本移除，建议删除配置中的所有引用。

-  ``meta-yocto-bsp`` 提供的 ``genericx86`` 和 ``genericx86-64`` 参考机器移除
   ``v86d/uvesafb``。多数现代 x86 开发板不需要它，它只会在启动时增加内核错误消息。
   若仍需 ``uvesafb`` 支持，只需将 ``v86d`` 加入镜像。

-  调试符号文件中现在移除构建系统根目录路径。因此，远程 GDB 使用未剥离的
   构建系统根目录的方式不再有效（该方式从未作为受支持方法记录）。
   支持的类似方案是将 ``IMAGE_GEN_DEBUGFS`` 设为 "1"，
   在镜像旁生成包含未剥离二进制文件和相关调试源码的配套调试镜像。
