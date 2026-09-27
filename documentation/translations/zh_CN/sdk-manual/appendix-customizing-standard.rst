.. SPDX-License-Identifier: CC-BY-SA-2.0-UK

************
定制标准 SDK
************

本附录介绍标准 SDK 的定制方法。

向标准 SDK 添加单个软件包
=========================

使用 ``bitbake -c populate_sdk`` 构建标准 SDK 时，生成的 SDK 会包含一组默认软件包。
:term:`TOOLCHAIN_HOST_TASK` 和 :term:`TOOLCHAIN_TARGET_TASK`
控制加入 SDK 的软件包集合。

若要向主机上运行的工具链添加软件包，将它们加入 :term:`TOOLCHAIN_HOST_TASK`。
同样，若要向目标端工具链的默认软件包集合添加软件包，
将它们加入 :term:`TOOLCHAIN_TARGET_TASK`。

向标准 SDK 添加 API 文档
========================

可以通过向 :term:`DISTRO_FEATURES` 添加 "api-documentation"，
将配方提供的 API 文档及其他文档包含在标准 SDK 中::

   DISTRO_FEATURES:append = " api-documentation"

上述设置会让 OpenEmbedded 构建系统构建文档，并将其加入标准 SDK。
