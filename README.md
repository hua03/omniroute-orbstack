# OmniRoute OrbStack

使用 Docker Compose 在 macOS 的 OrbStack 中运行
[OmniRoute](https://github.com/diegosouzapw/OmniRoute)。

## 前置条件

- 已安装并启动 OrbStack
- Docker context 为 `orbstack`

```bash
docker context use orbstack
```

## 启动

默认配置无需创建 `.env`：

```bash
docker compose up -d
```

启动完成后访问：

- Dashboard：<http://localhost:20128>
- OpenAI 兼容 API：<http://localhost:20128/v1>

查看状态和日志：

```bash
docker compose ps
docker compose logs -f omniroute
```

## 自定义配置

如需修改监听地址、端口或镜像，复制环境变量示例：

```bash
cp .env.example .env
```

默认仅监听本机地址 `127.0.0.1`。除非确实需要从局域网访问，否则不要将
`OMNIROUTE_HOST` 改为 `0.0.0.0`。

## 更新

上游目前只发布 `latest` 镜像标签。更新前建议先备份数据：

```bash
docker run --rm \
  -v omniroute-data:/data:ro \
  -v "$PWD:/backup" \
  alpine tar czf /backup/omniroute-data.tar.gz -C /data .

docker compose pull
docker compose up -d
```

## 停止与删除

停止容器并保留数据：

```bash
docker compose down
```

删除容器和持久化数据：

```bash
docker compose down --volumes
```

`--volumes` 会永久删除 OmniRoute 配置、凭据和使用数据，请谨慎执行。
