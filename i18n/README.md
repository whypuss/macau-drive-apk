# MACAU DRIVE 多語言（i18n）提案 + 語言包

## 背景

遊戲目前只有繁體中文。Google Play 評論裡已有玩家反映「沒有簡體中文」。
本 PR 提供完整的語言包與接入設計，作者只需把文案抽成 key 即可上線多語言。

## 本 PR 內容

`i18n/` 目錄下四個語言包，鍵為遊戲現有繁體原文，值為譯文：

| 檔案 | 語言 | 條數 |
|---|---|---|
| `zh-CN.json` | 簡體中文 | 2671 |
| `en.json` | English | 2671 |
| `fr.json` | Français | 2671 |
| `ru.json` | Русский | 2671 |

文案由現行 APK（v8.2.3）客戶端抽取，覆蓋 UI、修仙、經濟、裝備、任務、地名等全部模塊。
簡體包由 OpenCC 繁轉簡生成；英/法/俄為人工校對的機器輔助翻譯，術語統一（靈石 = Spirit Stones / Pierres spirituelles / Духовные камни）。
地名使用通用譯名（大三巴 = Ruins of St. Paul's）。

## 接入設計（建議）

1. **語言選擇**：設定面板加語言選項（繁體中文 / 简体中文 / English / Français / Русский），
   存 `localStorage["macau_drive_lang_v1"]`，預設跟隨 `navigator.language`，無匹配回退繁體。
2. **文案查找**：以繁體原文為 key 查語言包，查不到回退原文（零改動兼容現有文案）：
   ```js
   const LANG = localStorage.getItem('macau_drive_lang_v1') || 'zh-TW';
   const PACK = LANG === 'zh-TW' ? null : await fetch(`i18n/${LANG}.json`).then(r => r.json());
   const t = (s) => PACK?.[s] ?? s;
   ```
   之後逐步把 UI 字串包上 `t(...)` 即可，不需要一次性重構全部文案。
3. **動態文案**：模板字串建議改為佔位符形式（如 `靈石 {n}`），翻譯時保留 `{n}`；
   現語言包中數字/百分比/emoji 已原樣保留，可直接對照。
4. **存檔兼容**：語言設定只存本機，不進存檔 bundle，不影響聯機與舊存檔。

## 後續

- 歡迎母語者校對英/法/俄譯文，直接改對應 JSON 即可。
- 新增文案時把繁體原文加進四個語言包（缺失自動回退繁體，不會白屏）。
