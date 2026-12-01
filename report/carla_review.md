# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hien trang: Bus nam ngang gan nhu chiem het trung tam; person lo ro phia truoc. Duong phan xa uot nhung hat mua khong thay ro. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Them frame bus chech 20-30 do va cho person lo 30-70% de co occlusion trung gian.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hien trang: Bus nam ngang, person o mep phai; nen tuong va den ro hon dau hieu mua. Bo cuc van dung S-01. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Tang xac suat car vao FOV va tao car o 3 muc gan/vua/xa, toi thieu khoang 20x20 px.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hien trang: Bus, person va vach duong ro; mat duong hoi uot nhung thieu mua lon truc tiep. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Tang rain intensity, them giot nuoc tren kinh va phan xa den pha de xac thuc dem mua.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hien trang: Bus o giua, person gan than xe va co car nen; canh co chieu sau hon nhung traffic thua. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 1, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Them nhieu nguoi, nguoi cam o va cac huong person cat ngang trai-phai.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hien trang: Bus chan duong cong, person o ben trai; cay va nen toi tao ca kho low-light. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 1, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung. Co 1 box visibility thap/rat nho, nen giu nhu mau kho nhung khong dung lam positive manh.
- Can cai thien kich ban: Them pha den do, xe dung noi duoi va tuong tac person-vehicle tai vach qua duong.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hien trang: Bus gan tuong/cot, person truoc xe; vung bong toi lon va tuong phan khong deu. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Randomize exposure, khoang cach bus 10/12 m va vi tri person theo chieu sau.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hien trang: Bus truoc vach qua duong, person o phia phai; day la frame gan giao lo nhat. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 2, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung. Co 1 box visibility thap/rat nho, nen giu nhu mau kho nhung khong dung lam positive manh.
- Can cai thien kich ban: Tao frame car dang vuot bus hoac di nguoc chieu de co quan he nguy hiem ro hon.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hien trang: Bus trong khu vuc co mai, person truoc xe; anh vang phan xa manh va canh hep. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 1, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung. Co 1 box visibility thap/rat nho, nen giu nhu mau kho nhung khong dung lam positive manh.
- Can cai thien kich ban: Tach nhom ham/duoi mai hoac bo sung frame ngoai troi mua de khong tron phan phoi.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hien trang: Bus giua pho, person phia truoc; mat duong sang nhung it car nhin thay. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Them xe con co box ro, tranh actor bi che hoan toan trong phan lon frame.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hien trang: Bus trung tam, person phia phai va co person xa; canh co chieu sau nhung van lap motif. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Them frame person vua lo khoi bus, person bi che mot phan va bus khong luon nam vuong ngang.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hien trang: Bus nam ngang gan nhu chiem het trung tam; person lo ro phia truoc. Duong phan xa uot nhung hat mua khong thay ro. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Them frame bus chech 20-30 do va cho person lo 30-70% de co occlusion trung gian.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hien trang: Bus nam ngang, person o mep phai; nen tuong va den ro hon dau hieu mua. Bo cuc van dung S-01. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Tang xac suat car vao FOV va tao car o 3 muc gan/vua/xa, toi thieu khoang 20x20 px.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hien trang: Bus, person va vach duong ro; mat duong hoi uot nhung thieu mua lon truc tiep. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 2, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung. Co 2 box visibility thap/rat nho, nen giu nhu mau kho nhung khong dung lam positive manh.
- Can cai thien kich ban: Tang rain intensity, them giot nuoc tren kinh va phan xa den pha de xac thuc dem mua.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hien trang: Bus o giua, person gan than xe va co car nen; canh co chieu sau hon nhung traffic thua. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 1, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Them nhieu nguoi, nguoi cam o va cac huong person cat ngang trai-phai.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hien trang: Bus chan duong cong, person o ben trai; cay va nen toi tao ca kho low-light. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Them pha den do, xe dung noi duoi va tuong tac person-vehicle tai vach qua duong.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hien trang: Bus gan tuong/cot, person truoc xe; vung bong toi lon va tuong phan khong deu. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 2, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Randomize exposure, khoang cach bus 10/12 m va vi tri person theo chieu sau.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hien trang: Bus truoc vach qua duong, person o phia phai; day la frame gan giao lo nhat. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Tao frame car dang vuot bus hoac di nguoc chieu de co quan he nguy hiem ro hon.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hien trang: Bus trong khu vuc co mai, person truoc xe; anh vang phan xa manh va canh hep. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Tach nhom ham/duoi mai hoac bo sung frame ngoai troi mua de khong tron phan phoi.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hien trang: Bus giua pho, person phia truoc; mat duong sang nhung it car nhin thay. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Them xe con co box ro, tranh actor bi che hoan toan trong phan lon frame.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hien trang: Bus trung tam, person phia phai va co person xa; canh co chieu sau nhung van lap motif. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Them frame person vua lo khoi bus, person bi che mot phan va bus khong luon nam vuong ngang.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hien trang: Bus nam ngang gan nhu chiem het trung tam; person lo ro phia truoc. Duong phan xa uot nhung hat mua khong thay ro. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 2, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung. Co 2 box visibility thap/rat nho, nen giu nhu mau kho nhung khong dung lam positive manh.
- Can cai thien kich ban: Them frame bus chech 20-30 do va cho person lo 30-70% de co occlusion trung gian.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hien trang: Bus nam ngang, person o mep phai; nen tuong va den ro hon dau hieu mua. Bo cuc van dung S-01. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Tang xac suat car vao FOV va tao car o 3 muc gan/vua/xa, toi thieu khoang 20x20 px.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hien trang: Bus, person va vach duong ro; mat duong hoi uot nhung thieu mua lon truc tiep. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Tang rain intensity, them giot nuoc tren kinh va phan xa den pha de xac thuc dem mua.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hien trang: Bus o giua, person gan than xe va co car nen; canh co chieu sau hon nhung traffic thua. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Them nhieu nguoi, nguoi cam o va cac huong person cat ngang trai-phai.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hien trang: Bus chan duong cong, person o ben trai; cay va nen toi tao ca kho low-light. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 2, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung. Co 2 box visibility thap/rat nho, nen giu nhu mau kho nhung khong dung lam positive manh.
- Can cai thien kich ban: Them pha den do, xe dung noi duoi va tuong tac person-vehicle tai vach qua duong.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hien trang: Bus gan tuong/cot, person truoc xe; vung bong toi lon va tuong phan khong deu. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 1, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung. Co 1 box visibility thap/rat nho, nen giu nhu mau kho nhung khong dung lam positive manh.
- Can cai thien kich ban: Randomize exposure, khoang cach bus 10/12 m va vi tri person theo chieu sau.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hien trang: Bus truoc vach qua duong, person o phia phai; day la frame gan giao lo nhat. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Tao frame car dang vuot bus hoac di nguoc chieu de co quan he nguy hiem ro hon.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hien trang: Bus trong khu vuc co mai, person truoc xe; anh vang phan xa manh va canh hep. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 2, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Tach nhom ham/duoi mai hoac bo sung frame ngoai troi mua de khong tron phan phoi.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hien trang: Bus giua pho, person phia truoc; mat duong sang nhung it car nhin thay. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 0, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung.
- Can cai thien kich ban: Them xe con co box ro, tranh actor bi che hoan toan trong phan lon frame.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hien trang: Bus trung tam, person phia phai va co person xa; canh co chieu sau nhung van lap motif. So voi S-01, bus/person dung muc tieu, con mua va mat do xe chua du ro.
- Nhan xet nhan: Nhan bus/person/car nhin thay: {'person': 1, 'car': 1, 'bus': 1}. Box cua vat nhin thay canh sat; actor bi che hoan toan de null la dung. Co 1 box visibility thap/rat nho, nen giu nhu mau kho nhung khong dung lam positive manh.
- Can cai thien kich ban: Them frame person vua lo khoi bus, person bi che mot phan va bus khong luon nam vuong ngang.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: bus nam ngang chiem trung tam; person thuong lo hoan toan va it muc che khuat trung gian; mat duong phan sang nhung mua/giot nuoc kho thay, car visible it.
- Tình huống còn thiếu: car gan-vua co box du lon, nhieu person cung luc, person ban che sau bus, bus chech, giao lo/gio dong va nhieu muc mua/suong.
- Đề xuất kịch bản cho lần chạy sau: tao ma tran khoang cach bus 10/12 m x goc 0/20/30 do x visibility person 1.0/0.7/0.4; tang car vao FOV; them giot nuoc kinh, den pha va frame giao lo. Dung G1-G5 trong SCENARIO.md de bu phan phoi.
