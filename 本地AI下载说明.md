# 本地 AI 下载与安装说明

本地 AI 只用于 **RimTalk**，不参与一键汉化和 AI 修复。

汉化和 AI 修复仍然使用 DeepSeek API。

---

## 一、下载内容

GitHub Releases 页面：

https://github.com/fzkya/RimWorldTool/releases

需要下载两类文件：

### 1. 软件本体

```
RimWorldTool1.1.7.10.zip
```

正常解压使用即可。

### 2. 本地 AI 运行包

本地 AI 运行包不再使用压缩包，避免大文件解压损坏。

它由以下文件组成：

```
llama-server-win-x64.zip          运行程序，约 20MB
Qwen2.5-7B-Q4_K_M.gguf.part01     模型分卷 1
Qwen2.5-7B-Q4_K_M.gguf.part02     模型分卷 2
Qwen2.5-7B-Q4_K_M.gguf.part03     模型分卷 3
SHA256.txt                        校验值
```

模型是 **原始 GGUF 文件直接分卷**，没有二次压缩。

因此：

- 不会出现压缩包损坏
- 不需要解压模型
- 只需要把三个分卷按顺序合并

---

## 二、分卷是什么

模型文件总大小：

```
4,683,073,920 字节
```

分成三个等长的原始分卷：

```
part01  1,561,024,640 字节
part02  1,561,024,640 字节
part03  1,561,024,640 字节
```

三个文件必须全部下载。

不能只下载其中一个，也不能改名后单独使用。

---

## 三、合并模型

把三个分卷放在同一个文件夹，打开命令提示符，执行：

```bat
copy /b Qwen2.5-7B-Q4_K_M.gguf.part01+Qwen2.5-7B-Q4_K_M.gguf.part02+Qwen2.5-7B-Q4_K_M.gguf.part03 Qwen2.5-7B-Q4_K_M.gguf
```

合并后得到：

```
Qwen2.5-7B-Q4_K_M.gguf
```

---

## 四、校验

执行：

```bat
certutil -hashfile Qwen2.5-7B-Q4_K_M.gguf SHA256
```

正确结果：

```
da9272f09cd51d27aaadf37c1a2a3e079763682688aa1601d7406062b0caa5aa
```

如果一致，说明分卷完整、没有损坏。

---

## 五、放置文件

解压：

```
llama-server-win-x64.zip
```

把 `llama-server.exe` 和所有 DLL 放到：

```
offline7b\bin\
```

把合并后的模型放到：

```
offline7b\models\Qwen2.5-7B-Q4_K_M.gguf
```

目录应为：

```
offline7b\
  bin\
    llama-server.exe
    ggml-*.dll
    libllama*.dll
  models\
    Qwen2.5-7B-Q4_K_M.gguf
  启动本地AI.bat
```

---

## 六、启动

双击：

```
启动本地AI.bat
```

默认参数：

```
上下文：8192
端口：12345
地址：127.0.0.1
```

启动后不要关闭命令行窗口。

---

## 七、RimTalk 设置

Provider 选择：

```
Custom / OpenAI Compatible
```

Base URL：

```
http://127.0.0.1:12345/v1
```

Model：

```
Qwen2.5-7B-Q4_K_M.gguf
```

API Key 留空或随便填。

点 Verify / Fetch Models，选择模型后保存。

---

## 八、常见问题

### 分卷合并后哈希不一致

重新下载错误的分卷，不要用浏览器改名。

### 端口被占用

把启动脚本里的 `12345` 改成其他端口，并同步修改 RimTalk 地址。

### 内存不足

8K 上下文建议至少 12GB 内存。

内存不足时把 `--ctx-size 8192` 改成 `4096`。

### 本地 AI 是否影响汉化

不影响。

本地 AI 只给 RimTalk 使用。

---

## 九、GitHub 上为什么是分卷

GitHub Release 单个文件限制约 2GB。

4.68GB 的模型不能作为一个文件上传，所以拆成三个小于 2GB 的原始分卷。

分卷不是压缩包，合并后就是完整 GGUF。
