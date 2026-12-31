# Musebase 歌词匹配纠错包

当播放器识别到了正确的歌，但歌词来自另一个版本时，纠错包可以告诉 Musebase 应该使用哪个歌词来源和编号。

## 订阅 Brick 的匹配包

复制下面这一行，在支持纠错包的 Musebase 预览版中打开「匹配纠错包 → GitHub 订阅」，粘贴链接并点击「添加订阅」。这是公开订阅，令牌栏留空即可。

```text
https://github.com/BrickAZ/musebase-matching/blob/main/packs/brick.json
```

[查看当前匹配包](packs/brick.json) · [直接查看 JSON](https://raw.githubusercontent.com/BrickAZ/musebase-matching/main/packs/brick.json)

订阅后可以手动检查更新，预览版也会定期刷新。下次加载对应录音时生效。包里暂时没有对应记录时，播放器会沿用原来的匹配流程。

## 哪些数据会公开

- 纠错记录包含曲名、歌手、专辑、时长、可用的 Spotify 曲目编号，以及选中的歌词来源、编号和曲目信息。
- 纠错包不包含歌词正文、译文、音频、个人令牌或播放时间。录音室版和现场版可以分别指定匹配。
- 这是公开仓库。上传前请检查要发布的曲目，后续移除记录也可能在提交历史中留下旧版本。

## 匹配规则

本机手动选择和编辑的歌词优先，其次是个人纠错包、启用的订阅包，最后是普通缓存和自动搜索。需要从对应歌词源取回内容时，请在播放器中启用该来源。

正式订阅使用 `main` 分支的 `packs/brick.json`，文件格式为 `musebase.matches` 第 1 版。`preview-check` 分支仅用于验证上传和订阅，包含虚构测试曲目，请勿用作日常订阅。
