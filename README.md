
| Secret | Bắt buộc | Nội dung |
|---|---:|---|
| `TELEGRAM_BOT_TOKEN` | Có | Token từ BotFather |
| `CHAT_ID` | Có | Telegram chat ID được phép dùng bot |
| `SANDBASE_API_KEY` | Có* | API key tạo tại https://www.sandbase.ai/ |
| `TOKENROUTER_API_KEY` | Có* | API key tạo tại https://www.tokenrouter.com/console/token |
| `STATE_REPO` | Có | Repo dữ liệu riêng tư, dạng `ten-github/linh-bot-data` |
| `STATE_REPO_TOKEN` | Có | Token có quyền Contents Read/Write cho repo dữ liệu |
| `OPENROUTER_API_KEY` | Không | Cần cho voice/ảnh; thiếu thì bot chỉ nhắn chữ |
| `STATE_FILE` | Không | Tên file state; để trống dùng `state.json` |
| `SYSTEM_PROMPT` | Không | Prompt nhân vật; để trống dùng mặc định |
| `STYLE_REMINDER` | Không | Lời nhắc phong cách |
| `PROACTIVE_INSTRUCTION` | Không | Chỉ dẫn tin nhắn chủ động |
| `PHOTO_SCENES` | Không | Mỗi dòng một cảnh: `tên \| từ khóa, từ khóa \| hành động VN \| hành động EN \| lời dự phòng` |
| `PHOTO_OUTFITS` | Không | Trang phục, mỗi dòng một lựa chọn |
| `PHOTO_SETTINGS` | Không | Bối cảnh, mỗi dòng một lựa chọn |
| `PHOTO_PROMPT` | Không | Prompt tạo ảnh, giữ `{action}`, `{outfit}`, `{setting}` |
| `PHOTO_CAPTION_PROMPT` | Không | Prompt viết lời kèm ảnh |

`Có*` nghĩa là cần ít nhất một trong hai khóa chat. Nên tạo cả hai để có dự phòng. Nếu chỉ có một khóa, bot tự bỏ nhà cung cấp còn lại.


 Kiểm tra sau khi chạy

Trong Telegram:

- `/start`: kiểm tra phản hồi bot.
- `/llm`: xem model, nhà cung cấp đang tạm dừng và lỗi gần nhất.
- `/media`: xem trạng thái voice/ảnh.
- `/media test`: thử voice và ảnh nếu có OpenRouter key.
- `/voice`: bật/tắt voice.
- `/reset`: xóa lịch sử.

Nếu cả hai nhà cung cấp báo HTTP 401, kiểm tra lại API key. Nếu báo model không tồn tại, đối chiếu tên model trong dashboard của dịch vụ rồi sửa `SANDBASE_MODEL` hoặc `TOKENROUTER_MODEL` trong workflow. Hai endpoint và cách xác thực Bearer đã được kiểm tra bằng request thật với khóa giả; phản hồi 401 JSON là kỳ vọng khi chưa dùng khóa thật.

