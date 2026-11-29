# Lộ trình sắp xếp kho ảnh Claw Quest

Kho ảnh được chia theo giai đoạn phát triển, nhưng các file gốc trong `images/` và `images/imported/` vẫn được giữ nguyên để không làm hỏng đường dẫn hiện tại của game.

## Giai đoạn 1 — 01/12/2026 đến 31/12/2026: bản đồ và cảnh quan

Thư mục: `images/stages/2026-12-map/`

Ưu tiên các ảnh nền đảo, ô cỏ/đất, ô nước, bờ biển, cây, đá, nhà và cảnh quan nông trại. Mỗi bộ bản đồ nên thống nhất:

- cùng tỉ lệ ô và hướng nhìn;
- bảng màu đất, nước, cỏ và bờ biển hòa hợp;
- có biến thể ngày, đêm và vùng chưa khám phá;
- tên file theo mẫu `map_<island>_<role>_<variant>.png`.

## Giai đoạn 2 — 01/01/2027 đến 31/01/2027: sinh vật

Thư mục: `images/stages/2027-01-creatures/`

Nhóm này gồm cá, mực, ếch, rùa, cá mập, cá voi, chuột, capybara và các sinh vật khác. Mỗi sinh vật nên có cùng bộ biến thể:

`<creature>_idle.png`, `<creature>_walk.png`, `<creature>_attack.png`, `<creature>_hurt.png`, `<creature>_dead.png`.

Sinh vật biển chỉ được gắn vào khu biển sau khi người chơi đạt cấp 10 và mở khóa biển.

## Giai đoạn 3 — 01/02/2027 đến 28/02/2027: công cụ và vật dụng

Thư mục: `images/stages/2027-02-tools/`

Nhóm này gồm cần câu, súng, rìu, cuốc, xẻng, móc câu, bẫy, ba lô, giáp và vật dụng chế tạo. Tên file nên theo mẫu:

`tool_<name>_<state>.png` hoặc `item_<name>.png`.

## Quy tắc đưa ảnh vào game

1. Đưa ảnh mới vào đúng thư mục giai đoạn trước.
2. Giữ một bản nguồn trong `images/imported/` nếu ảnh còn cần kiểm duyệt.
3. Chỉ đưa ảnh đã thống nhất kích thước, nền trong suốt và bảng màu vào `SPRITE_FILES` hoặc `loadSpriteSafe`.
4. Không đổi tên file đang được game tham chiếu nếu chưa cập nhật đồng thời bản web và bản Android offline.
5. Sau mỗi đợt bổ sung, kiểm tra ảnh bằng `file`, kiểm tra mã bằng `node --check` và chạy test game.

## Trạng thái hiện tại

- Bản đồ/cảnh quan: đã tạo nhóm ưu tiên tháng 12/2026.
- Sinh vật: đã tạo nhóm ưu tiên tháng 01/2027.
- Công cụ/vật dụng: đã tạo nhóm ưu tiên tháng 02/2027.
- Các bản sao trong nhóm giai đoạn là bản tổ chức; file gốc vẫn được giữ lại để tương thích.
