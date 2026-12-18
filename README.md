# 官方溯源仓库 · Open Virtual Story Framework — Official Provenance

本仓库**只包含**官方站点的可验证溯源文件（签名清单、公钥、验证说明与版权声明），**不含网站源代码**。

- **官方站点 / Official sites**：https://openvirtualstory.cn （及 www.openvirtualstory.cn）
- **作者 / Author**：筑梦师1874（Dream Builder 1874）
- **上线日期 / Launch date**：2026-12-17
- **站点版本 / Site version**：v1.2.0
- **完整站点源码**：保存在作者私有仓库（仅作者可访问）；本仓库仅作为公开、可验证的官方身份与时间证据。

## 仓库内容

| 路径 | 说明 |
| --- | --- |
| `provenance/provenance.json` | 机器可读的官方溯源清单：项目、作者、官方域名、仓库、上线日期、版本、内容指纹（正文与已发布文件 SHA-256）、RSA-2048 签名 |
| `provenance/provenance.txt` | 人类可读的溯源声明 |
| `provenance/provenance_payload.json` | 被签名的规范化载荷（原始字节） |
| `provenance/provenance_public.pem` | RSA 公钥（用于验证签名；**私钥不在本仓库**） |
| `COPYRIGHT.md` | 版权与使用声明 |

## 验证签名

1. 下载 `provenance/provenance_public.pem`、`provenance/provenance_payload.json`；
2. 将 `provenance/provenance.json` 中 `signature.value_base64` 做 base64 解码，保存为 `sig.bin`；
3. 运行：

```bash
openssl dgst -sha256 -verify provenance_public.pem \
  -signature sig.bin provenance_payload.json
```

期望输出：`Verified OK`。

也可以直接对比：本仓库 `provenance/` 下的文件与官网 `https://openvirtualstory.cn/provenance.json`、`/provenance.txt`、`/provenance-public.pem` 应为同一份签名清单；签名算法为 `RSA-SHA256 (PKCS#1 v1.5)`。

## 这份签名能证明什么、不能证明什么

- **能证明**：这份清单是由作者（官方站点运营者）持有的 RSA 私钥签发的；清单中的官方域名、作者身份、版本与内容指纹由官方确认；任何改动清单的行为都会导致签名验证失败（除非拥有私钥，而私钥不在本仓库、也不在任何公开位置）。
- **不能单独证明**：“谁先创作”（时间无法由签名本身独立证明）。请结合：本仓库的 Git 提交时间、官方站点的上线日期（2026-12-17）与更新记录、Internet Archive 等第三方快照、可信时间戳/版权登记、GitHub 私有源码仓库的提交历史等证据链。
- 本仓库的溯源文件可以原样复制/转发用于验证；若有人把清单改到其他域名下并声称原创，其清单无法通过本公钥验证，或与官方站点/本仓库版本不一致。

## 官方声明

官方站点**仅为** `openvirtualstory.cn` 与 `www.openvirtualstory.cn`。其他域名上的相同内容均非官方；请以本仓库、官方站点 `/provenance.json` 与签名验证结果为准。

官方站点声明文字（10 种语言）：

> 本网站内容、设计与程序由筑梦师1874原创；官方站点仅 openvirtualstory.cn 与 www.openvirtualstory.cn，其他域名上的相同内容均非官方，请以本声明及源仓库记录为准。

## 联系方式

- 官方站点：https://openvirtualstory.cn
- 邮箱：2755632196@qq.com
- 版权与使用详见 [COPYRIGHT.md](COPYRIGHT.md)
