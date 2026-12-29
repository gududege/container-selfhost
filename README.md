# Docker Compose 项目仓库

本仓库收集了本地 NAS 上使用的 Docker 项目部署文件，统一放在 `container/` 目录下。每个项目目录包含：

- 上游项目的 `README.md`（由 GitHub Action 每日同步）
- 本地部署用的 `compose.yaml` 与 `.env`

`config.json` 保存人工维护的配置：`repo`（原仓库地址）、`readme_path`（原仓库内 README 相对路径）与 `type`（项目类型，参考 awesome-selfhosted 的一级分类）。抓取到的项目信息保存在 `containers.json` 中，由每日定时任务自动更新。状态取值为 `active`、`archived` 或 `deleted`。

表格中的“最新版本”优先取 `latest_release`，为空时取 `latest_tag`；“最后更新”优先取 `latest_release_date`，为空时取 `latest_tag_date`。

<!-- AUTO-GENERATED:START -->

| 项目 | 类型 | 描述 | 最新版本 | 最后更新 | Stars | 状态 | 仓库 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [3x-ui](container/3x-ui/) | Proxy | Supporting multi-protocol multi-user(Vmess, Vless, Trojan, ShadowSocks, Wireguard, Hysteria, Tunnel, Mixed, HTTP, Tun, MTProto، AmneziaWG)  | v3.13.0 | 2026-12-22 | 52348 | active | [repo](https://github.com/MHSanaei/3x-ui) |
| [alist](container/alist/) | File Transfer | 🗂️A file list/WebDAV program that supports multiple storages, powered by Gin and Solidjs. / 一个支持多存储的文件列表/WebDAV程序，使用 Gin 和 Solidjs。 | v3.70.0 | 2026-12-17 | 50596 | active | [repo](https://github.com/alist-org/alist) |
| [ani-rss](container/ani-rss/) | Automation | 基于RSS自动追番、订阅、下载、刮削、洗版 | v4.1.7 | 2026-12-27 | 3633 | active | [repo](https://github.com/wushuo894/ani-rss) |
| [apprise](container/apprise/) | Communication | A lightweight REST framework that wraps the Apprise Notification Library | v2.4.0 | 2026-12-06 | 1402 | active | [repo](https://github.com/caronc/apprise-api) |
| [auto-bangumi](container/auto-bangumi/) | Automation | AutoBangumi - 全自动追番工具 | 4.0.2 | 2026-12-27 | 8370 | active | [repo](https://github.com/EstrellaXD/Auto_Bangumi) |
| [bark](container/bark/) | Communication | Backend of Bark | v2.4.1 | 2026-12-17 | 3785 | active | [repo](https://github.com/Finb/bark-server) |
| [calibre-web](container/calibre-web/) | Document Management | Access your ebook library from anywhere on any device, be it phone, ereader, PC, it does it all. Fully automate and simplify your eBook set up! | v5.0.0 | 2026-12-28 | 6883 | active | [repo](https://github.com/crocodilestick/Calibre-Web-Automated) |
| [chinese-sub-finder](container/chinese-sub-finder/) | Media Management | 自动化中文字幕下载。字幕网站支持 shooter、xunlei、arrst、a4k、SubtitleBest 。支持 Emby、Jellyfin、Plex、Sonarr、Radarr、TMM | v0.55.2 | 2023-11-09 | 3933 | active | [repo](https://github.com/ChineseSubFinder/ChineseSubFinder) |
| [cloudflared](container/cloudflared/) | Proxy | Cloudflare Tunnel client | 2026.12.2 | 2026-12-17 | 17133 | active | [repo](https://github.com/cloudflare/cloudflared) |
| [code-server](container/code-server/) | Software Development | VS Code in the browser | v4.151.0 | 2026-12-17 | 80139 | active | [repo](https://github.com/coder/code-server) |
| [coder](container/coder/) | Software Development | Secure environments for developers and their agents | v2.39.9 | 2026-12-23 | 17733 | active | [repo](https://github.com/coder/coder) |
| [cookiecloud](container/cookiecloud/) | Miscellaneous | CookieCloud是一个和自架服务器同步浏览器Cookie和LocalStorage的小工具，支持端对端加密，可设定同步时间间隔。本仓库包含了插件和服务器端源码。CookieCloud is a small tool for synchronizing browser cookies and LocalStorage with a self-hosted server. It supports end-to-end encryption and allows for setting the synchronization interval. This repository contains both the plugin and the server-side source code | release-v1.0.4 | 2026-10-31 | 3254 | active | [repo](https://github.com/easychen/CookieCloud) |
| [cypht](container/cypht/) | Communication | Cypht: Lightweight Open Source webmail aggregator [PHP, JS].  Supports IMAP/SMTP, JMAP and EWS (Exchange Web Services) | v2.15.0 | 2026-11-23 | 1854 | active | [repo](https://github.com/cypht-org/cypht) |
| [dashy](container/dashy/) | Personal Dashboards | 🚀 A self-hostable personal dashboard built for you. Includes status-checking, widgets, themes, icon packs, a UI editor and tons more! | 4.10.0 | 2026-11-22 | 27313 | active | [repo](https://github.com/Lissy93/dashy) |
| [docker-proxy](container/docker-proxy/) | Proxy | 自建 Docker 镜像加速与管理服务。零磁盘缓存、可视化面板、支持上游账号认证，支持一键部署Docker、K8s、Quay、Ghcr、Mcr、elastic、nvcr等镜像加速 | v5.1.9 | 2026-09-22 | 4505 | active | [repo](https://github.com/dqzboy/Docker-Proxy) |
| [dozzle](container/dozzle/) | Monitoring & Status Pages | Realtime log viewer for containers.  Supports Docker, Swarm and K8s.  | v11.6.7 | 2026-12-25 | 15254 | active | [repo](https://github.com/amir20/dozzle) |
| [dsm](container/dsm/) | Self-hosting Solutions | Virtual DSM in a Docker container. | v7.67 | 2026-11-12 | 4054 | active | [repo](https://github.com/vdsm/virtual-dsm) |
| [duplicati](container/duplicati/) | Backup |  | v2.4.1.2_stable_2026-11-30-ls325 | 2026-12-26 | 449 | active | [repo](https://github.com/linuxserver/docker-duplicati) |
| [filecodebox](container/filecodebox/) | File Transfer | 文件快递柜-匿名口令分享文本，文件，像拿快递一样取文件（FileCodeBox - File Express Cabinet - Anonymous Passcode Sharing Text, Files, Like Taking Express Delivery for Files） | v2.12.0 | 2026-12-26 | 8898 | active | [repo](https://github.com/vastsa/FileCodeBox) |
| [flaresolverr](container/flaresolverr/) | Proxy | Proxy server to bypass Cloudflare protection | v3.5.2 | 2026-09-12 | 16623 | active | [repo](https://github.com/FlareSolverr/FlareSolverr) |
| [gitea](container/gitea/) | Software Development | Git with a cup of tea! Painless self-hosted all-in-one software development service, including Git hosting, code review, team collaboration, package registry and CI/CD | v29.0.0 | 2026-12-28 | 59901 | active | [repo](https://github.com/go-gitea/gitea) |
| [grafana](container/grafana/) | Monitoring & Status Pages | The open and composable observability and data visualization platform. Visualize metrics, logs, and traces from multiple sources like Prometheus, Loki, Elasticsearch, InfluxDB, Postgres and many more.  | v13.4.1 | 2026-12-22 | 78633 | active | [repo](https://github.com/grafana/grafana) |
| [halo](container/halo/) | Content Management Systems (CMS) | Halo 是一款强大易用的开源建站工具，从个人博客、知识库，到企业官网、在线商城，Halo 都能助您轻松实现，一站式满足您的多样化建站需求。 | v2.28.1 | 2026-12-20 | 40891 | active | [repo](https://github.com/halo-dev/halo) |
| [hlink](container/hlink/) | Automation | 批量、快速硬链工具(The batch, fast hard link toolkit) | v2.1.3 | 2026-10-24 | 719 | active | [repo](https://github.com/likun7981/hlink) |
| [homepage](container/homepage/) | Personal Dashboards | A highly customizable homepage (or startpage / application dashboard) with Docker and service API integrations. | v2.11.0 | 2026-12-22 | 34300 | active | [repo](https://github.com/gethomepage/homepage) |
| [immich](container/immich/) | Photo Galleries | High performance self-hosted photo and video management solution. | v4.0.1 | 2026-12-21 | 124659 | active | [repo](https://github.com/immich-app/immich) |
| [jackett](container/jackett/) | File Transfer | API Support for your favorite torrent trackers | v0.25.307 | 2026-12-28 | 16551 | active | [repo](https://github.com/Jackett/Jackett) |
| [jellyfin](container/jellyfin/) | Media Streaming | The Free Software Media System | v10.4.3 | 2019-12-06 | 264 | active | [repo](https://github.com/nyanmisaka/jellyfin) |
| [kutt](container/kutt/) | URL Shorteners | Free Modern URL Shortener. | v3.2.10 | 2026-12-28 | 11263 | active | [repo](https://github.com/thedevs-network/kutt) |
| [memos](container/memos/) | Note-taking & Editors | Memos is an open-source, self-hosted note-taking app that brings your everyday thoughts together in a personal timeline. Your data stays yours, and you choose what to keep private or share. | 26.11.3 | 2026-11-28 | 65347 | active | [repo](https://github.com/usememos/memos) |
| [metatube](container/metatube/) | Media Management | MetaTube Plugin for Jellyfin/Emby | v2026.1128.2345.0 | 2026-11-28 | 4603 | active | [repo](https://github.com/metatube-community/jellyfin-plugin-metatube) |
| [mihomo](container/mihomo/) | Proxy | A simple Python Pydantic model for Honkai: Star Rail parsed data from the Mihomo API. | v1.19.36 | 2026-12-24 | 37039 | active | [repo](https://github.com/MetaCubeX/mihomo) |
| [music-tag](container/music-tag/) | Media Management | 音乐标签编辑器，可编辑本地音乐文件的元数据, 音乐刮削。（Editable local music file metadata.） |  |  | 6280 | active | [repo](https://github.com/xhongc/music-tag-web) |
| [neko](container/neko/) | Remote Access | A self hosted virtual browser that runs in docker and uses WebRTC. | v3.2.0 | 2026-10-15 | 22865 | active | [repo](https://github.com/m1k1o/neko) |
| [newfuture-ddns](container/newfuture-ddns/) | DNS | 🌐自动更新域名解析到本机IP,支持dnspod,阿里DNS,CloudFlare,华为云,DNSCOM... | v4.2.0 | 2026-08-27 | 4698 | active | [repo](https://github.com/NewFuture/DDNS) |
| [next-terminal](container/next-terminal/) | Remote Access | A simple, secure, easy-to-use bastion and session auditing system. Supports RDP, SSH, VNC, Telnet, HTTP, records and replays sessions for auditing and compliance. | v3.11.1 | 2026-12-19 | 5707 | active | [repo](https://github.com/next-terminal/next-terminal) |
| [nginx-proxy-manager](container/nginx-proxy-manager/) | Proxy | Docker container for managing Nginx proxy hosts with a simple, powerful interface | v2.17.1 | 2026-11-19 | 35123 | active | [repo](https://github.com/NginxProxyManager/nginx-proxy-manager) |
| [npm](container/npm/) | Proxy | Docker container for managing Nginx proxy hosts with a simple, powerful interface | v2.17.1 | 2026-11-19 | 35123 | active | [repo](https://github.com/NginxProxyManager/nginx-proxy-manager) |
| [ntfy](container/ntfy/) | Communication | Send push notifications to your phone or desktop using PUT/POST | v2.40.0 | 2026-12-28 | 36398 | active | [repo](https://github.com/binwiederhier/ntfy) |
| [obsidian](container/obsidian/) | Note-taking & Editors | Run Obsidian as a self-hosted web app. Not remote desktop, an actual web app. | v0.9.2+obsidian.1.15.1 | 2026-12-23 | 1831 | active | [repo](https://github.com/Nystik-gh/ignis) |
| [obsidian-sync](container/obsidian-sync/) | Note-taking & Editors | High-performance, low-latency note synchronization, online management, and remote REST API service platform. | 3.7.2 | 2026-12-28 | 2691 | active | [repo](https://github.com/haierkeys/fast-note-sync-service) |
| [opengist](container/opengist/) | Pastebins | Self-hosted pastebin powered by Git, open-source alternative to Github Gist. | v1.16.0 | 2026-11-21 | 3454 | active | [repo](https://github.com/thomiceli/opengist) |
| [openlist](container/openlist/) | File Transfer | A new AList Fork to Anti Trust Crisis | v4.2.10 | 2026-11-19 | 26444 | active | [repo](https://github.com/OpenListTeam/OpenList) |
| [pairdrop](container/pairdrop/) | File Transfer | PairDrop: Transfer Files Cross-Platform. No Setup, No Signup. | v1.11.5 | 2026-12-21 | 12126 | active | [repo](https://github.com/schlagmichdoch/PairDrop) |
| [portainer](container/portainer/) | Self-hosting Solutions | Making Docker and Kubernetes management easy. | 2.45.6 | 2026-12-17 | 39087 | active | [repo](https://github.com/portainer/portainer) |
| [prometheus](container/prometheus/) | Monitoring & Status Pages | The Prometheus monitoring system and time series database. | v3.17.0 | 2026-12-11 | 68508 | active | [repo](https://github.com/prometheus/prometheus) |
| [prometheus-exporter](container/prometheus-exporter/) | Monitoring & Status Pages | Exporter for machine metrics | v1.13.1 | 2026-11-19 | 14084 | active | [repo](https://github.com/prometheus/node_exporter) |
| [qbittorrent](container/qbittorrent/) | File Transfer |  | 5.3.2_v2.1.3-ls497 | 2026-12-27 | 1813 | active | [repo](https://github.com/linuxserver/docker-qbittorrent) |
| [reader](container/reader/) | Document Management |  | v1.2.1 | 2026-12-28 | 11139 | active | [repo](https://github.com/hectorqin/reader) |
| [rustdesk](container/rustdesk/) | Remote Access | An open-source remote desktop application designed for self-hosting, as an alternative to TeamViewer. | 1.5.5 | 2026-12-08 | 138193 | active | [repo](https://github.com/rustdesk/rustdesk) |
| [semaphore](container/semaphore/) | Software Development | Modern UI and powerful API for Ansible, Terraform/OpenTofu/Terragrunt, PowerShell and other DevOps tools. | v2.20.26 | 2026-12-16 | 14661 | active | [repo](https://github.com/semaphoreui/semaphore) |
| [shadowsocks-rust-client](container/shadowsocks-rust-client/) | Proxy | A Rust port of shadowsocks | v1.25.0 | 2026-08-26 | 11083 | active | [repo](https://github.com/shadowsocks/shadowsocks-rust) |
| [shadowsocks-rust-server](container/shadowsocks-rust-server/) | Proxy | A Rust port of shadowsocks | v1.25.0 | 2026-08-26 | 11083 | active | [repo](https://github.com/shadowsocks/shadowsocks-rust) |
| [snappymail](container/snappymail/) | Communication | Simple, modern & fast web-based email client | v3.3.3 | 2026-12-17 | 1800 | active | [repo](https://github.com/the-djmaze/snappymail) |
| [sslocal](container/sslocal/) | Proxy | A Rust port of shadowsocks | v1.25.0 | 2026-08-26 | 11083 | active | [repo](https://github.com/shadowsocks/shadowsocks-rust) |
| [steam-headless](container/steam-headless/) | Games | A Headless Steam Docker image supporting NVIDIA GPU and accessible via Web UI | 0.2.0 | 2023-09-29 | 5045 | active | [repo](https://github.com/Steam-Headless/docker-steam-headless) |
| [swingmusic](container/swingmusic/) | Media Streaming |  Swing Music is a beautiful, self-hosted music player for your local audio files. Like a cooler Spotify ... but bring your own music. | v3.1.0 | 2026-12-23 | 2117 | active | [repo](https://github.com/swingmx/swingmusic) |
| [syncthing](container/syncthing/) | File Transfer | Open Source Continuous File Synchronization | v2.2.0 | 2026-12-08 | 92281 | active | [repo](https://github.com/syncthing/syncthing) |
| [talebook](container/talebook/) | Document Management | 一个简单好用的个人书库 | v26.12.04 | 2026-12-04 | 5979 | active | [repo](https://github.com/talebook/talebook) |
| [taosync](container/taosync/) | File Transfer | TaoSync 是一个支持内置存储引擎与 OpenList/AList v3+ 的自动化同步工具/TaoSync is an automated synchronization tool with a built-in storage engine and support for OpenList/AList v3+. | v0.5.6 | 2026-12-19 | 1594 | active | [repo](https://github.com/dr34m-cn/taosync) |
| [transmission](container/transmission/) | File Transfer | Official Transmission BitTorrent client repository | 4.1.5 | 2026-12-08 | 15632 | active | [repo](https://github.com/transmission/transmission) |
| [upsnap](container/upsnap/) | Network Utilities | A simple wake on lan web app written with SvelteKit, Go and PocketBase. | 5.7.7 | 2026-12-21 | 6583 | active | [repo](https://github.com/seriousm4x/UpSnap) |
| [uptime-kuma](container/uptime-kuma/) | Monitoring & Status Pages | A fancy self-hosted monitoring tool | 2.5.13 | 2026-12-01 | 96025 | active | [repo](https://github.com/louislam/uptime-kuma) |
| [vaultwarden](container/vaultwarden/) | Password Managers | Unofficial Bitwarden compatible server written in Rust, formerly known as bitwarden_rs | 1.38.0 | 2026-12-20 | 73458 | active | [repo](https://github.com/dani-garcia/vaultwarden) |
| [zerotier](container/zerotier/) | VPN | A Smart Ethernet Switch for Earth | 1.16.2 | 2026-05-28 | 17365 | active | [repo](https://github.com/zerotier/ZeroTierOne) |

<!-- AUTO-GENERATED:END -->
