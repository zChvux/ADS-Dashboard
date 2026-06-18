# ADS Dashboard

Ứng dụng web quản lý và theo dõi chiến dịch quảng cáo từ nhiều nền tảng (Facebook, Google, TikTok) trong một dashboard tập trung.

## 📋 Tính năng

- **Quản lý tài khoản**: Đăng ký, đăng nhập và quản lý hồ sơ người dùng
- **Dashboard tập trung**: Xem tổng hợp dữ liệu quảng cáo từ nhiều nền tảng
- **Tích hợp đa nền tảng**:
  - Facebook Ads
  - Google Ads
  - TikTok Ads
- **Quản lý Admin**: Giao diện quản trị cho người quản lý hệ thống
- **Tổng hợp dữ liệu**: Tự động tổng hợp và hiển thị dữ liệu từ các nền tảng

## 🚀 Cách cài đặt

### Yêu cầu
- Python 3.7 trở lên
- pip (trình quản lý gói Python)

### Bước 1: Clone hoặc tải xuống project
```bash
cd d:\ADS_Dashboard
```

### Bước 2: Cài đặt các dependencies
```bash
pip install -r requirements.txt
```

### Bước 3: Cấu hình ứng dụng
Chỉnh sửa file `config.py` để thiết lập:
- Cấu hình cơ sở dữ liệu
- Secret key cho phiên làm việc
- Cứu hình kết nối API từ các nền tảng

### Bước 4: Khởi tạo cơ sở dữ liệu
```bash
python app.py
```

## 📁 Cấu trúc Project

```
ADS_Dashboard/
├── app.py                 # File chính của ứng dụng Flask
├── config.py             # Cấu hình ứng dụng
├── database.py           # Cấu hình kết nối cơ sở dữ liệu
├── requirements.txt      # Danh sách các dependencies
├── instance/             # Thư mục chứa dữ liệu instance (SQLite, config cục bộ)
├── routes/               # Các route và API endpoints
│   ├── __init__.py
│   ├── admin.py         # Route quản trị
│   ├── auth.py          # Route xác thực (đăng nhập, đăng ký)
│   ├── dashboard.py     # Route dashboard chính
│   └── platforms.py     # Route quản lý các nền tảng quảng cáo
├── services/            # Logic xử lý và dịch vụ
│   ├── __init__.py
│   ├── data_aggregation.py   # Tổng hợp dữ liệu
│   ├── facebook.py           # Tích hợp Facebook Ads
│   ├── google.py             # Tích hợp Google Ads
│   ├── tiktok.py             # Tích hợp TikTok Ads
│   ├── helpers.py            # Các hàm tiện ích
│   └── mock_data.py          # Dữ liệu giả cho testing
└── templates/           # Template HTML
    ├── admin.html       # Trang quản trị
    ├── dashboard.html   # Trang dashboard
    ├── login.html       # Trang đăng nhập
    └── register.html    # Trang đăng ký
```

## ⚙️ Cấu hình

### config.py
Thiết lập các biến môi trường:
```python
SECRET_KEY = 'your-secret-key'
DATABASE_URL = 'sqlite:///instance/ads_dashboard.db'
```

### database.py
Kết nối và cấu hình cơ sở dữ liệu SQLAlchemy

## 🔑 API Key & Credentials

Để tích hợp các nền tảng quảng cáo, cần cấu hình:

- **Facebook Ads**: Cấp API token từ Meta Developers
- **Google Ads**: Cấp API key từ Google Cloud Console
- **TikTok Ads**: Cấp API token từ TikTok Business

Lưu trữ các credentials an toàn trong biến môi trường hoặc config file.

## 🏃 Chạy ứng dụng

```bash
python app.py
```

Ứng dụng sẽ chạy trên: `http://localhost:5000`

## 📊 Luồng sử dụng

1. **Đăng ký/Đăng nhập**: Tạo tài khoản mới hoặc đăng nhập
2. **Kết nối nền tảng**: Thêm các tài khoản quảng cáo từ Facebook, Google, TikTok
3. **Xem Dashboard**: Theo dõi hiệu suất chiến dịch trong dashboard tập trung
4. **Quản lý**: Cập nhật cấu hình và dữ liệu (chỉ admin)

## 🛠️ Phát triển

### Chạy trong môi trường phát triển
```bash
export FLASK_ENV=development
python app.py
```

### Chạy tests
```bash
pytest
```

## 📝 Ghi chú

- Ứng dụng sử dụng Flask làm framework web
- Dữ liệu được lưu trữ trong cơ sở dữ liệu SQLite (mặc định)
- Hỗ trợ xác thực qua session

## 🐛 Khắc phục sự cố

- **Lỗi import**: Đảm bảo tất cả dependencies trong requirements.txt đã được cài đặt
- **Lỗi cơ sở dữ liệu**: Kiểm tra cấu hình DATABASE_URL trong config.py
- **Lỗi API**: Xác minh credentials và API keys

## 📞 Liên hệ & Hỗ trợ

Nếu gặp vấn đề, vui lòng kiểm tra logs hoặc tạo issue.

## 📄 License

[Thêm thông tin giấy phép ở đây]

---

**Phiên bản**: 1.0.0  
**Cập nhật lần cuối**: 2026-06-18
