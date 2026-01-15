## 容器互通/数据库配置参考脚本

```bash
# 创建网络
docker network create mjopen-network

# 启动 Redis
docker run --name mjopen-redis --network mjopen-network --restart always -p 6379:6379 -v /root/mjopen/redis:/data -d redis:6.2.11 redis-server --appendonly yes --requirepass "123456"

# Redis 连接字符串（配置容器互通或局域网IP）
mjopen-redis:6379,password=123456,defaultDatabase=1,prefix=mjopen:

# 启动 MYSQL（内存 <= 2G 无需配置 innodb 参数）
docker run --name mjopen-mysql --network mjopen-network --restart always \
  -p 3306:3306 \
  -v /root/mjopen/mysql:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=*** \
  -e TZ=Asia/Shanghai \
  -d mysql:8.4 \
  --innodb_buffer_pool_size=1G \
  --innodb_redo_log_capacity=512M

# 启动 MariaDB（内存 <= 2G 无需配置 innodb 参数）
docker run --name mjopen-mariadb --network mjopen-network --restart always \
  -p 3306:3306 \
  -v /root/mjopen/mariadb:/var/lib/mysql \
  -e MARIADB_ROOT_PASSWORD=*** \
  -e TZ=Asia/Shanghai \
  -d mariadb:11 \
  --innodb_buffer_pool_size=1G \
  --innodb_log_file_size=256M

# MYSQL/MariaDB 连接字符串（配置容器互通或局域网IP）
Data Source=mjopen-mysql;Port=3306;User ID=root;Password=***;Initial Catalog=mjopen;SslMode=none;AllowPublicKeyRetrieval=true;Min pool size=1;Default Command Timeout=120;Connection Timeout=30

# PostgreSQL（可选）
# 先删除之前失败的容器
docker rm -f mjopen-postgres
# 创建命名卷
docker volume create mjopen-pgdata
docker run -d \
  --name mjopen-postgres \
  --restart always \
  --network mjopen-network \
  -p 5432:5432 \
  -v mjopen-pgdata:/var/lib/postgresql/data \
  -e POSTGRES_USER=mj \
  -e POSTGRES_PASSWORD=123456 \
  -e POSTGRES_DB=mjopen \
  -e TZ=Asia/Shanghai \
  postgres:18-alpine \
  postgres -c shared_buffers=1GB

# PostgreSQL 连接字符串（配置容器互通或局域网IP）
Host=mjopen-postgres;Port=5432;Username=mj;Password=123456;Database=mjopen;ArrayNullabilityMode=Always;Pooling=true;Minimum Pool Size=1

# 启动主程序
docker run --name mjopen -d --restart=always \
 --network mjopen-network \
 -p 8086:8080 --user root \
 -v /root/mjopen/logs:/app/logs:rw \
 -v /root/mjopen/data:/app/data:rw \
 -v /root/mjopen/attachments:/app/wwwroot/attachments:rw \
 -v /root/mjopen/ephemeral-attachments:/app/wwwroot/ephemeral-attachments:rw \
 -e TZ=Asia/Shanghai \
 -v /etc/localtime:/etc/localtime:ro \
 registry.cn-guangzhou.aliyuncs.com/trueai-org/midjourney-proxy
```

## MySQL 数据库参数说明

- 连接字符串参数：https://mysqlconnector.net/connection-options/

```bash
# Buffer Pool（数据库专用服务器 0.7 ~ 0.75）
innodb_buffer_pool_size = 服务器内存 × 0.7

# Log File Size (MariaDB)
innodb_log_file_size = innodb_buffer_pool_size × 0.25

# Redo Log Capacity (MySQL 8.4) 
innodb_redo_log_capacity = innodb_log_file_size × 2
```

## PostgreSQL 生产环境必须配置的参数

- 连接字符串参数：https://www.npgsql.org/doc/connection-string-parameters.html

### 核心必须参数

| 参数 | 默认值 | 问题 | 建议值 |
|------|--------|------|--------|
| `shared_buffers` | 128MB | 太小，性能差 | 内存的 **25%** |
| `max_connections` | 100 | 可能不够 | 按需 200-500 |
| `effective_cache_size` | 4GB | 影响查询计划 | 内存的 **50-75%** |
| `work_mem` | 4MB | 复杂查询慢 | 64MB-256MB |
| `maintenance_work_mem` | 64MB | VACUUM/索引慢 | 512MB-1GB |

### shared_buffers 建议值速查表

| 服务器内存 | shared_buffers | shm-size |
|-----------|----------------|----------|
| 4GB | 1GB | 1g |
| 8GB | 2GB | 2g |
| 16GB | 4GB | 4g |
| 32GB | 8GB | 8g |
| 64GB | 16GB | 16g |

> ⚠️ **注意**：`shared_buffers` 超过 8-16GB 后收益递减，一般不超过 16GB

### 生产环境 Docker Run 示例（16GB 内存服务器）

```bash
docker run -d \
  --name bench_postgresql \
  -e POSTGRES_PASSWORD=123456 \
  -e POSTGRES_DB=benchmark_test \
  -p 5432:5432 \
  --shm-size=4g \
  -v postgres_data:/var/lib/postgresql/data \
  postgres:18-alpine \
  postgres \
    -c shared_buffers=4GB \
    -c effective_cache_size=12GB \
    -c work_mem=128MB \
    -c maintenance_work_mem=1GB \
    -c max_connections=200
```

### 按服务器内存的完整配置

**8GB 内存：**
```bash
postgres \
  -c shared_buffers=2GB \
  -c effective_cache_size=6GB \
  -c work_mem=64MB \
  -c maintenance_work_mem=512MB \
  -c max_connections=200
```

**32GB 内存：**
```bash
postgres \
  -c shared_buffers=8GB \
  -c effective_cache_size=24GB \
  -c work_mem=256MB \
  -c maintenance_work_mem=2GB \
  -c max_connections=300
```

### 参数说明

| 参数 | 作用 |
|------|------|
| `shared_buffers` | PostgreSQL 专用缓存，存放热数据 |
| `effective_cache_size` | 告诉优化器系统总缓存大小（含 OS 缓存），影响查询计划 |
| `work_mem` | 每个排序/哈希操作的内存，**注意**：每个连接可能用多个 |
| `maintenance_work_mem` | VACUUM、CREATE INDEX 等维护操作的内存 |
| `max_connections` | 最大并发连接数 |

### 💡 简化记忆公式

```
shared_buffers     = 内存 × 25%
effective_cache_size = 内存 × 75%
work_mem           = 内存 / 连接数 / 4
maintenance_work_mem = 内存 × 5%（最大2GB）
```

## SQLServer 参数说明

- 连接字符串参数：https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlclient.sqlconnection.connectionstring

