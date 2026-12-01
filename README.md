# DalamudPlugins-TC

FFXIV 繁中服 Dalamud 插件倉庫。

## 加入倉庫

`/xlsettings` → 試驗性功能 → 第三方外掛程式倉庫，貼上下面網址並儲存：

```
https://raw.githubusercontent.com/KiyuM1n/DalamudPlugins-TC/main/repo.json
```

之後在 `/xlplugins` 就能搜尋並安裝。

## 收錄的插件

| 插件 | 說明 | 原始碼 |
|---|---|---|
| FF Logs Uploader (繁中服) | 遊戲內上傳紀錄到 FF Logs | [FFLogsUploaderPlugin-TC](https://github.com/KiyuM1n/FFLogsUploaderPlugin-TC) |
| Ranking Lookup | 右鍵玩家開啟繁中服排行榜頁面 | [RankingLookup](https://github.com/KiyuM1n/RankingLookup) |

## 發布新版本

1. 在插件自己的 repo 把 `latest.zip` 推到 `dist` 分支的 `v<版本>/` 資料夾。
2. 確認 `https://cdn.jsdelivr.net/gh/KiyuM1n/<repo>@dist/v<版本>/latest.zip` 下載得到。
3. 再改這裡 `repo.json` 對應插件的 `AssemblyVersion`、`TestingAssemblyVersion`、三個 `DownloadLink*` 和 `Changelog`。
