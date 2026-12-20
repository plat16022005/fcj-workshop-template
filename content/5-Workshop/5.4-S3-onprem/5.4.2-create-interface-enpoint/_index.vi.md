---
title: "Chống hack Trận đấu, Cửa hàng, BXH & Nhiệm vụ"
date: 2026-12-20
weight: 2
chapter: false
pre: " <b> 5.4.2. </b> "
---

Vì Unity WebGL chạy trực tiếp trong trình duyệt người chơi, việc tin tưởng số vàng hay trạng thái qua màn do client gửi lên là cực kỳ rủi ro. Phần này trình bày cách **Zombie Slayer** kiểm soát quyền hạn phía server cho trận đấu, hồ sơ, cửa hàng, bảng xếp hạng và lịch Live Ops.

## 1. Xác thực phiên đấu chống gian lận (`MatchFunction`)

Các route cũ cho phép client tự sửa dữ liệu (`POST /profile/gold` và `PATCH /profile/level`) đã được **gỡ bỏ hoàn toàn** khỏi API Gateway và `ProfileFunction` (trả về `HTTP 404` khi kiểm tra).

Thay vào đó, mọi trận đấu đều đi qua luồng hai bước xác thực phía server lưu trên `MatchSessionsTable` (DynamoDB bật **TTL trên thuộc tính `ttl`**, tự xóa sau 1 giờ):

```text
1. Bắt đầu màn chơi  ──► POST /match/start  { level }
                         • Tạo matchId duy nhất trong MatchSessionsTable
                         • Lưu userId, level, startedAt, ttl (+3600s)
                         • Trả về { matchId }

2. Hoàn thành màn    ──► POST /match/finish { matchId, kills, score }
                         • Kiểm tra matchId tồn tại và khớp JWT sub người gọi
                         • Đảm bảo phiên đấu chưa từng được trả thưởng
                         • Kiểm tra thời gian chơi thực tế trên server & đọc cấu hình thưởng từ S3
                         • Server tự tính tiền vàng và mở khóa màn tiếp theo
                         • Đánh dấu phiên đã kết thúc (chống replay attack)
```

{{% notice info %}}
**Không cần dọn rác thủ công:** Bật `TimeToLiveSpecification` trên thuộc tính `ttl` của DynamoDB đảm bảo các phiên chơi bị bỏ dở hoặc mất kết nối tự động biến mất sau 1 giờ mà không tốn dung lượng hay cần cron job dọn dẹp.
{{% /notice %}}

## 2. API Hồ sơ, Cửa hàng, Bảng xếp hạng & Nhiệm vụ

Tất cả các route đều yêu cầu JWT hợp lệ từ Cognito (`Authorization: Bearer <ID_TOKEN>`):

| Dịch vụ / Lambda | Các Route | Cơ chế bảo vệ chính |
|---|---|---|
| `ProfileFunction` | `GET /profile`, `POST /profile`, `POST /profile/upgrade` | Đảm bảo tên người chơi duy nhất qua `UsernamesTable`; server tự trừ vàng khi nâng chỉ số (`ATTACK_PER_POINT=5`, `HP_PER_POINT=20`, `DEFEND_PER_POINT=2`, `GOLD_PER_POINT=20`) |
| `ShopFunction` | `GET /shop/catalog`, `POST /shop/buy-character`, `POST /shop/select-character`, `POST /shop/upgrade-weapon` | Giá bán, kiểm tra sở hữu và số dư do server quyết định |
| `LeaderboardFunction` | `POST /leaderboard/submit`, `GET /leaderboard` | Truy vấn xếp hạng nhanh qua 2 GSI `GlobalScoreIndex` và `WeeklyScoreIndex`, không cần quét toàn bảng |
| `QuestsFunction` | `GET /quests`, `POST /quests/checkin`, `POST /quests/progress`, `POST /quests/claim` | Theo dõi điểm danh hằng ngày, tiến độ và chống nhận thưởng trùng lặp |

## 3. Tự động hóa Live Ops với EventBridge Scheduler

`SchedulerFunction` (`src/scheduler.mjs`) được kích hoạt tự động bởi hai lịch **Amazon EventBridge Scheduler** (`ScheduleV2`) khai báo ngay trong `template.yaml`:

| Tên lịch | Biểu thức Cron (UTC) | Giờ Việt Nam (UTC+7) | Payload | Mục đích |
|---|---|---|---|---|
| `DailyQuestReset` | `cron(0 17 * * ? *)` | `00:00` hằng ngày | `{"task":"daily_reset"}` | Reset chu kỳ nhiệm vụ hằng ngày |
| `WeeklyLeaderboardReward` | `cron(0 17 ? * SUN *)` | `00:00` Thứ Hai | `{"task":"weekly_reward"}` | Phát thưởng vàng Top 3 và đặt lại điểm tuần |

Không cần máy chủ cron EC2 hay thao tác thủ công — các tác vụ Live Ops tự vận hành chính xác mỗi ngày và mỗi tuần.
