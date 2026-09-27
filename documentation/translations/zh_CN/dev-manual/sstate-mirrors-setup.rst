.. SPDX-License-Identifier: CC-BY-SA-2.0-UK

设置共享状态缓存镜像站
**************************************

本文介绍如何设置托管共享状态产物的服务器，让连接到服务器的机器复用这些产物。

“共享状态”的概念见 Yocto Project 概述与概念手册的
:ref:`overview-manual/concepts:Setscene Tasks and Shared State` 一节。
这些产物是默认放在共享状态目录（:term:`SSTATE_DIR` ）中的文件。

本文介绍如何通过 :term:`SSTATE_MIRRORS` 变量共享该目录内容。

使用场景
========

设置共享状态缓存镜像站最常见的场景，是基础设施中有一台专用机器定期构建
镜像，因而频繁填充共享状态缓存目录。该机器通常属于
:wikipedia:`CI/CD <CI/CD>` 环境。

由于这台机器的共享状态目录包含加速新构建所需的大部分内容，可以将其共享给
远程客户端，让它们通过网络连接机器并获取产物：

.. code-block:: text

                      +---------------------+
                      |                     |
           +----------+    Build Machine    +-------------+
           |          |                     |             |
           |          +--------+------------+             |
           |                   |                          |
           |                   |                          |
           |                   |                          |
           |                   |                          |
           |                   |                          |
   +-------v------+    +-------v------+           +-------v------+
   |              |    |              |           |              |
   |   Client 1   |    |   Client 2   |   . . .   |   Client N   |
   |              |    |              |           |              |
   +--------------+    +--------------+           +--------------+

这种配置假定：

-  客户端通过 HTTP 等协议连接服务器。实际应使用 BitBake 支持的协议，见
   :doc:`支持的获取器 <bitbake:bitbake-user-manual/bitbake-user-manual-fetching>`。

-  构建机器的共享状态目录（:term:`SSTATE_DIR` ）对客户端只读。

-  因此，客户端会在自己的共享状态目录中保存产物副本。

服务器设置
============

文件托管服务器有多种设置方式。本文使用 Python ``http.server`` 模块启动
基本 HTTP 服务器作为示例。

假定服务器共享构建机器 :term:`Build Directory` 中的共享状态：

.. code-block:: text

   build/
   ├── ...
   ├── sstate-cache/
   └── ...

使用 Python ``http.server`` 模块，按如下方式启动服务器：

.. code-block:: console

   $ python3 -m http.server -d .../build/sstate-cache
   Serving HTTP on 0.0.0.0 port 8000 (http://0.0.0.0:8000/) ...

客户端配置
====================

通过 :term:`configuration file` 配置客户端，例如
:ref:`site.conf <structure-build-conf-site.conf>` 文件。设置连接只需要
:term:`SSTATE_MIRRORS` 变量::

   SSTATE_MIRRORS = "file://.* http://127.0.0.1:8000/PATH;downloadfilename=PATH"

上述内容取决于服务器配置。本例使用本地 IP 地址 ``127.0.0.1``，即客户端与
服务器在同一机器上，文件通过 8000 端口提供。

这样客户端便会从服务器下载共享状态产物。下载根据即将执行任务的
:ref:`签名 <overview-manual/concepts:Checksums (Signatures)>` 自动进行，
因此只获取相关产物。

运行一次构建后，客户端由 :term:`SSTATE_DIR` 指定的本地共享状态目录中，
会包含从服务器下载的文件。

进一步配置
=============

-  建议在构建机器上同时运行 :ref:`overview-manual/concepts:Hash Equivalence`
   服务和共享状态镜像站，进一步加快构建。更多信息见 Yocto Project 开发
   任务手册的 :doc:`/dev-manual/hashequivserver` 一节。

-  如果镜像站需要用户名和密码，应配置 :term:`build host`，使
   :term:`构建系统 <OpenEmbedded Build System>` 能通过身份验证下载共享状态缓存。

   推荐在 ``$HOME/.netrc`` 中设置以下参数，其中 ``$HOME`` 为
   :term:`build host` 上的用户主目录::

      machine someserver.tld
      login <user>
      password <password>

   此文件的权限必须设为 ``400`` 或 ``600``，防止其他用户读取：

   .. code-block:: console

      $ chmod 600 "$HOME/.netrc"

   另一种方法是在 :term:`SSTATE_MIRRORS` 的 URL 中通过 ``user`` 和 ``pswd``
   参数直接配置用户名和密码::

      SSTATE_MIRRORS ?= "\
          file://.* https://someserver.tld/share/sstate/PATH;user=<user>;pswd=<password>;downloadfilename=PATH \
      "

-  如果客户端将 :term:`BB_NO_NETWORK` 设为 "1" 来禁用网络访问，可以使用
   :term:`SSTATE_MIRROR_ALLOW_NETWORK` 作为例外，允许从共享状态镜像站获取。

-  :term:`SSTATE_MIRRORS` 可以指定多个共享状态来源，例如::

      SSTATE_MIRRORS = "\
         file://.* https://someserver.com/PATH;downloadfilename=PATH \
         file://.* https://someotherserver.com/PATH;downloadfilename=PATH \
      "

   将按变量中指定的顺序搜索远程位置，查找共享状态产物。

-  也可以通过 ``file://`` 获取器，从本地目录获取共享状态产物，例如
   :wikipedia:`NFS <Network_File_System>` 挂载目录::

      SSTATE_MIRRORS = "file://.* file:///path/to/shared-state/PATH;downloadfilename=PATH"

-  共享状态镜像站可以结合 GPG 签名，确保下载文件的真实性。更多信息见
   Yocto Project 安全手册的 :doc:`/security-manual/sstate-signing` 一节。

-  服务器共享状态目录可能随时间增大。可以使用
   :oecore_path:`sstate-cache-management.py <scripts/sstate-cache-management.py>`
   脚本删除重复文件，也可以用标准 ``find`` 命令删除一定时间内未访问的文件。
   例如，删除两个月未访问的文件：

   .. code-block:: console

      $ find sstate-cache/ -type f -atime +60 -delete

故障排查
===============

确认文件是否从服务器下载，最直接的方法通常是检查服务器日志。例如，
Python ``http.server`` 模块会显示如下日志：

.. code-block:: text

   127.0.0.1 - - [20/Jul/2026 14:36:23] "HEAD /d1/75/sstate%3Afile%3Ax86-64-v3-oe-linux%3A5.48%3Ar0%3Ax86-64-v3%3A14%3Ad175b18b8adc9cc3003edfc62f112fd421505bc715d41f36b4d04eef05d226ad_packagedata.tar.zst HTTP/1.1" 200 -
   127.0.0.1 - - [20/Jul/2026 14:36:23] "HEAD /f4/11/sstate%3Aos-release%3Aall-oe-linux%3A1.0%3Ar0%3Aallarch%3A14%3Af411b2f27319283694ab13bf0d8965a7dd26428431418dfb7505f3d1cdd0dbfd_package_write_ipk.tar.zst HTTP/1.1" 404 -

某些产物可以找到，如上面的 200 返回码。另一些可能因客户端所需产物不在
服务器上而找不到，此时客户端会重新构建任务及其依赖。
