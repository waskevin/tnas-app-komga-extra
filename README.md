# Komga for TerraMaster TOS

独立应用说明与部署配置。

- 上游：https://github.com/gotson/komga
- Docker镜像：`gotson/komga:1.30.2`
- 目标架构：`linux/amd64`、`linux/arm64`
- 上游许可证：MIT（详见 `LICENSE-NOTICE.md`）；仅引用并分发上游镜像。
- 真实 NAS 证据：`publish/reserve-komga-runtime-20261208.json`
- 修正版：`v1.0.2` 包内版本字段已与文件名一致；`SHA256SUMS-1.0.2` 对应新包。既有 `v1.0.1` Release 不覆盖。

```bash
docker compose up -d
```

容器端口 `25600` 映射到示例宿主端口 `25600`，数据持久化到 `./app-data:/config`。
