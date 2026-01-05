## 账号绘图速度模式匹配说明

- 优化账号绘图速度匹配策略调整为优先级模式：路径速度 > 账号过滤速度 > 提示词速度 > 无速度要求。
  - 路径前缀速度 **[ /mj-fast/ | /mj-relax/ | /mj-turbo/ ]** > 账号过滤速度(多选, 顺序优先) accountFilter.modes **[ "FAST" | "TURBO" | "RELAX" ]** > 提示词速度 **[ --fast | --relax | --turbo ]** > 无速度要求时，优先级为 **[ FAST > TURBO > RELAX ]**

> 账号绘图速度匹配优先级示例参考说明：

```bash
# 优先级为 FAST > RELAX > TURBO，优先找 FAST 账号，找不到则查找 RELAX 账号，依然找不到则找 TURBO 的账号。
curl -X 'POST' \
  'https://ai.trueai.org/mj-fast/mj/submit/imagine' \
  -H 'accept: text/plain' \
  -H 'Content-Type: application/json' \
  -d '{
  "prompt": "cat --turbo",
  "accountFilter": {
    "modes": [
      "RELAX", "FAST"
    ]
  }
}'

# 优先级为 RELAX > FAST > TURBO，优先找 RELAX 账号，找不到则查找 FAST 账号，依然找不到则找 TURBO 的账号。
curl -X 'POST' \
  'https://ai.trueai.org/mj/submit/imagine' \
  -H 'accept: text/plain' \
  -H 'Content-Type: application/json' \
  -d '{
  "prompt": "cat --turbo",
  "accountFilter": {
    "modes": [
      "RELAX", "FAST"
    ]
  }
}'

# 无速度要求时，默认优先级为 FAST > TURBO > RELAX，优先找 FAST 账号，找不到则查找 TURBO 账号，依然找不到则找 RELAX 的账号。
curl -X 'POST' \
  'https://ai.trueai.org/mj/submit/imagine' \
  -H 'accept: text/plain' \
  -H 'Content-Type: application/json' \
  -d '{
  "prompt": "cat"
}'
```