# compat —— 跨代兼容对拍向量

本目录承载**跨线格式代次**的可执行对拍向量：当 `compat.toml` 的 `readable_wire`
出现两个及以上代次时，这里放旧代字节 → 新代字节（或反向）的逐字节向量，供
`cargo test -p rr-ipc` 的兼容用例消费。

当前 `readable_wire = [1]`，只有一代线格式，故没有跨代向量：同一代内的字节基准
是 [`wire/golden/`](../wire/golden/)（`event-header-128.hex` 与
`tts-pcm-frames.json`），它们证明"本机编码与契约逐位一致"，不承担跨代职责。

新增代次时的落盘规则：

1. 先改 `compat.toml`（`wire` 升代、`readable_wire` 追加旧代、`incompatible` 记断点）；
2. 在本目录放 `<旧代>-to-<新代>/` 子目录，内含输入帧与期望输出帧（hex/JSON）；
3. 同批在 `rr-ipc` 兼容用例里接上向量路径——向量不进测试等于没落。
