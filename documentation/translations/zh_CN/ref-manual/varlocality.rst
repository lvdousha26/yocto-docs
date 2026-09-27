.. SPDX-License-Identifier: CC-BY-SA-2.0-UK

****************
变量的使用上下文
****************

大多数变量可以在几乎任意上下文中使用，例如 ``.conf``、``.bbclass``、
``.inc`` 和 ``.bb`` 文件。不过，有些变量通常与特定位置或上下文相关。
本章介绍一些常见的对应关系。

.. _ref-varlocality-configuration:

配置
=============

以下各节列出用于配置上下文的变量，分为发行版、机器和本地配置。

.. _ref-varlocality-config-distro:

发行版（Distro）
---------------------

本节列出用于发行版（distro）配置上下文的变量。

-  :term:`DISTRO`

-  :term:`DISTRO_NAME`

-  :term:`DISTRO_VERSION`

-  :term:`MAINTAINER`

-  :term:`PACKAGE_CLASSES`

-  :term:`TARGET_OS`

-  :term:`TARGET_FPU`

-  :term:`TCMODE`

-  :term:`TCLIBC`

.. _ref-varlocality-config-machine:

机器
-------

本节列出用于机器配置上下文的变量。

-  :term:`TARGET_ARCH`

-  :term:`SERIAL_CONSOLES`

-  :term:`PACKAGE_EXTRA_ARCHS`

-  :term:`IMAGE_FSTYPES`

-  :term:`MACHINE_FEATURES`

-  :term:`MACHINE_EXTRA_RDEPENDS`

-  :term:`MACHINE_EXTRA_RRECOMMENDS`

-  :term:`MACHINE_ESSENTIAL_EXTRA_RDEPENDS`

-  :term:`MACHINE_ESSENTIAL_EXTRA_RRECOMMENDS`

.. _ref-varlocality-config-local:

本地
-----

本节列出通过 :ref:`structure-build-conf-local.conf` 文件
进行本地配置时使用的变量。

-  :term:`DISTRO` （也可以通过 :ref:`ref-fragments-builtin-core-distro`
   :term:`built-in fragment` 设置）

-  :term:`MACHINE` （也可以通过 :ref:`ref-fragments-builtin-core-machine`
   :term:`built-in fragment` 设置）

-  :term:`DL_DIR`

-  :term:`EXTRA_IMAGE_FEATURES`

-  :term:`PACKAGE_CLASSES`

-  :term:`BB_NUMBER_THREADS`

-  :term:`BBINCLUDELOGS`

-  :term:`ENABLE_BINARY_LOCALE_GENERATION`

.. _ref-varlocality-recipes:

配方
========

以下各节列出用于配方上下文的变量，分为必需变量、依赖关系、
路径以及额外构建信息。

.. _ref-varlocality-recipe-required:

必需变量
--------

本节列出配方必需的变量。

-  :term:`LICENSE`

-  :term:`LIC_FILES_CHKSUM`

-  :term:`SRC_URI` --- 用于获取本地或远程文件的配方。

.. _ref-varlocality-recipe-dependencies:

依赖关系
------------

本节列出用于定义配方依赖关系的变量。

-  :term:`DEPENDS`

-  :term:`RDEPENDS`

-  :term:`RRECOMMENDS`

-  :term:`RCONFLICTS`

-  :term:`RREPLACES`

.. _ref-varlocality-recipe-paths:

路径
-----

本节列出用于定义配方路径的变量。

-  :term:`WORKDIR`

-  :term:`S`

-  :term:`FILES`

.. _ref-varlocality-recipe-build:

额外构建信息
-----------------------

本节列出用于定义配方额外构建信息的变量。

-  :term:`DEFAULT_PREFERENCE`

-  :term:`EXTRA_OECMAKE`

-  :term:`EXTRA_OECONF`

-  :term:`EXTRA_OEMAKE`

-  :term:`PACKAGECONFIG_CONFARGS`

-  :term:`PACKAGES`
