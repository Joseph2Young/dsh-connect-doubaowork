# FORK-NOTE — dsh-connect-doubaowork（dsh 0.3.x 最小版号 fork）

这是上游插件 <https://github.com/Joseph2Young/dsh-connect-doubaowork> 的**最小改动 fork**，
唯一目的：让它在运行中的 **DSH 0.3.0-rc.4** 上通过版本校验、能被安装加载。

- 上游仓库：`github:Joseph2Young/dsh-connect-doubaowork`
- 上游基线 commit：`dbfa77bf827ae76011c7e1265c78bf8b2c123e10`（上游 main 的 HEAD）
- 本 fork 的附注标签：`0.8.0-dsh0.3`
- 代码：**一行都没改**。所有 `.js`、`tests/`、`cordis.patch.yml`、`README.md`、`LICENSE` 与上游完全一致。

## 改了什么（只有 package.json 里的三处 + 本文件）

1. `peerDependencies["@deepseek-ai/dsh-llm"]`：`>=0.1.7-rc.1 <0.3.0-0` → `>=0.1.7-rc.1 <0.4.0-0`（只放宽上界，下界不变）
2. `peerDependencies["@deepseek-ai/dsh-llm-pi-ai"]`：`>=0.1.7-rc.1 <0.3.0-0` → `>=0.1.7-rc.1 <0.4.0-0`（只放宽上界，下界不变）
3. `engines` 里新增 `"dsh": ">=0.1.7-rc.1 <0.4.0-0"`（原有的 `"node": "^22.19.0 || >=24.0.0"` 原样保留）

依据 DSH 的版本判定规则：插件若声明了 `engines.dsh`，就以它为准（预发布版本参与匹配，判定按
`semver.satisfies(宿主版本, engines.dsh, { includePrerelease: true })`）；若没声明 `engines.dsh`，
则要求每一个 `@deepseek-ai/dsh*` 的 peerDependencies 范围都命中宿主版本 —— 原来 `<0.3.0-0` 的上界
正是 0.3.0-rc.4 下被跳过的唯一原因。已逐个核对过本插件用到的宿主 API 成员，在 0.3.0-rc.4 上都存在且签名一致。

## 没改的东西（有意保留）

- `version` 仍是 `0.8.0`。DSH 的版本豁免记录按 `包名@版本` 匹配，改 version 会让已有记录对不上；
  本 fork 的更新靠**钉 commit**，不靠版本号。
- `license: "MIT"` 与 `LICENSE` 文件（Copyright (c) 2026 Joseph2Young）**原样保留**，授权声明未改。
- `repository` / `homepage` / `bugs` 字段仍指向上游，便于溯源。

## 后续怎么办

上游一旦发布兼容 DSH 0.3.x 的版本（放宽 peer 上界或补上 `engines.dsh`），
就**换回原仓库** `github:Joseph2Young/dsh-connect-doubaowork`，并删掉这个 fork 的安装记录。
