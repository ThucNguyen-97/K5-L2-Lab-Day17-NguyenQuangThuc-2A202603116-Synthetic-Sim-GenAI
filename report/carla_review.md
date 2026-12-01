# Báo cáo review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Bộ ảnh được đối chiếu với ảnh gốc trong `data/class_pack/road/qc/rgb/`; ảnh overlay dùng để kiểm tra [nhãn mô phỏng](../labels_carla/README.md). Mỗi ảnh được đánh giá theo ba khía cạnh: hiện trạng hình ảnh, chất lượng nhãn và khả năng cải thiện kịch bản.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hien trang: Xe buýt nằm gần ngang đường và che phần lớn tầm nhìn; người đi bộ đang băng qua phía trước xe buýt. Mặt đường có phản xạ ướt nhưng hiệu ứng mưa chưa rõ, ánh sáng chập tối chưa nổi bật và không thấy xe con phía trước hoặc xe chạy tự do.
- Nhan xet nhan: Nhãn bus và person đều có mặt đúng với vật thể quan sát được. Box bus bao phủ khá sát toàn bộ xe; box person bao quanh phần cơ thể nhìn thấy. Không thấy car rõ trong ảnh nên không phát hiện box car.
- Doi chieu S-01: Xe buýt nằm gần ngang đường và che phần lớn tầm nhìn; người đi bộ đang băng qua phía trước xe buýt. Hiệu ứng mưa chưa rõ, ánh sáng chập tối chưa nổi bật, xe con phía trước hoặc xe chạy tự do không thấy. Ảnh mới đạt một phần các điều kiện của S-01.
- Can cai thien kich ban: Tăng hiệu ứng mưa và giọt nước trên kính; làm rõ ánh sáng chập tối và phản xạ mặt đường; bổ sung ít nhất một xe con ở phía trước hoặc trong vùng nhìn thấy; tạo thêm frame người đi bộ chỉ lộ một phần sau bus để tăng mức độ che khuất và đa dạng dữ liệu.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hien trang: Bus nam ngang, person o mep phai; nen tuong va den ro hon dau hieu mua. Doi chieu S-01: dat bus gan nhu ngang duong va person o vung truoc xe; chua dat ro yeu cau mua dem va xe con trong FOV.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Tang xac suat car vao FOV va tao car o 3 muc gan/vua/xa, toi thieu khoang 20x20 px.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hien trang: Bus, person va vach duong ro; mat duong hoi uot nhung thieu mua lon truc tiep. Doi chieu S-01: dat quan he bus-person va anh chieu toi; chua dat ro muc mua 42 va hieu ung mua tren camera.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Tang rain intensity, them giot nuoc tren kinh va phan xa den pha de xac thuc dem mua.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hien trang: Bus o giua, person gan than xe va co car nen; canh co chieu sau hon nhung traffic thua. Doi chieu S-01: dat bus che tam nhin va co car phu; chua dat mat do giao thong cao va person bang ngang ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 1, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Them nhieu nguoi, nguoi cam o va cac huong person cat ngang trai-phai.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hien trang: Bus chan duong cong, person o ben trai; cay va nen toi tao ca kho low-light. Doi chieu S-01: dat ca kho va bus che mot phan tam nhin; chua the hien ro person cat ngang va mua dang roi.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 1, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung. Co 1 box visibility thap/rat nho, nen giu nhu mau kho nhung khong dung lam positive manh.
- Can cai thien kich ban: Them pha den do, xe dung noi duoi va tuong tac person-vehicle tai vach qua duong.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hien trang: Bus gan tuong/cot, person truoc xe; vung bong toi lon va tuong phan khong deu. Doi chieu S-01: dat dieu kien chieu toi va bus gan 10-12 m; chua xac nhan duoc person bi che sau bus va mat do xe yeu.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Randomize exposure, khoang cach bus 10/12 m va vi tri person theo chieu sau.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hien trang: Bus truoc vach qua duong, person o phia phai; day la frame gan giao lo nhat. Doi chieu S-01: dat boi canh person truoc bus tai vach qua duong; chua dat tinh huong person bang ngang va giao thong dong.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 2, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung. Co 1 box visibility thap/rat nho, nen giu nhu mau kho nhung khong dung lam positive manh.
- Can cai thien kich ban: Tao frame car dang vuot bus hoac di nguoc chieu de co quan he nguy hiem ro hon.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hien trang: Bus trong khu vuc co mai, person truoc xe; anh vang phan xa manh va canh hep. Doi chieu S-01: dat bus-person nhung bi gioi han tam nhin; chua dat canh ngoai troi mua voi giot nuoc va phan xa den pha.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 1, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung. Co 1 box visibility thap/rat nho, nen giu nhu mau kho nhung khong dung lam positive manh.
- Can cai thien kich ban: Tach nhom ham/duoi mai hoac bo sung frame ngoai troi mua de khong tron phan phoi.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hien trang: Bus giua pho, person phia truoc; mat duong sang nhung it car nhin thay. Doi chieu S-01: dat bus gan nhu ngang duong va person truoc xe; chua dat yeu cau co xe con phia truoc va xe chay tu do.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Them xe con co box ro, tranh actor bi che hoan toan trong phan lon frame.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hien trang: Bus trung tam, person phia phai va co person xa; canh co chieu sau nhung van lap motif. Doi chieu S-01: dat bus-person va co them actor xa; chua dat su da dang ve vi tri, muc che khuat va mat do giao thong.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Them frame person vua lo khoi bus, person bi che mot phan va bus khong luon nam vuong ngang.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hien trang: Bus nam ngang gan nhu chiem het trung tam; person lo ro phia truoc. Duong phan xa uot nhung hat mua khong thay ro. Doi chieu S-01: dat bus gan nhu ngang duong va person o truoc bus; chua the hien ro mua 42, mat do xe va hanh dong person bang ngang.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Them frame bus chech 20-30 do va cho person lo 30-70% de co occlusion trung gian.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hien trang: Bus nam ngang, person o mep phai; nen tuong va den ro hon dau hieu mua. Doi chieu S-01: dat bus gan nhu ngang duong va person o vung truoc xe; chua dat ro yeu cau mua dem va xe con trong FOV.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Tang xac suat car vao FOV va tao car o 3 muc gan/vua/xa, toi thieu khoang 20x20 px.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hien trang: Bus, person va vach duong ro; mat duong hoi uot nhung thieu mua lon truc tiep. Doi chieu S-01: dat quan he bus-person va anh chieu toi; chua dat ro muc mua 42 va hieu ung mua tren camera.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 2, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung. Co 2 box visibility thap/rat nho, nen giu nhu mau kho nhung khong dung lam positive manh.
- Can cai thien kich ban: Tang rain intensity, them giot nuoc tren kinh va phan xa den pha de xac thuc dem mua.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hien trang: Bus o giua, person gan than xe va co car nen; canh co chieu sau hon nhung traffic thua. Doi chieu S-01: dat bus che tam nhin va co car phu; chua dat mat do giao thong cao va person bang ngang ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 1, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Them nhieu nguoi, nguoi cam o va cac huong person cat ngang trai-phai.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hien trang: Bus chan duong cong, person o ben trai; cay va nen toi tao ca kho low-light. Doi chieu S-01: dat ca kho va bus che mot phan tam nhin; chua the hien ro person cat ngang va mua dang roi.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Them pha den do, xe dung noi duoi va tuong tac person-vehicle tai vach qua duong.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hien trang: Bus gan tuong/cot, person truoc xe; vung bong toi lon va tuong phan khong deu. Doi chieu S-01: dat dieu kien chieu toi va bus gan 10-12 m; chua xac nhan duoc person bi che sau bus va mat do xe yeu.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 2, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Randomize exposure, khoang cach bus 10/12 m va vi tri person theo chieu sau.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hien trang: Bus truoc vach qua duong, person o phia phai; day la frame gan giao lo nhat. Doi chieu S-01: dat boi canh person truoc bus tai vach qua duong; chua dat tinh huong person bang ngang va giao thong dong.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Tao frame car dang vuot bus hoac di nguoc chieu de co quan he nguy hiem ro hon.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hien trang: Bus trong khu vuc co mai, person truoc xe; anh vang phan xa manh va canh hep. Doi chieu S-01: dat bus-person nhung bi gioi han tam nhin; chua dat canh ngoai troi mua voi giot nuoc va phan xa den pha.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Tach nhom ham/duoi mai hoac bo sung frame ngoai troi mua de khong tron phan phoi.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hien trang: Bus giua pho, person phia truoc; mat duong sang nhung it car nhin thay. Doi chieu S-01: dat bus gan nhu ngang duong va person truoc xe; chua dat yeu cau co xe con phia truoc va xe chay tu do.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Them xe con co box ro, tranh actor bi che hoan toan trong phan lon frame.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hien trang: Bus trung tam, person phia phai va co person xa; canh co chieu sau nhung van lap motif. Doi chieu S-01: dat bus-person va co them actor xa; chua dat su da dang ve vi tri, muc che khuat va mat do giao thong.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Them frame person vua lo khoi bus, person bi che mot phan va bus khong luon nam vuong ngang.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hien trang: Bus nam ngang gan nhu chiem het trung tam; person lo ro phia truoc. Duong phan xa uot nhung hat mua khong thay ro. Doi chieu S-01: dat bus gan nhu ngang duong va person o truoc bus; chua the hien ro mua 42, mat do xe va hanh dong person bang ngang.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 2, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung. Co 2 box visibility thap/rat nho, nen giu nhu mau kho nhung khong dung lam positive manh.
- Can cai thien kich ban: Them frame bus chech 20-30 do va cho person lo 30-70% de co occlusion trung gian.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hien trang: Bus nam ngang, person o mep phai; nen tuong va den ro hon dau hieu mua. Doi chieu S-01: dat bus gan nhu ngang duong va person o vung truoc xe; chua dat ro yeu cau mua dem va xe con trong FOV.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Tang xac suat car vao FOV va tao car o 3 muc gan/vua/xa, toi thieu khoang 20x20 px.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hien trang: Bus, person va vach duong ro; mat duong hoi uot nhung thieu mua lon truc tiep. Doi chieu S-01: dat quan he bus-person va anh chieu toi; chua dat ro muc mua 42 va hieu ung mua tren camera.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Tang rain intensity, them giot nuoc tren kinh va phan xa den pha de xac thuc dem mua.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hien trang: Bus o giua, person gan than xe va co car nen; canh co chieu sau hon nhung traffic thua. Doi chieu S-01: dat bus che tam nhin va co car phu; chua dat mat do giao thong cao va person bang ngang ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Them nhieu nguoi, nguoi cam o va cac huong person cat ngang trai-phai.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hien trang: Bus chan duong cong, person o ben trai; cay va nen toi tao ca kho low-light. Doi chieu S-01: dat ca kho va bus che mot phan tam nhin; chua the hien ro person cat ngang va mua dang roi.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 2, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung. Co 2 box visibility thap/rat nho, nen giu nhu mau kho nhung khong dung lam positive manh.
- Can cai thien kich ban: Them pha den do, xe dung noi duoi va tuong tac person-vehicle tai vach qua duong.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hien trang: Bus gan tuong/cot, person truoc xe; vung bong toi lon va tuong phan khong deu. Doi chieu S-01: dat dieu kien chieu toi va bus gan 10-12 m; chua xac nhan duoc person bi che sau bus va mat do xe yeu.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 1, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung. Co 1 box visibility thap/rat nho, nen giu nhu mau kho nhung khong dung lam positive manh.
- Can cai thien kich ban: Randomize exposure, khoang cach bus 10/12 m va vi tri person theo chieu sau.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hien trang: Bus truoc vach qua duong, person o phia phai; day la frame gan giao lo nhat. Doi chieu S-01: dat boi canh person truoc bus tai vach qua duong; chua dat tinh huong person bang ngang va giao thong dong.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Tao frame car dang vuot bus hoac di nguoc chieu de co quan he nguy hiem ro hon.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hien trang: Bus trong khu vuc co mai, person truoc xe; anh vang phan xa manh va canh hep. Doi chieu S-01: dat bus-person nhung bi gioi han tam nhin; chua dat canh ngoai troi mua voi giot nuoc va phan xa den pha.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 2, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Tach nhom ham/duoi mai hoac bo sung frame ngoai troi mua de khong tron phan phoi.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hien trang: Bus giua pho, person phia truoc; mat duong sang nhung it car nhin thay. Doi chieu S-01: dat bus gan nhu ngang duong va person truoc xe; chua dat yeu cau co xe con phia truoc va xe chay tu do.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Them xe con co box ro, tranh actor bi che hoan toan trong phan lon frame.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hien trang: Bus trung tam, person phia phai va co person xa; canh co chieu sau nhung van lap motif. Doi chieu S-01: dat bus-person va co them actor xa; chua dat su da dang ve vi tri, muc che khuat va mat do giao thong.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 1, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung. Co 1 box visibility thap/rat nho, nen giu nhu mau kho nhung khong dung lam positive manh.
- Can cai thien kich ban: Them frame person vua lo khoi bus, person bi che mot phan va bus khong luon nam vuong ngang.

## Tổng kết và đánh giá cả lô

### 1. Hiện trạng dữ liệu

- **Bus:** xuất hiện khá ổn định nhưng thường nằm ngang, chiếm vùng trung tâm và tạo bố cục lặp lại. Cách đặt này giúp kiểm tra bus dễ dàng nhưng chưa đại diện cho nhiều góc nhìn thực tế như bus đi cùng chiều, quay chéo, đi vào giao lộ hoặc chỉ xuất hiện một phần ở mép ảnh.
- **Person:** phần lớn person lộ khá rõ và đứng gần bus. Lô ảnh còn ít trường hợp person bị che một phần, đi cắt ngang, đứng ở nhiều khoảng cách hoặc xuất hiện đồng thời theo nhóm.
- **Car:** car xuất hiện không đều; nhiều ảnh không có car nhìn rõ hoặc car ở xa, kích thước box nhỏ. Điều này làm lô dữ liệu chưa đủ tốt để đánh giá khả năng nhận diện car trong điều kiện đông xe.
- **Thời tiết và ánh sáng:** mặt đường có dấu hiệu phản xạ ướt và một số ảnh có vùng tối, nhưng mưa, giọt nước trên kính, sương và phản xạ đèn chưa thể hiện mạnh. Vì vậy, yếu tố thời tiết chưa tạo ra khác biệt rõ giữa các ảnh.
- **Đa dạng bối cảnh:** một số nhóm ảnh lặp lại nền đường, vị trí bus và cách bố trí person. Các ảnh vẫn phù hợp mục tiêu S-01, nhưng độ đa dạng của kịch bản còn hạn chế.

### 2. Chất lượng nhãn

- Các lớp chính `person`, `car`, `bus` được sử dụng đúng taxonomy của bài.
- Các box nhìn chung bám theo phần vật thể quan sát được; actor bị che hoàn toàn được loại khỏi phần nhìn thấy là hợp lý.
- Một số box nhỏ hoặc visibility thấp nên được giữ như **hard case**, không nên xem là mẫu positive mạnh để đánh giá chất lượng nhận diện thông thường.
- Khi dùng lô này cho huấn luyện hoặc benchmark, nên tách riêng các ảnh có vật thể quá nhỏ, bị che nhiều hoặc nằm sát biên ảnh để tránh làm sai lệch kết quả.

### 3. Tình huống còn thiếu

- Person bị bus che 30–70%, chỉ lộ đầu hoặc thân người.
- Hai hoặc nhiều person cùng xuất hiện, có hướng di chuyển khác nhau.
- Car ở ba mức khoảng cách gần, trung bình và xa, với kích thước box tối thiểu đủ để nhận diện.
- Bus quay chéo 20–30°, đi cùng chiều, đi ngược chiều hoặc chỉ chiếm một phần khung hình.
- Giao lộ đông xe, car vượt bus, người băng qua đường và tình huống tương tác person–vehicle.
- Mưa lớn, sương mù, giọt nước trên kính, đèn pha và phản xạ mặt đường ở nhiều mức cường độ.

### 4. Đề xuất kịch bản cho lần chạy sau

Nên tạo ma trận dữ liệu theo các biến: khoảng cách bus 10/12 m; góc bus 0/20/30°; visibility của person 1.0/0.7/0.4; mật độ car thấp/vừa/cao; và cường độ mưa nhẹ/vừa/nặng. Mỗi tổ hợp nên có nhiều vị trí camera và hướng di chuyển khác nhau. Đồng thời cần tăng xác suất car vào vùng nhìn thấy, thêm person bị che một phần, bổ sung bối cảnh giao lộ và ghi nhận rõ các hard case trong metadata.

### Kết luận

Lô CARLA hiện tại **đủ để review 30 ảnh và xác nhận các lớp nhãn cơ bản**, nhưng chưa đủ đa dạng để đại diện cho toàn bộ kịch bản giao thông mưa có bus, car và person. Vấn đề ưu tiên cần cải thiện là giảm bố cục bus nằm ngang lặp lại, tăng car nhìn rõ, tạo nhiều mức che khuất person và làm cho hiệu ứng mưa/ánh sáng thể hiện trực tiếp hơn.
