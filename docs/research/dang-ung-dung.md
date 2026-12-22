# Dạng ứng dụng nào ghi nhanh trên điện thoại và dùng được trên máy tính?

Nghiên cứu cho [issue #2](https://github.com/mrtungnt/qlct/issues/2). Ngày tra cứu: 2026-12-22.

Tài liệu này so sánh và khuyến nghị **dạng** ứng dụng. Việc chọn công nghệ và nơi triển khai thuộc ticket "Chọn công nghệ và nơi triển khai nào?".

Quy ước:

- Câu có liên kết là điều nguồn đó nói.
- **[Suy luận]** là kết luận của người viết, chưa có nguồn nói thẳng.
- **[Chưa xác minh]** là điều không tìm được nguồn gốc xác nhận, hoặc chưa đo.

## Kết luận

Web cài được (PWA), một mã nguồn cho cả điện thoại và máy tính, hợp nhất với yêu cầu hiện tại: một người dùng, ít bảo trì, dữ liệu được phép nằm trên đám mây. Kết luận này đúng cho cả iOS và Android, nhưng chắc hơn trên Android.

Hai điều kiện đi kèm:

1. Đám mây giữ bản dữ liệu chính; dữ liệu trên máy chỉ là bộ đệm và hàng chờ gửi.
2. Phải thử trên điện thoại thật rằng ghi một khoản mất khoảng 5 giây. Không nguồn nào trả lời thay được phép đo này.

Khi nào nên đổi hướng: nếu bắt buộc có widget trên màn hình chính, hoặc thử thật cho thấy PWA quá chậm. Khi đó, bọc mã web bằng Capacitor là bước kế tiếp ít tốn nhất **[Suy luận]**.

## So sánh nhanh

| Tiêu chí | PWA | Ứng dụng gốc | Đa nền tảng (Expo, Flutter, Capacitor) |
|---|---|---|---|
| Điện thoại và máy tính | Một bản web | Viết riêng từng hệ, cộng thêm bản web | Một mã nguồn, nhưng vẫn phải phát hành cả bản di động lẫn bản web |
| Cài trên iOS | Thêm vào màn hình chính từ Safari | Xcode, TestFlight hoặc App Store | Như ứng dụng gốc |
| Cài trên Android | Cài từ Chrome | Play, APK hoặc ADB | Như ứng dụng gốc |
| Mở khi mất mạng | Được, nếu tự làm service worker | Được | Được |
| Tự đồng bộ nền | Android có; iOS không | Có cơ chế của hệ điều hành | Có, qua thư viện hoặc mã gốc |
| Nhắc hằng ngày | Cần máy chủ gửi push | Đặt lịch ngay trên máy | Đặt lịch ngay trên máy |
| Lối tắt khi nhấn giữ biểu tượng | Android có; iOS không | Có | Có |
| Widget | Không tìm thấy hỗ trợ trên điện thoại | Có | Có, nhưng thêm việc |
| Phí nền tảng | 0 | iOS dùng lâu dài: 99 USD/năm; Android: 0–25 USD | Như ứng dụng gốc |
| Bảo trì bắt buộc | Thấp nhất | Cao nhất | Trung bình đến cao |

Nguồn cho từng ô nằm ở các phần dưới. Dòng bảo trì là **[Suy luận]**.

## PWA

### Cài đặt

- **iOS:** mở trang trong Safari, chọn Share, Add to Home Screen, bật Open as Web App ([Apple, hướng dẫn iPhone](https://support.apple.com/guide/iphone/open-as-web-app-iphea86e5236/ios)). Từ iOS 26, mọi trang thêm vào màn hình chính mặc định mở như ứng dụng web ([WebKit, Safari 26.0](https://webkit.org/blog/17333/webkit-features-in-safari-26-0/)). iOS không có lời nhắc cài tự động; người dùng phải tự thêm ([web.dev](https://web.dev/learn/pwa/installation)).
- **Android:** trong Chrome, chọn More, "Install and create shortcut", Install ([Google Chrome Help](https://support.google.com/chrome/answer/9658361?hl=en&co=GENIE.Platform%3DAndroid)). Trên máy có dịch vụ Google, Chrome thường tạo một gói WebAPK đã ký; người dùng không phải tự cài APK ngoài, người làm không phải dựng hay ký gói ([web.dev](https://web.dev/learn/pwa/installation)).
- **Máy tính:** dùng thẳng trên trình duyệt, hoặc cài từ Chrome ([Google Chrome Help](https://support.google.com/chrome/answer/9658361?co=GENIE.Platform%3DDesktop)) hay từ Safari trên macOS 14 trở lên ([Apple](https://support.apple.com/en-us/104996)).

### Tốc độ mở và ghi

- Service worker có thể lưu sẵn khung giao diện để không phải chờ mạng khi mở ([Chrome, app shell](https://developer.chrome.com/docs/workbox/app-shell-model)).
- **Rủi ro trên iOS:** một kỹ sư Apple viết năm 2019 rằng họ không muốn lệnh focus từ mã làm hiện bàn phím nếu không có thao tác của người dùng và không có bàn phím rời. Lỗi này vẫn ở trạng thái mở; bình luận cuối, năm 2024, vẫn than phiền về hành vi đó ([WebKit bug 195884](https://bugs.webkit.org/show_bug.cgi?id=195884)). Vì vậy đừng giả định rằng mở ứng dụng là gõ được ngay. **[Chưa xác minh]** hành vi trên iOS 27 và trên Android.
- Cách tránh: vẽ sẵn bàn phím số trong trang, không cần bàn phím hệ thống để nhập số tiền **[Suy luận]**.
- **[Chưa xác minh]** Không tìm được số đo chính thức so sánh tốc độ mở của PWA với ứng dụng gốc. Mốc tham khảo duy nhất: Android coi khởi động nguội từ 5 giây trở lên là quá chậm ([Android Developers](https://developer.android.com/topic/performance/vitals/launch-time)). Đó là ngưỡng cảnh báo, không phải tốc độ điển hình.

### Mất mạng

- IndexedDB và Cache Storage dùng được trên các trình duyệt hỗ trợ PWA, đủ để lưu giao diện và dữ liệu trên máy ([web.dev](https://web.dev/learn/pwa/offline-data)).
- Background Sync có trên Chrome từ bản 49, Android theo cùng bản; Safari thì không ([MDN, dữ liệu tương thích](https://github.com/mdn/browser-compat-data/blob/main/api/SyncManager.json)). Trên iOS, khoản ghi lúc mất mạng chỉ nên coi là được gửi khi người dùng mở lại ứng dụng có mạng **[Suy luận]**.

### Độ bền dữ liệu trên máy

**iOS**

- Safari xóa dữ liệu do mã trang tạo ra sau 7 ngày không có tương tác. Tên miền của ứng dụng web **đã thêm vào màn hình chính được miễn** quy tắc này ([WebKit, Tracking Prevention](https://webkit.org/tracking-prevention/)).
- Được miễn quy tắc 7 ngày không có nghĩa là không bao giờ mất. Dữ liệu vẫn có thể bị xóa khi vượt hạn mức chung hoặc máy thiếu chỗ. Trang có thể xin chế độ lưu bền bằng `navigator.storage.persist()`; WebKit xét theo các dấu hiệu như trang có được mở từ màn hình chính không ([WebKit, chính sách lưu trữ](https://webkit.org/blog/14403/updates-to-storage-policy/)).
- Dữ liệu của ứng dụng web trên màn hình chính tách khỏi Safari ([WebKit](https://webkit.org/tracking-prevention/)), và mỗi lần cài có kho riêng ([web.dev](https://web.dev/learn/pwa/installation)). Đừng cho nhập dữ liệu trong Safari rồi mới cài, nếu dữ liệu chưa lên đám mây **[Suy luận]**.
- Các bản Safari gần đây vẫn sửa lỗi IndexedDB. Safari 27.3 sửa lỗi một lệnh ghi thất bại lại xóa mất bản ghi cũ ([Apple, Safari 27.3](https://developer.apple.com/documentation/safari-release-notes/safari-27_3-release-notes)).

**Android**

- Chrome tự duyệt hoặc từ chối yêu cầu lưu bền, có xét việc trang đã được cài hay chưa. Nhóm Chrome cho biết dữ liệu rất hiếm khi bị tự xóa ([web.dev](https://web.dev/articles/persistent-storage)).
- Dữ liệu của PWA nằm chung hồ sơ Chrome: xóa dữ liệu Chrome thì PWA cũng mất dữ liệu ([web.dev](https://web.dev/articles/webapks)).

### Thông báo nhắc

- iOS 16.4 trở lên có Web Push cho ứng dụng web **đã thêm vào màn hình chính**. Quyền phải được xin sau một thao tác của người dùng; không cần tham gia Apple Developer Program ([WebKit](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)). iOS 18.4 thêm Declarative Web Push, hiển thị được thông báo mà không cần service worker ([WebKit](https://webkit.org/blog/16535/meet-declarative-web-push/)).
- Web Push được gửi từ máy chủ, nên nhắc hằng ngày cần thêm một tác vụ định giờ ở máy chủ **[Suy luận]**. Báo thức hoặc lời nhắc có sẵn của điện thoại là phương án không cần viết mã.

### Lối tắt và widget

- `shortcuts` trong manifest chạy trên Chrome Android từ bản 84, **không** có trên Safari iOS ([MDN, dữ liệu tương thích](https://github.com/mdn/browser-compat-data/blob/main/manifests/webapp/shortcuts.json)). Chrome Android chỉ hiện 3 lối tắt ([web.dev](https://web.dev/articles/app-shortcuts)).
- Trên iOS, ứng dụng Phím tắt (Shortcuts) có thể gửi dữ liệu thẳng tới một API bằng hành động Get Contents of URL với POST ([Apple](https://support.apple.com/guide/shortcuts/apd58d46713f/ios)). Đây là đường ghi nhanh không cần mở PWA, nhưng cần mạng và cần một mã truy cập được giữ an toàn **[Suy luận]**.
- Đừng dựa vào `webapp://` để mở PWA từ Phím tắt. Cách này chỉ được người dùng chia sẻ từ bản thử iOS 26, và tháng 4/2026 chính họ báo không còn chạy ([diễn đàn Glide](https://community.glideapps.com/t/ios-26-beta-opening-an-installed-web-app-with-an-open-url-action/82464), nguồn không chính thức).
- **[Chưa xác minh]** Không tìm thấy tài liệu chính thức nào cho phép PWA tự tạo widget trên màn hình chính iOS hoặc Android.

## Ứng dụng gốc

**Điểm mạnh**

- Đặt lịch thông báo ngay trên máy, không cần máy chủ ([Apple](https://developer.apple.com/documentation/usernotifications/scheduling-a-notification-locally-from-your-app)).
- Có widget. Trên iOS, widget có nút bấm và công tắc chạy được chức năng mà không mở ứng dụng ([Apple, WidgetKit](https://developer.apple.com/documentation/widgetkit/adding-interactivity-to-widgets-and-live-activities)). Trên Android, widget chỉ nhận chạm và vuốt dọc ([Android Developers](https://developer.android.com/develop/ui/views/appwidgets/overview)). Vì vậy widget hợp để mở nhanh màn hình ghi hoặc chọn khoản có sẵn, không hợp để gõ số tiền tự do **[Suy luận]**.

**Điểm yếu:** muốn có cả iOS, Android và máy tính thì phải làm nhiều bản, trái với yêu cầu ít bảo trì **[Suy luận]**.

### Phân phối trên iOS

| Cách | Chi phí | Giới hạn |
|---|---|---|
| Tài khoản miễn phí (Personal Team) | 0 | Hồ sơ cài đặt hết hạn sau **7 ngày**, phải dựng và cài lại; tối đa 3 thiết bị, 3 ứng dụng mỗi thiết bị ([Apple](https://developer.apple.com/support/compare-memberships/)). Không có quyền dùng push ([Apple](https://developer.apple.com/help/account/reference/supported-capabilities-ios)) |
| Apple Developer Program | 99 USD/năm ([Apple](https://developer.apple.com/support/enrollment/)) | Cài được qua hồ sơ ad hoc cho thiết bị đã đăng ký ([Apple](https://developer.apple.com/help/account/provisioning-profiles/create-an-ad-hoc-provisioning-profile/)) |
| TestFlight | Cần tài khoản trả phí | Mỗi bản dùng tối đa 90 ngày ([Apple](https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview)) |
| App Store | Cần tài khoản trả phí | Phải qua duyệt; quy định 4.2 đòi hỏi hơn một trang web đóng gói lại ([Apple](https://developer.apple.com/app-store/review/guidelines/)) |

Với việc dùng hằng ngày, phải cài lại mỗi 7 ngày là không thực tế, nên iOS gần như đồng nghĩa với 99 USD/năm **[Suy luận]**. Bản tải lên App Store Connect còn phải dùng Xcode và SDK đủ mới; từ 28/4/2026 là Xcode 26 ([Apple](https://developer.apple.com/news/upcoming-requirements/)).

### Phân phối trên Android

Quy định xác minh nhà phát triển, theo trạng thái ngày 2026-12-22:

- Từ 30/9/2026, việc kiểm tra áp dụng ở Brazil, Indonesia, Singapore và Thái Lan, cho ứng dụng cài từ các kho tham gia. Google dự kiến mở rộng toàn cầu cho mọi ứng dụng trên máy Android được chứng nhận **trong năm 2027** ([Google, hướng dẫn](https://developer.android.com/developer-verification/guides)).
- Ở giai đoạn này, APK cài trực tiếp chưa bị ràng buộc ([Google, FAQ](https://developer.android.com/developer-verification/guides/faq)).

| Cách | Chi phí | Giới hạn |
|---|---|---|
| ADB từ máy tính | 0 | Không cần xác minh, không phải chờ ([FAQ](https://developer.android.com/developer-verification/guides/faq)) |
| Tài khoản phân phối hạn chế | 0 | Tối đa **50** thiết bị, không cần giấy tờ tùy thân; cần xác minh 2 bước và hồ sơ thanh toán Google ([Google](https://developer.android.com/developer-verification/guides/limited-distribution)) |
| Luồng nâng cao cho ứng dụng chưa đăng ký | 0 | Bật một lần, chờ 24 giờ; chọn hiệu lực 7 ngày hoặc vô thời hạn ([FAQ](https://developer.android.com/developer-verification/guides/faq)) |
| Phân phối đầy đủ ngoài Play | 25 USD | Phải xác minh danh tính ([FAQ](https://developer.android.com/developer-verification/guides/faq)) |
| Google Play | 25 USD, một lần ([Google](https://support.google.com/googleplay/android-developer/answer/6112435)) | Tài khoản cá nhân tạo sau 13/11/2023 cần 12 người thử trong 14 ngày liên tục trước khi phát hành chính thức ([Google](https://support.google.com/googleplay/android-developer/answer/14151465)). Kênh thử nội bộ cho tối đa 100 người ([Google](https://support.google.com/googleplay/android-developer/answer/9845334)) |

Bài blog tháng 3/2026 của Google ghi giới hạn 20 thiết bị ([Android Developers Blog](https://android-developers.googleblog.com/2026/03/android-developer-verification.html)). Tài liệu hiện hành ghi 50; mục FAQ tương ứng cập nhật ngày 30/11/2026, nên tài liệu này dùng số 50.

**[Chưa xác minh]** Không tìm thấy tài liệu nói quy định này áp dụng ra sao với WebAPK của PWA. Vì gói do nhà cung cấp tin cậy ký, nhiều khả năng người làm PWA không phải đăng ký **[Suy luận]**.

## Khung đa nền tảng

Các khung này giảm số mã phải viết, nhưng **không bỏ được** thủ tục ký và phân phối ở phần trên.

| Khung | Điểm đáng chú ý |
|---|---|
| Expo / React Native | Hỗ trợ web chính thức ([Expo](https://docs.expo.dev/workflow/web/)). `expo-widgets` làm được widget iOS và Android, bản Android còn hạn chế ([Expo](https://docs.expo.dev/versions/latest/sdk/widgets/)). Ba bản SDK mỗi năm ([Expo](https://docs.expo.dev/versions/latest/)). Có dịch vụ dựng ứng dụng trên đám mây, gói miễn phí giới hạn theo tháng ([Expo](https://docs.expo.dev/billing/plans/)) |
| Flutter | Tự nhận phù hợp với PWA và ứng dụng một trang; không còn tự tạo service worker để chạy ngoại tuyến ([Flutter](https://docs.flutter.dev/platform-integration/web/faq)). Hướng dẫn phát hành iOS yêu cầu Xcode và máy macOS ([Flutter](https://docs.flutter.dev/deployment/ios)) |
| Capacitor | Bọc mã web thành ứng dụng iOS/Android và vẫn hỗ trợ PWA ([Capacitor](https://capacitorjs.com/docs/web/progressive-web-apps)). Bản 9 ra ngày 30/11/2026; bản 8 hết bảo trì ngày 30/5/2027 ([Capacitor](https://capacitorjs.com/docs/main/reference/support-policy)) |

Lưu ý:

- Bọc bằng Capacitor không tự làm dữ liệu bền hơn. Tài liệu của họ cảnh báo hệ điều hành có thể thu hồi localStorage, và cả IndexedDB trên iOS, khi máy thiếu chỗ ([Capacitor](https://capacitorjs.com/docs/guides/storage)).
- Ý kiến ngược chiều: Expo khuyên làm ứng dụng gốc khi có thể vì hỗ trợ ngoại tuyến tốt nhất, và coi PWA là lựa chọn tốt cho người dùng máy tính ([Expo](https://docs.expo.dev/guides/progressive-web-apps/)). Nếu ghi ngoại tuyến là yêu cầu cứng thì lập luận này nặng hơn.

## Phụ thuộc vào hệ điều hành của điện thoại

| | iPhone | Android |
|---|---|---|
| Mức phù hợp của PWA | Tốt, có vài khoảng trống | Rất tốt |
| Khoảng trống | Không có lối tắt khi nhấn giữ biểu tượng, không đồng bộ nền, có thể phải chạm thêm để hiện bàn phím | Không tìm thấy hỗ trợ widget |
| Chi phí nếu đổi sang ứng dụng gốc | 99 USD/năm, cộng việc ký và dựng lại | Có thể 0 đồng qua ADB hoặc tài khoản hạn chế |

Trên Android, đổi sang ứng dụng gốc dễ hơn nhiều. Trên iPhone, PWA có lợi thế lớn nhất về chi phí và thủ tục **[Suy luận]**.

## Khuyến nghị cho ticket chọn công nghệ

1. Lấy PWA làm phương án mặc định, có giao diện riêng cho điện thoại và máy tính.
2. Mở ứng dụng là vào thẳng màn hình ghi, có bàn phím số vẽ sẵn trong trang.
3. Ghi vào hàng chờ trên máy trước, gửi lên đám mây ngay khi có mạng, và hiện rõ khoản nào chưa gửi.
4. Gọi `navigator.storage.persist()`, nhưng không coi đó là sao lưu.
5. Nếu chọn Capacitor làm đường lui, giữ mã web độc lập với các API chỉ có trên một trình duyệt.

Phép thử nên làm trước khi chốt: dựng một màn hình ghi tối giản, cài lên điện thoại thật, đo từ lúc chạm biểu tượng đến lúc lưu xong khi mở nguội, mở lại và mất mạng.

## Điều chưa xác minh được

- Tốc độ mở thực tế và mốc 5 giây trên máy của người dùng.
- Hành vi tự hiện bàn phím trên iOS 27 và Android hiện nay.
- Dữ liệu cục bộ của PWA trên iOS ra sao khi xóa biểu tượng, hoặc khi khôi phục từ bản sao lưu iCloud.
- Thời điểm trong năm 2027 mà quy định xác minh của Google áp dụng ở từng nước, và cách áp dụng với WebAPK.
- Độ ổn định của Web Push trên iOS khi dùng lâu dài.
