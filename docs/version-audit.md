# Webox 组件版本与维护范围

生产主线使用 Alpine 3.25。下列版本为 2026-12-27 读取 x86_64、aarch64、armv7 的 APKINDEX 时的可安装版本，不代表 Docker Hub 已发布镜像内的版本。

| 组件 | Alpine 3.25 | Alpine edge |
|---|---|---|
| Nginx | 1.30.9-r0 | 1.30.9-r1 |
| PHP 8.3 | 8.3.38-r0 | — |
| PHP 8.4 | 8.4.29-r0 | — |
| PHP 8.5 | 8.5.14-r0 | 8.5.14-r0 |
| PHP 8.6 | — | 8.6.1-r0（testing） |
| MariaDB | 11.8.10-r0 | 11.8.10-r1 |
| Redis | 8.8.1-r0 | 8.8.1-r0 |
| BusyBox | 1.38.0-r13 | 1.38.0-r13 |
| GoAccess | 1.12-r0 | 1.12-r0 |
| logrotate | 3.22.0-r0 | 3.22.0-r0 |

## 发布渠道

- `latest`、`nginx-php8.3`、`nginx-php8.4`、`nginx-php8.5` 使用稳定基础镜像；MariaDB 保持 11.8 LTS，避免隐式跨主要版本的数据迁移。
- `edge`、`nginx`、`nginx-geoip` 和 `slim` 跟随 edge。
- `nginx-php8.6-testing` 使用 edge/testing，不移动 `nginx-php`、`nginx-php8` 或 `latest`。
- `nginx-php8.2` 保留 Alpine 3.22，PHP 8.2 官方安全支持于 2026-12-31 结束。PHP 8.1 及以下、`legal-php7` 仅历史兼容，不作为生产推荐。

受维护标签固定 webox-alpine 安装脚本的 Git 提交，并定期刷新基础镜像和 APK 软件包。APK 仓库本身滚动更新，复现某次发布仍需记录镜像 digest 和已安装 APK 清单。PR 构建验证包括全部标签与三个架构。发布后应检查镜像实际版本与服务运行；数据卷跨主要版本升级必须另行验证。

## 数据来源

- [Alpine 发行分支](https://www.alpinelinux.org/releases/)及 [3.25 软件包索引](https://dl-cdn.alpinelinux.org/alpine/v3.25/)
- [Alpine edge 软件包索引](https://dl-cdn.alpinelinux.org/alpine/edge/)
- [PHP 支持周期](https://www.php.net/supported-versions.php)
- [Alpine 安全数据库](https://secdb.alpinelinux.org/)
