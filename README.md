# magpie-marvis-local

`zhuweiyou/magpie-marvis` v0.7.0（2026-12-16）的本地补丁版：**纯 JS 本地签 uskey**，不需要平台包 / Beacon native。

## 相对上游的改动

- 新增 `src/marvis/local-uskey.mjs`：纯 JS 的 504 字符 uskey 实现
  （来自 facron2004/magpie-marvis，MiraiHub MIT 算法，见 `THIRD-PARTY.md`）。
- `src/marvis/fingerprint.mjs`：`getUskey()` 先走 `mintUskey(qimei, busInfo)`（local-first），
  成功就直接返回；原来的 Beacon SDK 路径保留为兜底。
- `qimei36Of()` 额外从仓库根目录读 `qimei36.txt`。
- `package.json`：包名 `magpie-marvis-local`，去掉只能用于 pnpm workspace 的 optionalDependencies。

## 安装（手动）

```bash
magpie plugin add github:taylorSZSS/magpie-marvis-local
# 或直接用本地文件夹：
magpie plugin add C:\Users\zyb85\Desktop\magpie-marvis-local
```

装好后：设置 → 供应商 → 腾讯 Marvis TENCENT → 添加账号
（用「QQ 登录（粘贴回调地址）」/「微信登录（粘贴回调地址）」，无头也适用）。
`qimei36` 放仓库根 `qimei36.txt`（已带），或设置 `MARVIS_QIMEI36=<36 位 hex>`。

## 来源 / 许可

- 上游：https://github.com/zhuweiyou/magpie-marvis （v0.7.0，2026-12-16）
- uskey 算法：MiraiHub（MIT）；移植自 facron2004/magpie-marvis
- 非官方插件，与腾讯公司无关。
