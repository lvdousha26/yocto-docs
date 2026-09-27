.. SPDX-License-Identifier: CC-BY-SA-2.0-UK

*****
任务
*****

任务是 BitBake 的执行单元。配方（``.bb`` 文件）通过任务完成软件的配置、
编译和打包。本章提供 OpenEmbedded 构建系统中各任务的参考说明。

要按字母顺序查看某个配方定义的任务，可以运行：

.. code-block:: console

   $ bitbake -c listtasks recipename
   do_build                              Default task for a recipe - depends on all other normal tasks required to 'build' a recipe
   do_checkuri                           Validates the SRC_URI value
   do_clean                              Removes all output files for a target including ${WORKDIR}, sstate manifests and stamps
   do_cleanall                           Removes all output files, shared state cache, and downloaded source files for a target
   do_cleansstate                        Removes all output files and shared state cache for a target
   do_compile                            Compiles the source in the compilation directory
   ...

此外，配方构建完成后，可以在其 ``${WORKDIR}/temp/`` 目录中
查看生成的任务信息，包括：

-  每个任务的 ``run`` 文件，包含该任务执行的代码。

-  每个任务对应的 ``log`` 文件，显示任务执行结果。

-  一个 ``log.task_order`` 文件，显示该配方所有任务的执行顺序。

常规配方构建任务
=========================

以下各节介绍与配方构建有关的常规任务。有关任务和依赖关系的更多信息，
请参阅《BitBake 用户手册》的
“:ref:`bitbake-user-manual/bitbake-user-manual-metadata:tasks`”和
“:ref:`bitbake-user-manual/bitbake-user-manual-execution:dependencies`”两节。

.. _ref-tasks-build:

``do_build``
------------

所有配方的默认任务，依赖构建配方所需的其他全部常规任务。

.. _ref-tasks-compile:

``do_compile``
--------------

编译源码。此任务运行时，当前工作目录为 ``${``\ :term:`B`\ ``}``。

此任务的默认行为是：如果找到 makefile（``Makefile``、``makefile``
或 ``GNUmakefile``），则运行 ``oe_runmake`` 函数。
如果未找到，:ref:`ref-tasks-compile` 任务不执行任何操作。

.. _ref-tasks-compile_ptest_base:

``do_compile_ptest_base``
-------------------------

编译正在构建的软件附带的运行时测试套件。

.. _ref-tasks-configure:

``do_configure``
----------------

通过启用或禁用软件的构建选项和配置选项来配置源码。
任务运行时，当前工作目录为 ``${``\ :term:`B`\ ``}``。

默认情况下，如果找到 makefile（``Makefile``、``makefile`` 或
``GNUmakefile``），且 :term:`CLEANBROKEN` 未设为“1”，
此任务运行 ``oe_runmake clean``。
如果没有找到此类文件，或 :term:`CLEANBROKEN` 设为“1”，
:ref:`ref-tasks-configure` 任务不执行任何操作。

.. _ref-tasks-configure_ptest_base:

``do_configure_ptest_base``
---------------------------

配置正在构建的软件附带的运行时测试套件。

.. _ref-tasks-deploy:

``do_deploy``
-------------

写入将部署到 ``${``\ :term:`DEPLOY_DIR_IMAGE`\ ``}`` 的输出文件。
任务运行时，当前工作目录为 ``${``\ :term:`B`\ ``}``。

实现此任务的配方应继承 :ref:`ref-classes-deploy` 类，
并将输出写入 ``${``\ :term:`DEPLOYDIR`\ ``}``，
注意不要与 ``${``\ :term:`DEPLOY_DIR`\ ``}`` 混淆。
:ref:`ref-classes-deploy` 类将 :ref:`ref-tasks-deploy` 设置为共享状态
（sstate）任务，使其可以通过共享状态加速。
共享状态机制负责将输出从 ``${DEPLOYDIR}`` 复制到 ``${DEPLOY_DIR_IMAGE}``。

.. note::

   不要直接将输出写入 ``${DEPLOY_DIR_IMAGE}``，否则会导致共享状态机制失效。

默认情况下不会添加 :ref:`ref-tasks-deploy` 任务，因此需要手动添加。
如果希望它在 :ref:`ref-tasks-compile` 之后运行，可以这样添加::

      addtask deploy after do_compile

将 :ref:`ref-tasks-deploy` 添加到其他任务之后的方式相同。

.. note::

   无需向 ``addtask`` 命令添加 ``before do_build``，尽管添加也无害，
   因为 :ref:`ref-classes-base` 类包含以下设置::

           do_build[recrdeptask] += "do_deploy"


   更多信息请参阅《BitBake 用户手册》的
   “:ref:`bitbake-user-manual/bitbake-user-manual-execution:dependencies`”一节。

如果 :ref:`ref-tasks-deploy` 任务重新执行，会删除此前的所有输出，
即先进行清理。

.. _ref-tasks-fetch:

``do_fetch``
------------

获取源码。此任务根据 :term:`SRC_URI` 变量及其参数的前缀，
选择正确的
:ref:`获取器 <bitbake-user-manual/bitbake-user-manual-fetching:fetchers>` 模块。

.. _ref-tasks-image:

``do_image``
------------

开始镜像生成过程。OpenEmbedded 构建系统运行 :ref:`ref-tasks-rootfs`
任务后，再运行 :ref:`ref-tasks-image`。
前者确定需要安装到镜像中的软件包，创建根文件系统并完成其后处理。

:ref:`ref-tasks-image` 通过 :term:`IMAGE_PREPROCESS_COMMAND`
对镜像进行预处理，并根据需要动态生成辅助的
:ref:`do_image_* <ref-tasks-image>` 任务。

有关创建镜像的更多信息，请参阅《Yocto Project 概览与概念手册》的
“:ref:`overview-manual/concepts:image generation`”一节。

.. _ref-tasks-image-complete:

``do_image_complete``
---------------------

完成镜像生成过程。OpenEmbedded 构建系统运行 :ref:`ref-tasks-image`
任务后，再运行 :ref:`do_image_complete <ref-tasks-image-complete>`。
前者执行镜像预处理，并通过动态生成的
:ref:`do_image_* <ref-tasks-image>` 任务构建镜像。

:ref:`do_image_complete <ref-tasks-image-complete>` 通过
:term:`IMAGE_POSTPROCESS_COMMAND` 对镜像进行后处理。

有关创建镜像的更多信息，请参阅《Yocto Project 概览与概念手册》的
“:ref:`overview-manual/concepts:image generation`”一节。

.. _ref-tasks-install:

``do_install``
--------------

将待打包文件复制到暂存区 ``${``\ :term:`D`\ ``}``。
此任务运行时，当前工作目录为编译目录 ``${``\ :term:`B`\ ``}``。
:ref:`ref-tasks-install` 及其他直接或间接依赖已安装文件的任务，
例如 :ref:`ref-tasks-package`、
:ref:`do_package_write_* <ref-tasks-package_write_deb>` 和
:ref:`ref-tasks-rootfs`，都在
:ref:`fakeroot <overview-manual/concepts:fakeroot and pseudo>` 下运行。

.. note::

   安装文件时，注意不要将文件的所有者 ID 和组 ID 设成非预期值。
   某些复制方式，尤其是递归使用 ``cp`` 命令，可能保留原文件的 UID
   和／或 GID，这通常不是所需的行为。
   ``host-user-contaminated`` 质量检查会查找所有权可能不正确的文件。

   安全的文件安装方式包括：

   -  ``install`` 工具，这是首选方式。

   -  带 ``--no-preserve=ownership`` 选项的 ``cp`` 命令。

   -  带 ``--no-same-owner`` 选项的 ``tar`` 命令。
      示例见 :term:`OpenEmbedded-Core (OE-Core)` 的 ``meta/classes-recipe``
      子目录中的 ``bin_package.bbclass`` 文件。

.. _ref-tasks-install_ptest_base:

``do_install_ptest_base``
-------------------------

将运行时测试套件文件从编译目录复制到暂存区。

.. _ref-tasks-package:

``do_package``
--------------

分析暂存区 ``${``\ :term:`D`\ ``}`` 的内容，
根据可用的软件包和文件将其拆分成子集。
此任务使用 :term:`PACKAGES` 和 :term:`FILES` 变量。

:ref:`ref-tasks-package` 与 :ref:`ref-tasks-packagedata` 还共同保存
一些重要的软件包元数据。更多信息请参阅 :term:`PKGDESTWORK` 变量，
以及《Yocto Project 概览与概念手册》的
“:ref:`overview-manual/concepts:automatically added runtime dependencies`”一节。

.. _ref-tasks-package_qa:

``do_package_qa``
-----------------

对打包文件运行质量检查。有关这些检查的更多信息，
请参阅 :doc:`/ref-manual/qa-checks`。

.. _ref-tasks-package_write_deb:

``do_package_write_deb``
------------------------

创建 Debian 软件包（``*.deb`` 文件），并将其放入软件包源区域的
``${``\ :term:`DEPLOY_DIR_DEB`\ ``}`` 目录。
更多信息请参阅《Yocto Project 概览与概念手册》的
“:ref:`overview-manual/concepts:package feeds`”一节。

.. _ref-tasks-package_write_ipk:

``do_package_write_ipk``
------------------------

创建 IPK 软件包（``*.ipk`` 文件），并将其放入软件包源区域的
``${``\ :term:`DEPLOY_DIR_IPK`\ ``}`` 目录。
更多信息请参阅《Yocto Project 概览与概念手册》的
“:ref:`overview-manual/concepts:package feeds`”一节。

.. _ref-tasks-package_write_rpm:

``do_package_write_rpm``
------------------------

创建 RPM 软件包（``*.rpm`` 文件），并将其放入软件包源区域的
``${``\ :term:`DEPLOY_DIR_RPM`\ ``}`` 目录。
更多信息请参阅《Yocto Project 概览与概念手册》的
“:ref:`overview-manual/concepts:package feeds`”一节。

.. _ref-tasks-packagedata:

``do_packagedata``
------------------

将 :ref:`ref-tasks-package` 生成的软件包元数据保存到
:term:`PKGDATA_DIR`，使其全局可用。

.. _ref-tasks-patch:

``do_patch``
------------

定位补丁文件，并将其应用到源码。

获取并解包源码文件后，构建系统使用配方的 :term:`SRC_URI` 语句
定位补丁文件并将其应用到源码。

.. note::

   搜索补丁时，构建系统使用 :term:`FILESPATH` 变量确定默认目录集合。

默认补丁文件为 ``*.patch`` 和 ``*.diff``，创建并保存在配方文件所在目录
的子目录中。例如，:term:`OpenEmbedded-Core (OE-Core)` 层的
:oe_git:`bluez5 </openembedded-core/tree/meta/recipes-connectivity/bluez5>` 配方位于::

   meta/recipes-connectivity/bluez5

该配方有两个补丁文件，位于::

   meta/recipes-connectivity/bluez5/bluez5

在 ``bluez5`` 配方中，:term:`SRC_URI` 语句指向构建软件包所需的源码和补丁文件。

.. note::

   对于 ``bluez5_5.48.bb`` 配方，:term:`SRC_URI` 语句来自
   被包含的 ``bluez5.inc`` 文件。

如前所述，构建系统将 ``.patch`` 和 ``.diff`` 类型的文件视为补丁。
也可以在 :term:`SRC_URI` 语句中使用“apply=yes”参数，
将任意文件指定为补丁文件::

   SRC_URI = " \
       git://path_to_repo/some_package \
       file://file;apply=yes \
       "

反过来，如果某文件的类型为 ``.patch`` 或 ``.diff``，
但不希望 :ref:`ref-tasks-patch` 在补丁阶段应用它，
可以在 :term:`SRC_URI` 语句中使用“apply=no”参数::

   SRC_URI = " \
       git://path_to_repo/some_package \
       file://file1.patch \
       file://file2.patch;apply=no \
       "

在上例中，``file1.patch`` 默认会作为补丁应用，而 ``file2.patch`` 不会应用。

有关补丁过程的更多信息，请参阅《Yocto Project 概览与概念手册》的
“:ref:`overview-manual/concepts:patching`”一节，
以及《Yocto Project 开发任务手册》的
“:ref:`dev-manual/new-recipe:patching code`”一节。

.. _ref-tasks-populate_lic:

``do_populate_lic``
-------------------

写入配方的许可证信息，以便之后在构建镜像时收集。

.. _ref-tasks-populate_sdk:

``do_populate_sdk``
-------------------

创建可安装 SDK 的文件和目录结构。
更多信息请参阅《Yocto Project 概览与概念手册》的
“:ref:`overview-manual/concepts:sdk generation`”一节。

.. _ref-tasks-populate_sdk_ext:

``do_populate_sdk_ext``
-----------------------

创建可安装的可扩展 SDK（eSDK）的文件和目录结构。
更多信息请参阅《Yocto Project 概览与概念手册》的
“:ref:`overview-manual/concepts:sdk generation`”一节。


.. _ref-tasks-populate_sysroot:

``do_populate_sysroot``
-----------------------

将 :ref:`ref-tasks-install` 安装的部分文件暂存（复制）到相应系统根目录。
有关如何从其他配方访问这些文件的信息，请参阅
:term:`STAGING_DIR* <STAGING_DIR_HOST>` 变量。
默认不复制其他配方在构建时通常不需要的目录，例如 ``/etc``。

有关默认复制哪些目录的信息，请参阅 :term:`SYSROOT_DIRS* <SYSROOT_DIRS>`
变量。如果需要在构建时向其他配方提供更多或更少的目录，
可以在配方中修改这些变量。

:ref:`ref-tasks-populate_sysroot` 是共享状态（sstate）任务，
意味着它可以通过共享状态加速。另请注意，重新执行此任务时，
会删除此前的所有输出，即先进行清理。

.. _ref-tasks-prepare_recipe_sysroot:

``do_prepare_recipe_sysroot``
-----------------------------

根据 :term:`DEPENDS` 指定的依赖，将文件安装到各配方专用的系统根目录，
即 ``${``\ :term:`WORKDIR`\ ``}`` 下的 ``recipe-sysroot``
和 ``recipe-sysroot-native``。更多信息请参阅“:ref:`ref-classes-staging`”类。

.. _ref-tasks-recipe-qa:

``do_recipe_qa``
----------------

对配方执行完全基于配方元数据的质量检查，不需要构建产物或源码。

此任务定义的检查列表见 :doc:`/ref-manual/qa-checks`。

.. _ref-tasks-rm_work:

``do_rm_work``
--------------

在 OpenEmbedded 构建系统不再需要工作文件后将其删除。
更多信息见“:ref:`ref-classes-rm-work`”一节。

.. _ref-tasks-unpack:

``do_unpack``
-------------

将源码解包到 ``${``\ :term:`UNPACKDIR`\ ``}`` 指向的工作目录。
有关源码文件解包方式的更多信息，请参阅《Yocto Project 概览与概念手册》的
“:ref:`overview-manual/concepts:source fetching`”一节。

手动调用的任务
=====================

这些任务通常不属于标准构建流程，因此一般需要手动触发，
例如使用 ``bitbake -c`` 命令行选项。
以 ``listtasks`` 为例，它显示某个配方定义的任务，调用方式如下：

.. code-block:: console

   $ bitbake -c listtasks recipename

手动调用任务的典型定义如下::

   addtask listtasks
   do_listtasks[nostamp] = "1"
   python do_listtasks() {
      ... definition of task ...
   }

此定义将函数声明为任务，但不将其纳入任何任务依赖链；
同时设置 ``[nostamp]`` 标志，确保每次调用都会运行。

``do_checkuri``
---------------

验证 :term:`SRC_URI` 的值。

.. _ref-tasks-clean:

``do_clean``
------------

删除目标从 :ref:`ref-tasks-unpack` 开始的所有输出文件，
涉及 :ref:`ref-tasks-unpack`、:ref:`ref-tasks-configure`、
:ref:`ref-tasks-compile`、:ref:`ref-tasks-install`
和 :ref:`ref-tasks-package` 等任务。

可以使用 BitBake 运行此任务::

   $ bitbake -c clean recipe

此任务删除配方工作目录（由 :term:`WORKDIR` 的值表示）、共享状态清单，
以及 :ref:`时间戳 <overview-manual/concepts:Stamp Files and the Rerunning of Tasks>`。
但不会删除 :ref:`共享状态 <overview-manual/concepts:shared state cache>`
缓存文件。因此，如果未作任何修改，清理后重新构建配方时，
只会从共享状态缓存恢复输出文件。
若要删除配方的共享状态缓存文件，应改用 :ref:`ref-tasks-cleansstate`
任务，即 ``bitbake -c cleansstate`` recipe。

.. _ref-tasks-cleanall:

``do_cleanall``
---------------

删除目标的所有输出文件、
:ref:`共享状态 <overview-manual/concepts:shared state cache>` 缓存，
以及下载的源码文件（即 :term:`DL_DIR` 中的内容）。
本质上，:ref:`ref-tasks-cleanall` 与 :ref:`ref-tasks-cleansstate` 相同，
只是还会删除下载的源码文件。

可以使用 BitBake 运行此任务::

   $ bitbake -c cleanall recipe

正常场景下不应使用 :ref:`ref-tasks-cleanall`。
如果希望重新开始 :ref:`ref-tasks-fetch`，应改用::

  $ bitbake -f -c fetch recipe

.. note::

   推荐 ``bitbake -f -c fetch``，是因为 :ref:`ref-tasks-cleanall`
   在某些情况下会导致问题，例如::

      $ bitbake -c fetch    recipe
      $ bitbake -c cleanall recipe-native
      $ bitbake -c unpack   recipe

   第 1 步后，``recipe`` 的 :ref:`ref-tasks-fetch` 任务已有时间戳文件。
   第 2 步使用不同的工作目录，因此不会删除该时间戳。
   第 3 步的解包任务随后尝试解压下载的归档，
   却因该归档已在第 2 步删除而失败。

   配置了共享下载目录（:term:`DL_DIR`）时，
   并发的 BitBake 进程也会遇到同样的问题。

.. _ref-tasks-cleansstate:

``do_cleansstate``
------------------

删除目标的全部输出文件和
:ref:`共享状态 <overview-manual/concepts:shared state cache>` 缓存。
本质上，:ref:`ref-tasks-cleansstate` 与 :ref:`ref-tasks-clean` 相同，
只是还会删除
:ref:`共享状态 <overview-manual/concepts:shared state cache>` 缓存。

可以使用 BitBake 运行此任务::

   $ bitbake -c cleansstate recipe

运行 :ref:`ref-tasks-cleansstate` 后，OpenEmbedded 构建系统
不再使用相应共享状态，因此保证配方从头构建。

.. note::

   不建议对共享的 :term:`SSTATE_DIR` 使用 :ref:`ref-tasks-cleansstate`，
   因为这可能导致另一个 BitBake 实例的构建报错。
   构建会预先检查共享状态，但稍后才读取相应文件；
   如果文件在此期间被删除，就会报错。
   不过这不会导致完全失败，因为构建会重新生成产物。

   强制重新构建的可靠且推荐方式是改用 ``bitbake -f``。

.. note::

   :ref:`ref-tasks-cleansstate` 无法从远程共享状态镜像站删除共享状态。
   如果使用远程镜像站又需要从头构建目标，应使用“-f”选项，如下所示::

      $ bitbake -f -c do_cleansstate target


.. _ref-tasks-pydevshell:

``do_pydevshell``
-----------------

启动一个 shell，通过交互式 Python 解释器与 BitBake 构建环境交互。
在此 shell 中，可以直接查看和设置数据存储中的内容，
并像在 BitBake 环境内一样执行函数。
有关 ``pydevshell`` 的更多信息，请参阅《Yocto Project 开发任务手册》的
“:ref:`dev-manual/python-development-shell:using a Python development shell`”一节。

.. _ref-tasks-devshell:

``do_devshell``
---------------

启动一个为开发、调试或两者共同使用而设置好环境的 shell。
有关 ``devshell`` 的更多信息，请参阅《Yocto Project 开发任务手册》的
“:ref:`dev-manual/development-shell:using a development shell`”一节。

.. _ref-tasks-list_image_features:

``do_list_image_features``
--------------------------

列出镜像配方可用的功能。
这些功能可以通过 :term:`IMAGE_FEATURES` 或 :term:`EXTRA_IMAGE_FEATURES` 设置。

.. _ref-tasks-listtasks:

``do_listtasks``
----------------

列出目标定义的全部任务。

.. _ref-tasks-package_index:

``do_package_index``
--------------------

在 :ref:`overview-manual/concepts:package feeds` 区域创建或更新索引。

.. note::

   与本节其他任务不同，此任务不通过 ``bitbake -c`` 命令行选项触发。
   它专用于 ``package-index`` 配方，应使用 ``bitbake package-index`` 运行。

镜像相关任务
===================

以下任务适用于镜像配方。

.. _ref-tasks-bootimg:

``do_bootimg``
--------------

创建可启动的 live 镜像。
有关 live 镜像类型的更多信息，请参阅 :term:`IMAGE_FSTYPES` 变量。

.. _ref-tasks-bundle_initramfs:

``do_bundle_initramfs``
-----------------------

将 :term:`Initramfs` 镜像和内核组合成单个镜像。

.. _ref-tasks-rootfs:

``do_rootfs``
-------------

为镜像创建根文件系统，即文件和目录结构。
有关根文件系统创建方式的更多信息，请参阅《Yocto Project 概览与概念手册》的
“:ref:`overview-manual/concepts:image generation`”一节。

.. _ref-tasks-testimage:

``do_testimage``
----------------

启动镜像，并在其中执行运行时测试。有关镜像自动化测试的信息，
请参阅《Yocto Project 测试环境手册》的
“:ref:`test-manual/runtime-testing:performing automated runtime testing`”一节。

.. _ref-tasks-testimage_auto:

``do_testimage_auto``
---------------------

在镜像构建完成后立即启动镜像并执行运行时测试。
将 :term:`TESTIMAGE_AUTO` 设为“1”时启用此任务。

有关镜像自动化测试的信息，请参阅《Yocto Project 测试环境手册》的
“:ref:`test-manual/runtime-testing:performing automated runtime testing`”一节。

内核相关任务
====================

以下任务适用于内核配方。其中一些任务，例如 :ref:`ref-tasks-menuconfig`，
也适用于使用 Linux 内核风格配置的配方，例如 BusyBox。

.. _ref-tasks-compile_kernelmodules:

``do_compile_kernelmodules``
----------------------------

运行内核模块构建步骤（如果需要）。内核构建包含两个步骤：
先构建内核（``vmlinux``），再构建模块（即 ``make modules``）。

.. _ref-tasks-diffconfig:

``do_diffconfig``
-----------------

用户调用此任务时，它会生成一个差异文件，比较
:ref:`ref-tasks-kernel_configme` 产生的原始配置与用户通过其他方式
（例如 :ref:`ref-tasks-menuconfig`）修改后的配置。
然后可据此创建只包含差异的配置片段。
可以从命令行调用此任务::

   $ bitbake linux-yocto -c diffconfig

更多信息请参阅《Yocto Project Linux 内核开发手册》的
“:ref:`kernel-dev/common:creating configuration fragments`”一节。

.. _ref-tasks-kernel_checkout:

``do_kernel_checkout``
----------------------

将刚解包的内核源码转换为 OpenEmbedded 构建系统可以处理的形式。
由于内核源码可以通过多种方式获取，:ref:`ref-tasks-kernel_checkout`
确保后续任务获得一个干净的内核工作树副本，并已检出正确分支。

.. _ref-tasks-kernel_configcheck:

``do_kernel_configcheck``
-------------------------

验证 :ref:`ref-tasks-menuconfig` 产生的配置。
如果请求的配置未出现在最终 ``.config`` 文件中，
或者硬件配置片段覆盖了策略配置，:ref:`ref-tasks-kernel_configcheck`
会产生警告。可以使用以下命令显式运行此任务并查看输出::

   $ bitbake linux-yocto -c kernel_configcheck -f

更多信息请参阅《Yocto Project Linux 内核开发手册》的
“:ref:`kernel-dev/common:validating configuration`”一节。

.. _ref-tasks-kernel_configme:

``do_kernel_configme``
----------------------

:ref:`ref-tasks-patch` 为内核应用补丁后，
:ref:`ref-tasks-kernel_configme` 汇总并合并全部内核配置片段，
得到可以传递给正式内核配置阶段的合并配置。
此阶段还会应用用户指定的 defconfig（如果存在），
并应用 ``--allnoconfig`` 等配置模式。

.. _ref-tasks-kernel_metadata:

``do_kernel_metadata``
----------------------

收集某次内核构建所需的全部功能，无论它们来自 :term:`SRC_URI`
还是 Git 仓库。收集之后，:ref:`ref-tasks-kernel_metadata`
将这些功能处理为一系列配置片段和补丁，供 :ref:`ref-tasks-patch`
和 :ref:`ref-tasks-kernel_configme` 等后续任务应用。

.. _ref-tasks-menuconfig:

``do_menuconfig``
-----------------

由用户调用，用于操作构建 linux-yocto 配方的 ``.config`` 文件。
此任务启动 Linux 内核配置工具，然后可使用该工具修改内核配置。

可以从命令行调用：

.. code-block:: console

   $ bitbake linux-yocto -c menuconfig

有关此配置工具的更多信息，请参阅《Yocto Project Linux 内核开发手册》的
“:ref:`kernel-dev/common:using ``menuconfig```”一节。

.. _ref-tasks-savedefconfig:

``do_savedefconfig``
--------------------

用户调用时，创建一个可替代默认 defconfig 的文件。
保存的 defconfig 包含默认 defconfig 与用户通过其他方式
（例如 :ref:`ref-tasks-menuconfig`）所作更改之间的差异。
可以使用以下命令调用::

   $ bitbake linux-yocto -c savedefconfig

.. _ref-tasks-shared_workdir:

``do_shared_workdir``
---------------------

在内核已编译但模块尚未编译时，将内核构建生成的、模块构建所需的文件
复制到共享工作目录。复制成功后，:ref:`ref-tasks-compile_kernelmodules`
就能在下一构建步骤中成功构建内核模块。

.. _ref-tasks-sizecheck:

``do_sizecheck``
----------------

如果设置了 :term:`KERNEL_IMAGE_MAXSIZE`，此任务将
:term:`KERNEL_IMAGETYPES` 列出的全部已剥离内核镜像的大小与该值比较。
如果列出了多种镜像类型，任何超限镜像都会产生警告，
但只有全部镜像都不满足限制时任务才失败。

.. _ref-tasks-strip:

``do_strip``
------------

如果定义了 :term:`KERNEL_IMAGE_STRIP_EXTRA_SECTIONS`，
此任务从 ``vmlinux`` 中剥离该变量列出的节。
通常用于在对大小敏感的配置中删除 ``.comment`` 等非必要节。

常见的待剥离节包括：

-  ``.comment``：保存编译器版本字符串和相关信息。

-  ``.note.*``：编译器常常留下的额外注记。

-  ``.debug``：调试信息。

.. _ref-tasks-validate_branches:

``do_validate_branches``
------------------------

内核解包之后、应用补丁之前，此任务确保 :term:`SRCREV` 变量指定的
机器分支和元数据分支对应内容确实存在于指定分支中。
否则，如果未使用 :term:`AUTOREV`，
:ref:`ref-tasks-validate_branches` 会在构建期间失败。
