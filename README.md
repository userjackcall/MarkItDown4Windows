# MarkItDown4Windows

以 [microsoft/markitdown](https://github.com/microsoft/markitdown) 為基礎，使用 PyInstaller 打包成**不需要安裝 Python** 即可執行的單一 Windows `.exe` 檔案。

## 包含的執行檔

所有檔案在 `dist/` 目錄下：

| 執行檔 | 大小 | 說明 |
|--------|------|------|
| `MarkItDown.exe` | 11 MB | **GUI 管理介面**（建議從這裡開始） |
| `markitdown-pdf.exe` | 56 MB | PDF → Markdown |
| `markitdown-docx.exe` | 56 MB | Word DOCX → Markdown |
| `markitdown-xlsx.exe` | 72 MB | Excel XLSX → Markdown |
| `markitdown-pptx.exe` | 72 MB | PowerPoint PPTX → Markdown |
| `markitdown-html.exe` | 44 MB | HTML → Markdown |
| `markitdown-json.exe` | 44 MB | JSON / TXT / CSV / XML → Markdown |

## 快速開始

### GUI 介面（推薦）

![MarkItDown GUI](PixPin_2026-06-21_16-15-38.png)

雙擊 `MarkItDown.exe`：

1. 按 **Browse...** 選取欲轉檔案
2. 輸出檔名會自動填入（可修改）
3. 按 **Convert**，進度條跑完即完成
4. 轉檔時會有命令視窗跑出來，請勿關閉

### 命令列

```
markitdown-pdf.exe 輸入.pdf -o 輸出.md
markitdown-docx.exe 輸入.docx -o 輸出.md
markitdown-xlsx.exe 輸入.xlsx -o 輸出.md
markitdown-pptx.exe 輸入.pptx -o 輸出.md
markitdown-html.exe 輸入.html -o 輸出.md
markitdown-json.exe 輸入.json -o 輸出.md
```

## 支援格式與引擎

| 原始格式 | 引擎 |
|----------|------|
| PDF | `pdfminer.six` + `pdfplumber`（支援表格偵測） |
| DOCX | `mammoth`（OMML 數學公式轉 LaTeX） |
| XLSX / XLS | `pandas` + `openpyxl` / `xlrd` |
| PPTX | `python-pptx`（支援圖片、圖表、備忘稿） |
| HTML / HTM | `BeautifulSoup` + `markdownify` |
| JSON / JSONL / TXT / CSV / XML | 純文字直接輸出 |

## 系統需求

- Windows 10 / 11（64 位元）
- 不需要安裝 Python 或任何套件

## License

MIT - 原始專案 [microsoft/markitdown](https://github.com/microsoft/markitdown)
