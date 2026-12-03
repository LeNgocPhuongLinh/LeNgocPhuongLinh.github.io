# N6 Exchange – Demo sàn hoán đổi đa tiền tệ & Market Making trên Stellar

Đề tài 7 – Nhóm 6 (Nguyễn Nguyệt Minh, Lê Ngọc Phương Linh, Trần Tiến Anh)

Trang demo tương tác theo thiết kế giao diện trong slide báo cáo. Chạy hoàn toàn trên trình duyệt với **Stellar Testnet mô phỏng** (giá minh họa, không dùng tiền thật); mỗi bước "Sign" mô phỏng ví Freighter.

**Xem demo:** https://lengocphuonglinh.github.io/

## Các màn hình

| Vai trò | Màn hình | Chức năng |
| --- | --- | --- |
| Trader | Account overview | Tổng giá trị danh mục, số dư, hoạt động gần đây |
| Trader | Exchange | Sổ lệnh thời gian thực, biểu đồ giá, đặt/hủy lệnh Buy/Sell (ManageBuy/SellOffer), khớp lệnh một phần/toàn phần |
| Trader | Quick Swap | Path Payment strict send / strict receive, tìm đường hoán đổi qua tài sản trung gian, giới hạn trượt giá |
| Trader | Portfolio | Số dư đa tiền tệ, mở Trustline, tính XLM reserve tối thiểu |
| Trader / MM | History | Lịch sử lệnh, giao dịch khớp, hoán đổi |
| Market Maker | MM dashboard | Cấu hình spread, số mức giá, khối lượng; bot tự đặt lệnh, cân bằng tồn kho, theo dõi P&L |
| Issuer | Issue assets | Phát hành thêm USD, EUR, GBP, JPY, VND (AUTH_REQUIRED, AUTH_REVOCABLE) |
| Issuer | Approve trustlines | Duyệt / từ chối / thu hồi Trustline (SetTrustLineFlags) |

## Kịch bản demo gợi ý

1. Bấm **Connect Freighter wallet**.
2. **Exchange**: chọn cặp EUR/USD, bấm vào một mức giá trong sổ lệnh rồi đặt lệnh Buy → lệnh khớp ngay hoặc nằm chờ trên sổ.
3. **Quick Swap**: đổi GBP → JPY, xem các đường đi (path) và đường tốt nhất.
4. **Portfolio**: mở Trustline VND → chuyển vai trò **Issuer** → **Approve trustlines** để duyệt.
5. Vai trò **Market Maker**: bấm **Start bot**, quay lại Exchange để thấy lệnh gắn nhãn "MM".

## Chạy trên máy

Chỉ cần mở `index.html` bằng trình duyệt – không cần cài đặt gì.
