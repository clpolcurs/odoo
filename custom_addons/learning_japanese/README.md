# Learning Japanese — API v1

Addon có thêm REST API `/api/lj/v1` cho hai bên dùng:

- **lj-mcp**: Claude đọc và sửa nội dung qua MCP (công cụ này không còn ở repo này).
- **NihonGo**: đồng bộ một chiều nội dung đã xuất bản (change feed + snapshot), chỉ đọc.

Hợp đồng đầy đủ nằm ở [`static/api/openapi.yaml`](static/api/openapi.yaml).

## Có gì mới trong module

| Phần | Ghi chú |
| --- | --- |
| Cờ **Xuất bản NihonGo** trên Giáo trình | Mặc định tắt. Chỉ bài và từ vựng thuộc giáo trình đã bật cờ mới lên NihonGo. |
| **Mẫu khớp ngữ pháp** trên bài Grammar | Mỗi dòng một mẫu ở dạng từ điển (`ようとする`, `とする`). |
| Tab **Ghi đè ngữ pháp** trên bài đọc/nghe | Ghim hoặc ẩn một điểm ngữ pháp cho riêng bài đó. |
| Bảng `lj_change_log` | Outbox của change feed, ghi cùng transaction với thay đổi; cron xóa sự kiện quá 90 ngày. |
| **Nhật ký ghi qua API** | Trước/sau của mọi thao tác ghi qua API (Settings → Nhật ký ghi qua API). |
| **Nghĩa tiếng Anh**, **Nghĩa tiếng Trung** trên Từ vựng | Trường `english`, `chinese`; API `meaning_en`, `meaning_zh`. |
| **Description (tiếng Anh)**, **Description (tiếng Trung)** trên bài Grammar | Nghĩa ngắn của điểm ngữ pháp bằng tiếng Anh, tiếng Trung, cạnh Description tiếng Việt; trường và API `description_en`, `description_zh`. Còn trống thì không tính vào `version`, nên bài chưa có không đổi version (NihonGo ADR-104). |
| **Mốc thời gian của audio** trên bài nghe | Trường JSON `audio_cues`: câu nào của bài được audio đọc từ ms nào tới ms nào, kèm sha1 của file audio. Ghi bằng `PUT /comprehensives/{id}/audio-cues` (`tools/lj-audio-cues` đề xuất); NihonGo dùng để tô câu đang đọc. Không hiện trên form. |
| **Thứ tự trong bài học** | Trường số `sequence` của bài: NihonGo xếp các bài của một bài học theo số này, từ nhỏ tới lớn, rồi theo id (NihonGo ADR-101). 0 là chưa đặt, khi đó NihonGo xếp theo id như trước. Ghi bằng API v1 (`sequence` của `POST`/`PATCH /comprehensives`); bộ đề NihonGo JLPT đặt theo thứ tự của đề thật (`tools/lj-jlpt` của NihonGo). Hiện trên form, cạnh bài học. |
| **Câu hỏi và đáp án** của bài trong bộ đề | Trường JSON `questions`: các câu của bài theo thứ tự, mỗi câu có số, số phương án (3 hay 4), đáp án, phương án có in trong bài không, và giải thích tiếng Việt, tiếng Anh, tiếng Trung. NihonGo dùng cho chế độ làm đề (NihonGo ADR-102). Ghi bằng API v1 (`questions` của `POST`/`PATCH /comprehensives`, `null` để bỏ); `tools/lj-jlpt` của NihonGo ghi từ nguồn của bộ đề. Không hiện trên form, không có trong bản tóm tắt của danh sách. |
| Quyền | Hai nhóm sẵn có được ghi vào CSV: *Learning Japanese Read Only* (đọc), *Learning Japanese Admin* (đọc + ghi). |

## Cài lên server

1. Sao lưu database, rồi nâng cấp module:
   ```bash
   ./odoo-bin -c /etc/odoo/odoo.conf -d <database> -u learning_japanese --stop-after-init
   ```
   Cần PostgreSQL 13 trở lên (Odoo 19 cũng yêu cầu như vậy).
2. Tạo 2 user kỹ thuật (Settings → Users):
   - `claude-mcp`: nhóm **Learning Japanese Admin** (dùng cho MCP, được ghi).
   - `nihongo-sync`: nhóm **Learning Japanese Read Only** (dùng cho NihonGo, chỉ đọc).
3. Tạo API key cho từng user. Odoo 19 chỉ cho mỗi user tự tạo key của mình, tối đa 90 ngày
   (đăng nhập bằng user đó → Preferences → Account Security → New API Key).
   Muốn key dài hạn hơn, tạo bằng Odoo shell (key không hết hạn, chỉ hiện một lần):
   ```bash
   ./odoo-bin shell -c /etc/odoo/odoo.conf -d <database>
   ```
   ```python
   user = env["res.users"].search([("login", "=", "nihongo-sync")])
   print(env["res.users.apikeys"].with_user(user).sudo()._generate(None, "nihongo-sync", None))
   env.cr.commit()
   ```
4. Thử nhanh:
   ```bash
   curl -H "Authorization: Bearer $LJ_API_KEY" https://oht-t4-hcet.com/api/lj/v1/meta
   ```
5. Nên đặt giới hạn tốc độ cho `/api/lj/` ở nginx.

## Quy ước chính

- JSON `snake_case`, thời gian ISO-8601 UTC, lỗi dạng `application/problem+json` có trường `code`.
- Mỗi bản ghi có `version` (hash nội dung). `PATCH`/`DELETE` phải gửi `If-Match: "<version>"`;
  sai version trả `412` kèm `current_version`, thiếu header trả `428`.
- Markup giữ đúng quy ước cũ: `<<漢字 - よみ>>` cho cách đọc, `{{...}}` cho bản dịch tiếng Việt.
  Bản dịch tiếng Anh và tiếng Trung đứng cạnh nó, có tiền tố ngôn ngữ: `{{en: ...}}`, `{{zh: ...}}`
  (ví dụ `日本語の文。<br>{{Câu tiếng Việt.}}<br>{{en: The English sentence.}}<br>{{zh: 中文句子。}}`).
  Odoo đối xử với cả ba như nhau: tab Nội dung bỏ đi, tab Chú thích kanji giữ lại.
  API trả và nhận marker ở dạng chưa escape; sửa markup qua API được chuyển đổi lại y như khi gõ trong Odoo.
- Server không bao giờ tự tải file từ URL; muốn gắn audio từ URL thì client (lj-mcp) tải về rồi `PUT` file.
- Ảnh trong bài: `POST /comprehensives/{id}/images` nhận file PNG, JPEG, WebP hay GIF (tối đa 5 MiB, không nhận SVG),
  gắn vào bài như trình soạn thảo của Odoo, rồi trả thẻ `<img … data-attachment-id="…">`. Ảnh chỉ hiện khi markup có
  thẻ đó: client đặt `html` vào markup bằng `PATCH`. `GET /attachments/{id}` chỉ phục vụ ảnh mà markup của một bài trỏ
  tới.
- Mốc thời gian của audio gắn với file audio qua `audio_sha1`: `PUT .../audio-cues` từ chối (`409`) mốc làm cho file
  khác file bài đang có. Thay file audio thì mốc cũ vẫn nằm đó nhưng NihonGo bỏ qua; chạy lại công cụ tính mốc audio.
  `audio_cues` rỗng không tính vào `version`, nên thêm trường này không đổi version của bài nào.
- Change feed: `GET /changes?after=<cursor>`; con trỏ có dạng `<txid>-<seq>` và chỉ trả sự kiện của
  transaction đã kết thúc, nên không bỏ sót khi nhiều transaction commit lệch thứ tự.

## Chạy test

```bash
./odoo-bin -c <config> -d <database thử> -u learning_japanese --test-tags /learning_japanese --stop-after-init
```
