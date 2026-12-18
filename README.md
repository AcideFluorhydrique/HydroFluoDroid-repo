# HydroFluoDroid-repo

[HydroFluoDroid](https://github.com/AcideFluorhydrique/HydroFluoDroid) F-Droid 軟體源的鏡像，
用 GitHub Pages 以自訂網域提供。

這裡不放任何 APK，也不需要簽名金鑰：`.github/workflows/mirror.yml` 每小時檢查一次主站，
主站有新的發布時，照主站的 `files.txt` 下載整個軟體源，逐一核對 SHA-256，再部署到這裡的
`fdroid/repo/`。索引由 HydroFluoDroid 的金鑰簽名，客戶端只接受未經改動的副本。

## 設定

1. Settings → Pages → Build and deployment → Source 選 **GitHub Actions**。
2. Actions → Mirror HydroFluoDroid → Run workflow，跑第一次。
3. Settings → Pages → Custom domain 填網域，DNS 加一筆 CNAME 指向 `acidefluorhydrique.github.io`，
   生效後勾選 **Enforce HTTPS**。

鏡像地址是 `https://<網域>/fdroid/repo`，已經列在主倉庫 `fdroid/config.yml` 的 `mirrors:` 裡，
添加了主軟體源的客戶端會自動知道它。

## 即時同步（可選）

在 HydroFluoDroid 倉庫加 secret `MIRROR_DISPATCH_TOKEN`：一個只對本倉庫有
**Contents: Read and write** 權限的 fine-grained token。主倉庫發布完就會通知這裡，
不必等到下一個整點。
