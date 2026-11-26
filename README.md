# model-price-cny-repo

国产大模型国内站官方人民币（CNY）价目表仓库，供 Sub2API 服务端远程自动同步与热更新使用。

## 远程同步地址

- **价目表 JSON**：`https://raw.githubusercontent.com/paipaiio/model-price-cny-repo/main/model_prices_cny.json`
- **SHA-256 校验**：`https://raw.githubusercontent.com/paipaiio/model-price-cny-repo/main/model_prices_cny.sha256`

## 字段说明（单位：元 / 百万 Token）

直接在 GitHub 网页上编辑 `model_prices_cny.json` 提交即可，仓库内置的 GitHub Action 会自动更新 `model_prices_cny.sha256`，Sub2API 定时同步检测到哈希变化后会自动热更新（无需重启或重新构建镜像）：

```json
{
  "glm-5.3": {
    "provider": "zhipu",
    "input_price_per_m": 8,
    "output_price_per_m": 28,
    "cache_read_price_per_m": 2,
    "source": "https://bigmodel.cn/pricing"
  }
}
```

支持字段：
- `input_price_per_m`：输入单价（元 / 1M Token）
- `output_price_per_m`：输出单价（元 / 1M Token）
- `cache_read_price_per_m`：缓存命中输入单价（元 / 1M Token）
- `cache_write_price_per_m`：缓存写入单价（元 / 1M Token）
- `cache_write_5m_price_per_m` / `cache_write_1h_price_per_m`：5 分钟 / 1 小时缓存写入单价（元 / 1M Token）
- `image_input_price_per_m`：图像输入单价（元 / 1M Token）
- 同时也兼容标准 LiteLLM 按单个 token 计价字段（`input_cost_per_token` / `output_cost_per_token` 等）。
