# RimWorld Mod 管理器 1.1.7.8 更新日志

对比版本：上一个版本

- **修复不存在磁盘导致的启动失败**
  - 环境配置中保存 G 盘等不存在的路径时不再闪退
  - `Join-Path` 改为 `[IO.Path]::Combine`
  - 游戏目录、创意工坊目录、环境路径全部使用安全拼接
  - 路径无效时继续扫描其它 Steam 库

- **建议**
  - 如果旧版仍报 G 盘错误，可先删除
    `%LOCALAPPDATA%\RimWorldTool\environments.json`
    再重新指定游戏目录