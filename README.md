# model-price-cny-repo

国产大模型国内站官方人民币（CNY）价目表，供 Sub2API 远端定时同步热更新使用。

采用与官方 USD 价格仓库（[`Wei-Shaw/model-price-repo`](https://github.com/Wei-Shaw/model-price-repo) / LiteLLM `model_prices_and_context_window.json`）**完全一致的字段格式**，仅价格单位为 **人民币元 / Token**（例如 ¥8 / 百万 Token = `8e-06`），可直接复用同一套 `PricingService` 解析、长上下文阶梯折算、SHA-256 校验与本地 `override` 热重载机制。

## 文件说明

- `model_prices_cny.json`：主价目表（LiteLLM 标准字段，人民币元 / Token）
- `model_prices_cny.sha256`：`model_prices_cny.json` 的 SHA-256 校验值（GitHub Actions 会在修改 `model_prices_cny.json` 后自动更新）

## 原始访问地址

- JSON: `https://raw.githubusercontent.com/paipaiio/model-price-cny-repo/main/model_prices_cny.json`
- SHA-256: `https://raw.githubusercontent.com/paipaiio/model-price-cny-repo/main/model_prices_cny.sha256`

## 字段示例（与 LiteLLM 完全同构）

```json
{
  "glm-5.3": {
    "input_cost_per_token": 8e-06,
    "output_cost_per_token": 2.8e-05,
    "cache_read_input_token_cost": 2e-06,
    "litellm_provider": "zhipu",
    "mode": "chat",
    "supports_prompt_caching": true
  },
  "glm-5.1": {
    "input_cost_per_token": 6e-06,
    "output_cost_per_token": 2.4e-05,
    "cache_read_input_token_cost": 1.3e-06,
    "input_cost_per_token_above_32k_tokens": 8e-06,
    "output_cost_per_token_above_32k_tokens": 2.8e-05,
    "litellm_provider": "zhipu",
    "mode": "chat",
    "supports_prompt_caching": true
  }
}
```

## Sub2API 配置

Sub2API 默认已指向本仓库；如需自建镜像或本地补丁，可在 `config.yaml` 中覆盖：

```yaml
pricing:
  cny_remote_url: "https://raw.githubusercontent.com/paipaiio/model-price-cny-repo/main/model_prices_cny.json"
  cny_hash_url: "https://raw.githubusercontent.com/paipaiio/model-price-cny-repo/main/model_prices_cny.sha256"
  cny_fallback_file: ""
  cny_override_file: ""
```

## 维护说明

- 直接修改 `model_prices_cny.json` 并提交到 `main`，GitHub Action 会自动校验 JSON 并更新 `model_prices_cny.sha256`。
- DeepSeek 条目填写**闲时基价**（工作日 09:00–12:00 / 14:00–18:00 北京时间高峰时段由 Sub2API 自动乘以 `2x`）。
- 价格单位换算：`元 / 百万 Token ÷ 1,000,000 = 元 / Token`（如 ¥8/MTok → `8e-06`，¥28/MTok → `2.8e-05`）。
