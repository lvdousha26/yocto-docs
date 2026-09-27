在运行受支持的 Ubuntu 或 Debian Linux 发行版的无图形界面系统上，
构建镜像需要以下软件包：

.. literalinclude:: ../tools/host_packages_scripts/ubuntu_essential.sh
   :language: shell

还需要确保已启用 ``en_US.UTF-8`` 区域设置::

   $ locale --all-locales | grep en_US.utf8

如果尚未启用，可以重新配置 ``locales`` 软件包以添加它
（需要交互式 shell）::

   $ sudo dpkg-reconfigure locales

.. note::

   -  在非交互式 shell 中，``dpkg-reconfigure`` 无法按预期工作。
      要添加此区域设置，需要编辑 ``/etc/locale.gen`` 文件，添加
      ``en_US.UTF-8`` 条目或取消该条目的注释。
      一种简单的方法是以 root 身份执行::

         $ echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen
         $ locale-gen

   -  如果构建系统安装了 ``oss4-dev`` 软件包，QEMU 构建可能失败，
      原因是该软件包在 Debian 系统中安装了它自己定制的
      ``/usr/include/linux/soundcard.h``。遇到这种情况时，
      请尝试以下任一种解决方法::

         $ sudo apt build-dep qemu
         $ sudo apt remove oss4-dev
