# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Cảnh ngã tư chập tối có đèn đường vàng, mặt đường ướt phản chiếu vạch kẻ đường nhưng không thấy hạt mưa hay sương mù rõ như thông số S-01 (mưa 42, sương 12). Xe buýt Fuso Rosa chắn ngang đúng khoảng cách 10–12 m, người đi bộ áo đỏ đi ngang trước phần đầu-giữa xe buýt; hoàn toàn vắng xe con phía trước và xe tự do xung quanh.
- Nhận xét nhãn: `bus` (`vis=0.99`, `579×242`) và `person` (`vis=1.00`, `42×128`) có mask và box ôm sát thân xe, gương chiếu hậu và người. Các xe/người khác trong `objects.json` đều `vis=0.00` (`null`) nên không gây box nhiễu trên ảnh.
- Cần cải thiện kịch bản: Bổ sung thêm xe con ở làn bên cạnh/phía trước và người đi bộ trên vỉa hè trái đúng mật độ S-01; tăng `rain` lên 75–80 và `fog_density` lên 30 để thấy hiệu ứng thời tiết.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Xe buýt đỗ sát tường chắn bên phải và tán cây bên trái; nhánh cây đâm xuyên qua nóc sau xe buýt trông thiếu tự nhiên. Ánh sáng đèn đường vàng chiếu lên tường đá và mặt đường ẩm, không thấy mưa rơi; người đi bộ bước ngang trước đầu xe buýt, không có xe khác trong khung hình.
- Nhận xét nhãn: `bus` (`vis=0.94`, `659×271`) bị tán cây che nhẹ góc trên trái nhưng box và mask vẫn bám sát khung xe thực tế; `person` (`vis=1.00`, `48×145`) chính xác. Nên giữ frame này làm mẫu che khuất nhẹ bởi tán cây nhưng cần sửa lỗi xuyên vật thể.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm/khoảng cách với cây ven đường khi spawn xe buýt; thêm 1–2 xe con ở phía trước hoặc làn đối diện và tăng hạt mưa nhìn thấy được.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Giao lộ rộng chập tối dưới bầu trời xám, mặt đường ướt bóng nhẹ phản chiếu ánh đèn cột bên phải nhưng không có vệt mưa rơi hay sương. Xe buýt nằm ngang giữa ngã tư, người đi bộ đi ngang trước thân giữa xe buýt; nền cảnh phía sau trống, thiếu xe con và người đi bộ tự do theo S-01.
- Nhận xét nhãn: `bus` (`vis=0.99`, `569×240`) và `person` (`vis=1.00`, `40×120`) gán nhãn sạch, đường viền mask khớp cả bánh xe và phần đầu-chân người đi bộ. Không có nhãn thừa hoặc thiếu.
- Cần cải thiện kịch bản: Cho xe con xuất hiện ở làn cắt ngang hoặc phía sau xe buýt để tạo cảnh giao thông nhiều lớp; thêm người đi bộ khuất một phần sau đuôi/đầu xe buýt thay vì chỉ đi phía trước.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Frame hiếm hoi có thêm một xe con màu tối đang chạy ở phía xa bên phải (`car` nhìn rõ toàn thân), đúng tinh thần có xe tự do của S-01. Tuy nhiên trời tối hơn nhẹ, mặt đường chỉ hơi bóng chứ chưa thấy mưa 42 hay sương 12; người đi bộ đi gần đuôi xe buýt hoàn toàn không bị che khuất.
- Nhận xét nhãn: `bus` (`vis=0.93`, `533×230`), `person` (`vis=1.00`, `44×123`) và `car` bên phải (`vis=1.00`, `129×39`) đều có box và mask chuẩn, kích thước đủ lớn để giữ huấn luyện tốt.
- Cần cải thiện kịch bản: Di chuyển người đi bộ sang trạng thái ló ra từ sau xe buýt hoặc sau xe con bên phải để tăng độ khó che khuất; tăng cường độ mưa và độ mờ sương ở khoảng cách xa.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt ở rất gần camera nên chiếm phần lớn bề ngang ảnh và hơi bị cắt sát mép trái; bối cảnh là đoạn đường có dải phân cách trồng cây và vỉa hè lát gạch bên phải. Mặt đường hơi ướt nhưng không thấy mưa; người đi bộ đi ngang giữa thân xe buýt, phía xa vỉa hè có vài chậu cây nhưng vắng người và xe tự do.
- Nhận xét nhãn: `bus` (`vis=0.99`, `713×316`) và `person` (`vis=1.00`, `46×156`) gán tốt. Tuy nhiên xuất hiện một `car` (`vis=0.01`, `77×5`) lọt thỏm dưới gầm xe buýt chỉ là vệt mảnh 5 px, hoàn toàn không thể nhận diện bằng mắt; cần lọc bỏ box có `visibility < 0.15` hoặc chiều cao quá nhỏ này.
- Cần cải thiện kịch bản: Đưa xe buýt ra xa hơn chút (11–13 m) hoặc xoay góc nhẹ để không bị chật khung hình; áp dụng ngưỡng lọc nhãn `visibility >= 0.15` và kích thước tối thiểu 20×20 px.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đoạn đường cong có vạch vàng đôi và hàng rào gỗ/nhà mái đỏ ở nền phải, ánh sáng chập tối dịu và mặt đường ẩm phản chiếu đèn. Không thấy hạt mưa hay sương mù rõ; chỉ có xe buýt Fuso Rosa nằm ngang và người đi bộ phía trước bên phải, thiếu hoàn toàn xe con và người đi bộ thứ hai.
- Nhận xét nhãn: `bus` (`vis=0.98`, `628×255`) và `person` (`vis=1.00`, `44×138`) chính xác, mask ôm gọn phần gương và bánh xe. Không có vật thể nào bị bỏ sót nhãn.
- Cần cải thiện kịch bản: Tận dụng khúc cua này để đặt xe con đi tới từ phía ngược lại hoặc đỗ ven đường; thay đổi góc camera/hướng xe buýt lệch ±20° để tránh lặp lại góc nhìn vuông góc.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Cảnh ngã tư đô thị có tòa nhà gạch đỏ phía sau, mặt đường ướt phản chiếu ánh đèn hậu đỏ khá rõ nhưng không thấy mưa rơi. Có một xe con cắt vào mép trái khung hình (`car` bên trái) và một xe con khác bị xe buýt che gần hết chỉ lộ phần gầm/bánh dưới thân xe; người đi bộ đi trước xe buýt.
- Nhận xét nhãn: `bus` (`vis=0.99`), `person` (`vis=1.00`, `38×119`) và `car` bên trái (`vis=0.94`, `207×71`) gán rất sát. Riêng `car` dưới gầm xe buýt (`vis=0.18`, `82×18`) chỉ thấy một dải hẹp lốp/gầm, nên cân nhắc lọc nếu dùng ngưỡng `height >= 20 px` hoặc giữ có cờ `occluded` tùy bài toán.
- Cần cải thiện kịch bản: Đẩy xe con bị che ra lộ rõ khoảng 40–60% phía sau đuôi xe buýt thay vì ẩn dưới gầm; tăng mật độ người đi bộ trên vỉa hè.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Xe buýt nằm ngay cửa hầm/gầm cầu bê tông tối, sát trụ cầu bên trái và tường gạch trắng sáng bên phải; mặt đường ướt loang ánh sáng nhưng không có mưa rơi. Người đi bộ bước ngang trước phần đuôi xe buýt; nền hầm tối sâu nhưng thiếu xe khác lưu thông trong hầm.
- Nhận xét nhãn: `bus` (`vis=0.99`, `606×260`) và `person` (`vis=1.00`, `49×138`) chuẩn xác. Có một `car` (`vis=0.03`, `38×9`) ló một mẩu siêu nhỏ dưới gầm sau xe buýt, box này quá nhỏ và bị che 97% nên cần lọc bỏ khỏi tập nhãn huấn luyện.
- Cần cải thiện kịch bản: Giảm độ tối gắt trong hầm hoặc bật đèn pha xe buýt/xe ego để tạo tương phản tự nhiên hơn; lọc bỏ hoàn toàn các box có `vis < 0.1`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố trước dãy nhà cao tầng trắng có nhiều cửa sổ và hàng rào sắt bên phải, bầu trời tối nhưng ánh sáng mặt tiền khá rõ. Xe buýt nằm ngang gần mép trái, người đi bộ đi trước phần đầu xe buýt; không thấy hạt mưa, không có sương và không có xe con nào xuất hiện.
- Nhận xét nhãn: `bus` (`vis=0.99`, `614×275`) và `person` (`vis=1.00`, `43×133`) có box và mask khớp tốt, không bị lem sang nền nhà sáng phía sau.
- Cần cải thiện kịch bản: Thêm xe đang đỗ dọc lề đường bên phải hoặc xe chạy cắt ngang để khung cảnh bớt trống; thay đổi trang phục/tư thế người đi bộ (ví dụ chạy hoặc mang ô).

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Giao lộ chữ T có vạch đường cong và dãy cây xanh phía xa, ánh sáng chập tối đồng đều, mặt đường chỉ hơi phản chiếu mờ và không thấy mưa hay sương 12. Xe buýt và người đi bộ vẫn giữ đúng bố cục ngang quen thuộc, thiếu xe con phía trước và người khuất sau xe buýt.
- Nhận xét nhãn: `bus` (`vis=0.98`, `604×255`) và `person` (`vis=1.00`, `45×129`) được gán đúng, không có box nhiễu nào khác xuất hiện.
- Cần cải thiện kịch bản: Đổi seed hoặc vị trí spawn để người đi bộ xuất hiện từ phía sau đuôi xe buýt (bị che 40–60%) thay vì đi giữa thân xe; bổ sung thêm phương tiện giao thông nền.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đoạn đường có tường gạch và cột đèn bên phải, vạch kẻ vàng đôi chéo góc dưới trái, mặt đường ẩm nhưng không thấy mưa rơi. Xe buýt Fuso Rosa cách khoảng 11–12 m, người đi bộ đi trước phần đầu xe; vắng hoàn toàn xe con và người đi bộ phụ như mô tả S-01.
- Nhận xét nhãn: `bus` (`vis=0.99`, `544×239`) và `person` (`vis=1.00`, `38×115`) có mask và box gọn, bám sát đường biên. Không có nhãn thừa.
- Cần cải thiện kịch bản: Thêm người đi bộ thứ hai đang đi trên vỉa hè cạnh tường gạch bên phải và ít nhất 1 xe con ở làn phía trước để đạt mật độ kịch bản.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt tiến gần hơn (khoảng 8–9 m), chiếm phần lớn chiều rộng ảnh với đuôi xe sát mép trái; nền sau là tòa nhà nhiều tầng và vỉa hè rộng bên phải. Không thấy hạt mưa hay sương mù; người đi bộ đi trước phần đuôi-giữa xe buýt, không có xe khác.
- Nhận xét nhãn: `bus` (`vis=0.98`, `680×302`) và `person` (`vis=1.00`, `52×146`) gán chính xác, kích thước người rõ nét hơn nhờ khoảng cách gần.
- Cần cải thiện kịch bản: Giữ đa dạng khoảng cách gần như frame này nhưng cần đổi góc xe buýt (chéo 30–45° hoặc quay đầu ngược lại) và thêm xe cộ phía sau.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Cảnh đường tối hơn các frame khác, có vùng sáng đèn pha hắt ra phía trước đầu xe buýt bên phải và mặt đường ướt bóng. Ngoài xe buýt và người đi bộ chính, có một xe con nhỏ lấp ló phía sau đuôi xe buýt bên trái; vẫn không thấy hạt mưa rơi.
- Nhận xét nhãn: `bus` (`vis=0.99`, `533×216`) và `person` (`vis=1.00`, `36×113`) chuẩn. Xe con phía sau đuôi xe buýt (`vis=0.27`, `23×29`) là ca che khuất hợp lý nên giữ lại; tuy nhiên còn một `car` khác dưới gầm xe buýt (`vis=0.03`, `80×6`) quá mảnh, cần lọc bỏ.
- Cần cải thiện kịch bản: Bật hiệu ứng hạt mưa trong vùng ánh đèn pha để nhìn chân thực hơn; lọc bỏ box `car` có `vis < 0.15` dưới gầm xe buýt.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đoạn đường thẳng có tòa nhà tối bên trái và một xe con màu tối đang chạy ở phía xa bên phải, khá sát với yêu cầu có xe tự do của S-01. Mặt đường có độ bóng ướt nhẹ, không thấy mưa hay sương mù; người đi bộ băng ngang trước thân xe buýt.
- Nhận xét nhãn: `bus` (`vis=0.99`, `615×263`), `person` (`vis=1.00`, `48×140`) và `car` bên phải (`vis=0.97`, `181×59`) đều được khoanh box và tô mask rất sạch, không bị nhiễu.
- Cần cải thiện kịch bản: Đưa xe con bên phải chạy gần hơn hoặc chồng một phần với đầu xe buýt để tạo tương tác che khuất giữa 3 lớp `car–bus–person`.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đường phố chập tối có tường đá cao bên phải và mặt đường ướt phản chiếu vệt đèn sáng dài ở giữa đường, nhưng vẫn thiếu hạt mưa trong không trung. Người đi bộ đang bước gần tới mũi xe buýt (sát mép phải của xe buýt); vắng xe con và người đi bộ khác.
- Nhận xét nhãn: `bus` (`vis=0.98`, `564×230`) và `person` (`vis=1.00`, `38×122`) gán chuẩn xác, tách bạch rõ phần chân người trước bánh trước xe buýt.
- Cần cải thiện kịch bản: Cho người đi bộ bước hẳn qua mũi xe buýt hoặc bị đầu xe buýt che một phần để tạo tình huống nguy hiểm sát nút; thêm xe tự do ở làn đối diện.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đoạn đường có vỉa hè và ghế băng bên phải, xuất hiện người đi bộ thứ hai đứng gần ghế đá đúng phần nào yêu cầu nhiều người của S-01. Tuy nhiên trời vẫn thiếu mưa rơi và sương mù, người đi bộ chính vẫn đi phía trước xe buýt chứ chưa có người khuất sau xe buýt.
- Nhận xét nhãn: `bus` (`vis=0.98`, `629×271`), `person` chính (`vis=1.00`, `48×145`) và `person` đứng trên vỉa hè phải (`vis=1.00`, `53×187`) đều được gán box và mask chính xác, tách biệt rõ ràng.
- Cần cải thiện kịch bản: Đặt thêm người thứ ba đang bước từ sau đuôi xe buýt ra đường; tăng lượng xe tự do chạy ngang hoặc đỗ dọc lề.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Khung cảnh ngã tư chập tối có cầu vượt/dàn kết cấu phía xa bên trái và hàng cây ven đường, xe buýt nằm gần camera hơn trung bình nên khá to. Người đi bộ đi phía trước đuôi xe buýt, mặt đường hơi bóng nhưng không thấy hạt mưa, không có xe con nào trong cảnh.
- Nhận xét nhãn: `bus` (`vis=0.98`, `656×298`) và `person` (`vis=1.00`, `53×148`) có box sát vật thể, mask sắc nét. Không có nhãn bị sót hay box thừa.
- Cần cải thiện kịch bản: Đa dạng hóa hướng di chuyển của người đi bộ (đối diện hoặc chéo góc) và bổ sung xe cộ ở giao lộ phía sau.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt tiến rất gần (chỉ còn cách khoảng 8–9 m), thân xe choán gần hết bề ngang ảnh; nền sau có hàng rào trắng bên phải và tòa nhà gạch bên trái. Không thấy mưa rơi hay sương 12; người đi bộ đi trước đầu xe buýt, thiếu xe con phía trước.
- Nhận xét nhãn: `bus` (`vis=0.99`, `726×292`) và `person` (`vis=1.00`, `52×163`) gán rất chuẩn, tỷ lệ pixel lớn dễ học nhưng hơi lặp lại về tư thế.
- Cần cải thiện kịch bản: Xoay góc xe buýt chéo đi hoặc lùi ra xa 15–18 m ở một số frame; thêm người đi bộ bị thân xe buýt che một nửa.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư rộng có đèn giao thông đỏ ở góc xa và vũng nước phản chiếu ánh đèn khá rõ trên mặt đường, nhưng vẫn không có vệt mưa trong không khí. Xe buýt nằm ngang giữa giao lộ, người đi bộ nhìn nghiêng hẹp đi ngang trước thân xe; hoàn toàn vắng xe cộ khác ở ngã tư.
- Nhận xét nhãn: `bus` (`vis=0.99`, `582×237`) và `person` (`vis=1.00`, `27×126`) có box hẹp ôm sát dáng đi nghiêng của người, mask chính xác.
- Cần cải thiện kịch bản: Ngã tư có đèn tín hiệu nên bắt buộc có thêm xe dừng chờ đèn đỏ hoặc xe rẽ để hợp lý với mật độ tối đa 40 xe của S-01.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh dưới gầm cầu vượt có dầm cầu thép phía trên và trụ cột đá/bê tông sát phía sau đầu xe buýt tạo cảm giác hơi chật chội. Mặt đường ẩm phản chiếu sáng yếu, không có mưa rơi; chỉ có 1 xe buýt và 1 người đi bộ, không có xe con.
- Nhận xét nhãn: `bus` (`vis=0.99`, `594×258`) và `person` (`vis=1.00`, `41×128`) gán đúng, tách tốt khỏi trụ bê tông phía sau.
- Cần cải thiện kịch bản: Thêm xe đang chạy từ gầm cầu đi ra hoặc người đi bộ xuất hiện từ sau trụ cầu để tận dụng vật cản tự nhiên của bối cảnh.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Có một xe con màu xám ở làn bên trái bị cắt nhẹ bởi mép ảnh và che một phần đuôi xe buýt, đúng hướng tương tác giao thông nhưng vẫn thiếu mưa rơi và sương mù. Người đi bộ đi ngang trước phần đuôi xe buýt, mặt đường ướt bóng nhẹ.
- Nhận xét nhãn: `bus` (`vis=0.98`, `687×271`), `person` (`vis=1.00`, `54×154`) và `car` bên trái (`vis=0.58`, `129×77`) gán tốt. Tuy nhiên còn một box `car` rác (`vis=0.00`, `6×2`) dưới gầm xe buýt cần phải lọc bỏ hoàn toàn.
- Cần cải thiện kịch bản: Lọc bỏ mọi object có `visibility == 0.0` hoặc kích thước dưới 20×20 px; cho thêm người đi bộ từ sau xe con bên trái bước ra.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Xe buýt nằm ngay miệng đường hầm tối, vách hầm nghiêng bên trái che khuất một góc đuôi xe buýt và tạo vùng tối gắt. Mặt đường phản chiếu vạch vàng, không thấy mưa; người đi bộ đi trước đầu xe buýt, không có xe con.
- Nhận xét nhãn: `bus` (`vis=0.86`, `552×249`) bị tường hầm che góc trái nhưng mask và box chỉ bao đúng phần nhìn thấy rất tốt; `person` (`vis=1.00`, `44×137`) chính xác. Nên giữ frame này làm mẫu xe buýt bị che khuất một phần.
- Cần cải thiện kịch bản: Bật đèn pha của xe ego/xe buýt để chiếu sáng rõ hơn vùng tối cửa hầm; thêm xe con đi từ trong hầm ra.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đường phố trước khu nhà gạch đỏ và vạch qua đường bên dưới, ánh sáng chập tối khá rõ và mặt đường không thấy mưa rơi hay vũng nước lớn. Xe buýt nằm ngang sát vạch kẻ đường, người đi bộ đi chính giữa trước thân xe; vắng xe tự do.
- Nhận xét nhãn: `bus` (`vis=0.98`, `683×282`) và `person` (`vis=1.00`, `49×153`) gán sạch, sát biên vật thể. Không có lỗi nhãn.
- Cần cải thiện kịch bản: Cho người đi bộ đi đúng trên vạch qua đường (crosswalk) phía trước và bổ sung xe con đang dừng nhường đường.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Lỗi bố cục nghiêm trọng — một trụ cầu bê tông lớn đâm xuyên thẳng qua giữa thân xe buýt khiến xe bị cắt làm đôi rất phi thực tế, còn người đi bộ lại đứng ngay phía trước trụ cầu đó. Cảnh trong hầm/gầm cầu tối, mặt đường hơi ẩm nhưng không có mưa và vắng xe khác.
- Nhận xét nhãn: Dù vật lý sai, bộ sinh nhãn tự động vẫn tách đúng `bus` làm 2 mảng bị che (`vis=0.66`, `628×274`) và `person` (`vis=1.00`, `53×150`). Tuy nhiên không nên dùng frame lỗi xuyên vật thể nặng này vào tập huấn luyện chính vì sai ngữ nghĩa hình học.
- Cần cải thiện kịch bản: Bắt buộc kiểm tra va chạm (bounding-box/mesh collision check) với trụ cầu và tường khi spawn xe buýt để loại bỏ các ca đâm xuyên vật thể tĩnh.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Giao lộ rất tối với vạch qua đường rõ phía trước, có một xe con bị che hơn nửa phía trước đầu xe buýt bên phải; mặt đường hơi ẩm nhưng không thấy mưa rơi hay sương. Người đi bộ đi ngang trước phần đầu xe buýt.
- Nhận xét nhãn: `bus` (`vis=0.99`, `547×248`), `person` (`vis=1.00`, `33×117`) và `car` ló phía trước đầu xe buýt (`vis=0.46`, `57×36`) đều hợp lý và chính xác. Riêng `car` rác (`vis=0.00`, `3×3`) dưới gầm xe buýt cần phải lọc bỏ.
- Cần cải thiện kịch bản: Giữ mức ánh sáng tối như frame này nhưng tăng thêm đèn xe (headlight/taillight) và hạt mưa; lọc bỏ box `3×3 px` với `vis=0.00`.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Cảnh dưới dầm cầu vượt có ánh đèn đường chiếu sáng mặt đường ẩm; ngoài xe buýt và người đi bộ chính, ở rất xa bên trái dưới gầm cầu có một chấm xe con siêu nhỏ gần như không nhận ra bằng mắt thường. Không thấy mưa hay sương 12.
- Nhận xét nhãn: `bus` (`vis=0.99`, `654×279`) và `person` (`vis=1.00`, `48×146`) gán tốt. Riêng `car` ở xa bên trái (`vis=1.00`, `9×4`) quá nhỏ dưới ngưỡng `20×20 px`, sẽ gây nhiễu cho detector nếu giữ nguyên trong ground truth.
- Cần cải thiện kịch bản: Áp dụng bộ lọc kích thước tối thiểu (`w >= 20` hoặc `h >= 20 px`) khi xuất nhãn; thêm xe cộ ở cự ly trung bình (15–30 m).

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Ảnh tối gắt ở nửa trái do vách tường/hẻm tối che khuất phần đuôi xe buýt, làm mất khoảng 20% thân xe phía sau; mặt đường chỉ có vệt phản chiếu mờ, không thấy mưa rơi. Người đi bộ mặc đồ tối bước ngay sát mép vùng tối gần đuôi xe buýt, rất khó nhìn trong ảnh gốc.
- Nhận xét nhãn: `bus` (`vis=0.80`, `492×243`) và `person` (`vis=1.00`, `29×131`) được gán khá chính xác dù độ tương phản thấp; đây là mẫu ánh sáng yếu và che khuất hữu ích nên giữ.
- Cần cải thiện kịch bản: Tăng nhẹ đèn hậu xe buýt hoặc đèn đường để không bị mất hoàn toàn chi tiết nền trái; bổ sung thêm xe con ở làn bên phải.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Phố đô thị chập tối có tòa nhà hiện đại phía sau và vỉa hè rộng; có người đi bộ thứ hai xuất hiện ở sát mép phải trên vỉa hè. Mặt đường hơi ướt nhưng vẫn thiếu mưa rơi và sương mù; người đi bộ chính đi trước mũi xe buýt, không có xe con.
- Nhận xét nhãn: `bus` (`vis=0.98`, `670×274`), `person` chính (`vis=1.00`, `53×152`) và `person` ở mép phải (`vis=1.00`, `40×92`) đều được gán đúng, kích thước đủ lớn để giữ huấn luyện.
- Cần cải thiện kịch bản: Đưa thêm xe con chạy ở làn đường trống phía trước hoặc sau xe buýt; thay đổi góc nhìn xe buýt để không lặp lại góc ngang 90°.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Đoạn đường thẳng có dải cây tối và tòa nhà phía xa, ánh sáng chập tối đồng đều, mặt đường chỉ hơi phản chiếu ánh đèn cột bên phải chứ không thấy mưa hay sương 12. Xe buýt Fuso Rosa nằm ngang và người đi bộ đi trước thân giữa, hoàn toàn thiếu xe con và người khuất sau xe buýt.
- Nhận xét nhãn: `bus` (`vis=0.98`, `598×245`) và `person` (`vis=1.00`, `40×131`) gán sạch và sát đường biên, không có nhãn rác.
- Cần cải thiện kịch bản: Bổ sung người đi bộ băng ra từ sau đuôi xe buýt (bị che 30–60%) và thêm xe tự do ở hai chiều đường để tránh cảnh quá đơn điệu.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Cảnh ngã tư rộng chập tối với dải đèn vàng phía xa, mặt đường ướt nhẹ phản chiếu ánh đèn nhưng không có hạt mưa hay sương mù. Xe buýt nằm ngang giữa đường, người đi bộ đi trước đầu xe buýt; có một xe con ẩn gần hết phía sau gầm đuôi xe buýt.
- Nhận xét nhãn: `bus` (`vis=0.98`, `539×226`) và `person` (`vis=1.00`, `38×117`) gán chuẩn. Tuy nhiên `car` ẩn dưới gầm xe buýt (`vis=0.09`, `81×11`) chỉ lộ một dải mảnh 11 px của gầm/bánh xe, visibility quá thấp nên lọc bỏ khỏi tập nhãn.
- Cần cải thiện kịch bản: Điều chỉnh vị trí xe con phía sau lệch ra ngoài để lộ ít nhất 30–50% thân xe; tăng mật độ xe/người và bật hiệu ứng hạt mưa rõ hơn.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: 
  1. **Bố cục và chủ thể lặp lại đơn điệu**: Cả 30/30 frame đều đặt cùng một mẫu xe buýt Fuso Rosa nằm gần như vuông góc 90° ở cự ly ~10–12 m và cùng một người đi bộ chính áo đỏ đi phía trước với `visibility = 1.00`; chưa xuất hiện ca người đi bộ bị khuất một phần phía sau xe buýt như mục tiêu kịch bản S-01.
  2. **Thời tiết chưa đạt thông số S-01**: Dù kịch bản đặt mưa `42`, mây `66`, sương `12` và mặt trời `-8°`, ảnh thực tế chỉ có mặt đường ẩm phản chiếu nhẹ, hoàn toàn thiếu hạt mưa rơi, vệt nước bắn hay màn sương làm giảm tầm nhìn.
  3. **Mật độ giao thông thưa và lỗi sinh vật thể/nhãn nhiễu**: Không đạt mật độ tối đa 40 xe / 20 người (đa số frame chỉ có 1 xe buýt + 1 người, rất ít xe con phía trước hoặc xe tự do). Một số frame bị lỗi xuyên vật thể tĩnh (như frame `02` cây đâm nóc xe buýt, frame `24` trụ cầu đâm xuyên giữa thân xe buýt), và nhãn tự động giữ lại các box `car` siêu nhỏ hoặc bị che gần hết dưới gầm xe buýt (`vis = 0.00–0.09` ở các frame `05`, `08`, `13`, `21`, `25`, `30`; hoặc `9×4 px` ở frame `26`).
- Tình huống còn thiếu: 
  - Người đi bộ (nhiều lứa tuổi, trang phục tối/áo mưa, trẻ em) bước ra từ phía sau hoặc đầu xe buýt với mức che khuất `visibility` khoảng 0.2–0.7.
  - Đa dạng góc tiếp cận, hướng xe buýt (chéo 30–45°, đang rẽ, đỗ sát lề) và cự ly gần/xa (6–25 m).
  - Giao thông nhiều lớp đúng nghĩa (xe con phía trước, xe tự do hai chiều, nhiều người đi bộ trên vỉa hè/vạch kẻ đường).
  - Điều kiện tầm nhìn khó thực sự: mưa lớn có hạt mưa/nhòe kính, sương mù dày, chói đèn pha ngược chiều.
- Đề xuất kịch bản cho lần chạy sau: 
  - Đẩy `rain` lên `75–90`, `fog_density` lên `35–50`, hạ góc mặt trời xuống `-12°` đến `-15°` (kèm hiệu ứng hạt mưa/giọt nước trên camera) để tái hiện đúng đêm mưa.
  - Biến thiên góc `yaw` xe buýt ±15°–35°, khoảng cách 7–18 m và bật kiểm tra va chạm (collision check) khi spawn để tránh đâm xuyên cột cầu, tường hầm, tán cây.
  - Spawn thêm người đi bộ ở phía sau/cạnh xe buýt và tăng số lượng xe/người tự do trong vùng nhìn camera lên sát ngưỡng 25–40 xe, 15–20 người.
  - Áp dụng hậu xử lý lọc nhãn `objects.json`: loại bỏ các object có `visibility < 0.15` hoặc kích thước box dưới `20×20 px` (`min(w, h) < 10 px`) để loại bỏ box rác dưới gầm xe buýt.
