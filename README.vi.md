# Jini Store

[English](README.md)

Kho phát hành game và app cho máy chơi game cầm tay.

## Retronos: Jini Store

Cho **TrimUI Smart Pro S** và **Anbernic RG SP** chạy Retronos. Mỗi game hoặc app cài từ Jini Store có icon riêng trên kệ Ports, mở thẳng không cần qua cửa hàng.

Tải [Jini-Store-Retronos.zip](https://github.com/tradaonline/jini-games/releases/download/jini-games-v2.0.1/Jini-Store-Retronos.zip), giải nén vào gốc thẻ nhớ (gộp với thư mục `Roms` sẵn có), rồi mở **Ports → Jini Store**. Game và file lưu của Jini Games cũ được chuyển ra Ports ở lần mở đầu tiên.

Jini Store và UR Muse theo giấy phép GPL-3.0, mã nguồn đính kèm trong bản phát hành của từng app.

**Trạng thái:** Bản thử. Cửa hàng đã chạy trên Smart Pro S và RG SP; từng game chưa được thử hết trên máy thật.

## ZyperOS

Retronos được fork từ [ZyperOS](https://zyperos.com/), firmware cũng hỗ trợ TrimUI Smart Pro S. Jini Store hiện chưa mở được trên ZyperOS, vì các gói cài mới chỉ nhận máy chạy Retronos. Hai hệ có nhiều điểm chung nên có thể sẽ hỗ trợ sau.

Cảm ơn Tarik Caramanico và mọi người đứng sau ZyperOS, nền tảng của Retronos. Jini Store là dự án độc lập, không phải phần chính thức của ZyperOS.

## ROM gốc: Jini Games

Cho **TrimUI Smart Pro S (TG5050)** chạy ROM gốc.

Jini Games kèm **2048**. Nút `+` tải game bổ sung qua Wi‑Fi; tải xong có thể chơi offline. Game cài qua Jini dùng thư viện và save riêng, không ghi đè bản cài tay.

### Cài đặt

Tải [Jini-Games-TG5050.zip](https://github.com/tradaonline/jini-games/releases/download/jini-v1.0.0/Jini-Games-TG5050.zip). Giải nén `Apps/jini-games/` vào thư mục `Apps/` trên microSD. Khởi động lại và chọn **Apps → Jini Games**. Nếu cập nhật, giữ nguyên `Apps/jini-games/saves/` và `Apps/jini-games/library/`.

Wi‑Fi và ngày giờ chính xác là điều kiện tải game qua HTTPS. Chơi game đã cài không cần mạng. Không cần sửa firmware.

**Trạng thái:** Bản thử công khai, chưa nghiệm thu đầy đủ trên máy thật.

### Game cài tay

Tải ZIP có hậu tố `-TG5050-standalone.zip` trong [GitHub Releases](https://github.com/tradaonline/jini-games/releases). Chép thư mục game vào `Apps/` trên microSD, không cần Jini Games. Không ghi đè save cũ khi nâng cấp.
