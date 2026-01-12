## 容器互通参考脚本

```bash
# 创建网络
docker network create mjopen-network

# 启动 Redis
docker run --name mjopen-redis --network mjopen-network --restart always -p 6379:6379 -v /root/mjopen/redis:/data -d redis:6.2.11 redis-server --appendonly yes --requirepass "123456"

# Redis 连接字符串（配置容器互通或局域网IP）
mjopen-redis:6379,password=123456,defaultDatabase=1,prefix=mjopen:

# 启动 MYSQL（<= 2G 内存无需配置 innodb 参数）
docker run --name mjopen-mysql --network mjopen-network --restart always \
  -p 3306:3306 \
  -v /root/mjopen/mysql:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=*** \
  -e TZ=Asia/Shanghai \
  -d mysql:8.4 \
  --innodb_buffer_pool_size=1G \
  --innodb_redo_log_capacity=512M

# 启动 MariaDB（<= 2G 内存无需配置 innodb 参数）
docker run --name mjopen-mariadb --network mjopen-network --restart always \
  -p 3306:3306 \
  -v /root/mjopen/mariadb:/var/lib/mysql \
  -e MARIADB_ROOT_PASSWORD=*** \
  -e TZ=Asia/Shanghai \
  -d mariadb:11 \
  --innodb_buffer_pool_size=1G \
  --innodb_log_file_size=256M

# MYSQL/MariaDB 连接字符串（配置容器互通或局域网IP）
Data Source=mjopen-mysql;Port=3306;User ID=root;Password=***;Initial Catalog=mjopen;Charset=utf8mb4;SslMode=none;Min pool size=1

# PostgreSQL（可选）
docker run -d \
  --name mjopen-postgres \
  --restart always \
  --network mjopen-network \
  -p 5432:5432 \
  -v /root/mjopen/postgres:/var/lib/postgresql/data \
  -e POSTGRES_USER=mj \
  -e POSTGRES_PASSWORD=123456 \
  -e POSTGRES_DB=mjopen \
  -e TZ=Asia/Shanghai \
  postgres:18-alpine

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

# 数据库参数说明
# Buffer Pool（数据库专用服务器）
innodb_buffer_pool_size = 服务器内存 × 0.7

# Log File Size (MariaDB)
innodb_log_file_size = innodb_buffer_pool_size × 0.25

# Redo Log Capacity (MySQL 8.4) 
innodb_redo_log_capacity = innodb_log_file_size × 2
```


