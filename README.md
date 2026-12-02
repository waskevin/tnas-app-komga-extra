# Komga for TerraMaster TOS

独立应用说明与部署配置。

- 上游：https://github.com/gotson/komga
- Docker镜像：`gotson/komga:1.30.2`
- 目标架构：`linux/amd64`、`linux/arm64`

```bash
docker compose up -d
```

容器端口 `25600` 映射到示例宿主端口 `25600`，数据持久化到 `./app-data:/config`。
