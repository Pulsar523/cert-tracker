# 考照追蹤 Cert Tracker

把每一張證照做成一張**准考證**：倒數考試日期、記錄報名費與讀書進度，
通過的那張蓋上紅色印章。
**▸ [正式版](https://script.google.com/macros/s/AKfycbyRWNGeARovpfVXQfZqGXx8wxg-5BRJOxQTgDmv_tvoUfHnmd6MoqTKsNkzL9cOy_aZdA/exec)**
**▸ [使用說明]([https://pulsar523.github.io/cert-tracker/](https://docs.google.com/document/d/1tW6JDOVrufBUNf-9SrEJP7yPriOYrCeRfxWLxo2Q0LE/edit?usp=sharing))**

**▸ [線上試用（不用註冊、不用登入）](https://pulsar523.github.io/cert-tracker/)**

![考照追蹤介面](preview.png)

---

## 為什麼做這個

求職期間同時準備好幾張證照時，會有一堆散在各處的資訊：
報名截止在哪天、課程什麼時候開始、考試日期、每張多少報名費、書讀到第幾章。
記在備忘錄裡看不出「哪一張最急」，記在試算表裡又懶得打開。

所以做了這個：**打開就是一疊准考證，最急的排在最上面。**

- 票根左邊直接顯示 `D-9`、`D-DAY`、`12天前`，不用心算
- 考試日期過了但狀態還沒更新的，票根會變紅色提醒
- 總報名費自動加總（這筆錢比想像中多）

## 功能

| | |
| --- | --- |
| 六種狀態 | 未開始 → 準備中 → 已報名 → 已應試 → 已通過／未通過，一鍵循環切換 |
| 智慧排序 | 有考期的照倒數排前面，未定日期的居中，已結束的沉到最下面 |
| 倒數票根 | 自動換算成 D-x／D-DAY／已過期 |
| 費用統計 | 總數、進行中、已通過、報名費合計 |
| 備註欄 | 讀書進度、報名資訊、考後心得，點開票券才顯示 |
| 中英切換 | 介面全文雙語，選擇會記在瀏覽器裡 |

## 這個 repo 裡是什麼

**展示版** —— 一個完全獨立的 `index.html`，沒有後端、沒有登入、沒有資料庫。
範例資料寫在檔案裡，任何人打開都能隨意新增、修改、刪除，
資料只存在該分頁的記憶體中，重新整理就回到範例。

```
index.html    整個應用程式（HTML + CSS + JS 都在這一個檔案）
preview.png   社群預覽圖
```

正式版另外部署在 Google Apps Script 上，用 Google 帳號認證、
資料存在使用者自己的 Google 試算表裡。原始碼沒有放在這個 repo。

---

## 架構上的取捨

這個專案真正花時間的不是功能，是**「誰來認人、資料存在誰家」**這兩個問題。
最後做了三個版本，每一個都是為了解決前一個踩到的坑。

### 一、自訂帳號密碼版（初版，最後沒有採用）

Apps Script 部署成「以擁有者身分執行 + 任何人可存取」，
網頁自己做一套帳號系統（加鹽 + SHA-256 雜湊、HMAC 簽章的登入憑證）。

- ✅ 使用者不需要 Google 帳號，也不用通過任何授權畫面
- ❌ 密碼安全性得自己扛，而且所有人的資料都在我的雲端硬碟裡

### 二、Google 登入版（正式版）

改成「以存取者身分執行 + 有 Google 帳戶的任何人」，
用 `Session.getActiveUser().getEmail()` 認人。

- ✅ 不用註冊、不用記密碼，驗證交給 Google
- ✅ 每個人的資料建在**他自己的**雲端硬碟，我看不到
- ❌ 每個新使用者第一次要通過「這個應用程式未經 Google 驗證」的授權畫面

> 這裡有個關鍵限制：部署成「以擁有者身分執行」時，
> `getActiveUser().getEmail()` 會回傳空字串 —— Google 不會把來訪者的身分交給程式。
> 也就是說「用 Google 認人」和「使用者零授權」在 Apps Script 上**無法同時成立**，
> 必須二選一。這是做完第一版才發現的。

### 三、展示版（就是這個 repo）

把作品貼上 LinkedIn 後才發現：**社群 App 的內建瀏覽器不能登入 Google。**
LinkedIn、FB、IG 點連結時開的是自家 WebView，
Google 基於安全政策一律拒絕在這種瀏覽器裡登入，
畫面還會顯示一則會誤導人的「您的瀏覽器不支援 JavaScript」。

所以公開分享用的版本必須**完全不碰 Google 帳號**。
拿掉整個後端之後，它反而變成一個純靜態頁面，
可以直接放 GitHub Pages，在任何內建瀏覽器裡都跑得動。

**最後的分工**：GitHub Pages 放展示版給所有人看，
Apps Script 放正式版給真的要用來記錄的人。

---

## 技術

原生 HTML / CSS / JavaScript，**沒有任何框架、沒有建置流程、沒有相依套件**。
整個應用程式是單一檔案，唯一的外部資源是 Google Fonts。

正式版後端是 Google Apps Script，資料層直接用 Google 試算表。

### 幾個實作細節

- **日期以「今天」為基準計算**：範例資料存的是「距今幾天」而不是固定日期，
  所以不管什麼時候打開，倒數天數都是合理的，不會整排變成「已過期」
- **日期一律存成純文字**：寫入試算表前先 `setNumberFormat('@')`，
  否則 Sheets 會自作主張把 `2026-12-05` 轉成 Date 物件，讀回來就變樣了
- **准考證的視覺**：撕票口用 `border-right: dashed` 加兩個和背景同色的圓形打孔做出來的，
  沒有用圖片

## 設計

紙感底色 + 印刷網點、明體標題配等寬數字、朱紅色印章。
想做出「一疊實體准考證」的感覺，而不是又一個待辦清單 App。

---

## 作者

**闞婂綿 mienmienkan** — [LinkedIn](https://www.linkedin.com/in/%E9%97%9E%E5%A9%82%E7%B6%BFmienmienkan/)

---

<details>
<summary>English</summary>

### Cert Tracker

A certification-tracking tool that turns each exam into an **admission ticket**:
countdown to the exam date, registration fees, study notes, and a red stamp on the ones you pass.

**▸ [Live demo](https://pulsar523.github.io/cert-tracker/)** — no signup, no login, sample data you can freely edit.

Built while job hunting, to answer one question at a glance: *which exam is closest?*

**This repo** contains the demo build: a single self-contained `index.html` with no backend,
no dependencies and no build step. The production build runs on Google Apps Script,
authenticates through Google, and stores each user's data in their own Google Sheet.

**The interesting part** was authentication. Apps Script cannot give you both
"identify users via Google" and "zero authorization prompts" — deploying as the owner
makes `getActiveUser().getEmail()` return an empty string. And once the link went on LinkedIn,
a third constraint appeared: in-app browsers (LinkedIn, Facebook, Instagram) are blocked
from Google sign-in entirely, which is why the public build carries no authentication at all.

Vanilla HTML/CSS/JS. No frameworks.

</details>
