# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，16726 字节，SHA-256 `9bddc0cacbd4f92b757008273562b93ad2d0d47dade95092edecb101b847bf07`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 22304 个字符的 base64 串；`base64.b64decode(...)` 后应为 16726 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `e6708568bc105e814de5e00b99faf0bba3d1753a749935a4cf0b66b017702cfb` | 6000 | `46dcfa52c4ec20443a0473a83a1961dcf0471938cd10a066973108e747c2f97f` |
| `part02.txt` | 8000 | `ce9f81cc132275bbc5c7515e8d9f78cce193f5663e6f308a18929d9ed31158cc` | 6000 | `31daca992a1f36aca6c4a833f4f4c9a4ef2585c2422b1746174fbe04236516af` |
| `part03.txt` | 6304 | `a8fefedfca21028912d3d6f225d4e995a67ee1f5135ae682103af3ff17d461a4` | 4726 | `d4a062973a63867cb1869717509caeaac822aabc7635324d1834dd5eb565cdc5` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "e6708568bc105e814de5e00b99faf0bba3d1753a749935a4cf0b66b017702cfb", "decoded_bytes": 6000, "decoded_sha256": "46dcfa52c4ec20443a0473a83a1961dcf0471938cd10a066973108e747c2f97f"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "ce9f81cc132275bbc5c7515e8d9f78cce193f5663e6f308a18929d9ed31158cc", "decoded_bytes": 6000, "decoded_sha256": "31daca992a1f36aca6c4a833f4f4c9a4ef2585c2422b1746174fbe04236516af"}, {"part": "part03.txt", "chars": 6304, "text_sha256": "a8fefedfca21028912d3d6f225d4e995a67ee1f5135ae682103af3ff17d461a4", "decoded_bytes": 4726, "decoded_sha256": "d4a062973a63867cb1869717509caeaac822aabc7635324d1834dd5eb565cdc5"}]
```

