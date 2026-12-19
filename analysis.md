<!-- model: group/group-2 | 60.6s | events: 39 -->

## 一句话结论

谷歌 Gemini 系列密集更新, DeepSeek 与 Qwen 大幅降价, 平台价格战持续。

## 关键变化

- **谷歌新增 Gemini Helium 系列**:`gemini-helium`、`gemini-helium-latest` 及 `:batch` 变体同时上线(1M 上下文,$1.5/$7.5,批处理半价),说明谷歌在 OpenRouter 推进新一代大模型并支持批量推理。
- **Moonshot 新增 Kimi K3 TEE 变体**:`kimi-k3:tee` 与 `kimi-latest:tee` 以 $1.85/$9.5 加入,TEE(可信执行环境)变体成为平台新模型标配趋势。
- **DeepSeek 全线降价**:deepseek-v4-pro 从 $0.8882/$1.5082 降至 $0.8812/$1.5082(微调),v4-pro-0813 直接腰斩至 $0.66/$1.98,pro-latest/flash-latest 同步降价,输出价格普遍上调、输入大幅下调,结构性降价。
- **多家 Flash 级模型集体降价**:Mistral 5 flash/nano、GLM-5.3-flash、Qwen3.8-27b(输入 $0.45→$0.06,降幅 87%)等普遍降价,轻量模型市场竞争加剧。
- **个别模型反向涨价**:`meta/muse-glimmer-30b` 提价约 30-33%,`amazon/ergo-1.0:tee` 输入价上涨 33%,提示部分 TEE/私有化变体溢价仍存。
- **上下文窗口调整**:NVIDIA Nemotron-3.5-lightning 从 1M 缩减至 256K(Gemma 31B TEE 反向扩大),说明该模型定位从长上下文转向效率场景。

## 对使用者的影响

- **DeepSeek/Qwen/Mistral 用户**:现在是低成本批量任务的最佳窗口期,建议重新评估现有模型选择,v4-pro 系列性价比已达新低。
- **依赖长上下文的用户**:注意 nemotron-3.5-lightning 上下文缩减 75%,若在用需迁移或调整 prompt 策略。
- **企业/合规场景**:TEE 变体(`:tee` 后缀)正在成为标准部署形态,关注 kimi-k3:tee 和未来更多厂商跟进。
- **价格监控者**:`:latest` 别名模型(`deepseek-pro-latest`、`kimi-pro-latest` 等)跟随底层模型降价,使用别名的用户自动受益,但注意 kimi-pro-latest 输出价仍 $6.75 偏高。

## 值得关注的新模型

| 模型 | 上下文 | 价格(in/out, $/百万 token) | 为什么值得注意 |
|---|---|---|---|
| `google/gemini-helium` | 1,048,576 | $1.5 / $7.5 | 谷歌新一代主力模型,带 `:batch` 半价变体,1M 上下文+批处理支持 |
| `moonshotai/kimi-k3:tee` | 1,048,576 | $1.85 / $9.5 | Kimi K3 的 TEE 变体,延续 `:tee` 可信执行趋势 |
| `nex-agi/nex-ic` | 262,144 | $0.6 / $2.4 | Nex-AGI 新模型,256K 上下文中端定价 |
| `amazon/ergo-1.0:batch` | 1,048,576 | $0.5 / $1.5 | 亚马逊新模型,1M 上下文且批处理价为正价的 60% |