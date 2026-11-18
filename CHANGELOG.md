## [0.6.3] - 2026-11-17

### Changed

- 桌面已从 0.2.1 线升级到 `0.2.2-rc.3`（nightly），冒烟通过后补声明：`dshReleases["0.2.2-rc.3"] = "compatible"`，`engines.dsh` 维持 `>=0.1.0-rc.6 <0.3.0`。
- 0.2.2 线的 cordis 4.1 / schemastery 3.19 / loader 1.1.0 实测兼容：274 个技能在本机宿主正常挂载，provider 协议（`registerProvider` + `list`/`get`）未变，无代码改动。
- `dsh.plugin.json` 版本号同步到 0.6.3。
- 0.2.2-rc.1 / rc.2 未单独声明（未在对应构建上冒烟）。

## [0.6.2] - 2026-11-05

### Changed

- 声明对齐 DSH 0.2.1 线：`engines.dsh` 由 `>=0.1.0-rc.6` 收紧为 `>=0.1.0-rc.6 <0.3.0`。
- `dshReleases` 补 `0.2.0-rc.1` / `0.2.1-rc.2` / `0.2.1-rc.3` / `0.2.1-rc.4` / `0.2.1-rc.5`（均 `compatible`）；此前未发布的同批声明改动一并在本版纳入。
- `dsh.plugin.json` 的 `engines.dsh` 同步补上限，版本号与 `package.json` 对齐。
- 0.2.2-rc.1 暂不声明：该线 cordis 4.0 → 4.1、schemastery 3.18 → 3.19，待桌面升级后冒烟再补。

## [0.6.0] - 2026-09-11

### Changed

- **破坏性改名：`design-system` → `frontend-design-system`**。原因：本机 `~/.agents/skills`（游戏工作室工作流包，304 技能）中同名 `design-system` 是该包的**枢纽技能**（被 ≥11 个技能用 `/design-system [system-name]` 反引用，作为 GDD 编写入口）。技能装配是**跨层时近层整层覆盖、不比 rank**，因此 ECC 的这份通用前端技能被长期静默遮蔽、**在本机不可达**（`skill_inventory` 取证：`custom/dsh-ecc` 274 候选 → 273 生效）。
  改名后两侧都可达：游戏侧保留 `design-system`，通用侧以 `frontend-design-system` 生效。同步更新：`skills/design-system/SKILL.md`（frontmatter `name` + 标题 + 3 处调用示例）、`dsh.plugin.json` 的 `contributes.skills`、包内交叉引用（`accessibility` / `frontend-a11y` / `product-lens`）、`scripts/verify-provider.mjs` 的期望名单、README 的技能表。
  消费方注意：引用旧名 `design-system` 的地方需改为 `frontend-design-system`。

## [0.5.5] - 2026-09-10

### Changed

- **更正 `lib/index.js` 头部注释的身份残留**：原注释误写为 `mattpocock-skills-dsh` / `Matt Pocock's skills`（provider 实现移植自该包），现更正为 `dsh-ecc-skills` 与上游 `affaan-m/ECC`；`mattpocock` / `matt-pocock` 字样归零。仅注释层改动，无行为变更。
## [0.5.4] - 2026-09-10

### Fixed

- **5 个技能 frontmatter `name` 与目录名漂移**：`pubmed-database` / `uspto-database` / `gget` / `literature-review` / `scholar-evaluation` 改为与目录同名——`scientific-db-pubmed-database` / `scientific-db-uspto-database` / `scientific-pkg-gget` / `scientific-thinking-literature-review` / `scientific-thinking-scholar-evaluation`（技能正文与目录均未改动）；`dsh.plugin.json` 的 `contributes.skills` 同步为同一集合，消除"声明名 ↔ 目录名"不一致导致的注册/引用错配。

### Changed

- `dsh.compatibility.dshReleases` 由 17 键补至 20 键：新增 `0.1.5-alpha.2` / `0.1.5-rc.1` / `0.1.5-rc.2`（均 `compatible`），适配 0.1.5 线宿主；`engines.dsh` 维持 `>=0.1.0-rc.6`。
- README 的"支持的 DSH 版本"由 `>=0.1.0-rc.8` 更正为 `>=0.1.0-rc.6`（与 manifest 一致）。

> 0.5.2 / 0.5.3 未在本文件留条目，本次一并记录当前状态。

## [0.5.1] - 2026-09-02

### Fixed

- 补齐 skill-stocktake 引用的 scripts/ 附件(scan.sh / quick-diff.sh / save-results.sh)——
  SKILL.md 自 0.5.0 起引用这三个脚本但未随包分发,技能实际不可用;
  同步 ito-compute / nasiko-control-plane 的 agents/openai.yaml(上游 ECC ca185ef5, 2026-08-31)。
## [0.5.0] - 2026-08-26

### Added

- 移植上游新增的 `tasteforge-video` 技能(affaan-m/ECC 2026-08-18 提交 9c45004):
  可复现的 taste 驱动视频工作流——风格访谈 → style pack → 校验 → 应用 → 可编辑
  EDL/FCPXML 导出。累计 273 → **274** 技能;274/274 提供者测试通过。

## [0.4.1] - 2026-08-17

### Fixed

- cordis.patch.yml 的 name 从旧名 dsh-ecc 改为 dsh-ecc-skills(与 package.json 一致)——此前发布的 0.4.0 安装后会因加载器找不到包而崩溃。

# Changelog

## [0.4.0] - 2026-08-16

### Added

- **收官批:135 个垂直领域技能**(医疗/家庭网络/科学/金融/设计内容/网络运维/
  供应链/营销/研究与数据等),见 README v0.4.0 清单。
- 累计 **273/285(95.8%)**;零 harness 引用;273/273 提供者测试通过。
- 注:5 个 `scientific-*` 目录的 frontmatter `name` 不带前缀(pubmed-database 等),
  以 frontmatter 为准。

## [0.3.0] - 2026-08-16

### Added

- 50 个编排/自动化/运维技能(orch-* 六件套、council/dev-team/team-*、e2e-testing、
  browser-qa、repo-scan、autonomous-loops、benchmark 系列、context/token/cost 预算、
  canary-watch、production-audit 等),见 README v0.3.0 清单。
- 零 harness 引用,无需适配;138/138 提供者测试通过。

## [0.2.0] - 2026-08-16

### Added

- 68 个模式类技能(前端/后端框架/语言模式/数据与架构),见 README v0.2.0 清单。
- 批量复制自 ECC 上游,零 harness 引用,无需适配;88/88 提供者测试通过。

## [0.1.0] - 2026-08-16

### Added

- ECC 首批 20 个技能(工程方法论 / Agent 系统 / 工程基础 / 模式与数据 / 研究优化)。
- Cordis bundle 插件(`cordis.patch.yml` + `lib/index.js`,零运行时依赖,原生解析折叠 YAML)。
- 适配:2 处命令引用改为 DSH 裸名(`/bug-check`、`/prompt-optimize`)。
- CI + npm 自动发布工作流;`npm run verify` 冒烟测试。

### License

MIT;技能内容 © Affaan Mustafa([ECC](https://github.com/affaan-m/ECC)),DSH 移植 © dsh-ecc contributors。

