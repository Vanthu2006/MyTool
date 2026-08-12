# MyTool Update Website

Bộ website tĩnh dùng cho trang tải xuống và hệ thống cập nhật MyTool.

## File

- `index.html` — trang chính.
- `style.css` — giao diện.
- `version.json` — thông tin phiên bản mới nhất.
- `HUONG_DAN_GITHUB_PAGES.txt` — hướng dẫn đưa website lên GitHub Pages.

## Việc cần sửa trước khi đưa lên mạng

Trong `version.json`, thay:

- `Vanthu2006` bằng username GitHub của bạn.
- `version` bằng phiên bản MyTool hiện tại.
- `download_url` bằng link file tải trực tiếp hoặc link Release.
- `release_url` bằng trang Release.
- `file_size` bằng dung lượng file.
- `sha256` bằng SHA-256 của file cài/ZIP nếu MyTool sẽ xác minh update.

Ví dụ:

```json
{
  "version": "0.9.0",
  "release_date": "2026-08-20",
  "file_size": "145 MB",
  "download_url": "https://github.com/nguyenvana/MyTool/releases/download/v0.9.0/MyTool_v0.9.0.zip",
  "release_url": "https://github.com/nguyenvana/MyTool/releases/tag/v0.9.0",
  "github_url": "https://github.com/nguyenvana/MyTool",
  "mandatory": false,
  "sha256": "HASH_SHA256_CUA_FILE",
  "notes": [
    "Sửa lỗi AI",
    "Cải thiện downloader",
    "Tối ưu render NVENC"
  ]
}
```

## Website MyTool sẽ đọc version.json

Ví dụ URL sau khi bật GitHub Pages:

`https://Vanthu2006.github.io/MyTool/version.json`

MyTool trên Windows sẽ dùng URL này để kiểm tra phiên bản mới.
