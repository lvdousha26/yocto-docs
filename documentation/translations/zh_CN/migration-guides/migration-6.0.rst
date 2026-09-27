.. SPDX-License-Identifier: CC-BY-SA-2.0-UK

.. |yocto-codename| replace:: wrynose
.. |yocto-ver| replace:: 6.0
.. 注意：下方锚点 ID 不能包含替换变量，因此请使用上方 |yocto-ver| 的值。

|yocto-ver| (|yocto-codename|) 迁移说明
**************************************************

本节介绍如何从上一版本迁移到 Yocto Project |yocto-ver| 版本
（代号“|yocto-codename|”）。新功能与增强功能列表见
:doc:`/migration-guides/release-notes-6.0`。

|yocto-ver| (|yocto-codename|) 是继 5.0 (scarthgap) 之后的新长期支持版本。
如果从 5.0 迁移，请务必阅读之前的迁移指南：

-  :doc:`/migration-guides/migration-5.1`
-  :doc:`/migration-guides/migration-5.2`
-  :doc:`/migration-guides/migration-5.3`

另请参阅此前各版本的新功能与增强功能列表：

-  :doc:`/migration-guides/release-notes-5.1`
-  :doc:`/migration-guides/release-notes-5.2`
-  :doc:`/migration-guides/release-notes-5.3`

支持的内核版本
-------------------------

本版本将 :term:`OLDEST_KERNEL` 设置为 5.15，因此默认不支持更旧的内核。
详情见 :ref:`4.3 迁移说明 <migration-4.3-supported-kernel-versions>`。

支持的发行版
-----------------------

与此前版本相比，新增支持在以下 GNU/Linux 发行版上运行 BitBake：

-  Fedora 43
-  openSUSE Leap 16.0
-  Ubuntu 26.04 (LTS)

同时，不再支持以下较早的发行版：

-  Fedora 39
-  Fedora 40
-  Fedora 41
-  openSUSE Leap 15.5

参见 :ref:`所有受支持的发行版 <system-requirements-supported-distros>`。

移除的 BitBake 获取器
----------------------------

以下 :term:`BitBake` :ref:`获取器 <bitbake:bb-fetchers>` 已被禁用或移除：

-  由于安全问题（:bitbake_rev:`355cd226e0720a9ed7683bb01c8c0a58eee03664`）
   和缺乏维护，``npm`` 和 ``npmsw`` （:wikipedia:`NPM <Npm>`）获取器已被禁用。

   所有相关测试也已禁用。

-  移除对 :wikipedia:`Bazaar <GNU_Bazaar>` 获取器的支持
   (:bitbake_rev:`8e057d54f09ca0a1fb64c716da6b66f0ce4555b0`)。

-  移除对 `OSC <https://github.com/openSUSE/osc>`__ 获取器的支持
   (:bitbake_rev:`99497c1317788894cb00ecbb395df8693653f224`)。

-  移除对 `CVS` 获取器的支持
   (:bitbake_rev:`5427500e4f23580962126d2b27ed627ca237fe4a`)。

:term:`INIT_MANAGER` 的默认定义改为 ``systemd``
----------------------------------------------------------------

:oe_git:`defaultsetup.conf </openembedded-core/tree/meta/conf/distro/defaultsetup.conf>`
文件中 :term:`INIT_MANAGER` 的默认定义由 ``none`` 改为 ``systemd``。

这意味着使用默认发行版设置（显示为 ``nodistro`` :term:`DISTRO`）的用户
将以 :wikipedia:`systemd <Systemd>` 作为默认初始化管理器。

这不会改变 :term:`Poky` 发行版的默认初始化管理器，它仍为
:wikipedia:`SysVinit <UNIX_System_V>`。

若要改回 :wikipedia:`SysVinit <UNIX_System_V>`，可在自己的 :term:`DISTRO`
配置文件中指定 :term:`INIT_MANAGER`::

   INIT_MANAGER = "sysvinit"

更多信息见提交 :oecore_rev:`0b4061c5d50261f826d0edb4b478d2d305274b7c`。

默认 :term:`DISTRO_FEATURES` 和 :term:`MACHINE_FEATURES` 的提供方式变更
----------------------------------------------------------------------------------------

:term:`OpenEmbedded Build System` 提供默认 :term:`DISTRO_FEATURES` 和
:term:`MACHINE_FEATURES` 的方式发生了变化。

``DISTRO_FEATURES_BACKFILL``、``DISTRO_FEATURES_BACKFILL_CONSIDERED``、
``DISTRO_FEATURES_DEFAULT``、``MACHINE_FEATURES_BACKFILL`` 和
``MACHINE_FEATURES_BACKFILL_CONSIDERED`` 变量现已过时。

取而代之的是 :term:`DISTRO_FEATURES_DEFAULTS`、:term:`DISTRO_FEATURES_OPTED_OUT`、
:term:`MACHINE_FEATURES_DEFAULTS` 和 :term:`MACHINE_FEATURES_OPTED_OUT`。

建议用户按以下方式迁移到这些变量：

-  对于 :term:`DISTRO_FEATURES`：

   -  如果此前为 :term:`DISTRO_FEATURES` 赋值时未使用 ``DISTRO_FEATURES_DEFAULT``，
      现在会自动添加默认功能（来自 :term:`DISTRO_FEATURES_DEFAULTS`）。
      需要检查这些功能，并将不想使用的功能加入 :term:`DISTRO_FEATURES_OPTED_OUT`。

   -  ``DISTRO_FEATURES_DEFAULT`` 已不再使用。新变量名略有不同
      （:term:`DISTRO_FEATURES_DEFAULTS`），以确保尚未适应新命名的层不会意外使用它。

   -  如果此前设置了 ``DISTRO_FEATURES_BACKFILL_CONSIDERED``，
      请改用新的 :term:`DISTRO_FEATURES_OPTED_OUT` 变量。

   -  如果此前修改了 ``DISTRO_FEATURES_BACKFILL``，请移除这些赋值并按上述说明操作。

-  对于 :term:`MACHINE_FEATURES`：

   -  :term:`MACHINE_FEATURES` 现在会自动添加默认功能
      （来自 :term:`MACHINE_FEATURES_DEFAULTS`）。需要检查这些功能，
      并将不想使用的功能加入 :term:`MACHINE_FEATURES_OPTED_OUT`。

   -  如果此前设置了 ``MACHINE_FEATURES_BACKFILL_CONSIDERED``，
      请改用新的 :term:`MACHINE_FEATURES_OPTED_OUT` 变量。

   -  如果此前修改了 ``MACHINE_FEATURES_BACKFILL``，请移除这些赋值并按上述说明操作。

更多信息见提交 :oecore_rev:`159148f4de2595556fef6e8678578df83383857b` 和
:oecore_rev:`3194d6868dd14e40ae670db089e5bf6f862d3044`。

默认启用的 :term:`DISTRO_FEATURES` 列表变更
-----------------------------------------------------------------

:oe_git:`meta/conf/bitbake.conf </openembedded-core/tree/meta/conf/bitbake.conf>`
现在默认启用以下 :term:`DISTRO_FEATURES`：

-  ``multiarch``：启用支持多种架构的应用程序构建。

-  ``opengl``：包含 Open Graphics Library，这是用于渲染二维和三维图形的
   跨语言、多平台应用程序编程接口。

-  ``ptest``：为支持的软件配方启用软件包测试构建。若要将构建出的
   :ref:`ref-classes-ptest` 软件包加入镜像，请在镜像配方的
   :term:`IMAGE_FEATURES` 中添加 ``ptest-pkgs``。

-  ``vulkan``：包含对 :wikipedia:`Vulkan API <Vulkan>` 的支持。

-  ``wayland``：包含 Wayland 显示服务器协议及其支持库。

更多信息见提交 :oecore_rev:`2e1e7c86064ce36580953650b27cca9ae7c269c4`。

从 :yocto_git:`meta-poky </meta-yocto/tree/meta-poky>` 移除默认配置模板
------------------------------------------------------------------------------------------------

``meta-poky/conf/templates/default`` 中的配置模板已移除，因为现在统一由
:term:`OpenEmbedded-Core (OE-Core)` 的 :oecore_path:`meta/conf/templates/default`
提供。

两组默认模板之间的差异见提交
:meta_yocto_rev:`ac300baea7314ea3c80f2330b2a993f729f32150`。

:ref:`ref-classes-native` 和 :ref:`ref-classes-cross` 类的 :term:`DEBUG_BUILD` 变更
------------------------------------------------------------------------------------------------

此前，全局将 :term:`DEBUG_BUILD` 设置为 "1" 会阻止 :term:`OpenEmbedded Build System`
剥离目标、:ref:`ref-classes-native` 和 :ref:`ref-classes-cross` 二进制文件。
现在的行为改为，设置该变量时仅剥离 **目标** 二进制文件。

可以在 :term:`configuration file` 中添加以下两行来恢复此前的行为::

   INHIBIT_SYSROOT_STRIP:class-cross = "${@oe.utils.vartrue('DEBUG_BUILD', '1', '', d)}"
   INHIBIT_SYSROOT_STRIP:class-native = "${@oe.utils.vartrue('DEBUG_BUILD', '1', '', d)}"

更多信息见提交 :oecore_rev:`3c29afed1dc00ee8bccf93b8927d5ef2824065f6`。

.. _ref-migration-6-0-u-boot-config-flow-changes:

U-Boot 配置流程变更（:ref:`ref-classes-uboot-config`）
-------------------------------------------------------------------

过去，声明多个 U-Boot 配置时，每个配置完全由一个 :term:`UBOOT_CONFIG`
变量标志定义，例如::

   UBOOT_CONFIG ??= "foo bar"
   UBOOT_CONFIG[foo] = "config,images,binary"
   UBOOT_CONFIG[bar] = "config2,images2,binary2"

现在已拆分为更多变量标志，例如::

   UBOOT_CONFIG ??= "foo bar"
   UBOOT_CONFIG[foo] = "config"
   UBOOT_CONFIG[bar] = "config2"

   UBOOT_CONFIG_IMAGE_FSTYPES[bar] = "fstype"

   UBOOT_CONFIG_BINARY[foo] = "binary"

   UBOOT_CONFIG_MAKE_OPTS[foo] = "FOO=1"
   UBOOT_CONFIG_MAKE_OPTS[bar] = "BAR=1"

   UBOOT_CONFIG_FRAGMENTS[foo] = "foo.fragment"

完整信息见 :ref:`ref-classes-uboot-config` 文档。

目前仍支持旧方式，但将在下一个版本移除。建议用户迁移到新方式。

更多信息见提交 :oecore_rev:`cd9e7304481b24b27df61c03ad73496d18e4d47c`。

.. note::

   单配置构建没有变化，仍使用以下语句声明::

      UBOOT_MACHINE = "config"
      UBOOT_BINARY = "u-boot.bin"

不再自动导出与 :ref:`ref-classes-pkgconfig` 相关的变量
-----------------------------------------------------------------------------------

:term:`PKG_CONFIG_PATH` 等所有与 :ref:`ref-classes-pkgconfig` 相关的变量，
不再在 :oe_git:`meta/conf/bitbake.conf </bitbake/tree/meta/conf/bitbake.conf>`
中通过 :ref:`export <bitbake:bitbake-user-manual/bitbake-user-manual-metadata:Exporting
Variables to the Environment>` 指令导出。

这些 ``export`` 语句已移至 :ref:`ref-classes-pkgconfig` 类。因此，使用这些变量但尚未
继承 :ref:`ref-classes-pkgconfig` 类的配方，现在应通过以下语句继承此类::

   inherit pkgconfig

更多信息见提交 :oecore_rev:`68d2d38483efada7bc2409e10508b03a7431caff`。

:ref:`ref-classes-vex` 输出 JSON 文档的扩展名变更
--------------------------------------------------------------------

继承 :ref:`ref-classes-vex` 类的镜像配方会生成额外的 JSON 文档，
其后缀过去为 ``.json``。例如，构建继承该类的 ``core-image-minimal`` 镜像配方，
过去会生成以下文件::

   core-image-minimal-qemuarm64.rootfs.json

该文件的后缀现在改为 ``.vex.json``。以上例为例，同一文件现在命名为::

   core-image-minimal-qemuarm64.rootfs.vex.json

移除 SPDX 2.2 支持
----------------------------

已移除通过 ``create-spdx-2.2`` 类生成 SPDX 2.2 文档的支持：

.. code-block::

   Removes SPDX 2.2 support in favor of SPDX 3 support being the only
   option. The SPDX 3 data is far superior to SPDX 2.2 and thus more useful
   for SBoM uses cases.

更多信息见提交 :oecore_rev:`12abd0574c267bade0962ecb39d9e8da8c56842b`。

建议用户迁移到 :ref:`ref-classes-create-spdx` 类提供的 SDPX 3.0。

移除 ``cve-check`` 类
---------------------------

``cve-check`` 类已移除，由 :ref:`ref-classes-sbom-cve-check` 类取代。
以下引用移除该类的提交（:oecore_rev:`00de455f8d3aeca880129d23e8cfb7e246404699`）：

.. code-block:: text

   It's been long known that the cve-check class in oe-core is not that
   usable in the real world, for more details see "Future of CVE scanning
   in Yocto"[1].  This mail proposed an alternative direction that included
   a CVE scanning tool that can be ran both during the build and afterwards,
   so that periodic scans of a previously build image is possible.

   Last year, Bootlin wrote sbom-cve-check[2] and I compared this to my
   proposal in "Comparing cve-check with sbom-cve-check"[3], concluding
   that this is likely the missing piece.

   Support for sbom-cve-check has been merged into oe-core, and the
   cve-check class is now obsolete. So that we don't have to maintain it for
   the four-year lifecycle of the Wrynose release, delete it.

   This patch also deletes the database fetcher recipes, and the test cases
   that were specific to cve-check.  Note that the oe.cve_check library
   still exists as this is used by the SPDX classes.

   [1] https://lore.kernel.org/openembedded-core/7D6E419E-A7AE-4324-966C-3552C586E452@arm.com/
   [2] https://github.com/bootlin/sbom-cve-check
   [3] https://lore.kernel.org/openembedded-core/2CD10DD9-FB2A-4B10-B98A-85918EB6B4B7@arm.com/

建议目前使用 ``cve-check`` 类的用户切换到 :ref:`ref-classes-sbom-cve-check`：

-  应移除以下赋值::

      INHERIT += "cve-check"

   并替换为::

      OE_FRAGMENTS += "core/yocto/sbom-cve-check"

   这将启用 :ref:`ref-classes-sbom-cve-check` 类及其推荐设置。

   构建镜像后，会在部署目录（:term:`DEPLOY_DIR_IMAGE`）中部署两个文件：

   -  以 ``.sbom-cve-check.yocto.json`` 结尾的文件：输出的 JSON 报告，
      格式与 ``cve-check`` 类部署的报告相同。

   -  以 ``.sbom-cve-check.spdx.json`` 结尾的文件：标注了漏洞 CVE 的 SPDX 报告。

-  ``cve-check`` 类原来部署于 :term:`DEPLOY_DIR_IMAGE`、以 ``.cve.txt`` 结尾的
   摘要文件不再默认部署。可以在配置文件中添加以下语句恢复它::

      SBOM_CVE_CHECK_EXPORT_VARS:append = " SBOM_CVE_CHECK_EXPORT_SUMMARY"

   这会部署一个以 ``.cve.txt`` 结尾的新文件，其格式与此前 ``cve-check`` 类
   部署的摘要相同。

   更多信息见 :term:`SBOM_CVE_CHECK_EXPORT_VARS` 文档。

-  ``CVE_CHECK_SHOW_WARNINGS`` 原来用于控制 ``cve-check`` 在发现未修补的 CVE 时
   是否显示警告。该变量现已移除，由功能相同的 :term:`SBOM_CVE_CHECK_SHOW_WARNINGS`
   取代。

更多信息见 Yocto Project 安全手册的 :doc:`/security-manual/vulnerabilities` 一节。

:term:`CVE_PRODUCT` 字符转义变更
---------------------------------------------

:term:`CVE_PRODUCT` 变量指定将配方名称与上游
`NIST CVE 数据库 <https://nvd.nist.gov/>`__ 中的名称进行匹配时使用的名称，
过去要求对特殊字符进行转义。

现在不再需要如此。例如，``webkitgtk`` 配方的 :term:`CVE_PRODUCT` 不应再写成
``webkitgtk\+``，而应写成 ``webkitgtk+``。

建议用户检查 :term:`CVE_PRODUCT` 的赋值，移除所有特殊字符转义。

.. _ref-migration-6-0-wic-sector-size-change:

应将 :term:`WIC_SECTOR_SIZE` 替换为 ``--sector-size``
---------------------------------------------------------------------

:term:`WIC_SECTOR_SIZE` 变量此前用于定义 :doc:`WIC </dev-manual/wic>` 工具
生成的分区的扇区大小。``wic`` 命令行工具现在支持 ``--sector-size`` 参数，
用于替代该变量。

虽然配方中仍可使用此变量，但使用时现在会在控制台显示警告::

   DEPRECATED: WIC_SECTOR_SIZE is deprecated, use the --sector-size command-line argument instead.

可通过 :term:`WIC_CREATE_EXTRA_ARGS` 变量使用 ``--sector-size`` 命令行参数。

例如，原来的 :term:`WIC_SECTOR_SIZE` 赋值::

   WIC_SECTOR_SIZE = "4096"

应替换为::

   WIC_CREATE_EXTRA_ARGS += "--sector-size 4096"

更多信息见提交 :oecore_rev:`b50d6debf7baa555fbfb3521c4f952675bba2d37`。

将 :doc:`WIC </dev-manual/wic>` kickstart 文件移至 ``files/wic``
----------------------------------------------------------------------------

:doc:`WIC </dev-manual/wic>` kickstart 文件（:doc:`WKS </ref-manual/kickstart>` 文件）
应移至其所属层的 ``files/wic/`` 目录。

否则构建将失败，并显示说明如何移动这些文件的错误，例如::

   wic/wks files at ../meta-custom/wic need to be moved to files/wic within the layer to be found/used
   wic/wks files at ../meta-custom/scripts/lib/wic/canned-wks need to be moved to files/wic within the layer to be found/used

例如，撰写本文时 :term:`OpenEmbedded-Core (OE-Core)` 的 "meta" 层内容如下::

   meta/files/wic
   ├── common.wks.inc
   ├── directdisk-bootloader-config.cfg
   ├── directdisk-bootloader-config.wks
   ├── directdisk-gpt.wks
   ├── directdisk-multi-rootfs.wks
   ├── directdisk.wks
   ├── efi-bootdisk.wks.in
   ├── efi-uki-bootdisk.wks.in
   ├── mkefidisk.wks
   ├── mkhybridiso.wks
   ├── qemuloongarch.wks
   ├── qemuriscv.wks
   ├── qemux86-directdisk.wks
   ├── sdimage-bootpart.wks
   └── systemd-bootdisk.wks

该变更不影响 :ref:`WIC 插件 <dev-manual/wic:Using the Wic
Plugin Interface>`，它们应继续放在 ``scripts/lib/wic/plugins/source/``。

移除 systemd 中的 SysVinit 兼容支持
---------------------------------------------------------

已移除 :wikipedia:`systemd <Systemd>` 对 :wikipedia:`SysVinit <UNIX_System_V>`
的兼容支持。

原因是 `systemd` 的 `近期公告
<https://github.com/systemd/systemd/releases/tag/v260-rc1>`__ 表示计划移除
对 `SysVinit` 的兼容支持。

这意味着不能再同时使用 ``systemd`` 和 ``sysvinit``
:term:`发行版功能 <DISTRO_FEATURES>`。

建议用户完全切换到其中一种初始化管理器。

更多信息见提交 :oecore_rev:`d9ec9e20eebc062d084dd76b59d665994e0cb51b`。

已移除的配方
---------------

本版本移除了以下配方：

-  ``jquery``：此配方最后的使用者是可复现性测试，但这些测试已在
   :oecore_rev:`d3ee5497b1ce6eb487419f6d821c3ad38491e5ec` 中改用 `jQuery` CDN
   （见 :oecore_rev:`aae793a17e7d03293a9625c12eaf44c5a078614a`）

-  ``systemd-compat-units``：随 :wikipedia:`systemd <Systemd>` 移除
   :wikipedia:`SysVinit <UNIX_System_V>` 支持而移除
   (:oecore_rev:`d9ec9e20eebc062d084dd76b59d665994e0cb51b`)

-  ``gstreamer1.0-vaapi``：其功能已经由 ``gstreamer1.0-plugins-bad`` 的
   ``va`` :term:`PACKAGECONFIG` 选项提供，因此移除
   (:oecore_rev:`9e2d2a5b0c9e062f13651093bb1e459f210618e6`)

-  ``pkgconfig``：由 ``pkgconf`` 配方取代
   (:oecore_rev:`e32bf38fab8b2ae417022a4dbd36f7e1ce52c206`)

-  ``python3-pyzstd``：:term:`OpenEmbedded-Core (OE-Core)` 中没有使用者，
   且 Python 3.14 现在内置了 zstd 支持
   (:oecore_rev:`55061de857657ea01babc5652caa062e8d292c44`)

-  ``cve-update-db-native``、``cve-update-nvd2-native``：随着 ``cve-check`` 类
   一同移除，因为该类是这些配方的唯一使用者
   (:oecore_rev:`00de455f8d3aeca880129d23e8cfb7e246404699`)

-  ``python3-roman-numerals-py``：重命名为 ``python3-roman-numerals``
   (:oecore_rev:`faff756e829b852724ad706051d6a771071440cb`)

已移除的 :term:`PACKAGECONFIG` 选项
--------------------------------------------

-  ``mesa``: ``freedreno-fdperf`` (:oecore_rev:`293edd0d3d077d0fde7ba6671dc9a26d5b4cf5e4`)
-  ``libcxx``: ``no-atomics`` (:oecore_rev:`ccc585f94c51ebaef863f116bcd2b41b2d958666`)
-  ``systemd``: ``sysvinit`` (:oecore_rev:`e00d5d6eac65e2cd88e34c2790469c7325bfb37d`)
-  ``gstreamer1.0-plugins-good``: ``soup2`` (:oecore_rev:`61d653562a5b3903aa4e79791b58a75e4dc74236`)
-  ``webkitgtk``: ``soup2`` (:oecore_rev:`69af43387e809e595b992b3576dde89e700cc711`)

已移除的类
---------------

本版本移除了以下类：

-  ``oelint``：该类执行的大多数检查现在已由代码的其他部分完成，
   因此此类已经过时并被移除。

其他变更
---------------------

-  :ref:`ref-classes-meson`：移除无法正常工作的 ``meson_do_qa_configure``
   (:oecore_rev:`0514b451b5d96135c6d24e75e0afa8b5aea513dd`)

-  从 ``oe-init-build-env`` 脚本中移除 VSCode 设置支持。建议用户改用
   :doc:`bitbake-setup <bitbake:bitbake-user-manual/bitbake-user-manual-environment-setup>`
   (:oecore_rev:`4e781c6618ae8ba1a3d2c1242a92017dbe44caaf`)
