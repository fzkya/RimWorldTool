# RimWorld Mod 管理器 1.1.7.10 更新日志

对比版本：上一个版本

- **API Key 不再随更新丢失**
  - DeepSeek API Key 改存到用户数据目录
  - 路径：`%LOCALAPPDATA%\RimWorldTool\secrets\deepseek.key`
  - 覆盖更新、换软件目录都不会丢失
  - 首次运行会自动迁移旧 `config.json` 中的 Key
  - 仍然使用 Windows DPAPI 按当前用户加密保存

- **升级说明**
  - 换 Windows 用户或换电脑时才需要重新填写 Key
  - 旧版本保存的 Key 会自动迁移