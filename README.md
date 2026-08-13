# 徐惠珠人物特寫 — GitHub Pages 發佈包

這個資料夾包含一個自足式網頁 `index.html`（文字與照片都在同一個檔案裡，不需要其他檔案）。

發佈後的網址：**https://kblab2024.github.io/hsu-huichu/**

## 方法一：用 Claude Code 發佈（推薦）

在這個資料夾裡開啟 Claude Code，貼上這段話：

> 請把這個資料夾發佈成 GitHub Pages：用我登入的 GitHub 帳號（kblab2024）建立公開倉庫 hsu-huichu，把檔案 push 上去，開啟 GitHub Pages（Deploy from a branch，main 分支根目錄），完成後告訴我網址並確認網頁打得開。

## 方法二：自己下指令

```bash
git init -b main
git add .
git commit -m "Add 徐惠珠人物特寫"
gh repo create kblab2024/hsu-huichu --public --source=. --push
gh api -X POST repos/kblab2024/hsu-huichu/pages -f "source[branch]=main" -f "source[path]=/"
```

跑完約 1–2 分鐘後，網站就會在 https://kblab2024.github.io/hsu-huichu/ 生效。

## 注意

- 倉庫必須是**公開（public）**的，GitHub Pages 免費方案才能啟用；文章內容與照片會公開在網路上。
- 之後若要更新文章，只要替換 `index.html` 再 commit + push 即可。
