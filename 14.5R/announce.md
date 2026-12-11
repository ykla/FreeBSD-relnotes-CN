# FreeBSD 14.5-RELEASE 发行公告

日期：2026 年 9 月 8 日

FreeBSD 发布工程团队很高兴地宣布 FreeBSD 14.5-RELEASE 现已发布。这是 stable/14 分支的第六个版本。

由于本版本发布在旧的稳定分支后期，新增功能很少；重点主要放在维护上。因此，自 14.4-RELEASE 以来的变更主要是缺陷修复、驱动更新和外部维护软件的新版本。

完整的新功能、支持的硬件和已知问题列表，请参阅在线发行说明、硬件兼容性说明和勘误列表，地址如下：

- [https://www.FreeBSD.org/releases/14.5R/relnotes/](https://www.FreeBSD.org/releases/14.5R/relnotes/)
- [https://www.FreeBSD.org/releases/14.5R/hardware/](https://www.FreeBSD.org/releases/14.5R/hardware/)
- [https://www.FreeBSD.org/releases/14.5R/errata/](https://www.FreeBSD.org/releases/14.5R/errata/)

关于 FreeBSD 发布工程活动的更多信息，请参阅：

- [https://www.FreeBSD.org/releng/](https://www.FreeBSD.org/releng/)

## 获取途径

FreeBSD 14.5-RELEASE 现已支持 amd64、i386、aarch64、armv7、powerpc、powerpcspe、powerpc64、powerpc64le 和 riscv64 架构。

FreeBSD 14.5-RELEASE 可从可启动 ISO 镜像或通过网络安装。部分架构还支持从 USB 闪存盘安装。所需文件可按以下说明下载。

本消息底部包含发行版 ISO、闪存盘和 SD 卡镜像的 SHA512 和 SHA256 校验和。

发行版镜像的 PGP 签名校验和也可从以下地址获取：

- [https://www.FreeBSD.org/releases/14.5R/signatures/](https://www.FreeBSD.org/releases/14.5R/signatures/)

本公告的 PGP 签名版本可在以下地址获取：

- [https://www.FreeBSD.org/releases/14.5R/announce.asc](https://www.FreeBSD.org/releases/14.5R/announce.asc)

发行版所提供镜像的用途如下：

**dvd1**

包含安装 FreeBSD 基本系统、文档、调试发行集和少量预构建软件包（旨在启动图形工作站）所需的全部内容。还支持启动到基于“livefs”的救援模式。若你能刻录并使用 DVD 大小的介质，这应是你所需的全部。

此外，可将其写入 USB 闪存盘（U 盘）用于 amd64 架构，在可从 USB 启动的机器上进行安装。还支持启动到基于“livefs”的救援模式。

作为使用 dvd1 镜像的示例，假设 USB 驱动器在你的机器上显示为 **/dev/da0**，类似如下命令应可工作：

```sh
# dd if=FreeBSD-14.5-RELEASE-amd64-dvd1.iso \
    of=/dev/da0 bs=1m conv=sync
```

务必确保目标（`of=`）正确。

**disc1**

包含 FreeBSD 基本系统。还支持启动到基于“livefs”的救援模式。不含预构建软件包。

此外，可将其写入 USB 闪存盘（U 盘）用于 amd64 架构，在可从 USB 启动的机器上进行安装。还支持启动到基于“livefs”的救援模式。不含预构建软件包。

作为使用 disc1 镜像的示例，假设 USB 驱动器在你的机器上显示为 **/dev/da0**，类似如下命令应可工作：

```sh
# dd if=FreeBSD-14.5-RELEASE-amd64-disc1.iso \
    of=/dev/da0 bs=1m conv=sync
```

务必确保目标（`of=`）正确。

**bootonly**

支持使用 CDROM 驱动器启动机器，但不包含从 CD 本身安装 FreeBSD 所需的安装发行集。从 CD 启动后，需要执行基于网络的安装（例如从 HTTP 或 FTP 服务器）。

此外，可将其写入 USB 闪存盘（U 盘）用于 amd64 架构，在可从 USB 启动的机器上进行安装。还支持启动到基于“livefs”的救援模式。不含预构建软件包。

作为使用 bootonly 镜像的示例，假设 USB 驱动器在你的机器上显示为 **/dev/da0**，类似如下命令应可工作：

```sh
# dd if=FreeBSD-14.5-RELEASE-amd64-bootonly.iso \
    of=/dev/da0 bs=1m conv=sync
```

务必确保目标（`of=`）正确。

**memstick**

可写入 USB 闪存盘（U 盘），用于在可从 USB 启动的机器上进行安装。还支持启动到基于“livefs”的救援模式。不含预构建软件包。

作为使用 memstick 镜像的示例，假设 USB 驱动器在你的机器上显示为 **/dev/da0**，类似如下命令应可工作：

```sh
# dd if=FreeBSD-14.5-RELEASE-amd64-memstick.img \
    of=/dev/da0 bs=1m conv=sync
```

务必确保目标（`of=`）正确。

**mini-memstick**

可写入 USB 闪存盘（U 盘）用于启动机器，但介质本身不包含安装发行集，与 bootonly 镜像类似。还支持启动到基于“livefs”的救援模式。不含预构建软件包。

作为使用 mini-memstick 镜像的示例，假设 USB 驱动器在你的机器上显示为 **/dev/da0**，类似如下命令应可工作：

```sh
# dd if=FreeBSD-14.5-RELEASE-amd64-mini-memstick.img \
    of=/dev/da0 bs=1m conv=sync
```

务必确保目标（`of=`）正确。

**FreeBSD/arm SD 卡镜像**

可写入 SD 卡，用于启动受支持的 arm 系统。SD 卡镜像包含完整的 FreeBSD 安装，可安装到小至 5 GB 的 SD 卡。

为方便无法通过控制台访问系统的用户，默认提供 `freebsd` 用户（密码为 `freebsd`）用于 **ssh(1)** 访问。此外，`root` 用户密码设为 `root`；强烈建议在获得系统访问权限后立即更改这两位用户的密码。

要将 FreeBSD/arm 镜像写入 SD 卡，请使用 **dd(1)** 工具，并将 *KERNEL* 替换为系统对应的内核配置名。

```sh
# dd if=FreeBSD-14.5-RELEASE-arm64-aarch64-RPI.img \
    of=/dev/da0 bs=1m conv=sync
```

务必确保目标（`of=`）正确。

amd64（x86_64）、i386（x86_32）、AArch64（arm64）和 RISCV（riscv64）架构还提供预安装的虚拟机镜像，格式包括 `QCOW2`、`VHD` 和 `VMDK` 磁盘镜像格式，以及 raw（未格式化）镜像。

FreeBSD 14.5-RELEASE 还可在以下云托管平台上获取：

- FreeBSD Amazon EC2(TM)：

  FreeBSD/amd64 EC2 AMI ID 可在各区域的 Systems Manager Parameter Store 中使用以下键检索：

  ```sh
          /aws/service/freebsd/amd64/base/ufs/14.5/RELEASE
          /aws/service/freebsd/amd64/base/zfs/14.5/RELEASE
          /aws/service/freebsd/amd64/builder/ufs/14.5/RELEASE
          /aws/service/freebsd/amd64/builder/zfs/14.5/RELEASE
          /aws/service/freebsd/amd64/cloud-init/ufs/14.5/RELEASE
          /aws/service/freebsd/amd64/cloud-init/zfs/14.5/RELEASE
          /aws/service/freebsd/amd64/small/ufs/14.5/RELEASE
          /aws/service/freebsd/amd64/small/zfs/14.5/RELEASE
  ```

  AMI 预计也将在 AWS Marketplace 上提供：

  ```sh
          https://aws.amazon.com/marketplace/pp/prodview-sxzreyutwngxy (UFS)
          https://aws.amazon.com/marketplace/pp/prodview-4csbncujmsgbk (ZFS)
  ```

  FreeBSD/aarch64 EC2 AMI ID 可在各区域的 Systems Manager Parameter Store 中使用以下键检索：

  ```sh
          /aws/service/freebsd/arm64/base/ufs/14.5/RELEASE
          /aws/service/freebsd/arm64/base/zfs/14.5/RELEASE
          /aws/service/freebsd/arm64/builder/ufs/14.5/RELEASE
          /aws/service/freebsd/arm64/builder/zfs/14.5/RELEASE
          /aws/service/freebsd/arm64/cloud-init/ufs/14.5/RELEASE
          /aws/service/freebsd/arm64/cloud-init/zfs/14.5/RELEASE
          /aws/service/freebsd/arm64/small/ufs/14.5/RELEASE
          /aws/service/freebsd/arm64/small/zfs/14.5/RELEASE
  ```

  AMI 预计也将在 AWS Marketplace 上提供：

  ```sh
          https://aws.amazon.com/marketplace/pp/prodview-axdyrrhr6pboq (UFS)
          https://aws.amazon.com/marketplace/pp/prodview-7xtubzy4v4oo4 (ZFS)
  ```

- Google Compute Engine(TM)：

  可使用 `gcloud` 工具部署实例：

  ```sh
        % gcloud compute instances create INSTANCE \
          --image freebsd-14-5-release-amd64-ufs \
          --image-project=freebsd-org-cloud-dev
        % gcloud compute ssh INSTANCE
  ```

  将 *INSTANCE* 替换为 Google Compute Engine 实例的名称。

  FreeBSD 镜像也可在 Google Compute Engine(TM) Marketplace 获取：[https://console.cloud.google.com/marketplace/browse?filter=category:os&filter=price:free&q=freebsd](https://console.cloud.google.com/marketplace/browse?filter=category:os&filter=price:free&q=freebsd)

- Microsoft Azure(TM)：

  FreeBSD 虚拟机镜像预计可在 Azure Marketplace 获取：

  [https://azuremarketplace.microsoft.com/marketplace/apps/thefreebsdfoundation.freebsd-14_5](https://azuremarketplace.microsoft.com/marketplace/apps/thefreebsdfoundation.freebsd-14_5)

## 下载

FreeBSD 14.5-RELEASE 可从以下站点通过 https 下载：

- [https://download.freebsd.org/releases/ISO-IMAGES/14.5/](https://download.freebsd.org/releases/ISO-IMAGES/14.5/)

FreeBSD 14.5-RELEASE 虚拟机镜像可从以下地址下载：

- [https://download.freebsd.org/releases/VM-IMAGES/14.5-RELEASE/](https://download.freebsd.org/releases/VM-IMAGES/14.5-RELEASE/)

FreeBSD 14.5-RELEASE BASIC-CI 镜像可从以下地址下载：

- [https://download.freebsd.org/releases/CI-IMAGES/14.5-RELEASE/](https://download.freebsd.org/releases/CI-IMAGES/14.5-RELEASE/)

FreeBSD 14.5-RELEASE OCI 容器镜像可从以下地址下载：

- [https://download.freebsd.org/releases/OCI-IMAGES/14.5-RELEASE/](https://download.freebsd.org/releases/OCI-IMAGES/14.5-RELEASE/)

也可在 Docker 和 GitHub 容器仓库中获取。

关于安装 FreeBSD 或将现有机器更新到 14.5-RELEASE 的说明，请参阅：

- [https://www.FreeBSD.org/releases/14.5R/installation/](https://www.FreeBSD.org/releases/14.5R/installation/)

## 支持

本点版本 FreeBSD 14.5-RELEASE 将受支持至 2027 年 6 月 30 日。上一版本 FreeBSD 14.4-RELEASE 将于 2026 年 12 月 31 日到达生命周期终点。FreeBSD 14 发布系列将受支持至 2028 年 11 月 30 日。更多支持信息可在以下地址找到：

- [https://www.FreeBSD.org/platforms/](https://www.FreeBSD.org/platforms/)
- [https://www.FreeBSD.org/security/](https://www.FreeBSD.org/security/)

## 致谢

许多公司为支持 FreeBSD 14.5 的发布工程活动捐赠了设备、网络访问或人力，包括：

| 供应商 |
| :----- |
| [FreeBSD 基金会](https://www.freebsdfoundation.org) |
| [Juniper Networks](https://www.juniper.net) |
| [New York Internet](https://www.nyi.net) |
| [Sentex Data Communications](https://www.sentex.ca) |
| [Tarsnap](https://www.tarsnap.com) |
| [365 Data Centers](https://365datacenters.com/) |

14.5-RELEASE 的发布工程团队包括：

| 成员 | 角色 |
| :--- | :--- |
| Antoine Brodin <antoine@FreeBSD.org> | 软件包构建 |
| Dave Cottlehuber <dch@FreeBSD.org> | 发布工程 |
| Sergio Carlavilla Delgado <carlavilla@FreeBSD.org> | 发布工程 |
| Marc Fonvieille <blackend@FreeBSD.org> | 发布工程、文档 |
| Craig Leres <leres@FreeBSD.org> | 发布工程 |
| Xin Li <delphij@FreeBSD.org> | 发布工程、安全团队联络 |
| Ed Maste <emaste@FreeBSD.org> | 发布工程副负责人 |
| Colin Percival <cperciva@FreeBSD.org> | 发布工程负责人、14.5-RELEASE 发布工程师 |
| Vladlen Popolitov <vladlen@FreeBSD.org> | 发布工程 |
| Muhammad Moinur Rahman <bofh@FreeBSD.org> | 发布工程 |
| Lexi Winter <ivy@FreeBSD.org> | 发布工程 |
| Alexander Ziaee <ziaee@FreeBSD.org> | 发布工程 |

## 商标

FreeBSD 是 FreeBSD 基金会的注册商标。

