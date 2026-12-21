# RimWorld Mod 管理器 1.1.8.3 更新日志

发布日期：2026-12-21
对比版本：1.1.8.2

## 汉化扫描修复

- 支持扫描 `Common\Languages`（修复 Visible Pants 等 Mod 无法识别）
- 支持扫描 `1.6\Languages`、`1.7\Languages` 和旧版本语言目录
- 支持扫描 `1.7\Assemblies` 等版本子目录中的 DLL
- 修复 Loft Bed、Nice Health Tab、Missile Girl 等版本化 Mod 漏扫
- 修复 Keyed 补丁 XML 格式，改用 RimWorld 标准扁平节点
- 修复游戏不读取 Keyed 中文的问题
- 保持 DefInjected 扁平格式和翻译合并
- 已有 Keyed / DefInjected / IL 翻译不会被新翻译覆盖丢失
- 汉化补丁 loadAfter 自动包含所有启用 Mod

## 安全缓存

- 普通“扫描未汉化”可以使用缓存快速读取
- 缓存指纹包含 Mod、环境、游戏版本、补丁文件状态
- `ChineseFix.xml`、`Translations.json`、DefInjected 时间或数量变化时缓存自动失效
- 一键汉化完成后仍强制重新扫描
- 不会出现翻译完成后仍读旧缓存

## 一键汉化

- 保留全版本、全 DLL 扫描
- 主翻译使用 3 个并行 worker
- 每批最多 16 条 / 2000 字符
- 只接受 Key 匹配且值含中文的翻译
- 技术字符串自动跳过
- 先处理缺失少的 Mod，再处理复杂 Mod
- 自动补译最多 8 轮
- 汉化完成后自动扫描剩余缺失

## 界面

- 汉化检测页搜索框支持名称、packageId、状态、汉化来源实时搜索
