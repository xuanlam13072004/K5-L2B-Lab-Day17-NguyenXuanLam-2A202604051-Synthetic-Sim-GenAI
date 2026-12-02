# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bối cảnh chập tối đúng với mặt trời -8°, mặt đường ướt phản chiếu ánh đèn nhưng không thấy hạt mưa rơi (dù kịch bản đặt mưa 42). Xe buýt (`bus #1`) nằm chắn ngang 90° giữa đường, phần đầu hơi hẫng bóng tiếp xúc mặt đường. Người đi bộ (`person #3`) đi ngay phía trước thân xe buýt, hoàn toàn không bị che khuất; không có xe khác hay người đi bộ phụ nào xung quanh, chưa thể hiện đúng tình huống xe buýt che tầm nhìn người băng qua.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) ôm rất sát vật, đúng lớp. Không có đối tượng nào bị sót nhãn.
- Cần cải thiện kịch bản: Xoay xe buýt đỗ/chạy dọc theo làn đường hoặc lệch góc tự nhiên hơn thay vì chắn ngang đường; đặt thêm người đi bộ ló ra từ phía đầu hoặc đuôi xe buýt để tạo ca che khuất thực sự, đồng thời tăng mật độ xe tự do và hiệu ứng hạt mưa.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đêm tối, đường ướt bóng nhưng thiếu vệt mưa rõ rệt. Xe buýt đặt chắn ngang đường bị lỗi vật lý nghiêm trọng: thân sau xe đâm xuyên qua thân và tán cây trên vỉa hè trái, đầu xe sát tường chắn bên phải. `person #3` đi ở phía trước gần đầu xe buýt (`vis=1.00`), hoàn toàn lộ rõ, không có xe cộ hay người khác.
- Nhận xét nhãn: Nhãn `bus #1` (`vis=0.94`, bị tán lá cây che một phần) và `person #3` (`vis=1.00`) có mask và box bám sát phần nhìn thấy, không sót vật thể. Tuy nhiên ảnh bị lỗi va chạm xuyên cây nên không nên dùng làm mẫu chuẩn nếu chưa sửa cảnh.
- Cần cải thiện kịch bản: Thêm kiểm tra va chạm (collision check) hoặc đặt xe buýt theo làn đường hợp lệ trước khi sinh frame; thay đổi vị trí/góc đứng của người đi bộ để có frame bị xe buýt che một phần.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng ban đêm, ánh sáng đèn đường và mặt đường ướt khá ổn nhưng không thấy hạt mưa. Xe buýt nằm ngang giữa giao lộ, `person #3` đi ngang ngay trước thân xe buýt (lộ 100%). Đường hoàn toàn vắng, không có xe con phía trước hay giao thông xung quanh như kịch bản S-01 mô tả.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chính xác, sát viền. Không có vật thể ẩn hay nhãn nhiễu.
- Cần cải thiện kịch bản: Bổ sung xe con và phương tiện giao thông xung quanh tại ngã tư (theo ngưỡng tối đa 40 xe của S-01); cho người đi bộ xuất phát từ sau xe buýt hoặc từ vỉa hè đi vào vùng khuất tầm nhìn.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đoạn đường cong có tường chắn bê tông bên phải và cây bên trái; trời tối, đường ướt phản chiếu đèn nhưng thiếu hạt mưa. Xe buýt nằm ngang đường, đuôi xe chạm sát gốc cây trên vỉa hè trái; `person #3` bước sát vạch vàng/lề trái ngay trước thân xe buýt. Có thêm 1 xe con màu đỏ (`car #16`) đang chạy ở nhánh đường bên phải.
- Nhận xét nhãn: Cả 3 đối tượng `bus #1` (`vis=0.93`), `person #3` (`vis=1.00`) và `car #16` (`vis=1.00`, `129×39 px`) đều được gán nhãn chuẩn xác, mask khớp hoàn toàn. Nên giữ toàn bộ 3 nhãn này.
- Cần cải thiện kịch bản: Không đặt xe buýt chắn ngang đường sát cây; đổi nhân vật `person #3` sang nhiều ngoại hình/trang phục khác nhau và tạo thêm frame người này bị thân xe buýt che khuất một nửa.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đường phố ban đêm, đường ướt, mưa hầu như không thấy. Xe buýt nằm ngang đường với phần đầu xe chạm/đè lên bó vỉa hè và chậu hoa bên phải, trông thiếu tự nhiên. `person #3` đi ở phía trước xe buýt, lộ hoàn toàn. Ở phía xa bên phải cạnh tòa nhà có bóng một xe màu đỏ nhỏ nhưng mờ và xa.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật. Tuy nhiên có nhãn `car #4` (`vis=0.012`, kích thước `77×5 px`) chỉ là một dải mảnh dưới gầm xe buýt bị che gần như hoàn toàn — cần lọc bỏ nhãn này vì visibility quá thấp và chiều cao chỉ 5 px.
- Cần cải thiện kịch bản: Thiết lập ngưỡng lọc nhãn tự động (ví dụ `visibility >= 0.1` và `bbox` tối thiểu `20×20 px`) để loại các box gầm xe; đặt xe buýt đúng làn đường, tránh đâm vào vỉa hè.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Ngã ba khu dân cư ban đêm, mặt đường ướt nhưng không thấy mưa rơi. Xe buýt nằm ngang đường, đầu xe sát mép vỉa hè bên phải. `person #3` đi ngang phía trước xe buýt (`vis=1.00`), cùng một nhân vật và tư thế lặp lại như các frame trước. Không có xe cộ hay người đi bộ khác.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) chính xác, sát vật, không sót nhãn.
- Cần cải thiện kịch bản: Đa dạng hóa model người đi bộ (tuổi tác, giới tính, trang phục tối/sáng màu) thay vì dùng lại đúng 1 nhân vật; thêm xe chạy tự do trên làn đường giao cắt.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đường nhiều làn ban đêm, ánh sáng và phản chiếu mặt đường ổn nhưng thiếu hạt mưa. Xe buýt nằm ngang đường, đuôi xe chồm lên dải phân cách/vỉa hè bên trái. `person #3` đi phía trước xe buýt; có thêm xe con màu xanh đậm (`car #12`) ở làn bên trái và một phần bánh/gầm xe (`car #7`) bị xe buýt che phía sau.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.94`, `207×71 px`) được gán nhãn tốt. Riêng `car #7` (`vis=0.183`, `82×18 px`) chỉ thấy phần gầm và bánh dưới gầm xe buýt (cao 18 px, dưới ngưỡng 20 px và bị `person #3` cắt ngang) — nên cân nhắc lọc bỏ hoặc chỉ giữ nếu cần ca che khuất nặng.
- Cần cải thiện kịch bản: Sửa vị trí xe buýt để không trèo lên vỉa hè trái; điều chỉnh góc camera/vị trí xe con phía sau sao cho xe con ló ra rõ hơn thay vì chỉ lộ gầm xe dưới gầm buýt.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh nằm hoàn toàn trong đường hầm với đèn trần chiếu sáng rực, sai lệch rõ rệt so với bối cảnh "chập tối, đêm mưa" của S-01 (không có mưa, ánh sáng nhân tạo sáng đều). Xe buýt nằm chắn ngang toàn bộ chiều rộng lòng hầm từ cột trụ bên trái đến tường gạch bên phải. `person #3` đi ngay trước xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) ôm sát vật. Nhãn `car #2` (`vis=0.031`, `38×9 px`) chỉ là một vệt nhỏ 9 px dưới gầm đuôi xe buýt, visibility quá thấp (3%), cần lọc bỏ.
- Cần cải thiện kịch bản: Loại bỏ các điểm spawn trong đường hầm khi sinh dữ liệu kịch bản trời mưa/chập tối; áp dụng bộ lọc `visibility` tối thiểu để bỏ `car #2`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố ban đêm trước tòa nhà có nhiều cục nóng điều hòa bên phải. Mặt đường ướt bóng nhưng không thấy hạt mưa. Xe buýt nằm ngang đường, bánh trước chạm/leo lên mép vỉa hè phải. `person #3` đi phía trước xe buýt, không có phương tiện hay người nào khác.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật, chính xác, không thiếu nhãn.
- Cần cải thiện kịch bản: Cho xe buýt chạy hoặc dừng đúng hướng làn đường, thêm xe con chạy phía trước và ít nhất 1–2 người đi bộ khác (trên vỉa hè hoặc khuất sau xe buýt) để đúng mật độ kịch bản.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong ngoại ô ban đêm; mặt đường phía trước lộ rõ các mảng lưới/khối đa giác texture không thật. Xe buýt nằm ngang đường, bánh trước đâm lên thảm cỏ/vỉa hè bên phải. `person #3` đi phía trước xe buýt, hoàn toàn vắng xe cộ khác và không thấy mưa rơi.
- Nhận xét nhãn: Nhãn `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) đúng và sát vật. Không có nhãn nhiễu.
- Cần cải thiện kịch bản: Tăng độ phân giải/chi tiết shader mặt đường ướt để tránh lộ ô vuông; kiểm tra ranh giới lòng đường (road spline) để xe buýt không đè lên cỏ/vỉa hè.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đoạn đường có tường gạch bên phải và vệt phản chiếu mặt đường bị chia ô vuông giả tạo rất rõ. Không thấy hạt mưa. Xe buýt nằm ngang đường, phần đầu tiến sát vào vỉa hè/cỏ bên phải; `person #3` đi ngay trước xe buýt, không có xe khác hay người khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và box chuẩn xác. Không sót nhãn.
- Cần cải thiện kịch bản: Giảm hiệu ứng phản xạ phẳng gây lỗi ô vuông trên mặt đường hoặc bật hiệu ứng hạt mưa/sương mù rõ hơn; tăng mật độ giao thông nền.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đường phố ban đêm cạnh tòa nhà cao tầng bên phải; mặt đường ướt vẫn lộ các ô vuông phản chiếu không thật và không thấy hạt mưa. Xe buýt nằm ngang chắn hết lòng đường, `person #3` đi sát phía trước bánh sau xe buýt (lộ 100%). Không có phương tiện nào khác.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) bám sát đối tượng, không có lỗi nhãn.
- Cần cải thiện kịch bản: Đặt người đi bộ ở vị trí khuất một phần sau đầu/đuôi xe buýt thay vì luôn đứng trước thân xe; bổ sung xe con và người đi bộ phụ.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đường có tường chắn bê tông bên phải (bối cảnh lặp lại với `1ec8b76a`); đèn pha xe buýt chiếu thẳng vào tường ở khoảng cách rất gần trông thiếu tự nhiên. `person #3` đi phía trước xe buýt. Phía sau đuôi xe buýt bên trái có một phần đầu xe con (`car #17`) ló ra, cùng một xe khác khuất dưới gầm xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #17` (`vis=0.265`, `23×29 px`) được gán nhãn hợp lý (trong đó `car #17` là ca bị che khuất một phần đáng giữ). Riêng `car #2` (`vis=0.028`, `80×6 px`) chỉ là khe gầm xe cao 6 px, cần lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ các nhãn `car` có `visibility < 0.1` hoặc chiều cao dưới `20 px`; tránh spawn xe buýt hướng thẳng vuông góc vào tường chắn.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Bối cảnh trùng lặp hoàn toàn khu vực tường chắn bê tông của `1ec8b76a` và `659549ba`. Xe buýt nằm ngang đường với đuôi xe vươn qua vỉa hè trái, `person #3` đi trước thân xe buýt, bên phải có xe thể thao màu đỏ (`car #14`) chạy trên nhánh đường phụ. Vẫn thiếu hạt mưa rõ rệt.
- Nhận xét nhãn: Tất cả 3 nhãn `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #14` (`vis=0.97`, `181×59 px`) đều rất sát vật, sạch và chính xác.
- Cần cải thiện kịch bản: Giảm số lần chọn trùng một vị trí trên bản đồ Town03 để tăng đa dạng bối cảnh; đặt xe buýt theo đúng hướng lưu thông và cho người đi bộ xuất hiện từ phía khuất của xe buýt.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tiếp tục lặp lại đoạn đường tường chắn bê tông bên phải. Mắc lỗi vật lý nghiêm trọng: cây cột đèn bên trái đâm xuyên qua phần đuôi xe buýt (thấy rõ chân cột lộ ra dưới gầm đuôi xe), đồng thời bánh sau xe buýt đè/lún vào dải vỉa hè trái và đầu xe sát tường bên phải. `person #3` đứng/đi gần bánh trước xe buýt (`vis=1.00`), không có xe cộ hay người đi bộ khác.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát vật, không sót nhãn; tuy nhiên do xe buýt bị cột đèn xuyên qua nên frame này bị lỗi vật lý, không nên dùng làm dữ liệu chuẩn.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm (collision check) với cột đèn và vật thể ven đường trước khi spawn xe buýt; giới hạn khoảng cách tối thiểu giữa các điểm lấy mẫu để tránh lặp nền cảnh và chỉnh vị trí để bánh xe không lún vào mép vỉa hè.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khu dân cư/công viên ban đêm, đường ướt nhưng không thấy hạt mưa. Xe buýt nằm ngang đường, đầu xe sát vỉa hè phải. Điểm tích cực là có thêm người đi bộ thứ hai (`person #7`, nữ mặc áo xanh đứng trên vỉa hè phải) bên cạnh `person #3` đang đi trước đầu xe buýt; tuy nhiên cả hai đều lộ 100% và không có xe cộ khác.
- Nhận xét nhãn: Cả 3 đối tượng `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #7` (`vis=1.00`, `53×187 px`) đều được gán nhãn chính xác, mask sát viền. Nên giữ cả hai người đi bộ.
- Cần cải thiện kịch bản: Nhân rộng việc sinh thêm các người đi bộ khác nhau như `person #7`, đồng thời cho một số người đi từ phía sau xe buýt để tạo tình huống bị che khuất.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Lặp lại đoạn đường tường gạch bên phải và cầu vượt xa bên trái (giống `5b7d2bfe`), mặt đường ướt lộ rõ các ô vuông ghép texture. Xe buýt nằm ngang đường, đầu xe trèo lên vỉa hè phải; `person #3` đi phía trước đuôi xe buýt. Không có xe con hay người khác.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát vật, không có lỗi nhãn.
- Cần cải thiện kịch bản: Sửa lỗi lặp cảnh và texture mặt đường; xoay hướng xe buýt hợp lý hơn và bổ sung xe chạy tự do trên đường.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường khu dân cư có hàng rào trắng bên phải, trời tối, mặt đường ướt bóng nhưng không thấy hạt mưa. Xe buýt nằm chắn ngang toàn bộ mặt đường, đuôi xe tràn lên vỉa hè trái và đầu xe sát hàng rào phải. `person #3` đi ở chính giữa phía trước xe buýt, đường hoàn toàn vắng xe khác.
- Nhận xét nhãn: Nhãn `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn xác, sát viền.
- Cần cải thiện kịch bản: Thu hẹp hoặc thay đổi góc đặt xe buýt (ví dụ đỗ sát lề phải) để không chắn kín đường bất hợp lý; thêm người băng qua từ phía đầu xe buýt bị khuất một phần.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư lớn ban đêm có đèn tín hiệu đỏ; mặt đường ướt, thiếu hạt mưa. Xe buýt nằm ngang giữa giao lộ, `person #3` đi ngang qua trước thân xe buýt (`vis=1.00`, góc nghiêng hẹp `27×126 px`). Giao lộ rộng nhưng hoàn toàn không có xe nào khác ngoài xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) được gán box và mask chính xác, ôm sát dáng người nghiêng.
- Cần cải thiện kịch bản: Với bối cảnh ngã tư có đèn đỏ, nên cho các xe dừng chờ hoặc xe chạy cắt ngang để đúng mật độ giao thông S-01; thêm vạch người đi bộ và người băng qua từ vùng khuất sau xe buýt.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đường dưới gầm cầu vượt/đường sắt trên cao ban đêm; ánh sáng đèn vàng từ trên xuống tạo bóng đổ rõ, đường ướt nhưng không thấy mưa. Xe buýt nằm ngang đường với đầu xe sát cột trụ bê tông bên phải. `person #3` đi phía trước gần đầu xe buýt, không có xe khác.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật, không sót nhãn.
- Cần cải thiện kịch bản: Tránh đặt xe buýt quá sát cột cầu; thay đổi vị trí `person #3` ra phía sau đầu xe buýt hoặc sau cột trụ để tạo đa dạng mức độ che khuất.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư dưới gầm cầu vượt ban đêm, đường ướt phản chiếu đèn pha. Xe buýt nằm ngang giữa ngã tư, `person #3` đi trước phần đuôi xe buýt. Bên trái phía sau xe buýt có xe con màu xanh đậm (`car #4`) bị che khuất một phần (lộ đầu xe và đèn pha) — đây là tình huống che khuất tự nhiên khá tốt.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.58`, `129×77 px`) đều gán rất chuẩn, nên giữ `car #4` làm mẫu che khuất. Tuy nhiên `car #2` (`vis=0.001`, `6×2 px`) chỉ là một chấm 2 pixel dưới gầm xe buýt — bắt buộc phải lọc bỏ.
- Cần cải thiện kịch bản: Áp dụng bộ lọc loại bỏ nhãn `visibility < 0.05` hoặc diện tích quá nhỏ (`< 20×20 px`); giữ bối cảnh ngã tư có nhiều xe tương tác như ảnh này nhưng xoay hướng xe buýt hợp lý hơn.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Tiếp tục là cảnh trong đường hầm sáng đèn nhân tạo (lặp lại lỗi bối cảnh của `40394169`), không có mưa hay bầu trời chập tối. Phần đuôi xe buýt bị cột trụ bê tông lớn bên trái che khuất một phần; `person #3` đi trước đầu xe buýt. Không có phương tiện khác.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.86`, bị cột hầm che phần đuôi) và `person #3` (`vis=1.00`) bám sát phần nhìn thấy, không sót nhãn.
- Cần cải thiện kịch bản: Loại bỏ khu vực đường hầm khỏi danh sách vị trí sinh ảnh cho kịch bản đêm mưa ngoài trời.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đường dưới gầm cầu vượt ban đêm (gần khu vực `a126bc19`), mặt đường ướt nhưng không thấy hạt mưa. Xe buýt nằm ngang đường với bánh trước đè lên vỉa hè phải; `person #3` đi chính giữa phía trước thân xe buýt. Đường vắng, không có xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có box và mask chính xác, sát vật.
- Cần cải thiện kịch bản: Đảm bảo xe buýt nằm trọn trong lòng đường và theo chiều làn xe; thêm người đi bộ khác hoặc xe chạy phía sau/trước.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cảnh trong đường hầm sáng đèn (sai thời tiết/ánh sáng S-01) và mắc lỗi vật lý nặng nhất lô: xe buýt đâm xuyên thẳng qua cột trụ bê tông lớn ở giữa lòng hầm, chia thân xe thành hai nửa. `person #3` đứng ngay sát cột trụ trong vùng tối, khó nhìn thấy trong ảnh RGB.
- Nhận xét nhãn: Về mặt kỹ thuật, mask của `bus #1` (`vis=0.66`, tách làm 2 phần hai bên cột) và `person #3` (`vis=1.00`) khớp với pixel hiển thị, nhưng toàn bộ frame là dữ liệu lỗi do xe xuyên cột, cần loại bỏ khỏi tập huấn luyện.
- Cần cải thiện kịch bản: Bắt buộc kiểm tra va chạm (bounding-box / mesh overlap) với kiến trúc tĩnh trước khi render; loại đường hầm khỏi kịch bản trời mưa.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Giao lộ/vòng xuyến ban đêm có vạch kẻ người đi bộ, đường ướt phản chiếu đèn nhưng thiếu hạt mưa. Xe buýt nằm ngang ngay phía sau vạch qua đường, `person #3` đi hơi chếch phía sau vạch thay vì đi trên vạch. Phía trước đầu xe buýt bên phải có một xe con màu đỏ (`car #6`) bị che một nửa — tình huống khá sát thực tế.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #6` (`vis=0.46`, `57×36 px`) đều chuẩn xác, nên giữ `car #6` làm mẫu che khuất. Tuy nhiên vẫn sót nhãn rác `car #2` (`vis=0.002`, `3×3 px`) ở gần lốp sau xe buýt — cần lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ nhãn có `visibility < 0.05` hoặc kích thước `< 20×20 px`; cho người đi bộ đi đúng trên vạch qua đường và thêm vài frame người bị đầu xe buýt che khuất một nửa.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đường dưới gầm cầu vượt ban đêm (lặp lại khu vực `a126bc19`), mặt đường lộ rõ các ô vuông texture giả và không thấy hạt mưa. Xe buýt nằm ngang đường, bánh trước trèo lên vỉa hè phải; `person #3` đi trước thân xe buýt. Ở rất xa cuối đường bên trái có một chấm sáng của xe con (`car #4`).
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chính xác. Riêng `car #4` (`vis=1.00`, kích thước chỉ `9×4 px`) quá nhỏ ở tít đằng xa, mắt thường hầu như không nhận ra là ô tô — nên lọc bỏ theo ngưỡng kích thước tối thiểu `20×20 px`.
- Cần cải thiện kịch bản: Thêm bộ lọc kích thước box tối thiểu cho các xe ở quá xa camera; sửa lỗi texture mặt đường và vị trí xe buýt đè vỉa hè.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Khu vực lối vào/ra hầm có tường bê tông lớn bên trái và tường chắn bên phải; mắc lỗi vật lý nghiêm trọng khi phần đuôi xe buýt đâm xuyên vào khối tường bê tông bên trái khiến đuôi xe bị tường cắt mất một đoạn (`vis=0.80`), còn đầu xe sát tường phải. `person #3` đứng trong vùng bóng tối sát tường bên trái, rất tối và khó phân biệt trong ảnh RGB. Không thấy mưa và không có xe khác.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.80`) và `person #3` (`vis=1.00`) khớp với pixel hiển thị, nhưng do lỗi vật lý nghiêm trọng (đuôi xe bị tường cắt xuyên) và người quá tối nên nên loại bỏ frame này khỏi tập huấn luyện.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm với tường/kiến trúc và tránh đặt cảnh tại miệng hầm hẹp; đảm bảo có nguồn sáng phụ hoặc đèn xe chiếu nhẹ để người đi bộ trong vùng tối vẫn giữ được độ tương phản hợp lý.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Ngã tư đô thị ban đêm, đường ướt phản chiếu nhẹ nhưng không thấy hạt mưa. Xe buýt nằm ngang đường, `person #3` đi phía trước gần đầu xe buýt; ngoài ra trên vỉa hè bên phải có thêm người đi bộ thứ hai (`person #29`, nam mặc áo caro đứng quay lưng). Chưa có xe con nào xung quanh.
- Nhận xét nhãn: Tất cả 3 nhãn `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #29` (`vis=1.00`, `40×92 px`) đều sạch, sát vật và đúng lớp.
- Cần cải thiện kịch bản: Bổ sung thêm xe con ở làn đối diện/phía trước và đa dạng hóa hướng di chuyển của `person #3` (ví dụ đi từ phía sau xe buýt băng ra).

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn tín hiệu ban đêm, mặt đường ướt bóng nhưng thiếu hạt mưa. Xe buýt nằm ngang đường, đầu xe sát cột đèn tín hiệu màu trắng bên phải; `person #3` đi phía trước bánh sau xe buýt. Không có xe cộ hay người khác xung quanh.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có box và mask sát vật, không sót nhãn.
- Cần cải thiện kịch bản: Đặt xe buýt theo hướng lưu thông qua ngã tư thay vì chắn ngang sát cột đèn; thêm xe tự do và người đi bộ bị che khuất một phần.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tiếp tục lặp lại đoạn đường tường chắn bê tông bên phải (tương tự `1ec8b76a`, `659549ba`, `6b3f55f3`, `72f550e0`). Đầu xe buýt chúc sát vào tường chắn bê tông, `person #3` đi gần bánh trước xe buýt. Không thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) gán chuẩn xác. Tuy nhiên nhãn `car #2` (`vis=0.094`, `81×11 px`) chỉ là một dải bánh/gầm xe rất mỏng dưới đuôi xe buýt (cao 11 px, visibility < 10%) — nên lọc bỏ.
- Cần cải thiện kịch bản: Bổ sung bộ lọc `visibility >= 0.1` và `min_size >= 20×20 px`; loại bỏ sự lặp lại của đoạn đường tường chắn bê tông và thay đổi góc đặt xe buýt.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Đặt xe buýt và kịch bản che khuất phi thực tế:** Cả 30/30 ảnh đều đặt xe buýt nằm chắn ngang 90° qua đường, gây nhiều lỗi vật lý nghiêm trọng (đâm xuyên cây `097fbf54`, xuyên cột đèn `72f550e0`, xuyên cột hầm `ba18d40f`, đuôi xe bị tường cắt xuyên `dc597ecd`, hoặc leo vỉa hè/húc sát tường); đồng thời chỉ có duy nhất 1 model người đi bộ (`person #3`) luôn đứng phía trước xe buýt (`vis=1.00`), không có frame nào người bị xe buýt che khuất một phần như mục tiêu kịch bản S-01.
  2. **Sai lệch thời tiết, ánh sáng và lỗi render:** Dù kịch bản đặt mưa 42 nhưng toàn lô hầu như không thấy hạt mưa rơi (chỉ có mặt đường bóng ướt, nhiều chỗ lộ rõ ô vuông texture giả như `506e3c94`, `5b7d2bfe`, `d5f2d73a`); ngoài ra có nhiều frame spawn trong đường hầm sáng đèn (`40394169`, `aa16401a`, `ba18d40f`) làm mất bối cảnh đêm mưa chập tối.
  3. **Nhiễu nhãn nhỏ / bị che gần hết và mật độ giao thông quá thưa:** Nhiều ảnh hoàn toàn trống trải (chỉ 1 xe buýt + 1 người, thiếu hẳn xe con và mật độ tối đa 40 xe / 20 người); đồng thời bộ sinh nhãn giữ lại nhiều box `car` rác chỉ thấy khe bánh dưới gầm xe buýt (`vis` từ `0.001` đến `0.094`, cao `2–11 px`) hoặc xe quá xa (`9×4 px` ở `d5f2d73a`).
- Tình huống còn thiếu:
  - Người đi bộ thực sự **bị xe buýt che khuất một phần** (ló nửa người từ đầu/đuôi xe buýt đang đỗ dọc đường hoặc từ sau xe buýt).
  - Sự đa dạng về đối tượng người đi bộ (trẻ em, người lớn nhiều trang phục, người đi xe hai bánh) và đa dạng loại xe (`car`, xe tải nhỏ, xe buýt ở nhiều góc độ).
  - Các tình huống thời tiết/ánh sáng khắc nghiệt thực sự (mưa nặng hạt làm nhòe kính/ánh đèn, sương mù dày, ngược sáng đèn pha) và đường hẹp/đông đúc đặc trưng giao thông thực tế (bối cảnh Việt Nam).
- Đề xuất kịch bản cho lần chạy sau:
  - **Sửa logic đặt xe buýt & người đi bộ:** Cho xe buýt chạy hoặc dừng dọc theo làn đường (góc tự nhiên 0°–30°), bật kiểm tra va chạm (collision check) với cây/cột/vỉa hè và loại bỏ các điểm spawn trong đường hầm. Tạo chuỗi frame liên tiếp khi người đi bộ bước từ phía bị xe buýt che ra vùng nhìn thấy (`visibility` tăng dần từ `0.2` → `0.5` → `1.0`).
  - **Tăng mật độ & đa dạng:** Bắt buộc spawn thêm 10–30 xe tự do và 5–15 người đi bộ đa dạng trang phục/chiều cao; giãn khoảng cách điểm lấy mẫu trên Town03 hoặc kết hợp thêm bản đồ khác (Town05/Town10) để tránh lặp cảnh tường chắn và gầm cầu.
  - **Chuẩn hóa thời tiết & hậu xử lý nhãn:** Tăng hiệu ứng hạt mưa/sương hoặc dùng shader kính ướt để mưa hiện rõ hơn; áp dụng bộ lọc nhãn đầu ra chỉ giữ đối tượng có `visibility >= 0.15` và kích thước bounding box tối thiểu `20×20 px` để loại bỏ hoàn toàn các box khe gầm xe.
