# CCTV h5e 媒体加密：调用协议、状态机与信任边界

> 本文只讨论媒体加密架构、调用协议与防御启示；不提供可执行客户端、wasm/worker、解密驱动、密钥、媒体标识、真实域名/URL/UA、脚本指纹或逐步绕过步骤。所有代码片段均为**示意**，去实例值、不可直接运行。

## 1. 产品指纹

| 观察点 | 结论 |
|--------|------|
| 页面取流 | 播放配置内嵌媒体标识（32 位 hex 形态），直接推导 CDN 播放列表；公开视频信息接口对示例已过期，不是当前播放器主路径 |
| 播放链 | `/asp/<chain>/hls/...` 多条链并存（明文、两种加密、h5e），示例期仅 h5e 稳定可用；开放度随时间/风控变化 |
| 列表结构 | 主列表多档（低清到高清），变体列表为固定时长 TS 分片 |
| 模块形态 | worker JS 以 data URI 内嵌 WebAssembly（百 KB 量级），Emscripten 引导 |
| DRM 类型 | 自定义 wasm 媒体加密，非 EME/Widevine/PlayReady |
| 访问条件 | 示例中播放列表与分片无需 cookie/登录，普通桌面浏览器 UA 即可（不展开具体值） |

## 2. 加密流水线（概念）

```text
点播页
  → 播放配置（媒体标识）
  → main.m3u8（多档）
  → 变体 m3u8（N 段，固定时长）
  → 加密 TS 分片
  → worker：TS 解复用 → 逐 NAL 调用 wasm → 重新封装 fMP4
  → MSE appendBuffer → <video>
```

- 明文链与加密链使用同一套分段命名；切换链只改变路径前缀
- 音频轨为明文 ADTS AAC，视频轨为逐 NAL 加密
- 播放器不依赖 EME 的许可证流程；密钥材料由媒体标识与时间轴在客户端派生

## 3. 模块导出与调用协议

### 3.1 导出面

| 导出（名称示意） | 作用 |
|---|---|
| `InitPlayer(tag_ptr)` | 初始化播放器状态，传入媒体标识缓冲 |
| `UpdatePlayer(tag_ptr)` | 读取/推进状态，返回 n 位十六进制状态码（vmpTag） |
| `JsdecVOD0..7(key, data, len, url_len)` | 按 vmpTag 位触发的静态预调用 |
| `JsdecVOD8(key, data, len, url_len)` | 实际解密入口 |

> 导出名、前缀与位序在不同版本可能变化；本文只描述形态。

### 3.2 逐 NAL 调用节奏

```text
对每个 NAL：
  tag = UpdatePlayer(tag_ptr)
  for pos, ch in enumerate(tag):
      if ch in '0'..'6':
          JsdecVOD[7-pos](key_ptr, data_ptr, len, url_len)   # 预调用
  out = JsdecVOD8(key_ptr, data_ptr, len, url_len)           # 解密
```

- vmpTag 每一位对应一个静态模块槽位（NAL 集、HASHMap、BASE64 解码、MediaSession、fMP4 封装等）
- 位值为 `'7'` 时跳过对应预调用
- 模块是**有状态**的：预调用先于解密改写内部状态；单喂一条切片不能复现结果

### 3.3 key 规则（去实例值）

| NAL | 是否解密 | key 形态 |
|---|---|---|
| AUD / SEI | 否（只更新 tag） | — |
| type25 控制头（32 B，含标志位） | 是 | `<media-tag>` |
| slice（type 1/5） | 是 | `<media-tag>##<PES DTS + 常量>##0` |

- DTS 直接取 TS PES 头的绝对时间轴，**不取模**（早期按分段内偏移取模是错误假设）
- `<media-tag>` 是播放器内嵌字面量，本文不展开；常量与 DTS 偏移不展开
- 示例中每个分片可独立初始化模块解密，段间无共享状态

### 3.4 输出回填规则（与播放器一致的四个细节）

1. **窗口覆盖**：解密输出在切片头部固定窗口（示例约 16 字节，具体偏移不展开）内与播放器最终流不一致；播放器保留输入原字节，回填时须用该窗口覆盖输出
2. **RBSP 规范化**：输出会删除防竞争字节 `00 00 03`；窗口回填必须使用规范化后的输入字节，尾部截短部分按播放器规则补零
3. **控制头保留**：播放器最终流丢弃 type25，但重封装管线不能清零——清零会产生空 NAL，Annex-B→AVCC 转换报错；保留原字节后解码零错误
4. **偶发失败重试**：极少数切片首次解密返回错误，同一 tag 重放即成功；驱动需显式重试并在最终失败时报错，不能静默拼入密文

> 以上规则来自页面调用录像与逐帧对拍，不依赖任何密钥值。

## 4. 关键实现脚本/片段（示意，不可直接运行）

> 只保留字段形状、调用顺序与回填骨架；占位符、常量、导出名与实例值全部省略。

```text
# 示意：TS 段 → 样本序列（不可直接运行）
for pes in demux_video_pes(ts):
    for nal_type, nal in split_annex_b(pes.payload):
        samples.append({type: nal_type, dts: pes.dts, data: nal_without_startcode})
```

```text
# 示意：逐 NAL 驱动（不可直接运行）
init(media_tag)
expect = false
for s in samples:
    tag = update_player()
    if s.type == 25:
        expect = control_header_flag(s.data)
        out = decrypt(tag, media_tag, s.data)
    elif s.type in (1, 5) and expect and len(s.data) > MIN_SLICE:
        key = media_tag + "##" + str(s.dts + DTS_OFFSET) + "##0"
        out = decrypt(tag, key, s.data)
    keep(s, out)   # 回填见 3.4
```

```text
# 示意：回填骨架（不可直接运行）
out = wasm_output
ok = overlay(out, normalized_input, window=(W0, W1))
if len(out) < len(nal):
    zero_tail(nal, len(out))
keep_type25(nal)           # 保留原字节，避免空 NAL
retry_once_on_failure()
```

- 占位符：`media_tag`、`DTS_OFFSET`、窗口边界、`MIN_SLICE`、模块导出名
- 不提供 wasm/worker、加载器、网络请求、真实列表结构或完整驱动
- 片段说明的是“调用协议长什么样”，不是可直接运行的下载/解密程序

## 5. 验证方法论

| 层次 | 方法 |
|---|---|
| 调用级 | 页面真实调用录像（key/输入/输出/tag）与独立驱动逐字节对拍 |
| 片段级 | 单段解密后与 MSE `appendBuffer` 分片对比 |
| 整片级 | 与浏览器 MSE 产物逐帧 MD5 对比；`ffmpeg` 解码零错误 |
| 稳定性 | 改变并行度/顺序重跑，成品哈希不变 |

- MSE 旁路只作为**真值基准**：包装 `appendBuffer` 记录播放器已解密的 fMP4 分片，用于对拍，不作为下载方案
- 验证结论只证明“协议复刻正确”，不代表内容可自由再分发
- 示例验证显示：调用序列对齐后，独立驱动的输出可与播放器调用录像逐字节一致

## 6. 失败与教训

| 现象 | 早期判断 | 真实原因 |
|---|---|---|
| 单条切片解密不一致，差异固定在第 34 字节附近 | 怀疑隐藏状态/种子 | 回填窗口规则错误（固定窗口未按输入覆盖） |
| 强制固定 vmpTag 仍不一致 | 怀疑 tag 未稳定 | 预调用状态不完整，单喂一条必然错 |
| 整段单独解密失败 | 怀疑跨段依赖 | 段内调用节奏不完整；补全后每段可独立 |
| 解密输出比输入短 | 怀疑丢数据 | 输出已做 RBSP 规范化，尾部截短需补零 |
| 清零控制头后 remux 报错 | 以为该 NAL 可丢弃 | Annex-B→AVCC 产生空 NAL；应保留原字节 |
| 极少数切片偶发失败 | 怀疑数据损坏 | 模块偶发错误；同 tag 重试即成功 |

**方法论教训：**

- “差异固定在某字节”优先怀疑后处理规则，而不是模块隐藏状态
- 页面调用录像是最强真值；先对齐调用序列，再讨论算法
- 结构合法 ≠ 算法正确；必须逐字节/逐帧对拍

## 7. 信任边界

| 客户端持有 | CDN/服务端可验证 | 风险 |
|---|---|---|
| 解密模块、调用协议、派生 key | 无（仅分发列表与分片） | 协议可被离线复用 |
| 媒体标识、DTS | 分片与列表的对应关系 | 无会话/设备绑定 |
| 解密后的明文 | 无逐请求签名 | 加密只提高分析成本 |

- 该设计的“控制点”在客户端代码混淆与状态机，而不在密码学或服务端授权
- 一旦调用协议被录像复刻，加密分片可在无浏览器条件下还原

## 8. 防御启示

1. **区分混淆与访问控制**：自定义 wasm + 状态机提高逆向成本，但不提供密钥保密与授权能力
2. **密钥与授权解耦**：标准 DRM（EME + 许可证服务）可做设备绑定、短 TTL、撤销、并发限制
3. **服务端可验证状态**：会话/设备/版本/请求签名至少一项应服务端校验；纯客户端派生必然可离线复刻
4. **水印与追溯**：不可见水印 + 泄露追溯比单纯加密更有威慑
5. **异常检测**：批量并发、非播放器节奏、跨地域高频请求是更可靠的信号
6. **隐私与可访问性**：不要用强设备指纹换取防护；保留降级码率与失败回退

## 9. 合规边界

- 本档案不包含：播放器 JS/wasm、worker、Node 驱动、下载器、密钥、媒体标识、真实域名/URL/UA、脚本指纹、调用录像或逐帧产物
- 示意片段去掉了所有常量与实例值，不可直接运行；不构成对任何站点的授权
- 仅用于学习研究、防护评估与教学；请遵守目标站点服务条款与适用法律

## 10. 参考资料

- 源项目：`spider research/短视频/pro7 CCTV`（2026-11-27 ~ 2026-12-05）
- RFC 8216（HTTP Live Streaming）
- ISO/IEC 14496-12（ISOBMFF）、ITU-T H.264 Annex B
- W3C Media Source Extensions、Encrypted Media Extensions
