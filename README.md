# 千反田爱瑠 · GPT-SoVITS 推理预设

适用于 GPT-SoVITS v2ProPlus 的中文和日文推理配置。JSON 里的采样、停顿和批处理参数取自实际使用的语音网关默认值。

| 预设 | 用途 | 分句及停顿 |
| --- | --- | --- |
| [中文](presets/zh.json) | 普通话主参考引导语调，单条辅助参考提供音色 | 先分句，再用 `cut0`，间隔 0.18 秒 |
| [日文](presets/ja.json) | 一条日文参考同时用于语调与音色 | 先分句，再用 `cut0`，间隔 0.18 秒 |
| [中文（日文参考）](presets/zh-ja-reference.json) | 合成普通话，使用一条日文参考 | 单句可直接提交，`cut3` 按中文句号切分，间隔 0.25 秒 |

三个预设均使用 `top_k=12`、`top_p=0.85`、`temperature=0.75`、`repetition_penalty=1.35`、`speed_factor=1.0`、`batch_size=8` 和 `seed=2026`，输出非流式 WAV。

## 使用方法

1. 在 [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) 加载自己的 v2ProPlus 兼容权重，并启动 `api_v2.py`。原调优使用同一个官方 GPT v2 底模 `s1bert25hz-5kh-longer-epoch=12-step=369668.ckpt`。中文与日文分别使用 e4 和 e8 的 SoVITS 微调检查点。
2. 复制一份 JSON，将 `ref_audio_path` 换成推理服务能读取的参考音频路径，将 `prompt_text` 换成该音频对应的逐字稿。`prompt_lang` 跟着参考音频的语言，`text_lang` 跟着待合成文本的语言。
3. 用 `text` 填入要读的内容。建议先试短句。中文、日文的 `cut0` 预设用于已经分句的文本，长文本可按标点预先分段，并在 JSON 字符串里用 `\n` 连接。此时由 API 处理段落之间的停顿。
4. 将 JSON 作为请求体 POST 到你的 GPT-SoVITS `/tts` 接口，保存返回的 WAV。

中文预设里的 `aux_only_timbre` 需要[音色解耦补丁](https://github.com/phanhanhngoc220-lab/chitanda-qqbot/tree/8646b2eb6e59038c4dcd5e1a534cebe17a730630/components/gpt-sovits)。使用该功能时，把 `aux_ref_audio_paths` 的占位路径换成自己的音色参考。原版 API 可以用中文预设的采样值，需删除 `aux_only_timbre` 和 `aux_ref_audio_paths`，由普通话主参考同时提供语调与音色。

这里发布的是推理参数。音色还取决于模型权重、参考音频和参考文本，请使用你有权使用的素材。预设和说明以 [MIT 许可证](LICENSE) 发布。