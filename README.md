<div align="center">

<img src="docs/images/sigil.svg" width="112" alt="Logo Sigil">

# Sigil

**Mỗi dấu là một ấn ký.** Bộ gõ tiếng Việt gọn nhẹ cho Windows, hiểu lúc nào bạn gõ chữ, lúc nào bạn gõ lệnh và lúc nào bạn chơi game.

[![Phiên bản](https://img.shields.io/github/v/release/dinhgiaan/Sigil?label=phi%C3%AAn%20b%E1%BA%A3n&color=FF5A36)](https://github.com/dinhgiaan/Sigil/releases/latest)
![Windows 10 và 11](https://img.shields.io/badge/Windows-10%20%7C%2011-1F47C7)

[**Tải SigilVN.exe**](https://github.com/dinhgiaan/Sigil/releases/latest) · [Các bản phát hành](https://github.com/dinhgiaan/Sigil/releases) · [Báo lỗi](https://github.com/dinhgiaan/Sigil/issues)

<img src="docs/images/go-thu.gif" width="820" alt="Gõ Telex trong Sigil ra câu Tôi đang học tiếng Việt">

</div>

## Mục lục

- [Điểm nổi bật](#điểm-nổi-bật)
- [Cài đặt](#cài-đặt)
- [Bắt đầu nhanh](#bắt-đầu-nhanh)
- [Tính năng](#tính-năng)
- [Bảng mã](#bảng-mã)
- [Cập nhật và gỡ bỏ](#cập-nhật-và-gỡ-bỏ)
- [Câu hỏi thường gặp](#câu-hỏi-thường-gặp)
- [Góp ý và đóng góp](#góp-ý-và-đóng-góp)

## Điểm nổi bật

| | |
|---|---|
| **Một file duy nhất** | Chưa tới 1 MB, không cần cài đặt hay thêm phần mềm nào khác. |
| **Nhớ theo từng app** | Zalo có dấu, app khác không dấu. Chuyển cửa sổ là Sigil tự đổi theo. |
| **Yên lặng khi gõ lệnh** | Tự tắt dấu trong cmd, PowerShell và Windows Terminal. |
| **Hiểu game** | Tự tắt dấu khi chơi, có thể bật dấu riêng cho khung chat. |
| **Sửa câu quên bật dấu** | Lỡ gõ `Tooi ddang hocj`? Một phím là thành `Tôi đang học`. |
| **Logo theo ý bạn** | 3 mẫu có sẵn, đổi màu, thêm viền hoặc dùng ảnh riêng. |

## Cài đặt

**Yêu cầu:** Windows 10 hoặc 11, bản 64-bit.

1. Tải [`SigilVN.exe`](https://github.com/dinhgiaan/Sigil/releases/latest) và để vào một thư mục cố định, ví dụ `Documents\Sigil`.
2. Thoát bộ gõ khác nếu đang chạy (UniKey, EVKey, OpenKey…). Hai bộ gõ chạy cùng lúc sẽ làm chữ bị lặp.
3. Mở `SigilVN.exe`. Biểu tượng nằm ở góc phải thanh taskbar, cạnh đồng hồ. Lần sau chỉ cần bấm phím Windows rồi gõ `Sigil`.

> [!NOTE]
> Sigil chưa có chữ ký số nên Windows SmartScreen có thể cảnh báo ở lần mở đầu tiên. Nếu bạn tải file từ đúng trang này, bấm **More info** rồi **Run anyway**.

## Bắt đầu nhanh

| Muốn | Làm |
|---|---|
| Bật hoặc tắt dấu | Bấm `Ctrl` + `Shift`, hoặc bấm biểu tượng Sigil cạnh đồng hồ |
| Lấy lại chữ gốc, ví dụ `lít` về `list` | Bấm `Esc` ngay sau khi gõ |
| Thêm dấu cho câu vừa gõ khi quên bật | Bấm `Ctrl` + `Alt` + `Z`, bấm lần nữa để trở về |
| Mở cài đặt | Bấm chuột phải vào biểu tượng, chọn **Cài đặt** |

Mọi phím tắt đều đổi được trong cài đặt.

<details>
<summary><b>Bảng gõ Telex và VNI</b></summary>

| Kết quả | Telex | VNI |
|---|---|---|
| Sắc, huyền, hỏi, ngã, nặng | `s` `f` `r` `x` `j` | `1` `2` `3` `4` `5` |
| â, ê, ô | `aa` `ee` `oo` | `a6` `e6` `o6` |
| ơ, ư | `ow` `uw` | `o7` `u7` |
| ă | `aw` | `a8` |
| đ | `dd` | `d9` |

</details>

## Tính năng

### Kiểu gõ

Telex, VNI hoặc Telex đơn giản. Từ không đúng vần tiếng Việt như `google`, `background` tự trở về chữ gốc ngay khi đang gõ. Bấm phím dấu lần nữa là bỏ dấu: `tes` ra `té`, `tess` ra `tes`, muốn có `pass` thì bấm `s` ba lần. Từ nào bạn lấy lại hai lần, Sigil sẽ nhớ giúp. Trang này có sẵn bảng phím nào ra chữ nào.

<img src="docs/images/kieu-go.png" width="820" alt="Trang Kiểu gõ">

### Bật và tắt dấu

Phím tắt nào cũng được, bấm vào ô rồi bấm tổ hợp bạn muốn. **Âm thanh 2 chiều** cho lúc bật và lúc tắt mỗi bên một tiếng, tắt đi thì cả hai dùng chung một tiếng. Bạn dùng tiếng có sẵn hoặc file riêng. Mỗi lần chuyển, một thanh nhỏ hiện ở góc phải dưới màn hình rồi tự tắt.

<img src="docs/images/bat-tat.png" width="820" alt="Trang Bật và tắt dấu đang mở danh sách tiếng">

### Theo từng app

Mỗi app có chế độ riêng và được nhớ cho lần sau. Các cửa sổ gõ lệnh mặc định không dấu. Bấm **Thêm app** để tìm và chọn nhiều app một lần. Mỗi app chỉ nằm ở một nơi: thêm vào **Chơi game** thì app rời danh sách này.

<img src="docs/images/theo-app.png" width="820" alt="Trang Theo từng app với Zalo, Word, Telegram và Windows Terminal">

### Chơi game

Khi vào game, dấu tự tắt để phím W, A, S, D, Q, E, R hoạt động bình thường. Game chạy toàn màn hình được nhận ra tự động, game chạy trong cửa sổ thì bạn bấm **Thêm game**. Mỗi game có thể bật thêm **Chat có dấu**: bấm `Enter` mở chat thì có dấu, gửi xong thì tắt.

<img src="docs/images/choi-game.png" width="820" alt="Trang Chơi game">

> [!WARNING]
> Chat có dấu mặc định tắt. Khi bật, Sigil gửi phím vào game và phần chống gian lận có thể thấy việc này. Bạn tự cân nhắc trước khi dùng.

### Logo

Chọn một trong ba logo rồi đổi màu nét chính, điểm nhấn và viền theo ý bạn. Biểu tượng cạnh đồng hồ và logo trong app đổi theo ngay, còn taskbar và Start Menu luôn dùng logo mặc định.

<img src="docs/images/logo.png" width="820" alt="Trang Logo với ba mẫu có sẵn">

### Hướng dẫn trong app

Trang **Giới thiệu** có hướng dẫn nhanh. Phím tắt ghi ở đó luôn là phím bạn đang đặt.

<img src="docs/images/huong-dan.png" width="820" alt="Ngăn Hướng dẫn nhanh mở bên phải trang Giới thiệu">

## Bảng mã

Bảng mã là cách máy tính lưu chữ có dấu. Hầu hết mọi người chỉ cần **Unicode**.

| Bảng mã | Khi nào dùng |
|---|---|
| **Unicode** | Mọi app, trang web và điện thoại hiện nay |
| TCVN3 (ABC) | Sửa văn bản cũ dùng font `.VnTime` |
| VNI Windows | Sửa văn bản cũ dùng font `VNI-Times` |
| Unicode tổ hợp | Chỉ khi một phần mềm yêu cầu |

## Cập nhật và gỡ bỏ

**Cập nhật:** Sigil tự kiểm tra bản mới khi mở. Bạn bấm **Cập nhật ngay**, app tải về, kiểm tra mã SHA-256, thay file cũ rồi mở lại. Cài đặt được giữ nguyên.

<img src="docs/images/gioi-thieu.png" width="820" alt="Trang Giới thiệu với phiên bản đang dùng và nút kiểm tra cập nhật">

**Gỡ bỏ:** tắt **Mở cùng Windows** trong cài đặt, bấm chuột phải vào biểu tượng chọn **Thoát**, rồi xoá `SigilVN.exe`, thư mục `%APPDATA%\Sigil` và lối tắt **Sigil** trong Start Menu.

## Câu hỏi thường gặp

<details>
<summary><b>Gõ trong một app bị lặp hoặc mất chữ?</b></summary>

Mở **Theo từng app**, thêm app đó rồi đổi **Cách gửi chữ** sang **Từng phím** hoặc **Phá gợi ý trước**.

</details>

<details>
<summary><b>Không gõ được dấu trong Task Manager hoặc app chạy quyền Admin?</b></summary>

Windows không cho app thường gửi phím vào app chạy quyền Admin. Mở **Chẩn đoán** rồi bấm **Mở lại với quyền Admin** khi cần.

</details>

<details>
<summary><b>Sigil có dùng mạng không?</b></summary>

Có, để kiểm tra và tải bản cập nhật từ kho GitHub này. Bạn tắt được phần tự kiểm tra trong mục **Giới thiệu**.

</details>

## Góp ý và đóng góp

Sigil đang được phát triển và chưa thử trên nhiều loại máy, nên góp ý của bạn rất có ích.

- **Gặp lỗi hoặc có ý tưởng:** mở một [Issue](https://github.com/dinhgiaan/Sigil/issues), ghi rõ phiên bản Sigil, phiên bản Windows và app bạn đang gõ.
- **Muốn sửa nội dung:** fork kho này rồi gửi Pull Request. Mọi thay đổi đều được chủ kho xem trước khi đưa vào.

Kho này chứa bản phát hành và tài liệu, chưa kèm mã nguồn. Danh sách từ tiếng Anh trong app lấy từ SCOWL, xem [nguồn dữ liệu](docs/nguon-du-lieu.md).

© Đinh Gia Ân
