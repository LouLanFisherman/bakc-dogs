# BAKC 宠物狗 · 全量 10000 只（以太坊原版）

Bored Ape Kennel Club（BAKC，以太坊主网 `0xba30e5f9bb24caa003e9f2f0497ad287fdf95623`）全部 10000 只，编号 0–9999。

## 目录

- `jpg/0000.jpg` … `jpg/9999.jpg` —— 512×512 JPG（q88，平均 ~72KB/张，共约 720MB）
- `traits.json` —— 每只的完整属性（Background / Fur / Eyes / Mouth / Head / Neck / Feet / Back），外加 `image_cid` 和按属性稀有度算的 `rarity_score` / `rarity_rank`

## 来源

- 元数据：`ipfs://QmTDcCdt3yb6mZitzWBmQr65AW6Wska295Dg9nbEYpSUDR/<id>`（合约 tokenURI 的 IPFS 前缀）
- 原图：元数据里的 `image` CID，1262×1262 RGBA PNG
- 本仓库的 jpg 是把 1262 PNG 缩到 512 的版本，方便传输；需要 1262 原尺寸 PNG 可再导

## 注意

- 这是 Yuga Labs（Bored Ape Yacht Club 官方）的美术资产，版权归 Yuga Labs。仅作内部参考 / 配对机制研究，不要当成自家原创素材对外发行或宣传。
- `rarity_rank` 是按「各属性出现频率的倒数求和」算的展示用稀有度，跟官方 rarity 工具口径可能略有差异。
