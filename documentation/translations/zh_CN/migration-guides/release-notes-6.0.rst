.. SPDX-License-Identifier: CC-BY-SA-2.0-UK

.. |yocto-codename| replace:: wrynose
.. |yocto-ver| replace:: 6.0
.. 注意：下方锚点不能使用替换变量，应使用上方 |yocto-ver| 的值。

|yocto-ver| (|yocto-codename|) 发布说明
================================================

本文列出 Yocto Project |yocto-ver| （代号“ |yocto-codename| ”）的新功能与增强。
不兼容变更和迁移指南见 :doc:`/migration-guides/migration-6.0`。

|yocto-ver| (|yocto-codename|) 是继 5.0 (scarthgap) 之后的新 LTS。
从 5.0 迁移时，请务必阅读此前迁移指南：

-  :doc:`/migration-guides/migration-5.1`
-  :doc:`/migration-guides/migration-5.2`
-  :doc:`/migration-guides/migration-5.3`

另请参阅此前版本的新功能与增强列表：

-  :doc:`/migration-guides/release-notes-5.1`
-  :doc:`/migration-guides/release-notes-5.2`
-  :doc:`/migration-guides/release-notes-5.3`

|yocto-ver| 的新功能与增强
------------------------------------------

-  Linux 内核 6.18、gcc 15.2、glibc 2.43、LLVM 22.1.2，以及超过 300 个其他配方升级。

..
   来源：meta/lib/oe/sanity.py:check_sanity_everybuild

-  主机最低 Python 版本为 3.9。

-  内核相关变更：

   -  :ref:`ref-classes-kernel-fit-image`：支持任意可加载项。
      (:oecore_rev:`2535427d8de07f6e432d08cbdc046bdfd8788911`)

   -  :ref:`ref-classes-kernel-yocto`：继承该类的 Linux 内核配方可向 :term:`KERNEL_FEATURES` 添加 ``rust``，启用内核 Rust。
      (:oecore_rev:`6719ed4a34051cf3dcbb67984ee15613512c061a`)

   -  启用 Linux 内核 Rust 支持时禁用 :ref:`ref-classes-ccache`。
      (:oecore_rev:`d80d006ae85172eb5125b7e1b44d4dee48615c92`)

-  新核心配方：

   -  ``libconfig``：从 :oe_git:`/meta-openembedded/` 导入，某个 Mesa 配方需要它。 (:oecore_rev:`1a0196a794f8858c4715871558e97c3d69deb19e`)

   -  ``python3-sphinxcontrib-svg2pdfconverter``：用于生成 Yocto Project 文档。 (:oecore_rev:`f3f001967744b593fb39c32058d29595bbf0ffb6`)

   -  ``python3-pyzstd``：从 :oe_git:`meta-python </meta-openembedded/tree/meta-python>` 导入，供 systemd v258 的 ``ukify`` 使用。 (:oecore_rev:`88a27133c184125e1503d1397cbd276a9a76f6ab`)

   -  ``python3-uv-build``：提供 ``python3-cryptography`` 所需的 uv Python 构建后端。 (:oecore_rev:`0880cd2b79ee47274d62035e354aa4b93966b4d0`)

   -  ``blueprint-compiler``：epiphany 升级 49.2 后需要此依赖。 (:oecore_rev:`4212392ca7ebf890e1e192ddd0e7dbe1f8dabcf2`)

   -  ``python3-sbom-cve-check``：构建和使用轻量 SBOM CVE 分析工具 `sbom-cve-check <https://github.com/bootlin/sbom-cve-check>`__。
      (:oecore_rev:`0fdacec2d7101d3fe638b430c43b1e14acd148ae`)

   -  ``python3-shacl2code``、``python3-hatch-build-scripts``、``python3-spdx-python-model``：作为 python3-sbom-cve-check 的依赖加入。
      (:oecore_rev:`48622216cb1a80f9cc127ebb08e13cc455d09240`,
      :oecore_rev:`41591afd51ddbdaf1779799f4258a81afcff238d`,
      :oecore_rev:`a83eaca5d9f3e2eb76a5d3c6bb42cf3b3bfe92fb`)

   -  ``libfyaml``：作为 appstream 的依赖加入。
      (:oecore_rev:`b8b7b5873fecef4040c5f35d5a0e857f8f9fc907`)

   -  ``meta-world-recipe-sbom``：构建时通过 :ref:`ref-classes-create-spdx` 为环境中的每个配方生成 SBOM。这不同于构建镜像后同样通过 :ref:`ref-classes-create-spdx` 生成的镜像 SBOM。详情见 :doc:`/dev-manual/sbom`。
      (:oecore_rev:`d999ac407c86b462134008818d5863ecb577f3c6`)

   -  ``python3-kirk``：Kirk 从 runltp-ng 分叉，现为官方 `LTP <https://linux-test-project.readthedocs.io/en/latest/>`__ 测试执行器。
      (:oecore_rev:`c33fd4e50a66ace990f3820f980876bfbfc07baa`)

   -  ``wic``：构建 :doc:`WIC </dev-manual/wic>` 命令行工具；它过去属于 :term:`OpenEmbedded-Core (OE-Core)`，现已外部维护。
      (:oecore_rev:`25ca1cb46dd6d0c57f61f2dc3b649601dc81b50c`,
      :oecore_rev:`b9e2a2f584376076c4552bef7309c81b9fe986c0`)

-  新核心类：

   -  :ref:`ref-classes-kernel-yocto-rust`：添加构建 Linux 内核 Rust 组件所需依赖。
      (:oecore_rev:`6c90097bebeffe7c5be35fc56e61b1994f03d6a9`)

   -  :ref:`ref-classes-module-rust`：支持树外 Rust 内核模块。示例见 :oecore_path:`meta-skeleton/recipes-kernel/rust-out-of-tree-module`。
      (:oecore_rev:`76fd22f09fab6c1de339dac310f9b31cb5e4ad69`,
      :oecore_rev:`76fd22f09fab6c1de339dac310f9b31cb5e4ad69`)

   -  :ref:`ref-classes-sbom-cve-check`：内部使用 `sbom-cve-check <https://github.com/bootlin/sbom-cve-check>`__，在构建后分析镜像 CVE。
      (:oecore_rev:`8ef22ad9e302f86b2da4fa81541a464e95b9ef3c`)

   -  :ref:`ref-classes-sbom-cve-check-recipe`：使用配方 SBOM 分析 CVE，无需构建配方软件，内部调用 `sbom-cve-check <https://github.com/bootlin/sbom-cve-check>`__。这也使旧 cve-check 类过时。
      (:oecore_rev:`e2518b1eaabef13c9f8d44b52b8ec9d4dd4ed916`,
      :oecore_rev:`00de455f8d3aeca880129d23e8cfb7e246404699`)

-  新变量：

   -  :term:`OPENSSH_HOST_KEY_DIR` 指定 OpenSSH 主机密钥目录，默认 ``/etc/ssh``。 (:oecore_rev:`addd80ddfd892eb4513f323d369d210935416e05`)

   -  :term:`OPENSSH_HOST_KEY_DIR_READONLY_CONFIG` 指定只读文件系统设备的 OpenSSH 主机密钥目录，默认 ``/var/run/ssh``。
      (:oecore_rev:`addd80ddfd892eb4513f323d369d210935416e05`)

   -  :term:`SPDX_INCLUDE_KERNEL_CONFIG` 设为 "1" 时，:ref:`ref-classes-create-spdx` 将内核配置 ``CONFIG_*`` 导出到 SPDX。
      (:oecore_rev:`228a968e7c47d811c06143279bdb0f9c5f374bef`)

   -  :term:`SPDX_INCLUDE_PACKAGECONFIG` 设为 "1" 时，:ref:`ref-classes-create-spdx` 将配方 :term:`PACKAGECONFIG` 的启用／禁用功能导出到 SPDX。
      (:oecore_rev:`228a968e7c47d811c06143279bdb0f9c5f374bef`)

   -  :term:`SPDX_PACKAGE_URL` 为 :ref:`ref-classes-create-spdx` 指定以空格分隔的软件包 URL（purl）。
      (:oecore_rev:`874b2d301d3cac617b1028bc6ce91b1f916a6508`)

   -  :term:`SPDX_GIT_PURL_MAPPINGS` 将域名映射到 SPDX 文档的包 URL。
      (:oecore_rev:`9f1825e74d0f70917676201286b148aea84cc660`)

   -  :term:`SPDX_CONCLUDED_LICENSE` 为 :ref:`ref-classes-create-spdx` 的各 SBOM 包指定 ``hasConcludedLicense`` 对象。
      (:oecore_rev:`bb21c6a429a2ecec82a8afe7d79502291ccaef01`)

   -  :term:`FIT_MKIMAGE_EXTRA_OPTS` 在 :ref:`ref-classes-kernel-fit-image` 创建 FIT 镜像时向 mkimage 传入额外选项。
      (:oecore_rev:`d925d67061ef5d7a8abe15c715614650094d50c6`)

   -  :term:`FIT_CONF_MAPPINGS` 将额外配置映射到已有配置，或重命名 :ref:`ref-classes-kernel-fit-image` 所创建 FIT 镜像中的配置。 (:oecore_rev:`e30f809a50c2151e525424879383c02325a7ec9a`)

   -  :term:`UBOOT_CONFIG_FRAGMENTS` 和 :term:`UBOOT_FRAGMENTS` 向现有 U-Boot 配置添加片段，详情见变量定义及 :ref:`ref-classes-uboot-config`。
      (:oecore_rev:`9e96d3dedee47657657686310508e0aaee7f4e02`)

   -  :term:`IMAGE_EXTRA_PARTITION_FILES` 指定从部署目录 :term:`DEPLOY_DIR_IMAGE` 安装到 extra_partition 插件所建 WIC 分区的额外文件。
      (:oecore_rev:`e1526079d205dac6e3cff6d8e5cb37f68b631009`)

   -  :term:`FIT_LOADABLES`、:term:`FIT_LOADABLE_FILENAME`、:term:`FIT_LOADABLE_TYPE`、:term:`FIT_LOADABLE_ARCH`、:term:`FIT_LOADABLE_OS`、:term:`FIT_LOADABLE_LOADADDRESS` 可指定 FIT 镜像的任意 loadables。
      (:oecore_rev:`2535427d8de07f6e432d08cbdc046bdfd8788911`)

-  全局配置变更：

   -  :term:`DISTRO_FEATURES` 默认值及其与 :term:`MACHINE_FEATURES` 的提供方式改变，
      详情见 :doc:`/migration-guides/migration-6.0`。

   -  ``base-passwd``：新增 clock 组，systemd v258 通过它 `允许 linuxptp 等应用无需 root 权限打开时钟 <https://github.com/systemd/systemd/commit/af96ccfc24bc4803078a46b4ef2cdeb5decdfbcd>`__。
      (:oecore_rev:`aad849301be157b5605fc0133e7312ca30250d82`)

   -  ``lto.inc``：新增 Clang 专用 :term:`LTO` 配置。
      (:oecore_rev:`253da2e6fc0aa01cbd1b249cfcca35d9fe7740ba`)

   -  ``bitbake.conf``:

      -  从 :term:`TARGET_LDFLAGS` 移除 :term:`DEBUG_PREFIX_MAP`。
         (:oecore_rev:`1797741aad02b8bf429fac4b81e30cdda64b5448`)

      -  :term:`TARGET_LDFLAGS` 默认曾包含 :term:`DEBUG_PREFIX_MAP`，用于修复二进制可复现性。相关 `GCC 错误 <https://gcc.gnu.org/bugzilla/show_bug.cgi?id=101473>`__ 修复后不再需要。 (:oecore_rev:`1797741aad02b8bf429fac4b81e30cdda64b5448`)

      -  默认 :term:`BB_SIGNATURE_HANDLER` 改为 ``OEEquivHash``，:term:`BB_HASHSERVE` 改为 ``auto``。
         (:oecore_rev:`5596ea156d3f2abea57e590798bbbf1bf4a860de`,
         :oecore_rev:`4a388406acf0210e8a47c4733979256b10e078ff`)

   -  默认启用 :ref:`ref-classes-uninative`，使一个发行版构建的 native 共享状态可在另一个复用。
      (:oecore_rev:`722897f96d30e978b20e140419fb044d850f5c74`)

   -  默认发行版设置（``nodistro`` :term:`DISTRO`）默认包含 :oe_git:`no-static-libs.inc </openembedded-core/tree/meta/conf/distro/include/no-static-libs.inc>`，禁用多种配方的大多数静态库。 (:oecore_rev:`03fc931bfe9ea3fa9f33553e6020cbc067b24291`)

   -  默认发行版设置（``nodistro`` :term:`DISTRO`）默认包含 :oe_git:`security_flags.inc </openembedded-core/tree/meta/conf/distro/include/security_flags.inc>`，为编译器与链接器添加安全标志。
      (:oecore_rev:`4c2d64c10a5b0437ab1ea04df22386f0f95124d1`)

   -  默认发行版设置（``nodistro`` :term:`DISTRO`）默认包含 :oe_git:`yocto-space-optimize.inc </openembedded-core/tree/meta/conf/distro/include/yocto-space-optimize.inc>`，应用多项空间优化。
      (:oecore_rev:`175fcf9fad699dd122680d3f6961af9bf8487046`)

-  QEMU / ``runqemu`` 变更：

   -  ``qemuboot``：可通过 :term:`QB_TAP_NAMESERVER` 配置 tap 接口名称服务器。
      (:oecore_rev:`0e8c2582d46dc703511521386d1cc1694ae21e22`)

   -  ``qemu``：禁用 libkeyutils。
      (:oecore_rev:`30cc9f5192436f5498ff9c55c0545eebb50fa423`)

   -  ``runqemu-extract-sdk``：支持 tar.zst。
      (:oecore_rev:`650bb45251b518847fd998891d5b6b5989fb7cd8`)

   -  ``qemurunner``：改善 qmp 模块检测。
      (:oecore_rev:`a7386d071d42c7cd8413a957d1f72d73838ad6e7`)

   -  ``runqemu``：支持 .tar.zst、.tar,xz、.tar 根文件系统归档。 (:oecore_rev:`3a6172fbb6d3866b84627bcbf13e0a96837a85b1`)

   -  ``runqemu``：未设 DISPLAY 时允许回退到 VNC。
      (:oecore_rev:`df9e9f382eb27f15cee4f3f77023646dcc1273fa`)

-  文档变更：

   -  文档构建从远程 `releases.json <https://dashboard.yoctoproject.org/releases.json>`__
      获取活跃和非活跃文档版本列表，:term:`BitBake` 文档也采用此方式。

-  Go 变更：

   -  :ref:`ref-classes-go`：构建时禁用工作区（``GOWORK="off"``）。 (:oecore_rev:`c52c5e88626968b08510818f09829f2e1c9f94ae`)

   -  ``meta-go-toolchain``：禁用原本不支持的 riscv32 和 ppc32。
      (:oecore_rev:`f55407185c63c895fa3c4fdf74e6e63ea9517a20`)

-  Rust 变更：

   -  支持动态链接 ``libLLVM.so``，而不是静态链接 LLVM。
      (:oecore_rev:`74ba238ff1ba1e9b612aece1989b828f3a8f8770`)

   -  安装 Rust 库源码，支持 ``make rustavailable``。
      (:oecore_rev:`2912ca3b341a5c5f6a658cde332ccd87368bd39d`)

   -  默认启用动态 LLVM 链接。
      (:oecore_rev:`d0671c3dad87a063b3a41dd07cde89b5684e692c`)

   -  :term:`TCLIBC` 为 musl 时启用完全静态链接。
      (:oecore_rev:`75409c60e9e63fdcbb9d4f54130052991362ec08`)

-  Wic 镜像创建器变更：

   -  ``wic/engine``：修复向含 ext* 分区的 Wic 镜像复制目录。 (:oecore_rev:`1ed38aff5f810d064c87aff9cbd310906833b6ba`)

   -  重新实现扇区大小支持。
      (:oecore_rev:`b50d6debf7baa555fbfb3521c4f952675bba2d37`)

   -  Wic 现由独立项目 :yocto_git:`/wic/` 维护，不再属于 :term:`OpenEmbedded-Core (OE-Core)`。

   -  :term:`IMAGE_FSTYPES` 新增 wicenv 类型，将 Wic 生成的 .env 放入 :term:`DEPLOY_DIR_IMAGE`。
      (:oecore_rev:`e4d49702f21fb75444d58f419432649a04e351c9`)

-  测试相关变更：

   - 以下配方新增 :ref:`ref-classes-ptest` 支持：

      -  ``libarchive`` (:oecore_rev:`6e0bf90e31c969fb18efb18aaceaee886194a7b7`)
      -  ``libassuan`` (:oecore_rev:`1010abf3e32e6616ef0075d4d826c1734937152b`)
      -  ``libcheck`` (:oecore_rev:`1bb06e23c1c87829e5c4211e34229305c7d5f851`)
      -  ``libconfig`` (:oecore_rev:`f3e9d1326bf37361ff94dc4eef52de13b64651b2`)
      -  ``libksba`` (:oecore_rev:`f50a2005dda8cecf3a9db44edb131e7e332fa42d`)
      -  ``libmd`` (:oecore_rev:`4c0a41389bdab30e3b349fef8df6ca0ef4893b89`)
      -  ``libpcre2`` (:oecore_rev:`a7b79bf6ab86cb3ca82234e80f31c5f0208cd92d`)
      -  ``libsolv`` (:oecore_rev:`f5432d1c45f9eb47182049c6930cfc6d5b26bc8d`)
      -  ``libyaml`` (:oecore_rev:`ed2a3459829bb3b6c10143cceaef0147a0cb2b98`)
      -  ``utfcpp`` (:oecore_rev:`49314caa7eb8efd86577121337a0b0d7472eab1b`)

   -  ``selftests``：RPM 测试使用 SHA256 密钥。
      (:oecore_rev:`692919be1947b95a73b9655977396c4f65f811c4`)

   -  ``oeqa``：在上下文管理器中打开待解析 JSON。
      (:oecore_rev:`e96baf588dfa90d366e94f2a72ec8941e397c596`)

   -  ``resulttool``：JUnit 输出支持 :ref:`ref-classes-ptest`。 (:oecore_rev:`2abe2d701c98cbf3a81f211252157de523742b0b`)

   -  :ref:`ref-tasks-testimage`：测试失败时打印内核日志末尾。
      (:oecore_rev:`fea3c445a9ccb803468b83ea4e8fa92fe442b8e0`)

   -  ``reproducible``：使用 jQuery CDN 代替 jquery-native。
      (:oecore_rev:`d3ee5497b1ce6eb487419f6d821c3ad38491e5ec`)

   -  ``selftest``：测试复杂打包配方的安装。
      (:oecore_rev:`6f3aab6bfa754ecaeee0acc013cb6be1f07c1ec0`)

   -  新增 test_sdk_runqemu，测试从 SDK 运行 runqemu。
      (:oecore_rev:`7fbb281cc16b6a0071777df5a6ed988463dda263`)

   -  新增 Linux 内核 Rust 支持测试。
      (:oecore_rev:`01ea2b2add3c0e87a4a23c9d2dabee8a46b60702`,
      :oecore_rev:`10dff9f0ed2a87512d96c9419f3b4b35db41dd8b`)

   -  官方 LTP 执行器改为 kirk，替换 runltp。
      (:oecore_rev:`c1e5ed4133729212e6ce3e135a2e4d1d624de20b`)

   -  :doc:`WIC </dev-manual/wic>` 移至独立外部仓库后，更新关联测试。
      (:oecore_rev:`b9e2a2f584376076c4552bef7309c81b9fe986c0`)

-  实用脚本变更：

   -  ``bitbake-config-build``：通过 ``bitbake-config-build disable-fragment <prefix>/`` 禁用指定前缀的全部片段。 (:oecore_rev:`573695d2ff3e0d47c6ef91418e5002df017bb7bc`)

   -  ``recipetool``：支持 Python pyproject.toml 中 PEP639 形式的许可证键。 (:oecore_rev:`9d1a7bb5d8aa94b74cd66edcb88e323c926d299b`)

   -  :ref:`ref-classes-buildhistory`:

      -  也显示重命名的目录 (:oecore_rev:`9bf22112ea4687e4bf855f12b592b37479aa40df`)
      -  修复 :term:`RDEPENDS` 风格字符串处理 (:oecore_rev:`b013d62d1092a5f2ed14c11d6e7bb37d74e5e6cc`)

   -  ``create-pull-request``：在封面邮件中保留待拉取提交哈希。
      (:oecore_rev:`c78f5ae4a5ba3675b78cc226feb7b9fbbfd8da19`)

   -  ``yocto-check-layer``：为 test_readme 断言添加消息。
      (:oecore_rev:`9fe883ce4c6284f1b75031adafeeafb47e56958c`)

   -  ``improve_kernel_cve_report``:

      -  排序 ``kernel_compiled_files`` (:oecore_rev:`682e5beb0ce100ddc8413296334dfdbe0426dd38`)
      -  修正已修复版本的描述 (:oecore_rev:`b76da2048bf3d72708d0d26215b959d09de17da0`)
      -  CVE 存在时更新数据 (:oecore_rev:`9ea6d9209b95f8d31975d71315fb52343e6aa729`)
      -  验证 CVE 详情字段存在 (:oecore_rev:`80ff4903ea1b839f9cd9393b314c3adfbb80b765`)

   -  ``oe-pkgdata-util``：改善 :term:`RPROVIDES` 包的 lookup-pkg 错误消息。
      (:oecore_rev:`46ff3a8d2c18fcba87c711bb23dbdabae20eef84`)

-  BitBake 变更：

   -  ``bitbake-layers``:

      -  show-recipes 新增 ``--show-variants``，显示 :term:`BBCLASSEXTEND` 变体。
         (:bitbake_rev:`353d5e948c99a5d4f76f414054aca039a78e7ab9`)

      -  修复 layerindex-fetch 分支检测。
         (:bitbake_rev:`af9dd012e7f4d16dccd1d6118be5da94ede68f85`)

   -  ``bitbake-setup``:

      -  init 子命令的 ``--use-local-source`` 将本地源码符号链接到构建中。
         (:bitbake_rev:`ed5a3a0fc82041c95a8104ba8a123f7eb1c19e57`)

      -  将 print() 改为 :term:`BitBake` 日志器。
         (:bitbake_rev:`6e511d035a3d1e4129dab7b0dfbf216bd8e99b47`)

      -  修复多种层更新场景。
         (:bitbake_rev:`aa15cc7bd10264ca28aabd3b5a652d818efc389e`)

      -  git-remote 区段现在可通过 uri 属性而非 remotes 更简单地指定源码
         (:bitbake_rev:`7941a5dc4dba81ab2141531b8af94371a923b32b`)。例如：

         .. code-block:: json

            "bitbake": {
                "git-remote": {
                    "uri": "https://git.openembedded.org/bitbake",
                    "branch": "master",
                    "rev": "master"
                }
            }

      -  从 Git 检出运行时使用内部注册表，否则使用远程 :term:`BitBake` 仓库。
         (:bitbake_rev:`675e9076a25248d49f01d7877a78f5a08a9daabc`)

      -  oe-fragments-one-of 属性中的片段可包含描述。 (:bitbake_rev:`29f2cee655be31c401e30ad818a1c4b10458b530`)

      -  改善 :ref:`bitbake:ref-bbsetup-command-init` 时选项的可读性。
         (:bitbake_rev:`d9700632bd6b627d1124fdc83ddf7bfb4199228d`)

      -  :ref:`bitbake:ref-bbsetup-command-status` 和
         :ref:`bitbake:ref-bbsetup-command-update` 的差异输出启用颜色。

      -  :ref:`bitbake:ref-bbsetup-command-update` 改为非破坏式行为：考虑本地提交和修改，停止或警告用户是否可更新。
         (:bitbake_rev:`2ee3a195bbe1b7458f44a712a271abd9686f90c7`)

      -  :ref:`bitbake:ref-bbsetup-command-init` 创建的 :ref:`structure-build-conf-auto.conf` 定义 :term:`SSTATE_DIR` 和 :term:`BB_HASHSERVE_DB_DIR`，默认在构建间共享 :ref:`overview-manual/concepts:Shared State`。
         (:bitbake_rev:`a70c336790a9188aae67975fac6ca13579ad1d3e`)

      -  默认生成 VSCode 配置，除非向 :ref:`bitbake:ref-bbsetup-command-init` 传入 --no-init-vscode。
         (:bitbake_rev:`92fd721941fd17d1febc7205739e9f9ce1bb3aee`)

   -  实现 :ref:`ref-tasks-unpack` 的 unpack() 接受 update 参数，允许原地更新 Git 仓库而非删除重建。新增别名 unpack_update()，详情见 :ref:`bitbake:bb-the-unpack-update`。
      (:bitbake_rev:`e7d5e156275782948d3346f299780389ab263ab6`)

   -  ``cooker``：用 :term:`bitbake:BB_HASHSERVE_DB_DIR` 作为哈希数据库位置，未设置时保持旧行为。
      (:bitbake_rev:`b339d05ad2b69a6518522ee4c46dd5f5a6e33f65`)

   -  ``bitbake-getvar``：找不到提供者时显示近似匹配。
      (:bitbake_rev:`1f8fa7c25e71cd0f230a2f6bfd9d5153c694da81`)

   -  Git 获取器考虑 GIT_CONFIG_GLOBAL 环境变量，允许获取时使用不同配置选项。
      (:bitbake_rev:`4c378445969853d6aff4694d937b9af47c7f7300`)

   -  Git 获取器在 :term:`SRC_URI` 使用 subpath 时，正确将 HEAD 指向 :term:`SRCREV`。

-  Clang/LLVM 相关变更：

   -  ``compiler-rt``:

      -  不再需要依赖 libgcc
         (:oecore_rev:`f504b6bb8366019d46e48efc5f3fa79859476431`)
      -  始终构建 C 运行时（crt）文件
         (:oecore_rev:`56fe42abe21eb5a5f809abb9893d8f33dac8bc12`)

   -  ``libcxx``：移除 GNU 运行时依赖。
      (:oecore_rev:`8034509d30657ce40eb0773c4cf39c0e77af84c8`)

   -  ``libcxx/compiler-rt``：支持可直接替代 libgcc 和 crt 的 llvm-libgcc。
      (:oecore_rev:`ed02230e3bba030b227e3af0c5438d00800d3457`)

-  SPDX 相关变更：

   -  输出 SBOM 现在包含配方元数据。
      (:oecore_rev:`d999ac407c86b462134008818d5863ecb577f3c6`)

   -  ``spdx30_tasks``：修复 :term:`SPDX_CUSTOM_ANNOTATION_VARS` 实现。
      (:oecore_rev:`52ab3b640c6bb7ece34cb4ea6026fd6375f17af4`)

   -  :ref:`ref-classes-kernel`：新增将内核配置导出到 SPDX 的任务。 (:oecore_rev:`228a968e7c47d811c06143279bdb0f9c5f374bef`)

   -  支持将 :term:`PACKAGECONFIG` 导出到 SPDX。
      (:oecore_rev:`7ec61ac40345a5c0ef1ce20513a4596989c91ef4`)

   -  通过 :term:`SPDX_PACKAGE_URL` 支持包 URL。
      (:oecore_rev:`874b2d301d3cac617b1028bc6ce91b1f916a6508`)

   -  仅支持 SPDX 3，移除 SPDX 2.2。
      (:oecore_rev:`12abd0574c267bade0962ecb39d9e8da8c56842b`)

   -  :ref:`ref-classes-create-spdx` 过去在各软件包 SPDX 文档中包含
      `VEX <https://cyclonedx.org/capabilities/vex/>`__ 声明，现在直接放在配方 SPDX 文档中，
      减少同一配方生成多个包时的重复。

      镜像配方的 SPDX 仍包含 VEX，因为镜像文档也包含配方 SPDX 元数据。

      可通过 :term:`SPDX_INCLUDE_VEX` 控制 SPDX 文档是否包含 VEX。
      (:oecore_rev:`d999ac407c86b462134008818d5863ecb577f3c6`)

-  devtool 变更：

   -  ``ide-sdk``:

      -  优先寻找 bitbake-setup 的 init-build-env，未找到再找 oe-init-build-env。
         (:oecore_rev:`6ab7e9e8e52fa123551438820c59b8c5e0c9c8a5`)

      -  支持 gdbserver attach 模式。
         (:oecore_rev:`119171087681bd47842865d6451868c1127f1149`)

      -  支持 GDB 对 C++ STL 类型的美化打印。
         (:oecore_rev:`a69e2baba81b0cd88d58b164433c72e1156424b1`)

      -  支持内核模块开发。
         (:oecore_rev:`aaf15d656db0f83b440de3b22a817355dd8dfebb`)

   -  devtool finish 按正确顺序添加新补丁。
      (:oecore_rev:`fa7877d25826f58a74909908148b6b963dfe6908`)

   -  避免 devtool modify -n 损坏 Linux 内核 Git 仓库。
      (:oecore_rev:`d383ea37e4987ecabe011226f1a8e658a52ede12`)

-  Patchtest 相关变更：

   -  代码重构与改进。
      (:oecore_rev:`86d0b2254ae9dc5bf9d19469c7ef71f8129fbf93`,
      :oecore_rev:`317ef42b9b2324847574f62b1ec3627ffcf76e38`,
      :oecore_rev:`6cdb5cbbee6281af1b71407da0d0af74dc7b9631`,
      :oecore_rev:`ae787b32d501d8dce85c26c01229297f9184b7f8`,
      :oecore_rev:`a850252348096e5d6b0bb267e5108bf73de88e85`)

   -  拒绝剪切线之后的 Upstream-Status。
      (:oecore_rev:`2156ef9e6defa3ec9087789fcea25fb4fee7b83c`)

-  :ref:`ref-classes-insane` / :ref:`ref-classes-sanity` 相关变更：

   -  拒绝包含冗余斜杠的 :term:`TMPDIR`，避免 :ref:`ref-tasks-populate_sysroot` 错误。
      (:oecore_rev:`3e72ebe9ed4e2e5f34eb89cd460e75a9242e296f`)

   -  :ref:`ref-classes-sanity`：:ref:`共享状态 <overview-manual/concepts:Shared State>` 缓存 :term:`SSTATE_DIR` 位于 :term:`BUILDDIR` 外，而 :ref:`哈希等价 <overview-manual/concepts:Hash Equivalence>` 数据库在其内时警告。
      (:oecore_rev:`491de0db64a0decd616a9e1c035f105faa14cc3c`)

-  安全变更：

   -  新增 :doc:`/security-reference/index`，介绍如何向 Yocto Project 安全团队报告漏洞。

-  :ref:`ref-classes-sbom-cve-check` 相关变更：

   -  转义 CPE 2.3 字符串的特殊字符。
      (:oecore_rev:`9dd9c0038907340ba08ff4c8ee06a8748c1ac00a`)

-  各配方新增 :term:`PACKAGECONFIG` 选项：

   -  ``curl``: ``schannel``
   -  ``gstreamer1.0-plugins-bad``: ``fdkaac``
   -  ``gstreamer1.0-plugins-good``: ``qt6``
   -  ``libinput``: ``lua``, ``libwacom``, ``mtdev``
   -  ``librepo``: ``sequoia``
   -  ``mesa``: ``expat``, ``zlib``
   -  ``openssl``: ``legacy``
   -  ``opkg``: ``acl``, ``xattr``
   -  ``orc``: ``hotdoc``
   -  ``python3``: ``freethreading`` （实验性，见
      :oecore_rev:`c56990178b31b893fbf695eaf6b67de501e9d2e9`)
   -  ``python3-cryptography``: ``legacy-openssl``
   -  ``systemd``: ``osc-context``
   -  ``systemtap``: ``readline``

-  systemd 相关变更：

   -  ukify 单独打包为 systemd-ukify。
      (:oecore_rev:`e9242749621040accba8252d50c036b3e4b10e09`)

-  U-Boot 相关变更：

   -  :ref:`ref-classes-uboot-config` 通过 :term:`UBOOT_INITIAL_ENV_BINARY` 支持二进制初始环境。
      (:oecore_rev:`cf11b14a4cfc0617f45f7cdb87d1dec4aa58e765`)

   -  新增多 U-Boot 配置指定方式
      (:oecore_rev:`cd9e7304481b24b27df61c03ad73496d18e4d47c`)，
      见 :ref:`ref-migration-6-0-u-boot-config-flow-changes`。

-  其他变更：

   -  ``curl``：遵循主机环境的 CURL_CA_BUNDLE。
      (:oecore_rev:`545e43a7a45be02fda8fc3af69faa20e889f58c4`)

   -  ``weston``：:term:`PACKAGECONFIG` 含 pipewire 时添加 PipeWire 运行时依赖。
      (:oecore_rev:`9f5286725ad4c3ab241ce7992f992d4e81acc81e`)

   -  :ref:`ref-classes-uki`：使用 :term:`KERNEL_DEVICETREE` 提供的设备树基本文件名。
      (:oecore_rev:`27a7fbb767c0a25b34a03cae90320908f8ade8de`)

   -  ``rpcbind``：将 /run/rpcbind 所有者设为 rpc。
      (:oecore_rev:`80e428924715fa954fc68c381cb0aea19e73a5b8`)

   -  :ref:`ref-classes-archiver`：从补丁目录移除 :term:`WORKDIR`。 (:oecore_rev:`c99d22827c9515e9fdb31d4989925aa9e9604134`)

   -  ``gtk4``：改用 :ref:`ref-classes-gnomebase`。
      (:oecore_rev:`fcd5e7c4468fe28b8d1e22ba134346bf92ddbe1c`)

   -  ``udev-extraconf``：automount 和 autonet 分别拆为 udev-extraconf-automount 与 udev-extraconf-autonet。
      (:oecore_rev:`08662d71cd357c29c47dc42ead1d9106c584a1b8`)

   -  ``e2fsprogs``：修复大于 2GB 文件的错误。
      (:oecore_rev:`683a1e773899f3042458604b3f136861318c1028`)

   -  ``mesa``：支持 virtio、gfxstream、hasvk Vulkan 驱动。
      (:oecore_rev:`8e7ffdceded33091e72c9a3ceb239d847cf917a9`,
      :oecore_rev:`3b56f14b2019c42e0efce2a8d10cb7aeaf782da8`)

   -  ``mesa``：上游移除支持后，清理配方中的 :wikipedia:`VDPAU <VDPAU>` 残留。 (:oecore_rev:`3b05f58586bc3cc156c194342fe1775e567870d1`)

   -  :ref:`ref-classes-cross`：向 outhash 传播依赖，改善 :ref:`哈希等价 <overview-manual/concepts:Hash Equivalence>`。 (:oecore_rev:`267b651e875d9381a23ffd5757d426714c029409`)

   -  ``run-postinsts``：向 systemd 的 run-postinsts.service 传播退出状态。 (:oecore_rev:`7f74d88bb628f186309c9228cf01293b046e43ca`)

   -  ``freetype``：使用 :ref:`ref-classes-meson` 而非 :ref:`ref-classes-autotools`。 (:oecore_rev:`7395e4f99e90063dbb9c07b62ddffd824fba84fc`)

   -  ``wpa-supplicant``:

      -  默认启用 :wikipedia:`OWE <Opportunistic_Wireless_Encryption>`。 (:oecore_rev:`d16c66b4efada276536ccd3c8456f02ab9753e2e`)

      -  默认启用 :wikipedia:`802.11be <Wi-Fi_7>`。
         (:oecore_rev:`d16c66b4efada276536ccd3c8456f02ab9753e2e`)

   -  ``overlayfs``：移除辅助单元。
      (:oecore_rev:`623c20ff1e989730138c3fbe6e8247eaada20707`)

   -  :ref:`ref-classes-patch`：补丁应用失败时显示完整路径。
      (:oecore_rev:`602e28b4813479f87d3f949e5cf23b34fc34a478`)

   -  kea：初始化脚本以 kea 守护进程（kea-dhcp*）替代 keactrl
      (:oecore_rev:`7f9d9297a84f8f5dc08bc310f825ac8a4acf5452`)，并从配方移除 keactrl
      (:oecore_rev:`08c3877f4df8392ae347b03ac5334b170b1a4fec`)。

   -  ``initramfs-framework``:

      -  向模块传递 PID 1 的参数。
         (:oecore_rev:`a0ab3d1c4f9ed34d1d17e6534f42d17b3387ebb3`)

      -  修复传入双引号时的内核命令行解析。
         (:oecore_rev:`f9acaf1c130220859150bb4c0a0635fca2ad8487`)

   -  ``perl`` 在 :term:`PROVIDES` 提供 pod2man，多个配方用它生成 :wikipedia:`手册页 <Man_page>`，可显式依赖 pod2man-native。
      (:oecore_rev:`1d1e55d200fb0363d1cb96cc1323a407f3b93349`)

   -  ``build-sysroots``：默认构建包含系统根目录任务，并移除警告。
      (:oecore_rev:`e73f1509552285b628477267824e48eb79790fb7`)

   -  设置 :term:`COPY_LIC_DIRS` 和／或 :term:`COPY_LIC_MANIFEST` 时，为 SDK 主机和目标系统根目录部署许可证与清单。 (:oecore_rev:`f757ae4dadabd09cfa056bd34172c09ca3693441`)

   -  ``openssl``：默认禁用 TLS 1.0/1.1。
      (:oecore_rev:`d5501e77208825b6ebffe51e8d680cdd84cfd0ab`)

   -  ``python3-cryptography``：默认禁用 legacy-openssl。
      (:oecore_rev:`1acd1998bbaf6b346c756aea7c11916e5e22fbbb`)

   -  ``openssl``：支持配置片段，可将额外配置安装到 ``${sysconfdir}/ssl/openssl.cnf.d/``。
      (:oecore_rev:`34bafcf3d8cdaa87506df30ef554d18981454c5e`)

   -  ``busybox``:

      -  :term:`DISTRO_FEATURES` 含 selinux 时启用 SELinux。 (:oecore_rev:`c544f12073ea712c3d3ce08105d52640a7a322b9`)

      -  没有小程序时不构建 SUID 二进制文件。
         (:oecore_rev:`1406f9523c104d5357ce9594737c3bd32625b068`)

   -  ``coreutils`` 不再提供 kill 和 uptime。 (:oecore_rev:`cedeb958dfa892e409bdce8525030c20b3400332`)

   -  ``tcl8``：跳过时间敏感的 :ref:`ptest <ref-classes-ptest>`。
      (:oecore_rev:`1b93479f7b5ae4e2a62f929386e516adabbce46b`)

   -  ``license_image.bbclass``：使用 :term:`INCOMPATIBLE_LICENSE` 时报告全部不兼容包。
      (:oecore_rev:`57fe3e411faec8cc60853f2e499661f9ede4f453`)

   -  ``python3``：将全部压缩模块放入 python3-compression。
      (:oecore_rev:`5f346802198f14d4c315783dea6a55743e34a2e8`)

   -  ``gobject-introspection``：:ref:`ref-tasks-compile` 期间以 ``GI_SCANNER_DISABLE_CACHE=1`` 禁用扫描器缓存，修复间歇构建失败。
      (:oecore_rev:`2b55dd12fc9593beba20d684c8b143483e212bc6`)

   -  :ref:`ref-classes-archiver`：复制文件时不尝试保留所有属性。 (:oecore_rev:`6e8313688fa994c82e4c846993ed8da0d1f4db0e`)

   -  :ref:`ref-classes-useradd`：仅依赖其他配方用户／组时，允许只设置 :term:`USERADD_DEPENDS` 就继承此类。 (:oecore_rev:`09a901b9874f76e665fb4ba9e537703a792011e3`)

   -  ``vim`` 默认禁用 GTK+3 界面。
      (:oecore_rev:`a07763f03d4faacca4470e4f1f80f766ed068296`)

|yocto-ver| 的已知问题
---------------------------

在 :term:`DISTRO_FEATURES` 中引用未设置的变量，会使 :term:`DISTRO_FEATURES_NATIVE`
和 :term:`DISTRO_FEATURES_NATIVESDK` 设置错误，引发难以理解的错误，例如：

-  ``Nothing PROVIDES 'libseccomp-native'``

-  ``Required build target 'glibc' has no buildable providers.``

确保 :term:`DISTRO_FEATURES` 引用的全部变量都已设置，即可解决。
不需要的变量可以设为空字符串。

修复正在进行，预计纳入 Yocto Project 6.0.1。详情见 :yocto_bug:`16275`。

|yocto-ver| 的配方许可证变更
-------------------------------------

..
   按 License-Update 筛选 OE-Core 提交：
   git log -U0 --patch --grep "License-Update:" yocto-5.3..origin/master

配方设置的 :term:`LICENSE` 值有以下变化：

.. list-table::
   :widths: 20 40 40
   :header-rows: 1

   * - 配方
     - 原值
     - 新值
   * - ``libxcrypt-compat``, ``libxcrypt``
     - ``LGPL-2.1-only``
     - ``LGPL-2.1-only & 0BSD & BSD-3-Clause``
   * - ``libpcre2``
     - ``BSD-3-Clause``
     - ``BSD-3-Clause & BSD-2-Clause & MIT``
   * - ``libtest-fatal-perl``
     - ``Artistic-1.0 | GPL-1.0-or-later``
     - ``Artistic-1.0-Perl | GPL-1.0-or-later``
   * - ``python3-cffi``
     - ``MIT``
     - ``MIT-0``
   * - ``icu``
     - ``ICU``
     - ``ICU & MIT``
   * - ``iso-code``
     - ``LGPL-2.1-only``
     - ``LGPL-2.1-or-later``
   * - ``ruby``
     - ``Ruby | BSD-2-Clause | BSD-3-Clause | GPL-2.0-only | ISC | MIT``
     - ``Ruby | BSD-2-Clause | BSD-3-Clause | GPL-2.0-only | ISC | MIT | BSL-1.0 | Apache-2.0``

|yocto-ver| 的安全修复
-----------------------------

..
   Generated with documentation/tools/gen-cve-release-notes

The following CVEs have been fixed:

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - Recipe
     - CVE IDs
   * - ``avahi``
     - :cve_nist:`2025-59529`, :cve_nist:`2026-34933`
   * - ``binutils``
     - :cve_nist:`2025-69644`, :cve_nist:`2025-69647`, :cve_nist:`2025-69648`, :cve_nist:`2025-69649`, :cve_nist:`2025-69650`, :cve_nist:`2025-69651`, :cve_nist:`2025-69652`, :cve_nist:`2026-3441`, :cve_nist:`2026-3442`, :cve_nist:`2026-4647`
   * - ``binutils-cross-x86_64``
     - :cve_nist:`2025-69644`, :cve_nist:`2025-69647`, :cve_nist:`2025-69648`, :cve_nist:`2025-69649`, :cve_nist:`2025-69650`, :cve_nist:`2025-69651`, :cve_nist:`2025-69652`, :cve_nist:`2026-3441`, :cve_nist:`2026-3442`, :cve_nist:`2026-4647`
   * - ``binutils-testsuite``
     - :cve_nist:`2025-69644`, :cve_nist:`2025-69647`, :cve_nist:`2025-69648`, :cve_nist:`2025-69649`, :cve_nist:`2025-69650`, :cve_nist:`2025-69651`, :cve_nist:`2025-69652`, :cve_nist:`2026-3441`, :cve_nist:`2026-3442`, :cve_nist:`2026-4647`
   * - ``cargo``
     - :cve_nist:`2026-39837`, :cve_nist:`2026-39839`, :cve_nist:`2026-39840`, :cve_nist:`2026-39841`
   * - ``cups``
     - :cve_nist:`2026-34978`, :cve_nist:`2026-34979`, :cve_nist:`2026-34980`, :cve_nist:`2026-34990`, :cve_nist:`2026-39314`, :cve_nist:`2026-39316`
   * - ``ffmpeg``
     - :cve_nist:`2025-69693`, :cve_nist:`2026-40962`
   * - ``glibc``
     - :cve_nist:`2026-4046`, :cve_nist:`2026-4437`, :cve_nist:`2026-4438`
   * - ``go``
     - :cve_nist:`2026-27140`, :cve_nist:`2026-27143`, :cve_nist:`2026-27144`, :cve_nist:`2026-32280`, :cve_nist:`2026-32281`, :cve_nist:`2026-32282`, :cve_nist:`2026-32283`, :cve_nist:`2026-32288`, :cve_nist:`2026-32289`
   * - ``go-binary-native``
     - :cve_nist:`2026-27140`, :cve_nist:`2026-27143`, :cve_nist:`2026-27144`, :cve_nist:`2026-32280`, :cve_nist:`2026-32281`, :cve_nist:`2026-32282`, :cve_nist:`2026-32283`, :cve_nist:`2026-32288`, :cve_nist:`2026-32289`
   * - ``go-cross-x86-64-v3``
     - :cve_nist:`2026-27140`, :cve_nist:`2026-27143`, :cve_nist:`2026-27144`, :cve_nist:`2026-32280`, :cve_nist:`2026-32281`, :cve_nist:`2026-32282`, :cve_nist:`2026-32283`, :cve_nist:`2026-32288`, :cve_nist:`2026-32289`
   * - ``go-runtime``
     - :cve_nist:`2026-27140`, :cve_nist:`2026-27143`, :cve_nist:`2026-27144`, :cve_nist:`2026-32280`, :cve_nist:`2026-32281`, :cve_nist:`2026-32282`, :cve_nist:`2026-32283`, :cve_nist:`2026-32288`, :cve_nist:`2026-32289`
   * - ``gstreamer1.0``
     - :cve_nist:`2026-2920`, :cve_nist:`2026-2921`, :cve_nist:`2026-2922`, :cve_nist:`2026-2923`, :cve_nist:`2026-3081`, :cve_nist:`2026-3082`, :cve_nist:`2026-3083`, :cve_nist:`2026-3084`, :cve_nist:`2026-3085`, :cve_nist:`2026-3086`
   * - ``libarchive``
     - :cve_nist:`2026-5121`
   * - ``libexif``
     - :cve_nist:`2026-40385`, :cve_nist:`2026-40386`
   * - ``libinput``
     - :cve_nist:`2026-35093`, :cve_nist:`2026-35094`
   * - ``libpng``
     - :cve_nist:`2026-33416`, :cve_nist:`2026-33636`
   * - ``libsndfile1``
     - :cve_nist:`2024-50613`, :cve_nist:`2025-52194`
   * - ``libsoup``
     - :cve_nist:`2026-1467`, :cve_nist:`2026-1536`, :cve_nist:`2026-1539`, :cve_nist:`2026-1801`, :cve_nist:`2026-2443`, :cve_nist:`2026-3099`, :cve_nist:`2026-3632`, :cve_nist:`2026-3633`, :cve_nist:`2026-3634`, :cve_nist:`2026-4271`, :cve_nist:`2026-5119`
   * - ``linux-yocto``
     - :cve_nist:`2019-14899`, :cve_nist:`2021-3714`, :cve_nist:`2021-3864`, :cve_nist:`2022-0400`, :cve_nist:`2022-1247`, :cve_nist:`2022-4543`, :cve_nist:`2023-3397`, :cve_nist:`2023-3640`, :cve_nist:`2023-4010`, :cve_nist:`2023-6238`, :cve_nist:`2023-6240`, :cve_nist:`2025-40039`, :cve_nist:`2025-40040`, :cve_nist:`2025-40082`, :cve_nist:`2025-40149`, :cve_nist:`2025-40164`, :cve_nist:`2025-40251`, :cve_nist:`2025-68211`, :cve_nist:`2025-68214`, :cve_nist:`2025-68223`, :cve_nist:`2025-68333`, :cve_nist:`2025-68340`, :cve_nist:`2025-68351`, :cve_nist:`2025-68358`, :cve_nist:`2025-68365`, :cve_nist:`2025-68725`, :cve_nist:`2025-68749`, :cve_nist:`2025-68817`, :cve_nist:`2025-68823`, :cve_nist:`2025-71071`, :cve_nist:`2025-71072`, :cve_nist:`2025-71073`, :cve_nist:`2025-71074`, :cve_nist:`2025-71075`, :cve_nist:`2025-71076`, :cve_nist:`2025-71077`, :cve_nist:`2025-71078`, :cve_nist:`2025-71079`, :cve_nist:`2025-71080`, :cve_nist:`2025-71081`, :cve_nist:`2025-71082`, :cve_nist:`2025-71083`, :cve_nist:`2025-71084`, :cve_nist:`2025-71085`, :cve_nist:`2025-71086`, :cve_nist:`2025-71087`, :cve_nist:`2025-71088`, :cve_nist:`2025-71089`, :cve_nist:`2025-71091`, :cve_nist:`2025-71093`, :cve_nist:`2025-71094`, :cve_nist:`2025-71095`, :cve_nist:`2025-71096`, :cve_nist:`2025-71097`, :cve_nist:`2025-71098`, :cve_nist:`2025-71099`, :cve_nist:`2025-71100`, :cve_nist:`2025-71101`, :cve_nist:`2025-71102`, :cve_nist:`2025-71104`, :cve_nist:`2025-71105`, :cve_nist:`2025-71107`, :cve_nist:`2025-71108`, :cve_nist:`2025-71109`, :cve_nist:`2025-71111`, :cve_nist:`2025-71112`, :cve_nist:`2025-71113`, :cve_nist:`2025-71114`, :cve_nist:`2025-71115`, :cve_nist:`2025-71116`, :cve_nist:`2025-71117`, :cve_nist:`2025-71118`, :cve_nist:`2025-71119`, :cve_nist:`2025-71120`, :cve_nist:`2025-71121`, :cve_nist:`2025-71122`, :cve_nist:`2025-71124`, :cve_nist:`2025-71125`, :cve_nist:`2025-71126`, :cve_nist:`2025-71127`, :cve_nist:`2025-71128`, :cve_nist:`2025-71129`, :cve_nist:`2025-71130`, :cve_nist:`2025-71131`, :cve_nist:`2025-71132`, :cve_nist:`2025-71133`, :cve_nist:`2025-71134`, :cve_nist:`2025-71135`, :cve_nist:`2025-71136`, :cve_nist:`2025-71137`, :cve_nist:`2025-71138`, :cve_nist:`2025-71141`, :cve_nist:`2025-71142`, :cve_nist:`2025-71143`, :cve_nist:`2025-71147`, :cve_nist:`2025-71148`, :cve_nist:`2025-71149`, :cve_nist:`2025-71150`, :cve_nist:`2025-71151`, :cve_nist:`2025-71152`, :cve_nist:`2025-71153`, :cve_nist:`2025-71154`, :cve_nist:`2025-71156`, :cve_nist:`2025-71157`, :cve_nist:`2025-71158`, :cve_nist:`2025-71160`, :cve_nist:`2025-71161`, :cve_nist:`2025-71162`, :cve_nist:`2025-71163`, :cve_nist:`2025-71180`, :cve_nist:`2025-71182`, :cve_nist:`2025-71183`, :cve_nist:`2025-71184`, :cve_nist:`2025-71185`, :cve_nist:`2025-71186`, :cve_nist:`2025-71187`, :cve_nist:`2025-71188`, :cve_nist:`2025-71189`, :cve_nist:`2025-71190`, :cve_nist:`2025-71191`, :cve_nist:`2025-71200`, :cve_nist:`2025-71201`, :cve_nist:`2025-71202`, :cve_nist:`2025-71203`, :cve_nist:`2025-71204`, :cve_nist:`2025-71220`, :cve_nist:`2025-71221`, :cve_nist:`2025-71222`, :cve_nist:`2025-71223`, :cve_nist:`2025-71225`, :cve_nist:`2025-71227`, :cve_nist:`2025-71229`, :cve_nist:`2025-71230`, :cve_nist:`2025-71231`, :cve_nist:`2025-71232`, :cve_nist:`2025-71233`, :cve_nist:`2025-71234`, :cve_nist:`2025-71235`, :cve_nist:`2025-71236`, :cve_nist:`2025-71237`, :cve_nist:`2025-71238`, :cve_nist:`2026-22976`, :cve_nist:`2026-22977`, :cve_nist:`2026-22978`, :cve_nist:`2026-22979`, :cve_nist:`2026-22980`, :cve_nist:`2026-22981`, :cve_nist:`2026-22982`, :cve_nist:`2026-22984`, :cve_nist:`2026-22985`, :cve_nist:`2026-22986`, :cve_nist:`2026-22989`, :cve_nist:`2026-22990`, :cve_nist:`2026-22991`, :cve_nist:`2026-22992`, :cve_nist:`2026-22993`, :cve_nist:`2026-22994`, :cve_nist:`2026-22996`, :cve_nist:`2026-22997`, :cve_nist:`2026-22998`, :cve_nist:`2026-22999`, :cve_nist:`2026-23000`, :cve_nist:`2026-23001`, :cve_nist:`2026-23002`, :cve_nist:`2026-23003`, :cve_nist:`2026-23005`, :cve_nist:`2026-23006`, :cve_nist:`2026-23007`, :cve_nist:`2026-23008`, :cve_nist:`2026-23009`, :cve_nist:`2026-23010`, :cve_nist:`2026-23011`, :cve_nist:`2026-23013`, :cve_nist:`2026-23015`, :cve_nist:`2026-23017`, :cve_nist:`2026-23018`, :cve_nist:`2026-23019`, :cve_nist:`2026-23020`, :cve_nist:`2026-23021`, :cve_nist:`2026-23023`, :cve_nist:`2026-23025`, :cve_nist:`2026-23026`, :cve_nist:`2026-23060`, :cve_nist:`2026-23061`, :cve_nist:`2026-23062`, :cve_nist:`2026-23063`, :cve_nist:`2026-23064`, :cve_nist:`2026-23065`, :cve_nist:`2026-23066`, :cve_nist:`2026-23067`, :cve_nist:`2026-23068`, :cve_nist:`2026-23069`, :cve_nist:`2026-23070`, :cve_nist:`2026-23071`, :cve_nist:`2026-23072`, :cve_nist:`2026-23073`, :cve_nist:`2026-23074`, :cve_nist:`2026-23075`, :cve_nist:`2026-23076`, :cve_nist:`2026-23077`, :cve_nist:`2026-23078`, :cve_nist:`2026-23080`, :cve_nist:`2026-23081`, :cve_nist:`2026-23083`, :cve_nist:`2026-23084`, :cve_nist:`2026-23085`, :cve_nist:`2026-23086`, :cve_nist:`2026-23087`, :cve_nist:`2026-23088`, :cve_nist:`2026-23089`, :cve_nist:`2026-23090`, :cve_nist:`2026-23091`, :cve_nist:`2026-23092`, :cve_nist:`2026-23093`, :cve_nist:`2026-23094`, :cve_nist:`2026-23095`, :cve_nist:`2026-23096`, :cve_nist:`2026-23097`, :cve_nist:`2026-23098`, :cve_nist:`2026-23099`, :cve_nist:`2026-23100`, :cve_nist:`2026-23101`, :cve_nist:`2026-23102`, :cve_nist:`2026-23103`, :cve_nist:`2026-23104`, :cve_nist:`2026-23105`, :cve_nist:`2026-23107`, :cve_nist:`2026-23108`, :cve_nist:`2026-23109`, :cve_nist:`2026-23110`, :cve_nist:`2026-23111`, :cve_nist:`2026-23112`, :cve_nist:`2026-23113`, :cve_nist:`2026-23114`, :cve_nist:`2026-23115`, :cve_nist:`2026-23116`, :cve_nist:`2026-23118`, :cve_nist:`2026-23119`, :cve_nist:`2026-23120`, :cve_nist:`2026-23121`, :cve_nist:`2026-23122`, :cve_nist:`2026-23123`, :cve_nist:`2026-23124`, :cve_nist:`2026-23125`, :cve_nist:`2026-23126`, :cve_nist:`2026-23128`, :cve_nist:`2026-23129`, :cve_nist:`2026-23130`, :cve_nist:`2026-23131`, :cve_nist:`2026-23133`, :cve_nist:`2026-23135`, :cve_nist:`2026-23136`, :cve_nist:`2026-23137`, :cve_nist:`2026-23138`, :cve_nist:`2026-23139`, :cve_nist:`2026-23140`, :cve_nist:`2026-23141`, :cve_nist:`2026-23142`, :cve_nist:`2026-23143`, :cve_nist:`2026-23144`, :cve_nist:`2026-23146`, :cve_nist:`2026-23147`, :cve_nist:`2026-23148`, :cve_nist:`2026-23150`, :cve_nist:`2026-23151`, :cve_nist:`2026-23152`, :cve_nist:`2026-23154`, :cve_nist:`2026-23156`, :cve_nist:`2026-23157`, :cve_nist:`2026-23158`, :cve_nist:`2026-23160`, :cve_nist:`2026-23161`, :cve_nist:`2026-23163`, :cve_nist:`2026-23164`, :cve_nist:`2026-23166`, :cve_nist:`2026-23167`, :cve_nist:`2026-23168`, :cve_nist:`2026-23169`, :cve_nist:`2026-23170`, :cve_nist:`2026-23171`, :cve_nist:`2026-23172`, :cve_nist:`2026-23173`, :cve_nist:`2026-23186`, :cve_nist:`2026-23187`, :cve_nist:`2026-23188`, :cve_nist:`2026-23190`, :cve_nist:`2026-23191`, :cve_nist:`2026-23192`, :cve_nist:`2026-23193`, :cve_nist:`2026-23195`, :cve_nist:`2026-23196`, :cve_nist:`2026-23197`, :cve_nist:`2026-23198`, :cve_nist:`2026-23199`, :cve_nist:`2026-23201`, :cve_nist:`2026-23204`, :cve_nist:`2026-23205`, :cve_nist:`2026-23206`, :cve_nist:`2026-23208`, :cve_nist:`2026-23209`, :cve_nist:`2026-23210`, :cve_nist:`2026-23212`, :cve_nist:`2026-23213`, :cve_nist:`2026-23214`, :cve_nist:`2026-23215`, :cve_nist:`2026-23216`, :cve_nist:`2026-23217`, :cve_nist:`2026-23219`, :cve_nist:`2026-23220`, :cve_nist:`2026-23221`, :cve_nist:`2026-23222`, :cve_nist:`2026-23223`, :cve_nist:`2026-23224`, :cve_nist:`2026-23226`, :cve_nist:`2026-23227`, :cve_nist:`2026-23228`, :cve_nist:`2026-23229`, :cve_nist:`2026-23230`, :cve_nist:`2026-23231`, :cve_nist:`2026-23233`, :cve_nist:`2026-23234`, :cve_nist:`2026-23235`, :cve_nist:`2026-23236`, :cve_nist:`2026-23237`, :cve_nist:`2026-23238`
   * - ``mesa``
     - :cve_nist:`2026-40393`
   * - ``nfs-utils``
     - :cve_nist:`2025-12801`
   * - ``nghttp2``
     - :cve_nist:`2026-27135`
   * - ``openssh``
     - :cve_nist:`2026-35414`
   * - ``python3``
     - :cve_nist:`2026-4519`
   * - ``python3-requests``
     - :cve_nist:`2026-25645`
   * - ``qemu``
     - :cve_nist:`2024-6519`
   * - ``qemu-system-native``
     - :cve_nist:`2024-6519`
   * - ``sqlite3``
     - :cve_nist:`2025-70873`
   * - ``systemd-boot``
     - :cve_nist:`2026-29111`, :cve_nist:`2026-40226`
   * - ``vim``
     - :cve_nist:`2026-28417`, :cve_nist:`2026-28418`, :cve_nist:`2026-28419`, :cve_nist:`2026-28420`, :cve_nist:`2026-28421`, :cve_nist:`2026-28422`, :cve_nist:`2026-33412`, :cve_nist:`2026-34714`, :cve_nist:`2026-35177`
   * - ``xz``
     - :cve_nist:`2026-34743`

|yocto-ver| 的配方升级
------------------------------

..
   Generated with https://layers.openembedded.org/layerindex/branch_comparison
   With "rST" output selected

The following recipes have been upgraded:

.. list-table::
   :widths: 20 40 40
   :header-rows: 1

   * - Recipe
     - Previous version(s)
     - New version(s)
   * - ``acpica``
     - 20250807
     - 20251212
   * - ``adwaita-icon-theme``
     - 48.0
     - 49.0
   * - ``alsa-lib``
     - 1.2.14
     - 1.2.15.3
   * - ``alsa-tools``
     - 1.2.14
     - 1.2.15
   * - ``alsa-ucm-conf``
     - 1.2.14
     - 1.2.15.3
   * - ``alsa-utils``
     - 1.2.14
     - 1.2.15.2
   * - ``appstream``
     - 1.0.6
     - 1.1.2
   * - ``aspell``
     - 0.60.8.1
     - 0.60.8.2
   * - ``at-spi2-core``
     - 2.56.4
     - 2.60.0
   * - ``autoconf``
     - 2.72
     - 2.73
   * - ``barebox``
     - 2025.09.3
     - 2026.04.0
   * - ``barebox-tools``
     - 2025.09.3
     - 2026.04.0
   * - ``base-passwd``
     - 3.6.7
     - 3.6.8
   * - ``bash-completion``
     - 2.16.0
     - 2.17.0
   * - ``bind``
     - 9.20.15
     - 9.20.22
   * - ``binutils``
     - 2.45.1+git
     - 2.46
   * - ``binutils-cross``
     - 2.45.1+git
     - 2.46
   * - ``binutils-cross-canadian``
     - 2.45.1+git
     - 2.46
   * - ``binutils-crosssdk``
     - 2.45.1+git
     - 2.46
   * - ``binutils-testsuite``
     - 2.45.1+git
     - 2.46
   * - ``bluez5``
     - 5.84
     - 5.86
   * - ``boost``
     - 1.89.0
     - 1.90.0
   * - ``boost-build-native``
     - 1.89.0
     - 1.90.0
   * - ``btrfs-tools``
     - 6.16
     - 6.19.1
   * - ``cargo``
     - 1.90.0
     - 1.94.1
   * - ``cargo-c``
     - 0.10.16+cargo-0.91.0
     - 0.10.21+cargo-0.95.0
   * - ``ccache``
     - 4.12.3
     - 4.13.2
   * - ``clang``
     - 21.1.7
     - 22.1.3
   * - ``cmake``
     - 4.1.2
     - 4.3.1
   * - ``cmake-native``
     - 4.1.2
     - 4.3.1
   * - ``compiler-rt``
     - 21.1.7
     - 22.1.3
   * - ``compiler-rt-sanitizers``
     - 21.1.7
     - 22.1.3
   * - ``connman``
     - 1.45
     - 2.0
   * - ``coreutils``
     - 9.7
     - 9.10
   * - ``createrepo-c``
     - 1.2.1
     - 1.2.3
   * - ``cross-localedef-native``
     - 2.42+git
     - 2.43+git
   * - ``cryptodev-linux``
     - 1.14 (135cbff90af2…)
     - 1.14 (08644db02d43…)
   * - ``cryptodev-module``
     - 1.14 (135cbff90af2…)
     - 1.14 (08644db02d43…)
   * - ``cryptodev-tests``
     - 1.14 (135cbff90af2…)
     - 1.14 (08644db02d43…)
   * - ``cups``
     - 2.4.15
     - 2.4.16
   * - ``curl``
     - 8.17.0
     - 8.19.0
   * - ``dhcpcd``
     - 10.2.4
     - 10.3.0
   * - ``diffoscope``
     - 306
     - 314
   * - ``dmidecode``
     - 3.6
     - 3.7
   * - ``dnf``
     - 4.23.0
     - 4.24.0
   * - ``dos2unix``
     - 7.5.2
     - 7.5.4
   * - ``dpkg``
     - 1.22.21
     - 1.23.7
   * - ``dropbear``
     - 2025.88
     - 2025.89
   * - ``e2fsprogs``
     - 1.47.3
     - 1.47.4
   * - ``ed``
     - 1.22.2
     - 1.22.5
   * - ``elfutils``
     - 0.193
     - 0.194
   * - ``ell``
     - 0.80
     - 0.83
   * - ``enchant2``
     - 2.8.14
     - 2.8.15
   * - ``epiphany``
     - 48.5
     - 49.7
   * - ``erofs-utils``
     - 1.8.10
     - 1.9.1
   * - ``ethtool``
     - 6.15
     - 6.19
   * - ``expat``
     - 2.7.4
     - 2.7.5
   * - ``fastfloat``
     - 8.0.2
     - 8.2.4
   * - ``ffmpeg``
     - 8.0
     - 8.0.1
   * - ``file``
     - 5.46
     - 5.47
   * - ``fmt``
     - 11.2.0
     - 12.1.0
   * - ``font-alias``
     - 1.0.5
     - 1.0.6
   * - ``freetype``
     - 2.13.3
     - 2.14.3
   * - ``gawk``
     - 5.3.2
     - 5.4.0
   * - ``gdb``
     - 16.3
     - 17.1
   * - ``gdb-cross``
     - 16.3
     - 17.1
   * - ``gdb-cross-canadian``
     - 16.3
     - 17.1
   * - ``gdk-pixbuf``
     - 2.42.12
     - 2.44.5
   * - ``gettext``
     - 0.26
     - 1.0
   * - ``gettext-minimal-native``
     - 0.26
     - 1.0
   * - ``gi-docgen``
     - 2025.4
     - 2026.1
   * - ``git``
     - 2.51.0
     - 2.53.0
   * - ``glew``
     - 2.2.0
     - 2.3.1
   * - ``glib-2.0``
     - 2.86.4
     - 2.88.0
   * - ``glib-2.0-initial``
     - 2.86.4
     - 2.88.0
   * - ``glibc``
     - 2.42+git
     - 2.43+git
   * - ``glibc-locale``
     - 2.42+git
     - 2.43+git
   * - ``glibc-mtrace``
     - 2.42+git
     - 2.43+git
   * - ``glibc-scripts``
     - 2.42+git
     - 2.43+git
   * - ``glibc-testsuite``
     - 2.42+git
     - 2.43+git
   * - ``glslang``
     - 1.4.328.1
     - 1.4.341.0
   * - ``gn``
     - 0+git (81b24e01531e…)
     - 0+git (9d19a7870add…)
   * - ``gnu-efi``
     - 4.0.2
     - 4.0.4
   * - ``gnupg``
     - 2.5.11
     - 2.5.17
   * - ``gnutls``
     - 3.8.10
     - 3.8.12
   * - ``go``
     - 1.25.9
     - 1.26.2
   * - ``go-binary-native``
     - 1.25.9
     - 1.26.2
   * - ``go-cross-canadian``
     - 1.25.9
     - 1.26.2
   * - ``go-cross-core2-32``
     - 1.25.9
     - 1.26.2
   * - ``go-crosssdk``
     - 1.25.9
     - 1.26.2
   * - ``go-helloworld``
     - 0.1 (8b405629c4a5…)
     - 0.1 (7f05d217867b…)
   * - ``go-runtime``
     - 1.25.9
     - 1.26.2
   * - ``gobject-introspection``
     - 1.84.0
     - 1.86.0
   * - ``groff``
     - 1.23.0
     - 1.24.0
   * - ``grub``
     - 2.12
     - 2.14
   * - ``grub-efi``
     - 2.12
     - 2.14
   * - ``gsettings-desktop-schemas``
     - 48.0
     - 50.0
   * - ``gst-devtools``
     - 1.26.7
     - 1.28.2
   * - ``gst-examples``
     - 1.26.7
     - 1.28.2
   * - ``gstreamer1.0``
     - 1.26.7
     - 1.28.2
   * - ``gstreamer1.0-libav``
     - 1.26.7
     - 1.28.2
   * - ``gstreamer1.0-plugins-bad``
     - 1.26.7
     - 1.28.2
   * - ``gstreamer1.0-plugins-base``
     - 1.26.7
     - 1.28.2
   * - ``gstreamer1.0-plugins-good``
     - 1.26.7
     - 1.28.2
   * - ``gstreamer1.0-plugins-ugly``
     - 1.26.7
     - 1.28.2
   * - ``gstreamer1.0-python``
     - 1.26.7
     - 1.28.2
   * - ``gstreamer1.0-rtsp-server``
     - 1.26.7
     - 1.28.2
   * - ``gtk-doc``
     - 1.34.0
     - 1.35.1
   * - ``gtk4``
     - 4.18.6
     - 4.22.1
   * - ``harfbuzz``
     - 11.4.5
     - 12.3.2
   * - ``hwdata``
     - 0.399
     - 0.405
   * - ``hwlatdetect``
     - 2.9
     - 2.10
   * - ``icu``
     - 77-1
     - 78.3
   * - ``ifupdown``
     - 0.8.44
     - 0.8.45
   * - ``igt-gpu-tools``
     - 2.1
     - 2.3
   * - ``inetutils``
     - 2.6
     - 2.7
   * - ``iproute2``
     - 6.16.0
     - 6.19.0
   * - ``iptables``
     - 1.8.11
     - 1.8.13
   * - ``iso-codes``
     - 4.18.0
     - 4.20.1
   * - ``kbd``
     - 2.8.0
     - 2.9.0
   * - ``kea``
     - 3.0.1
     - 3.0.3
   * - ``kern-tools-native``
     - 0.3+git (f589e1df2325…)
     - 0.3+git (a4a362d9f4f0…)
   * - ``kexec-tools``
     - 2.0.31
     - 2.0.32
   * - ``kmscube``
     - 0.0.1+git (2c1f2646c5e5…)
     - 0.0.1+git (f60e50e887d3…)
   * - ``less``
     - 679
     - 692
   * - ``libadwaita``
     - 1.7.6
     - 1.8.4
   * - ``libarchive``
     - 3.8.6
     - 3.8.7
   * - ``libatomic-ops``
     - 7.8.4
     - 7.10.0
   * - ``libcap``
     - 2.76
     - 2.77
   * - ``libcap-ng``
     - 0.8.5
     - 0.9.1
   * - ``libcap-ng-python``
     - 0.8.5
     - 0.9.1
   * - ``libclc``
     - 21.1.7
     - 22.1.3
   * - ``libcomps``
     - 0.1.22
     - 0.1.24
   * - ``libcxx``
     - 21.1.7
     - 22.1.3
   * - ``libdisplay-info``
     - 0.2.0
     - 0.3.0
   * - ``libdnf``
     - 0.74.0
     - 0.75.0
   * - ``libdrm``
     - 2.4.125
     - 2.4.131
   * - ``libedit``
     - 20250104-3.1
     - 20251016-3.1
   * - ``libevdev``
     - 1.13.5
     - 1.13.6
   * - ``libexif``
     - 0.6.25
     - 0.6.26
   * - ``libfontenc``
     - 1.1.8
     - 1.1.9
   * - ``libgcrypt``
     - 1.11.2
     - 1.12.1
   * - ``libgit2``
     - 1.9.1
     - 1.9.2
   * - ``libgloss``
     - 4.5.0+git
     - 4.6.0+git
   * - ``libgpg-error``
     - 1.56
     - 1.59
   * - ``libinput``
     - 1.29.1
     - 1.30.2
   * - ``libjpeg-turbo``
     - 3.1.2
     - 3.1.3
   * - ``libksba``
     - 1.6.7
     - 1.6.8
   * - ``libnl``
     - 3.11.0
     - 3.12.0
   * - ``libnotify``
     - 0.8.6
     - 0.8.8
   * - ``libpam``
     - 1.7.1
     - 1.7.2
   * - ``libpciaccess``
     - 0.18.1
     - 0.19
   * - ``libpcre2``
     - 10.46
     - 10.47
   * - ``libproxy``
     - 0.5.10
     - 0.5.12
   * - ``librsvg``
     - 2.61.0
     - 2.61.3
   * - ``libsolv``
     - 0.7.35
     - 0.7.36
   * - ``libstd-rs``
     - 1.90.0
     - 1.94.1
   * - ``libtasn1``
     - 4.20.0
     - 4.21.0
   * - ``libtest-fatal-perl``
     - 0.017
     - 0.018
   * - ``libtirpc``
     - 1.3.6
     - 1.3.7
   * - ``libtraceevent``
     - 1.8.4
     - 1.9.0
   * - ``libubootenv``
     - 0.3.6
     - 0.3.7
   * - ``libunistring``
     - 1.3
     - 1.4.2
   * - ``liburcu``
     - 0.15.3
     - 0.15.6
   * - ``libuv``
     - 1.51.0
     - 1.52.1
   * - ``libva``
     - 2.22.0
     - 2.23.0
   * - ``libva-initial``
     - 2.22.0
     - 2.23.0
   * - ``libva-utils``
     - 2.22.0
     - 2.23.0
   * - ``libx11``
     - 1.8.12
     - 1.8.13
   * - ``libx11-compose-data``
     - 1.8.4
     - 1.8.12
   * - ``libxcomposite``
     - 0.4.6
     - 0.4.7
   * - ``libxcrypt``
     - 4.4.38
     - 4.5.2
   * - ``libxcrypt-compat``
     - 4.4.38
     - 4.5.2
   * - ``libxdamage``
     - 1.1.6
     - 1.1.7
   * - ``libxext``
     - 1.3.6
     - 1.3.7
   * - ``libxinerama``
     - 1.1.5
     - 1.1.6
   * - ``libxkbcommon``
     - 1.11.0
     - 1.13.1
   * - ``libxkbfile``
     - 1.1.3
     - 1.2.0
   * - ``libxml2``
     - 2.14.6
     - 2.15.2
   * - ``libxmu``
     - 1.2.1
     - 1.3.1
   * - ``libxpm``
     - 3.5.17
     - 3.5.18
   * - ``libxrandr``
     - 1.5.4
     - 1.5.5
   * - ``libxslt``
     - 1.1.43
     - 1.1.45
   * - ``libxvmc``
     - 1.0.14
     - 1.0.15
   * - ``libxxf86vm``
     - 1.1.6
     - 1.1.7
   * - ``lighttpd``
     - 1.4.81
     - 1.4.82
   * - ``linux-firmware``
     - 20251111
     - 20260410
   * - ``linux-libc-headers``
     - 6.17
     - 6.18
   * - ``linux-yocto``
     - 6.12.69+git, 6.16.11+git
     - 6.18.24+git
   * - ``linux-yocto-dev``
     - 6.18+git
     - 7.0+git
   * - ``linux-yocto-rt``
     - 6.12.69+git, 6.16.11+git
     - 6.18.24+git
   * - ``linux-yocto-tiny``
     - 6.12.69+git, 6.16.11+git
     - 6.18.24+git
   * - ``lld``
     - 21.1.7
     - 22.1.3
   * - ``lldb``
     - 21.1.7
     - 22.1.3
   * - ``llvm``
     - 21.1.7
     - 22.1.3
   * - ``llvm-tblgen-native``
     - 21.1.7
     - 22.1.3
   * - ``lsof``
     - 4.99.5
     - 4.99.6
   * - ``ltp``
     - 20250930
     - 20260130
   * - ``lttng-modules``
     - 2.14.3
     - 2.14.4
   * - ``lttng-tools``
     - 2.14.0
     - 2.14.1
   * - ``lua``
     - 5.4.8
     - 5.5.0
   * - ``lzlib``
     - 1.15
     - 1.16
   * - ``m4``
     - 1.4.20
     - 1.4.21
   * - ``m4-native``
     - 1.4.20
     - 1.4.21
   * - ``makedumpfile``
     - 1.7.7
     - 1.7.8
   * - ``man-pages``
     - 6.15
     - 6.17
   * - ``mdadm``
     - 4.4
     - 4.6
   * - ``mesa``
     - 25.2.8
     - 26.0.5
   * - ``mesa-gl``
     - 25.2.8
     - 26.0.5
   * - ``meson``
     - 1.9.1
     - 1.10.2
   * - ``mpg123``
     - 1.33.2
     - 1.33.4
   * - ``msmtp``
     - 1.8.31
     - 1.8.32
   * - ``mtd-utils``
     - 2.3.0
     - 2.3.1
   * - ``musl``
     - 1.2.5+git
     - 1.2.6+git
   * - ``nasm``
     - 2.16.03
     - 3.01
   * - ``ncurses``
     - 6.5
     - 6.6
   * - ``newlib``
     - 4.5.0+git
     - 4.6.0+git
   * - ``nfs-utils``
     - 2.8.4
     - 2.8.7
   * - ``nghttp2``
     - 1.66.0
     - 1.68.1
   * - ``ninja``
     - 1.13.1
     - 1.13.2
   * - ``ofono``
     - 2.18
     - 2.19
   * - ``openmp``
     - 21.1.7
     - 22.1.3
   * - ``opensbi``
     - 1.7
     - 1.8.1
   * - ``openssh``
     - 10.2p1
     - 10.3p1
   * - ``opkg``
     - 0.8.0
     - 0.9.0
   * - ``orc``
     - 0.4.41
     - 0.4.42
   * - ``ovmf``
     - edk2-stable202508
     - edk2-stable202511
   * - ``p11-kit``
     - 0.25.5
     - 0.26.2
   * - ``perl``
     - 5.40.2
     - 5.42.0
   * - ``perlcross``
     - 1.6.2
     - 1.6.4
   * - ``picolibc``
     - 1.8.6+git
     - 1.8.11+git
   * - ``picolibc-helloworld``
     - 1.8.6+git
     - 1.8.11+git
   * - ``procps``
     - 4.0.5
     - 4.0.6
   * - ``pseudo``
     - 1.9.3+git
     - 1.9.5
   * - ``puzzles``
     - 0.0+git (a7c7826bce5c…)
     - 0.0+git (ecb576fb2a0a…)
   * - ``python3``
     - 3.13.12
     - 3.14.4
   * - ``python3-attrs``
     - 25.3.0
     - 25.4.0
   * - ``python3-babel``
     - 2.17.0
     - 2.18.0
   * - ``python3-bcrypt``
     - 4.3.0
     - 5.0.0
   * - ``python3-beartype``
     - 0.21.0
     - 0.22.9
   * - ``python3-build``
     - 1.3.0
     - 1.4.0
   * - ``python3-calver``
     - 2025.04.17
     - 2025.10.20
   * - ``python3-certifi``
     - 2025.8.3
     - 2026.2.25
   * - ``python3-cffi``
     - 1.17.1
     - 2.0.0
   * - ``python3-chardet``
     - 5.2.0
     - 6.0.0.post1
   * - ``python3-click``
     - 8.2.2
     - 8.3.1
   * - ``python3-cryptography``
     - 45.0.7
     - 46.0.5
   * - ``python3-cryptography-vectors``
     - 45.0.7
     - 46.0.5
   * - ``python3-cython``
     - 3.1.3
     - 3.2.4
   * - ``python3-dbusmock``
     - 0.37.0
     - 0.38.1
   * - ``python3-docutils``
     - 0.22
     - 0.22.4
   * - ``python3-dtschema``
     - 2025.8
     - 2025.12
   * - ``python3-hatchling``
     - 1.27.0
     - 1.29.0
   * - ``python3-hypothesis``
     - 6.142.2
     - 6.151.9
   * - ``python3-imagesize``
     - 1.4.1
     - 2.0.0
   * - ``python3-iniconfig``
     - 2.1.0
     - 2.3.0
   * - ``python3-jsonschema``
     - 4.25.1
     - 4.26.0
   * - ``python3-markdown``
     - 3.9
     - 3.10.2
   * - ``python3-markupsafe``
     - 3.0.2
     - 3.0.3
   * - ``python3-maturin``
     - 1.9.4
     - 1.12.4
   * - ``python3-meson-python``
     - 0.18.0
     - 0.19.0
   * - ``python3-numpy``
     - 2.3.4
     - 2.4.3
   * - ``python3-packaging``
     - 25.0
     - 26.0
   * - ``python3-pathspec``
     - 0.12.1
     - 1.0.4
   * - ``python3-pbr``
     - 7.0.1
     - 7.0.3
   * - ``python3-pdm``
     - 2.25.9
     - 2.26.6
   * - ``python3-pdm-backend``
     - 2.4.5
     - 2.4.7
   * - ``python3-pdm-build-locked``
     - 0.3.5
     - 0.3.7
   * - ``python3-pip``
     - 25.2
     - 26.0.1
   * - ``python3-poetry-core``
     - 2.1.3
     - 2.3.1
   * - ``python3-psutil``
     - 7.0.0
     - 7.2.2
   * - ``python3-pyasn1``
     - 0.6.1
     - 0.6.2
   * - ``python3-pycairo``
     - 1.28.0
     - 1.29.0
   * - ``python3-pycparser``
     - 2.22
     - 3.0
   * - ``python3-pygobject``
     - 3.52.3
     - 3.56.1
   * - ``python3-pyopenssl``
     - 25.1.0
     - 26.0.0
   * - ``python3-pyparsing``
     - 3.2.4
     - 3.3.2
   * - ``python3-pyproject-metadata``
     - 0.9.1
     - 0.11.0
   * - ``python3-pytest``
     - 8.4.2
     - 9.0.2
   * - ``python3-pytest-subtests``
     - 0.14.2
     - 0.15.0
   * - ``python3-pytz``
     - 2025.2
     - 2026.1
   * - ``python3-pyyaml``
     - 6.0.2
     - 6.0.3
   * - ``python3-rdflib``
     - 7.1.4
     - 7.6.0
   * - ``python3-rpds-py``
     - 0.27.1
     - 0.30.0
   * - ``python3-ruamel-yaml``
     - 0.18.15
     - 0.19.1
   * - ``python3-scons``
     - 4.9.1
     - 4.10.1
   * - ``python3-setuptools``
     - 80.9.0
     - 82.0.1
   * - ``python3-setuptools-scm``
     - 8.3.1
     - 9.2.2
   * - ``python3-sphinx``
     - 8.2.1
     - 9.1.0
   * - ``python3-sphinx-rtd-theme``
     - 3.0.2
     - 3.1.0
   * - ``python3-testtools``
     - 2.7.2
     - 2.8.7
   * - ``python3-trove-classifiers``
     - 2025.9.11.17
     - 2026.1.14.14
   * - ``python3-unittest-automake-output``
     - 0.3
     - 0.4
   * - ``python3-uritools``
     - 5.0.0
     - 6.0.1
   * - ``python3-urllib3``
     - 2.5.0
     - 2.6.3
   * - ``python3-wcwidth``
     - 0.2.13
     - 0.6.0
   * - ``python3-webcolors``
     - 24.11.1
     - 25.10.0
   * - ``python3-websockets``
     - 15.0.1
     - 16.0
   * - ``python3-wheel``
     - 0.46.1
     - 0.46.3
   * - ``python3-xmltodict``
     - 0.15.1
     - 1.0.4
   * - ``python3-yamllint``
     - 1.37.1
     - 1.38.0
   * - ``qemu``
     - 10.0.6
     - 10.2.0
   * - ``qemu-native``
     - 10.0.6
     - 10.2.0
   * - ``qemu-system-native``
     - 10.0.6
     - 10.2.0
   * - ``quota``
     - 4.10
     - 4.11
   * - ``re2c``
     - 4.3
     - 4.4
   * - ``repo``
     - 2.58
     - 2.61.1
   * - ``resolvconf``
     - 1.93
     - 1.94
   * - ``rgb``
     - 1.1.0
     - 1.1.1
   * - ``rpm-sequoia``
     - 1.9.0
     - 1.10.1
   * - ``rpm-sequoia-crypto-policy``
     - git (ae1df75b1155…)
     - git (f3f5fa454345…)
   * - ``rt-tests``
     - 2.9
     - 2.10
   * - ``ruby``
     - 3.4.5
     - 4.0.2
   * - ``rust``
     - 1.90.0
     - 1.94.1
   * - ``rust-cross-canadian``
     - 1.90.0
     - 1.94.1
   * - ``sbc``
     - 2.1
     - 2.2
   * - ``scdoc``
     - 1.11.3
     - 1.11.4
   * - ``seatd``
     - 0.9.1
     - 0.9.3
   * - ``shaderc``
     - 2025.3
     - 2026.1
   * - ``shadow``
     - 4.18.0
     - 4.19.4
   * - ``socat``
     - 1.8.0.3
     - 1.8.1.1
   * - ``spirv-headers``
     - 1.4.328.1
     - 1.4.341.0
   * - ``spirv-llvm-translator``
     - 21.1.1
     - 22.1.1
   * - ``spirv-tools``
     - 1.4.328.1
     - 1.4.341.0
   * - ``sqlite3``
     - 3.48.0
     - 3.51.3
   * - ``squashfs-tools``
     - 4.7.2
     - 4.7.5
   * - ``strace``
     - 6.16
     - 6.19
   * - ``stress-ng``
     - 0.19.04
     - 0.20.01
   * - ``swig``
     - 4.3.1
     - 4.4.1
   * - ``sysstat``
     - 12.7.8
     - 12.7.9
   * - ``systemd``
     - 257.8
     - 259.5
   * - ``systemd-boot``
     - 257.8
     - 259.5
   * - ``systemd-boot-native``
     - 257.8
     - 259.5
   * - ``systemd-systemctl-native``
     - 257.8
     - 259.5
   * - ``systemtap``
     - 5.3
     - 5.4
   * - ``systemtap-native``
     - 5.3
     - 5.4
   * - ``taglib``
     - 2.1.1
     - 2.2.1
   * - ``tcl``
     - 9.0.2
     - 9.0.3
   * - ``texinfo``
     - 7.2
     - 7.3
   * - ``ttyrun``
     - 2.38.0
     - 2.41.0
   * - ``u-boot``
     - 2025.10
     - 2026.01
   * - ``u-boot-tools``
     - 2025.10
     - 2026.01
   * - ``usbutils``
     - 018
     - 019
   * - ``utfcpp``
     - 4.0.6
     - 4.0.9
   * - ``util-linux``
     - 2.41.1
     - 2.41.3
   * - ``util-linux-libuuid``
     - 2.41.1
     - 2.41.3
   * - ``valgrind``
     - 3.25.1
     - 3.26.0
   * - ``vim``
     - 9.1.1683
     - 9.2.0340
   * - ``vim-tiny``
     - 9.1.1683
     - 9.2.0340
   * - ``virglrenderer``
     - 1.1.1
     - 1.2.0
   * - ``vte``
     - 0.82.1
     - 0.82.2
   * - ``vulkan-headers``
     - 1.4.328.1
     - 1.4.341.0
   * - ``vulkan-loader``
     - 1.4.328.1
     - 1.4.341.0
   * - ``vulkan-samples``
     - git (d27205d14d01…)
     - git (fa2cf45adde0…)
   * - ``vulkan-tools``
     - 1.4.328.1
     - 1.4.341.0
   * - ``vulkan-utility-libraries``
     - 1.4.328.1
     - 1.4.341.0
   * - ``vulkan-validation-layers``
     - 1.4.328.1
     - 1.4.341.0
   * - ``vulkan-volk``
     - 1.4.328.1
     - 1.4.341.0
   * - ``wayland-protocols``
     - 1.45
     - 1.47
   * - ``wayland-utils``
     - 1.2.0
     - 1.3.0
   * - ``webkitgtk``
     - 2.50.4
     - 2.50.6
   * - ``weston``
     - 14.0.2
     - 15.0.0
   * - ``wpebackend-fdo``
     - 1.16.0
     - 1.16.1
   * - ``x264``
     - r3039+git (31e19f92f00c…)
     - r3039+git (0480cb05fa18…)
   * - ``xauth``
     - 1.1.4
     - 1.1.5
   * - ``xcb-util-cursor``
     - 0.1.5
     - 0.1.6
   * - ``xeyes``
     - 1.3.0
     - 1.3.1
   * - ``xkbcomp``
     - 1.4.7
     - 1.5.0
   * - ``xkeyboard-config``
     - 2.45
     - 2.47
   * - ``xorgproto``
     - 2024.1
     - 2025.1
   * - ``xserver-xorg``
     - 21.1.18
     - 21.1.21
   * - ``xwayland``
     - 24.1.8
     - 24.1.9
   * - ``xz``
     - 5.8.1
     - 5.8.2
   * - ``zlib``
     - 1.3.1
     - 1.3.2

|yocto-ver| 的贡献者
---------------------------

..
   List obtained with the following shell snippet:

      authors=""
      for repo in openembedded-core yocto-docs bitbake meta-yocto; do
         authors="${authors}\n$(git --no-pager -C $repo log --format="-  %an" yocto-5.3..origin/master)"
      done
      echo $authors | sort | uniq

   Email addresses and duplicates removed.

Thanks to the following people who contributed to this release:

-  Adam Blank
-  Adam Duskett
-  Adarsh Jagadish Kamini
-  Aditya Kurdunkar
-  Adrian Freihofer
-  Ahmad Fatoum
-  Alejandro Hernandez Samaniego
-  Aleksandar Nikolic
-  Alexander Kanavin
-  Alexander Sverdlin
-  Alex Bradbury
-  Alex Kiernan
-  Amaury Couderc
-  Andrej Kozemcak
-  Anibal Limon
-  Ankur Tyagi
-  Antonin Godard
-  Ashish Kumar Mishra
-  Ashish Sharma
-  BELHADJ SALEM Talel
-  Benjamin Robin
-  Bruce Ashfield
-  Changqing Li
-  Chen Qi
-  Clement Faure
-  Colin Pinnell McAllister
-  Corentin Guillevic
-  Daiane Angolini
-  Daniel Dragomir
-  Daniel Turull
-  Dan McGregor
-  Deepesh Varatharajan
-  Dmitry Baryshkov
-  Dragomir, Daniel
-  El Mehdi YOUNES
-  Enrico Jörns
-  Ernst Persson
-  Etienne Cordonnier
-  Fabio Berton
-  Fabio Estevam
-  Favazza, Samuele
-  Florian Schmaus
-  Francesco Valla
-  Franz Schnyder
-  Germann, Bastian
-  Guðni Már Gilbert
-  Gyorgy Sarvari
-  Haiqing Bai
-  Harish Sadineni
-  Hemanth Kumar M D
-  Het Patel
-  Hiago De Franco
-  Himanshu Jadon
-  hongxu
-  Hongxu Jia
-  Jaeyoon Jung
-  Jan Luebbe
-  Jan Vermaete
-  Jason Schonberg
-  Javier Tia
-  Jiaying Song
-  Jinfeng Wang
-  João Marcos Costa
-  Jörg Sommer
-  Jose Quaresma
-  Joshua Watt
-  Kai Kang
-  Kamel Bouhara
-  Kavinaya S
-  Ken Kurematsu
-  Khai Dang
-  Khalifa Rouis
-  Khem Raj
-  Koen Kooi
-  Kory Maincent
-  Kristiyan Chakarov
-  Krupal Ka Patel
-  Lee Chee Yang
-  Leon Anavi
-  Le Qi
-  Liu Yiding
-  Livin Sunny
-  Liyin Zhang
-  Logan Gallois
-  Louis Rannou
-  Lucas Stach
-  Luka Krstic
-  Mahesh Angadi
-  Mark Hatle
-  Mark-Pk Tsai
-  Markus Volk
-  mark.yang
-  Martin Jansa
-  Martin Schwan
-  Mathieu Dubois-Briand
-  Matt Madison
-  Maxin B. John
-  Maxin John
-  Max Krummenacher
-  Miaoqing Pan
-  Michael Arndt
-  Michael Halstead
-  Michael Opdenacker
-  Michal Sieron
-  Mikko Rapeli
-  Ming Liu
-  Mingli Yu
-  Miroslav Cernak
-  Mohammad Rafi Shaik
-  Mohammad Rahimi
-  Moritz Haase
-  Naftaly RALAMBOARIVONY
-  Naman Jain
-  Nikhil R
-  Niko Mauno
-  Nora Schiffer
-  Osama Abdelkader
-  Patrick Vogelaar
-  Patrick Wicki
-  Paul Barker
-  Pavel Löbl
-  Peter Bergin
-  Peter de Ridder
-  Peter Kjellerstedt
-  Peter Marko
-  Peter Tatrai
-  Philip Lorenz
-  Pierre-Loup GOSSE
-  Piotr Buliński
-  Pratik Farkase
-  Quentin Schulz
-  Randolph Sapp
-  Randy MacLeod
-  Ricardo Salveti
-  Ricardo Simoes
-  Ricardo Ungerer
-  Richard Purdie
-  Robert Joslyn
-  Robert P. J. Day
-  Robert Yang
-  Rob Woolley
-  Ross Burton
-  Rouven Rastetter
-  Ryan Eatmon
-  Sam Povilus
-  Samuli Piippo
-  Sandeep Gundlupet Raju
-  Scott Murray
-  Shaik Moin
-  Shotaro Uchida
-  Stefano Babic
-  Stefano Tondo
-  Sunil Dora
-  sven.kalmbach
-  Swami
-  Telukula Jeevan Kumar Sahu
-  Theo GAIGE
-  Thomas Perrot
-  Tim Orling
-  Tom Geelen
-  Trevor Gamblin
-  Trevor Woerner
-  Ulrich Ölmann
-  Uwe Kleine-König
-  Veeresh Kadasani
-  Victor Kamensky
-  Vijay Anusuri
-  Viswanath Kraleti
-  Vivek Puar
-  Vyacheslav Yurkov
-  Wang Mingyu
-  Weisser, Pascal
-  Xiangyu Chen
-  Yanis BINARD
-  Yann Dirson
-  Yannic Moog
-  Yash Gupta
-  Yash Shinde
-  Yasir Al-Latifi
-  Yiding Liu
-  Yi Zhao
-  Yoann Congal
-  Yongxin Liu
-  Zhangfei Gao
-  Zhang Peng
-  Zk47T
-  Zoltán Böszörményi

Yocto-|yocto-ver| 的仓库与下载
----------------------------------------------

yocto-docs

-  Repository Location: :yocto_git:`/yocto-docs`
-  Branch: :yocto_git:`wrynose </yocto-docs/log/?h=wrynose>`
-  Tag:  :yocto_git:`yocto-6.0 </yocto-docs/log/?h=yocto-6.0>`
-  Git Revision: :yocto_git:`eb74fdfd9e5e579a65e8872d1a73b51e77b14f63 </yocto-docs/commit/?id=eb74fdfd9e5e579a65e8872d1a73b51e77b14f63>`
-  Release Artefact: yocto-docs-eb74fdfd9e5e579a65e8872d1a73b51e77b14f63
-  sha: 50d7391b4b4d169649a5628a8f367443eb03fb78faa813b9c20d5214e49ce782
-  Download Locations:

   https://downloads.yoctoproject.org/releases/yocto/yocto-6.0/yocto-docs-eb74fdfd9e5e579a65e8872d1a73b51e77b14f63.tar.bz2

   https://mirrors.edge.kernel.org/yocto/yocto/yocto-6.0/yocto-docs-eb74fdfd9e5e579a65e8872d1a73b51e77b14f63.tar.bz2

openembedded-core

-  Repository Location: :oe_git:`/openembedded-core`
-  Branch: :oe_git:`wrynose </openembedded-core/log/?h=wrynose>`
-  Tag:  :oe_git:`yocto-6.0 </openembedded-core/log/?h=yocto-6.0>`
-  Git Revision: :oe_git:`42fa856a00ac16b2a7a83d7ecfa60a5be192b16c </openembedded-core/commit/?id=42fa856a00ac16b2a7a83d7ecfa60a5be192b16c>`
-  Release Artefact: oecore-42fa856a00ac16b2a7a83d7ecfa60a5be192b16c
-  sha: 14abd19071d1b31737f5d3946182f21825e0a7121468054bbaa68f207b018fb6
-  Download Locations:

   https://downloads.yoctoproject.org/releases/yocto/yocto-6.0/oecore-42fa856a00ac16b2a7a83d7ecfa60a5be192b16c.tar.bz2

   https://mirrors.edge.kernel.org/yocto/yocto/yocto-6.0/oecore-42fa856a00ac16b2a7a83d7ecfa60a5be192b16c.tar.bz2

meta-yocto

-  Repository Location: :yocto_git:`/meta-yocto`
-  Branch: :yocto_git:`wrynose </meta-yocto/log/?h=wrynose>`
-  Tag:  :yocto_git:`yocto-6.0 </meta-yocto/log/?h=yocto-6.0>`
-  Git Revision: :yocto_git:`904846ae078ee20de073040ebb77c86e19250f56 </meta-yocto/commit/?id=904846ae078ee20de073040ebb77c86e19250f56>`
-  Release Artefact: meta-yocto-904846ae078ee20de073040ebb77c86e19250f56
-  sha: d3470939772339d2d70a2bbdd4e01563357c376fdb496d5515a1f96bce4e2ea2
-  Download Locations:

   https://downloads.yoctoproject.org/releases/yocto/yocto-6.0/meta-yocto-904846ae078ee20de073040ebb77c86e19250f56.tar.bz2

   https://mirrors.edge.kernel.org/yocto/yocto/yocto-6.0/meta-yocto-904846ae078ee20de073040ebb77c86e19250f56.tar.bz2

meta-mingw

-  Repository Location: :yocto_git:`/meta-mingw`
-  Branch: :yocto_git:`wrynose </meta-mingw/log/?h=wrynose>`
-  Tag:  :yocto_git:`yocto-6.0 </meta-mingw/log/?h=yocto-6.0>`
-  Git Revision: :yocto_git:`a4ba674d6a0a17e4c0bc4c11bbb9d0ea9de2b315 </meta-mingw/commit/?id=a4ba674d6a0a17e4c0bc4c11bbb9d0ea9de2b315>`
-  Release Artefact: meta-mingw-a4ba674d6a0a17e4c0bc4c11bbb9d0ea9de2b315
-  sha: cea731150cd3caedd90ca6a82bf050a00c3705cea166d24a6077d07b1b7b2404
-  Download Locations:

   https://downloads.yoctoproject.org/releases/yocto/yocto-6.0/meta-mingw-a4ba674d6a0a17e4c0bc4c11bbb9d0ea9de2b315.tar.bz2

   https://mirrors.edge.kernel.org/yocto/yocto/yocto-6.0/meta-mingw-a4ba674d6a0a17e4c0bc4c11bbb9d0ea9de2b315.tar.bz2

bitbake

-  Repository Location: :oe_git:`/bitbake`
-  Branch: :oe_git:`2.18 </bitbake/log/?h=2.18>`
-  Tag:  :oe_git:`yocto-6.0 </bitbake/log/?h=yocto-6.0>`
-  Git Revision: :oe_git:`33581c84f3a85008239acbd940501a35de48dc91 </bitbake/commit/?id=33581c84f3a85008239acbd940501a35de48dc91>`
-  Release Artefact: bitbake-33581c84f3a85008239acbd940501a35de48dc91
-  sha: 8a0b0243b50b6e004f3350824628f69ee66be0d3a28bc25f3d96b35406015ba7
-  Download Locations:

   https://downloads.yoctoproject.org/releases/yocto/yocto-6.0/bitbake-33581c84f3a85008239acbd940501a35de48dc91.tar.bz2

   https://mirrors.edge.kernel.org/yocto/yocto/yocto-6.0/bitbake-33581c84f3a85008239acbd940501a35de48dc91.tar.bz2
