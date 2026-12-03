# DX API 开发者价目与 2026 年 12 月活动

2026 年 12 月 3 日核对，GPT 福利组为 0.05 倍，GPT Plus 组为 0.11 倍，GPT Pro 组为 0.20 倍。倍率按本站对应模型的基础价计算，各模型适用的分组见[实时模型报价](https://api.dxlingxiapi.top/api/pricing)。

使用本目录的接入示例时，可先用两端的 Token 数量估算单次调用费用，再与控制台的实际账单核对。下表按 2026 年 12 月 2 日的普通用户价格和常规充值比例换算，1 元人民币对应 1 美元站内额度。

| 模型 | 分组 | 每 100 万输入 Token | 每 100 万输出 Token |
| --- | --- | ---: | ---: |
| GPT-6.2 Sol | GPT 福利组 0.05 倍 | ¥0.10 | ¥0.50 |
| GPT-6.2 Astra | GPT 福利组 0.05 倍 | ¥0.40 | ¥2.00 |
| Claude Sonnet 5 | Claude Kiro 组 0.09 倍 | ¥0.18 | ¥0.90 |
| Claude Opus 5.5 | Claude Kiro 组 0.09 倍 | ¥0.36 | ¥1.80 |
| Gemini 4 Neon Medium | Gemini 反重力组 0.55 倍 | ¥1.65 | ¥8.25 |

GPT 两项取常规上下文档（不超过 272,000 Token）。举例说，GPT-6.2 Sol 接收 10,000 个 Token 并输出 2,000 个 Token，预估费用为 `10,000 / 1,000,000 × 0.10 + 2,000 / 1,000,000 × 0.50 = 0.002 元`。长上下文、缓存和其他分组各有定价。GPT Image 2.6 按张收费，每张 0.045 元，20 张约 0.90 元。[模型价格](https://api.dxlingxiapi.top/pricing)

## 12 月活动

- 单笔实付满 30 元返 8% 算力，满 100 元返 12%，满 1,000 元返 15%，满 3,000 元返 18%。单笔充 100 元可额外获得 12 元算力。
- 北京时间当日有效 API 消费在 5 至 45 元之间，每满 5 元可抽一次。满 50 元且此前尚未中奖，点击保底档即可获得一张 5 元算力卡。每天最多中一张，2027 年 1 月 1 日零点起可兑换。[年终活动](https://api.dxlingxiapi.top/yearend)
- 好友消耗充值本金的 50% 后解锁邀请奖励，按符合条件的实际本金消费额返 12%。好友充 100 元并消费其中 50 元，邀请人可获 6 元。[邀请中心](https://api.dxlingxiapi.top/referral)

## 接入示例

OpenAI 兼容客户端可使用 `https://api.dxlingxiapi.top/v1` 作为 Base URL。从模型广场选定模型和分组，再按示例传入自己的密钥。[站点首页](https://api.dxlingxiapi.top/) · [接入教程](https://api.dxlingxiapi.top/quickstart/) · [本目录示例](README.md)
