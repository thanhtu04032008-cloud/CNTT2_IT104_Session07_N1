| Đo | Trước khi sửa | Sau khi sửa |
| --- | --- | --- |
| Bề rộng main | 960 px | 351 px |
| Bề rộng khung đặt lịch tính đến viền | 1012 px | 351 px |
| Mép phải khung đặt lịch (lề trái của nó cộng bề rộng tính đến viền) so với mép màn hình 390 px | 622 px | -19,5 px |
| Có phải kéo ngang mới đọc hết trang | có | không |
| font-size của h1 ở cỡ Trung bình / cỡ Lớn | 30 px / 30 px | 30 px / 37.5 px |

1. vì sao khung đặt lịch rộng 100% mà vẫn tràn?
Do thiếu box-sizing: border-box và main khóa cứng 960px vượt màn hình 390px

2. vì sao đệm, viền giữ px vẫn ổn khi chữ lớn theo cài đặt?
Cỡ chữ cài đặt chỉ đổi 1rem, còn padding/border px giữ khung gọn, không phình quá cỡ