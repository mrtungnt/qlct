# Dịch vụ đám mây nào hợp với ứng dụng một người dùng?

Nghiên cứu cho issue [#3](https://github.com/mrtungnt/qlct/issues/3). Giá và giới hạn được đọc từ trang chính thức ngày 2026-12-22. Không đăng ký dịch vụ hay chạy thử gì.

**Cách đọc:** câu có liên kết là điều nguồn chính thức nói. Câu ghi *(suy luận)* là đánh giá của người viết. Mục "Chưa kiểm chứng được" liệt kê những gì còn thiếu bằng chứng.

## Kết luận ngắn

1. **Cloudflare Workers + D1 + Access** hợp nhất với tiêu chí ít bảo trì. Một nhà cung cấp lo cả chạy ứng dụng, dữ liệu và đăng nhập; gói miễn phí tự khôi phục được về bất kỳ phút nào trong 7 ngày; xuất ra SQL.
2. **Firebase** là phương án dự phòng mạnh nhất, nhất là nếu ghi khi mất mạng trở thành yêu cầu. Đổi lại, mức phụ thuộc cao nhất và gói miễn phí không có sao lưu hay công cụ xuất dữ liệu.
3. **Neon + Vercel**, rồi **Supabase + một host web tĩnh**, hợp nếu muốn PostgreSQL.
4. **PocketBase trên máy chủ nhỏ** và **Turso** kém hợp hơn ở thời điểm này.

Dung lượng và chi phí không phải yếu tố quyết định: vài nghìn dòng mỗi năm nằm rất xa mọi giới hạn lưu trữ dưới đây *(suy luận)*. Khác biệt nằm ở sao lưu, tạm dừng, số nhà cung cấp phải quản lý và khả năng rời đi.

Đây là khuyến nghị, chưa phải quyết định. Quyết định thuộc ticket "Chọn công nghệ và nơi triển khai nào?".

## Bảng so sánh gói miễn phí

| | Cloudflare | Firebase (Spark) | Neon + Vercel Hobby | Supabase | PocketBase trên Fly.io | Turso |
|---|---|---|---|---|---|---|
| Lưu trữ | 500 MB/CSDL | 1 GiB | 1 GB/dự án | 500 MB | Volume tối đa 5 GB | 5 GB |
| Tạm dừng khi ít dùng | Không thấy quy định | Không thấy quy định | Không; chỉ ngủ sau 5 phút, tự thức | **Có, sau 1 tuần**, mở lại bằng tay | Không thấy quy định | **Có, sau 10 ngày**, mở lại bằng lệnh |
| Tự khôi phục | **7 ngày** | Không | 6 giờ + 1 bản chụp tay | Không | Ảnh chụp volume hằng ngày, giữ 5 ngày | 24 giờ |
| Đăng nhập | Access, không cần viết mã | Firebase Auth | Vercel Authentication hoặc Neon Auth | Supabase Auth | Có sẵn trong PocketBase | Không có cho người dùng cuối |
| Xuất dữ liệu | `.sql` (SQLite) | Tự viết | `pg_dump` | `.sql` (PostgreSQL) | ZIP chứa tệp SQLite | Tệp SQLite |
| Chạy cả giao diện web | Có | Có | Có (Vercel) | Cần thêm host | Có | Cần thêm host |
| Vùng gần Việt Nam | Gợi ý `apac` | Singapore, Bangkok, Jakarta | Singapore | Singapore | Singapore | Tokyo, Mumbai |
| Mức phụ thuộc *(suy luận)* | Trung bình | Cao | Thấp đến trung bình | Trung bình | Thấp | Thấp |
| Công bảo trì *(suy luận)* | Thấp | Thấp | Thấp đến trung bình | Trung bình | Cao | Trung bình |

Nguồn cho từng ô nằm ở các mục bên dưới.

## Chi tiết từng phương án

### 1. Cloudflare Workers + D1 + Access

**Chi phí và giới hạn**

- Workers miễn phí: 100.000 yêu cầu/ngày, 10 ms CPU mỗi lần gọi; tệp tĩnh miễn phí, không giới hạn ([giá Workers](https://developers.cloudflare.com/workers/platform/pricing/)).
- D1 miễn phí: đọc 5 triệu dòng/ngày, ghi 100.000 dòng/ngày ([giá D1](https://developers.cloudflare.com/d1/platform/pricing/)); tối đa 500 MB mỗi cơ sở dữ liệu ([giới hạn D1](https://developers.cloudflare.com/d1/platform/limits/)).
- Vượt hạn mức ngày thì truy vấn báo lỗi, không tự tính tiền ([giá D1](https://developers.cloudflare.com/d1/platform/pricing/)). Gói trả phí tối thiểu 5 USD/tháng ([giá Workers](https://developers.cloudflare.com/workers/platform/pricing/)).
- Zero Trust (gồm Access) miễn phí tới 50 người dùng ([bảng giá](https://www.cloudflare.com/plans/zero-trust-services/)). **Vẫn phải nhập thông tin thanh toán khi thiết lập**, dù không bị tính tiền ([hướng dẫn thiết lập](https://developers.cloudflare.com/cloudflare-one/setup/)).

**Đăng nhập.** Access bảo vệ được cả địa chỉ `workers.dev`, nên không bắt buộc mua tên miền ([Access cho Workers](https://developers.cloudflare.com/workers/configuration/cloudflare-access/)). Có thể đăng nhập bằng tài khoản Cloudflare ([nhà cung cấp danh tính Cloudflare](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cloudflare/)) hoặc mã một lần gửi qua email ([One-time PIN](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/one-time-pin/)). Phiên mặc định 24 giờ, đặt được tới một tháng ([quản lý phiên](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/session-management/)). Nên kéo dài phiên, vì phải đăng nhập lại mỗi ngày sẽ phá mục tiêu ghi một khoản trong khoảng 5 giây *(suy luận)*.

**Sao lưu.** Time Travel luôn bật, khôi phục về bất kỳ phút nào trong 7 ngày ở gói miễn phí, 30 ngày ở gói trả phí. Khôi phục sẽ ghi đè cơ sở dữ liệu tại chỗ, nhưng hoàn tác được ([Time Travel](https://developers.cloudflare.com/d1/reference/time-travel/)). Cơ chế này không bảo vệ khi mất tài khoản *(suy luận)*, nên vẫn cần bản xuất cất nơi khác. Cloudflare có [mẫu tự động xuất D1 sang R2 theo lịch](https://developers.cloudflare.com/workflows/examples/backup-d1/), nhưng R2 vẫn nằm trong cùng tài khoản.

**Xuất dữ liệu.** `wrangler d1 export` hoặc REST API cho ra tệp `.sql`. Trong lúc xuất, các yêu cầu khác bị chặn; không xuất được khi có bảng ảo ([xuất, nhập D1](https://developers.cloudflare.com/d1/best-practices/import-export-data/)).

**Phụ thuộc** *(suy luận)*. Dữ liệu theo cú pháp SQLite nên dễ mang đi. Phần gắn với Cloudflare là lớp gọi D1 và Access; nên gom vào một chỗ trong mã.

**Vùng.** Gợi ý `apac` không bảo đảm quốc gia cụ thể ([vị trí dữ liệu D1](https://developers.cloudflare.com/d1/configuration/data-location/)). Mạng Cloudflare có điểm ở Hà Nội, Đà Nẵng và TP. Hồ Chí Minh ([mạng Cloudflare](https://www.cloudflare.com/network/)), nhưng điều đó không chứng minh cơ sở dữ liệu nằm ở Việt Nam hay lưu lượng gói miễn phí luôn đi qua các điểm này.

**Rủi ro.** Điều khoản cho phép ngừng dịch vụ bất kỳ lúc nào, có hoặc không báo trước ([điều khoản](https://www.cloudflare.com/terms/)). 10 ms CPU đủ cho thao tác đơn giản, nhưng tài liệu nói kết xuất phía máy chủ và xác thực thường tốn 10–20 ms ([giới hạn Workers](https://developers.cloudflare.com/workers/platform/limits/)). Vì vậy nên phục vụ giao diện dạng tệp tĩnh và để Access lo đăng nhập *(suy luận)*.

### 2. Firebase (Firestore + Authentication + Hosting)

**Chi phí và giới hạn**

- Firestore: 1 GiB; mỗi ngày đọc 50.000, ghi 20.000 và xóa 20.000 tài liệu ([hạn mức Firestore](https://firebase.google.com/docs/firestore/quotas)).
- Hosting: 10 GB lưu trữ, 360 MB truyền mỗi ngày ([giá Firebase](https://firebase.google.com/pricing)).
- Gói Spark không cần thông tin thanh toán. Vượt hạn mức thì sản phẩm đó bị ngắt đến hết kỳ ([các gói giá](https://firebase.google.com/docs/projects/billing/firebase-pricing-plans)).
- Nếu có 30.000 khoản sau nhiều năm, một lần quét toàn bộ đã dùng hơn nửa hạn mức đọc trong ngày. Phải đọc theo tháng hoặc lưu sẵn tổng tháng *(suy luận)*.

**Đăng nhập.** Tắt được việc tự tạo tài khoản, chỉ quản trị viên tạo ([người dùng Firebase](https://firebase.google.com/docs/auth/users)). Quy tắc bảo mật giới hạn được theo `request.auth.uid` ([quy tắc cơ bản](https://firebase.google.com/docs/rules/basics)). Tránh đăng nhập bằng liên kết email: Spark chỉ cho 5 email/ngày ([giới hạn Auth](https://firebase.google.com/docs/auth/limits)).

**Sao lưu và xuất dữ liệu.** Sao lưu theo lịch cần gói Blaze ([sao lưu](https://firebase.google.com/docs/firestore/backups)). Khôi phục theo thời điểm không có phần miễn phí ([PITR](https://firebase.google.com/docs/firestore/pitr)). Công cụ xuất được quản lý cũng cần Blaze ([xuất, nhập](https://firebase.google.com/docs/firestore/manage-data/export-import)). Ở Spark phải tự viết chức năng xuất CSV/JSON; với lượng dữ liệu này việc đó nhỏ *(suy luận)*.

**Điểm riêng.** SDK web có bộ nhớ đệm bền và tự đồng bộ khi có mạng lại, nhưng mặc định tắt và chỉ hỗ trợ một số trình duyệt ([dữ liệu ngoại tuyến](https://firebase.google.com/docs/firestore/manage-data/enable-offline)). Đây là lợi thế lớn nếu bản đồ chọn hỗ trợ mất mạng.

**Phụ thuộc** *(suy luận)*. Cao nhất: mô hình tài liệu, quy tắc bảo mật và SDK đều riêng. Các phép so sánh tháng cũng kém tự nhiên hơn SQL.

**Vùng.** Có Singapore, Bangkok, Jakarta và Hồng Kông; không đổi được sau khi tạo ([vị trí Firestore](https://firebase.google.com/docs/firestore/locations)).

### 3. Neon + Vercel Hobby

**Chi phí và giới hạn**

- Neon miễn phí: 100 CU-giờ, 1 GB lưu trữ và 5 GB truyền tải cho mỗi dự án mỗi tháng. Gói Launch tính theo mức dùng, không có phí tối thiểu ([các gói Neon](https://neon.com/docs/introduction/plans)).
- Vercel Hobby: 1 triệu lần gọi hàm, 100 GB truyền tải ([Hobby](https://vercel.com/docs/plans/hobby)).

**Tạm dừng.** Neon nói không tạm dừng dự án vì ít dùng ở bất kỳ gói nào ([FAQ Neon](https://neon.com/faqs/does-neon-pause-inactive-projects)). Máy tính toán ngủ sau 5 phút và thức dậy trong vài trăm mili giây ([scale to zero](https://neon.com/docs/introduction/scale-to-zero)). Người mở ứng dụng vài lần mỗi ngày gần như luôn gặp độ trễ này *(suy luận)*.

**Đăng nhập.** Vercel Authentication có ở mọi gói ([tài liệu](https://vercel.com/docs/deployment-protection/methods-to-protect-deployments/vercel-authentication)), và chế độ "All Deployments" bảo vệ cả bản chính thức ở mọi gói ([Deployment Protection](https://vercel.com/docs/deployment-protection)). Một người dùng có thể đăng nhập bằng chính tài khoản Vercel mà không cần viết mã *(suy luận)*. Neon cũng có dịch vụ đăng nhập riêng, nhưng mặc định ai cũng đăng ký được ([danh sách kiểm tra](https://neon.com/docs/auth/production-checklist)).

**Sao lưu và xuất dữ liệu.** Lịch sử 6 giờ, 1 bản chụp tay, không có sao lưu theo lịch ở gói miễn phí ([các gói Neon](https://neon.com/docs/introduction/plans)). Lỗi phát hiện vào hôm sau có thể đã quá hạn *(suy luận)*. Xuất bằng `pg_dump` chuẩn ([hướng dẫn](https://neon.com/docs/manage/backup-pg-dump)).

**Phụ thuộc và vùng.** PostgreSQL chuẩn, dễ chuyển nhất cùng Supabase *(suy luận)*. Neon có Singapore ([vùng Neon](https://neon.com/docs/introduction/regions)). Hàm Vercel mặc định chạy ở Washington, nên phải đổi sang Singapore ([cấu hình vùng](https://vercel.com/docs/functions/configuring-functions/region)).

**Rủi ro.** Vercel Hobby chỉ cho dùng cá nhân hoặc phi thương mại, có thể xóa dự án mà không báo trước, và được dùng nội dung để huấn luyện AI trừ khi người dùng tắt ([điều khoản](https://vercel.com/legal/terms)). Neon Functions không thay được Vercel vì không hỗ trợ chạy website ([Neon Functions](https://neon.com/docs/compute/functions/overview)).

### 4. Supabase + host web tĩnh

**Chi phí và giới hạn.** Miễn phí 500 MB, 5 GB truyền tải, 2 dự án hoạt động; gói Pro từ 25 USD/tháng ([giá](https://supabase.com/pricing)).

**Tạm dừng.** Dự án miễn phí ít hoạt động trong 7 ngày sẽ bị tạm dừng. Vài yêu cầu mỗi ngày thường là đủ để tránh, nhưng tài liệu không cam kết. Có email báo trước; mở lại bằng tay trong vòng 1 năm ([tạm dừng dự án](https://supabase.com/docs/guides/platform/free-project-pausing)). Dùng hằng ngày thì rủi ro thấp, nhưng một kỳ nghỉ không ghi khoản nào có thể làm ứng dụng ngừng *(suy luận)*.

**Đăng nhập.** Tắt được đăng ký mới ([cấu hình chung](https://supabase.com/docs/guides/auth/general-configuration)). Email mặc định chỉ 2 thư/giờ và chỉ gửi tới thành viên dự án ([SMTP](https://supabase.com/docs/guides/auth/auth-smtp)); với một người dùng, mật khẩu hoặc đăng nhập Google tiện hơn *(suy luận)*.

**Sao lưu và xuất dữ liệu.** Sao lưu hằng ngày chỉ có từ gói Pro; Supabase khuyên người dùng miễn phí tự chạy `supabase db dump` và cất bản sao nơi khác ([sao lưu](https://supabase.com/docs/guides/platform/backups)). Kết quả là tệp `.sql` ([sao lưu và khôi phục](https://supabase.com/docs/guides/platform/migrating-within-supabase/backup-restore)).

**Vùng và host.** Có Singapore ([vùng](https://supabase.com/docs/guides/platform/regions)). Edge Functions chỉ trả HTML khi có tên miền riêng ([giới hạn](https://supabase.com/docs/guides/functions/limits)), nên trên thực tế cần thêm host cho giao diện *(suy luận)*.

### 5. PocketBase trên máy chủ nhỏ (ví dụ Fly.io)

**Tình trạng dự án**

- Kho GitHub đã bị lưu trữ, và README báo mã nguồn chuyển sang máy chủ riêng của tác giả ([GitHub](https://github.com/pocketbase/pocketbase)). Dự án vẫn ra bản mới: trang tài liệu ghi v0.43.3.
- PocketBase chưa cam kết tương thích ngược trước v1.0 và không khuyến nghị cho ứng dụng quan trọng, trừ khi chấp nhận tự di chuyển dữ liệu ([giới thiệu](https://pocketbase.io/docs/)).
- Đây là dự án tình nguyện cá nhân, không hứa bảo trì, không có dịch vụ host ([FAQ](https://pocketbase.io/faq/)).

**Chi phí.** Fly.io có gói miễn phí với 5 USD mức dùng mỗi tháng khi thêm thẻ. Nếu vượt 5 USD, tài khoản tự chuyển gói và **cả tháng bị tính tiền từ xu đầu tiên** ([gói miễn phí](https://docs.fly.io/about/free-plan)). Máy nhỏ nhất giá 2,19 USD/tháng ở Mỹ, volume 0,15 USD/GB/tháng ([giá Fly.io](https://docs.fly.io/about/pricing)). Ở Singapore đắt hơn, ước tính 2,8 USD/tháng *(suy luận từ tỷ lệ giá máy 1 GB trên cùng trang)*, tức vẫn trong 5 USD.

**Sao lưu.** PocketBase tạo được bản ZIP, lưu tại chỗ hoặc sang kho tương thích S3 ([vận hành](https://pocketbase.io/docs/going-to-production/)). Volume của Fly chỉ nằm trên một máy chủ. Ảnh chụp hằng ngày giữ 5 ngày mặc định, và Fly nói không nên dùng làm bản sao lưu chính ([volume](https://docs.fly.io/volumes/overview)).

**Đánh giá** *(suy luận)*. Ít phụ thuộc nhất vì dữ liệu là một tệp SQLite, nhưng phải tự cập nhật, vá lỗi, theo dõi và sao lưu. Điều này trái với ưu tiên ít bảo trì.

### 6. Turso + một host web

- Miễn phí 5 GB, khôi phục trong 1 ngày; gói Developer 4,99 USD/tháng khi trả theo năm ([giá](https://turso.tech/pricing)).
- Cơ sở dữ liệu gói miễn phí bị lưu trữ sau 10 ngày không hoạt động ([unarchive](https://docs.turso.tech/cli/group/unarchive)).
- Xuất ra tệp SQLite, nhưng bản xuất có thể thiếu thay đổi mới nhất ([export](https://docs.turso.tech/cli/db/export)).
- Danh sách vị trí mẫu trong tài liệu có Tokyo và Mumbai, không có Singapore ([locations](https://docs.turso.tech/api-reference/locations/list)).
- Supabase công bố mua Turso ngày 2026-10-02 và nói người dùng hiện tại không bị ảnh hưởng ([thông báo](https://supabase.com/blog/supabase-is-acquiring-turso)). Hướng đi dài hạn của gói miễn phí vẫn chưa rõ *(suy luận)*.
- So với D1, Turso cùng họ SQLite nhưng cần thêm host và phần đăng nhập, nên không có lợi thế rõ cho bài toán này *(suy luận)*.

## Việc cần làm dù chọn dịch vụ nào *(suy luận)*

- **Có nút xuất CSV/JSON trong ứng dụng.** Nó đáp ứng yêu cầu xuất dữ liệu mà không cần công cụ dòng lệnh, và giảm phụ thuộc.
- **Định kỳ cất một bản xuất ngoài nhà cung cấp.** Các gói miễn phí đều có thể thay đổi, và khôi phục có sẵn không cứu được khi mất tài khoản.
- **Không đặt bản sao lưu trong repo này**, vì repo công khai. GitHub còn tự tắt lịch chạy ở repo công khai sau 60 ngày không có hoạt động ([tài liệu GitHub](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)).

## Xếp hạng khuyến nghị

| Hạng | Phương án | Lý do chính | Khi nào nên đổi hạng |
|---|---|---|---|
| 1 | Cloudflare Workers + D1 + Access | Một nhà cung cấp, khôi phục 7 ngày miễn phí, đăng nhập không cần mã | Không muốn khai thông tin thanh toán, hoặc Access cản trở việc dùng khi mất mạng |
| 2 | Firebase | Một nhà cung cấp, có sẵn đồng bộ khi mất mạng, không cần thẻ | Lên hạng 1 nếu mất mạng là yêu cầu bắt buộc |
| 3 | Neon + Vercel | PostgreSQL chuẩn, không bị tạm dừng | Lên hạng nếu cần PostgreSQL hoặc framework hợp với Vercel |
| 4 | Supabase + host tĩnh | PostgreSQL và đăng nhập đi kèm | Lên hạng nếu chấp nhận trả 25 USD/tháng |
| 5 | PocketBase + Fly.io | Dữ liệu là một tệp, tự chủ cao | Lên hạng nếu muốn tự vận hành |
| 6 | Turso + host | Không hơn D1 ở bài toán này | Lên hạng nếu cần bản sao SQLite trên thiết bị |

Dạng ứng dụng đang được nghiên cứu riêng. Kết quả đó có thể đổi thứ hạng giữa Cloudflare và Firebase.

## Chưa kiểm chứng được

- **Độ trễ thật từ Việt Nam.** Không tìm thấy số liệu chính thức và chưa đo. Vùng gần hơn chỉ là dấu hiệu, chưa phải bằng chứng.
- **D1 `apac` đặt ở đâu**, và lưu lượng gói miễn phí từ Việt Nam đi qua điểm nào của Cloudflare.
- **Chính sách khi không hoạt động của Cloudflare và Firebase.** Không tìm thấy quy định tạm dừng; điều này không chứng minh là không có. Google có quyền xóa tài khoản Google không dùng trong 2 năm ([chính sách](https://support.google.com/accounts/answer/12418290?hl=en)).
- **Access với ứng dụng dùng khi mất mạng.** Chưa thử điều gì xảy ra khi phiên hết hạn lúc ứng dụng đang đồng bộ.
- **Thẻ thanh toán phát hành tại Việt Nam** có được Cloudflare hoặc Fly.io chấp nhận hay không.
- **Danh sách vị trí hiện hành của Turso.** Tài liệu chỉ có danh sách mẫu; danh sách thật cần tài khoản.
- **Giá máy 256 MB của Fly.io ở Singapore** là ước tính.

## Phương án không đưa vào so sánh

- **AWS, Google Cloud, Azure dùng trực tiếp:** nhiều cấu hình hơn mức một ứng dụng cá nhân cần *(suy luận, chưa khảo sát)*.
- **Tự chạy PostgreSQL trên máy chủ ảo:** công bảo trì cao hơn PocketBase mà không thêm lợi ích cho bài toán này *(suy luận, chưa khảo sát)*.
