.. SPDX-License-Identifier: CC-BY-SA-2.0-UK

确定所属组件
************

Yocto 项目与 OpenEmbedded 生态系统由 :term:`层 <Layer>` 组成，
因此首先要判断问题可能属于哪个组件。例如，硬件问题通常与使用的 BSP 有关，
最适合咨询的是 BSP 提供者或相应的 :term:`层 <layer>` 的维护者。
如果是构建或配置问题，并且你正在使用某个发行版，应先向该发行版询问。
如果问题具有通用性，或出现在核心类、核心元数据中，则可能属于核心层或 BitBake。

使用的每个元数据层都应包含 ``README`` 文件，说明如何报告问题、提交修改以及联系维护者。

核心元数据层（OpenEmbedded-Core）或 BitBake 的问题可在
:yocto_bugs:`Yocto 项目 Bugzilla <>` 中报告。
如果无法判断应当联系谁，可以向通用的 :yocto_lists:`yocto 邮件列表 </g/yocto>` 提问。
