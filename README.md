# LocalTranslator

适用于桌面版 Chrome 和 Microsoft Edge 的翻译扩展。可以对照阅读网页和 PDF，选中文字或悬停翻译段落，也可以翻译播放器已有的字幕。

## 下载 v0.10.17 Beta

**[下载 Chrome / Edge 安装包（ZIP，约 2.61 MB）](https://github.com/Mia-024/LocalTranslator-Releases/releases/download/v0.10.17/LocalTranslator-0.10.17.zip)** · [版本说明](https://github.com/Mia-024/LocalTranslator-Releases/releases/tag/v0.10.17) · [SHA-256 校验文件](https://github.com/Mia-024/LocalTranslator-Releases/releases/download/v0.10.17/LocalTranslator-0.10.17.zip.sha256)

这是公开测试版。请下载 `LocalTranslator-0.10.17.zip`。GitHub 自动生成的 `Source code` 压缩包只含仓库资料，无法安装扩展。

**使用前请准备自己的 Microsoft Azure Translator 资源。** 扩展免费，微软可能按你的定价层和用量收费。翻译时，相关文字会发送给微软。自动翻译默认关闭。[阅读隐私政策](./PRIVACY.md)

## 安装与首次翻译

1. 把 ZIP 解压到一个长期保留的文件夹。打开后应能直接看到 `manifest.json`。
2. 在 Chrome 地址栏输入 `chrome://extensions/`，或在 Edge 输入 `edge://extensions/`。开启「开发者模式」。
3. 点击「加载已解压的扩展程序」或「加载解压缩的扩展」，选择包含 `manifest.json` 的文件夹。将 LocalTranslator 固定到工具栏。
4. 点击工具栏的「译」，填写 Azure 翻译资源的 Key 和 Region。全球（Global）单服务资源可留空 Region。若还没有密钥，点击「确认」右侧的「帮助与支持」查看配置步骤。
5. 点击「确认」会向微软发送一次 `Hello` 试译。连接成功后刷新已打开的网页，点击页面右侧的「译」，选择目标语言并开启需要的功能。

## 更新与反馈

通过 ZIP 安装的版本需要手动更新。请从[所有版本](https://github.com/Mia-024/LocalTranslator-Releases/releases)下载新版，保留原安装路径，用新版解压后的完整内容替换旧文件，再到扩展管理页点击「重新加载」并刷新网页。

遇到问题时，可在「设置 → 帮助与支持 → 意见反馈」预览和复制诊断信息，也可以[提交 GitHub Issue](https://github.com/Mia-024/LocalTranslator-Releases/issues/new)。Issue 公开可见，请勿粘贴密钥、私人原文或带访问令牌的网址。

[隐私政策](./PRIVACY.md) · [下载完整使用指南](https://github.com/Mia-024/LocalTranslator-Releases/releases/download/v0.10.17/README.md) · [下载第三方声明](https://github.com/Mia-024/LocalTranslator-Releases/releases/download/v0.10.17/THIRD-PARTY.md)
