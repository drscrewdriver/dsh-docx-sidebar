# Changelog — dsh-docx-sidebar

## 0.3.3 (2026-12-29)

**0.4.0-rc.1 认证闸声明面更新（`<0.5.0-0`）。**

- `engines.dsh`、`dsh.plugin.json` 与 `@deepseek-ai/dsh-client-locale` peer 上界从 `<0.4.0-0` 抬到 `<0.5.0-0`；无业务代码改动。
- 顺延 2026-10-01 停维说明：本插件不再单独维护，本次仅为 0.4.0 线加载闸放行的声明面更新。

## 0.3.2 (2026-12-13)

**三个 0.3 换血面全清，声明抬到 0.3.0-rc.1。**

- 三问实测：无 useAnchoredPosition 命中、无包根 / /client 导入、无 Session 构造 / exec.parent / sessionActivities 命中。
- engines.dsh、client-locale 等 peer 与 dsh.plugin.json 各 1 处抬到 <0.4.0-0。

## 0.3.1

- 设置面新增 star 快车道行（单源 _tools/star-row 生成，10 语；GitHub 单色图标 + 仓库直达链接 + 一句工程话术，整行可点，无弹窗无打断）。
- 发布后顺带修正 latest 线标签滞留（0.2.0→本版）。

## 2026-10-01 — ⛔ 停维（最终交付）

### Deprecated

- **项目停止维护**：DSH 宿主较新版本已内置 office 文档的侧栏预览，本插件不再单独维护、不再发版（含 npm），不参与后续宿主版本线适配。已发布版本仍可安装使用；0.1.x 宿主请使用冻结分支 `compat/0.1.7` / `compat/0.1.5` 的对应版本。

### Added

- i18n 收尾（最终交付）：运行时词典补齐至 9 语言（新增 fr/de/it/ru/es/ja/ko，共 zh/en/ja/ko/fr/de/it/ru/es），词典注册加 try/catch 硬化；`lib/` 产物同步重建。
- 新增 `locale/*.json` 九语言插件元数据（`meta.title` / `meta.description`），`package.json` 增加 `./locale/*.json` exports 与 `locale` files 声明。

## 0.3.0 — 2026-09-29

### Changed

- **宿主线换代到 DSH 0.2.0**（`main`，自 `compat/0.2.0` 升格）：`engines.dsh` 与 `@deepseek-ai/dsh-client-locale` peer 从 `>=0.1.5-rc.1 <0.2.0-0` 换到 `>=0.2.0-rc.1 <0.2.1-0`（rc 窗口锁线，0.2.1 起重新评估）。纯元数据适配——消费面全部是 `ctx.get(...)` 纯 caller（自带本地接口定义），0.2.0-rc.1 对 0.1.7 插件 API 完全兼容，零代码修改。0.1.x 线（0.1.5/0.1.7）由冻结分支 `compat/0.1.7` / `compat/0.1.5`（≤0.2.0）继续服务。
- 依赖树按新线刷新，lockfile 重新生成；`dsh.plugin.json` 的 version/engines 与 `package.json` 同步拉齐。

### 文档（2026-09-29 — 未重新发版）

- 分支结构归位：`main` 升格为 0.2.0 线（自 `compat/0.2.0`）；0.1.x 宿主线由冻结分支 `compat/0.1.7` / `compat/0.1.5` 服务。npm 映射不变：`dsh-0.2.0` → 本线，`dsh-0.1.7` / `dsh-0.1.5` → 0.1.x 线。
- 安装（本线）：`dsh plugin --profile <profile> add dsh-docx-sidebar@dsh-0.2.0`。
- README 增补德/法/俄/西/意五语安装与兼容性速览。

## 0.2.0 — 2026-09-23

按侧栏宽度自适应：阅读视图随面板宽度等比缩放，带上下限。

### Added

- **宽度自适应缩放**（`src/client/scale.ts` + `useReaderScale.ts`）：由容器宽度推出一个比例系数，写进 CSS 变量 `--reader-scale`，根字号 `13px × scale`，正文全部改用 `em` 因此随它缩放。基准宽度 **360px 时比例恰为 1**（正常宽度下视觉与 0.1.0 完全一致），下限 **0.9**、上限 **1.15**。
- **缩放只作用于文档内容**：标题、段落、列表、代码、备注、表格与图片说明随比例缩放；**信息条、熔断横幅、加载/空态保持固定字号** —— 拖分隔条时界面文字跟着变会像故障，而不是像自适应。
- **比例量化到两位小数**：拖动分隔条只会在 0.01 的台阶上生效，避免每像素重排。
- **不可测量宽度回退到 1**：0 / 负数 / NaN / Infinity（首帧或异常上报）一律按基准渲染，而不是取极端值 —— 否则打开瞬间会闪一下极小字号。
- **缩进改用 `em`**：项目符号缩进 `INDENT_EM = 1.08em`，在比例 1 时等于原来的 14px。
- **表格单元格上限 320px → 24.6em**：窄面板里单元格跟着变窄，而不是逼出横向滚动条。

### Changed

- 图片仍按文档声明尺寸显示、仅以面板宽度封顶：把位图放大到超过其原始尺寸去追字号，只会更糊，谈不上更还原。

### Tests

- 新增 5 项断言（共 19）：基准宽度比例恒为 1、上下限与单调性、不可测量宽度回退、两位小数量化、缩进比例与 14px 对齐。

### Packaging

- **首个 npm 发布**：`dsh-docx-sidebar@0.2.0`，dist-tags `latest` + `dsh-0.1.5`；38 files / 75.8 kB，tarball shasum `1060a5e8bc35e0629cbd59b62d71620bfc5790b0`。
- 声明 **`repository`** 指回 `drscrewdriver/dsh-docx-sidebar`。收录列表只在已发布包指回仓库时才把 npm 包与仓库关联。
- **补齐被声明却不存在的脚本**：`publish-npm.ps1` 与 `migrate-profile.ps1` 从同族仓库恢复（前者逐字节相同、本身不含包名，取名与版本都读 package.json）；`fixtures` 与 `report` 在本仓库没有对应实现，悬空声明已删除。

## 0.1.0 — 2026-09-22

首个版本：`.docx` 阅读视图（非版式还原），零运行时依赖。

### Added

- **文档预览器**（`registerFileViewer`，`exts: ['docx','docm']`，`fetchStrategy: 'custom'`）：从宿主 `/sidebar/file` 路由取归档字节，工作区路径围栏留在宿主侧。
- **解析**（`src/client/docx.ts`）：标题层级由 `styles.xml` 的样式**名称**决定（`heading N`），`w:outlineLvl` 兜底，id 尾数字不再误判（`List1` 不是标题）；段落与行内格式（粗/斜/下划线/等宽/`w:tab`/`w:br`）；`w:numPr`+`w:ilvl` → 列表缩进；`w:tbl` → 真表格（单元格不再重复成段）；页眉/页脚 → 带标签的 note 块。
- **图片**：从归档取出字节 → `blob:` URL（内联图在 zip 内，没有宿主路由可指），卸载/切换时 `revokeObjectURL` 回收；EMF/WMF/TIFF 等不可渲染格式 → 标注占位，不静默留空。
- **七道熔断**：归档大小 / 累计解压 / 单部件（三道容器闸门）+ 块数 / 单块文本 / 图片张数 / 单张图片。图片体积在目录里就超限时**不解压直接跳过**。
- **每个维度最多一条警告**：breaker 内部按 reason 建 Map，结构性防重（兄弟插件曾出现同维度双警告）。
- **测试**：14 项断言，夹具为现场构造的真实 docx zip（CRC32 + 中央目录 + 真 PNG），覆盖解析路径、五道闸门与 zh/en 占位符完整性；退出码 0/1。

### Notes

- 刻意不做：分页/页边距、字体与字号还原、浮动与锚定对象、分栏、修订痕迹、批注、编号序列重建、公式排版。界面顶部标注「阅读视图 —— 非版式还原」。
- 与 `dsh-opensheet-sidebar`（表格域）互不 import：插件自包含；共享代码待第三个使用者出现后再抽。
