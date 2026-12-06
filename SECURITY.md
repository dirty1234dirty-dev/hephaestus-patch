# 安全性政策 · Security Policy

## 支援範圍

這個倉庫是 Agent Skill 文件與提示詞包，不含伺服器或可執行服務。仍請回報：

- 提示詞注入導致資料外洩、越權操作或繞過品質門檻。
- 誘導 Agent 執行危險命令、讀取敏感檔案或外傳內容。
- 文件中的惡意連結、偽造安裝指令或供應鏈風險。
- 倉庫中意外提交的金鑰、token、個資或內部路徑。

## 如何回報

**請不要開公開 Issue。** 請使用以下任一私下管道：

1. GitHub 的 **Security → Report a vulnerability**（若倉庫已啟用私人漏洞回報）。
2. [OLITHM 官方支援入口](https://www.olithm.com/support)，主旨請註明 `SECURITY` 與倉庫名稱 `hephaestus-patch`。

回報時請附上：

- 影響範圍與受影響版本。
- 重現步驟或概念驗證（請避免實際破壞資料）。
- 預期與實際結果。
- 你希望如何被致謝（可匿名）。

## 回應流程

- 我們會盡量在 3 個工作天內確認收到回報。
- 需要更多資訊時，會透過私下管道聯絡。
- 修復與公告時程依嚴重度、影響範圍與使用者風險決定。
- 在修復發布前，請給我們合理的時間，不要公開利用細節。

## 安全使用建議

- 不要把 API Key、token 或個資貼進 Issue、Prompt 或截圖。
- 只從官方 Release 或官網下載產品。
- 安裝第三方技能前，先閱讀 `SKILL.md` 與相關文件。
- 對 Agent 產生的命令與檔案操作保持審查。

## English summary

Do not open a public issue for security problems. Report privately through GitHub's private vulnerability reporting or <https://www.olithm.com/support> with `SECURITY` and `hephaestus-patch` in the subject. Include impact, affected versions, reproduction steps, and expected versus actual behavior. We aim to acknowledge reports within three business days and will coordinate disclosure after a fix is available.
