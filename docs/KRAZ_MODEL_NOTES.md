# Ghi chú về mô hình Kraz trong Chrono 10.0.0

Những điểm cần biết trước khi dùng mô hình `pychrono.vehicle.Kraz` làm đối tượng nghiên cứu xe đầu kéo – sơ mi rơ moóc. Mỗi mục ghi rõ file nguồn trong repo để kiểm tra lại.

## 1. Cấu hình

| Thành phần | Giá trị | File |
|---|---|---|
| Đầu kéo | Kraz 64431, 3 trục, thân 10 000 kg, trọng tâm (-2.0, 0, 0.8) m | `src/chrono_models/vehicle/kraz/Kraz_tractor_Chassis.cpp` |
| Sơ mi rơ moóc | Krone Dry Liner, 3 trục, thân 20 000 kg, trọng tâm (-6, 0, 2) m | `Kraz_trailer_Chassis.cpp` |
| Treo đầu kéo | trục trước `ToeBarLeafspringAxle`, hai trục sau `LeafspringAxle` | `Kraz_tractor_FrontSuspension.cpp`, `Kraz_tractor_RearSuspension.cpp` |
| Treo rơ moóc | `LeafspringAxle` | `Kraz_trailer_Suspension.cpp` |
| Lái | tay đòn quay (RotaryArm) | `Kraz_tractor_Steering.cpp` |
| Truyền lực | động cơ và hộp số tự động dạng bảng tra | `Kraz_tractor_EngineSimpleMap.cpp`, `Kraz_tractor_AutomaticTransmissionSimpleMap.cpp` |
| Lốp | TMeasy | `Kraz_tractor_Tire.cpp`, `Kraz_trailer_Tire.cpp` |
| Mâm kéo | `ChChassisConnectorFifthWheel` | `src/chrono_vehicle/chassis/ChChassisConnectorFifthWheel.*` |

Nguồn thông số: catalogue của KrAZ và Krone (`data/vehicle/longhaul/README.md`).

## 2. Hạn chế cần lưu ý

1. **Mâm kéo khoá chuyển động lắc ngang (roll).** Mâm kéo được mô hình hoá bằng khớp các-đăng: rơ moóc chỉ quay tương đối theo chúi (pitch) và quay quanh trục đứng (yaw). Nếu nghiên cứu ổn định ngang hoặc lật, cần thay bằng khớp có độ cứng xoắn (`ChChassisConnectorTorsion`) hoặc tự viết khớp. Việc này phải sửa C++ và build lại.
2. **Thông số lốp là ước lượng, không phải đo.** Lốp TMeasy được sinh tự động từ cỡ lốp (12R20, load index 150, 8.5 bar) bằng hàm `GuessTruck80Par`. Nếu có file `.tir` của lốp thật, nên đổi sang `ChPac02Tire` (Magic Formula), lớp này đọc được file `.tir`.
3. **Nhíp được mô hình đơn giản.** `LeafspringAxle` là trục cứng cộng cặp lò xo – giảm chấn. Không có độ cứng xoắn và độ cứng ngang của bộ nhíp, không có ma sát giữa các lá. `SAELeafspringAxle` (mô hình 3 khâu theo SAE) sát thực tế hơn.
4. **Lò xo và giảm chấn:** lò xo tuyến tính (khoảng 1.03 MN/m mỗi bên ở trục sau đầu kéo, 0.71 MN/m ở rơ moóc), cộng vấu hạn chế hành trình phi tuyến (bảng lấy từ ADAMS/Car). Giảm chấn phi tuyến suy giảm, hệ số nén và trả khác nhau.
5. **Không có cầu cân bằng** ở cụm hai trục sau đầu kéo, nên tải không tự chia đều giữa hai trục.
6. **`Kraz.SetInitFwdVel()` chỉ gán vận tốc cho thân đầu kéo.** Rơ moóc và các bánh xe vẫn đứng yên lúc bắt đầu, khiến xe bị "giật" mất tốc độ (ví dụ từ 60 xuống khoảng 15 km/h). Cách khắc phục trong Python sau khi `Initialize()`:
   ```python
   v = 60 / 3.6
   for body in truck.GetSystem().GetBodies():
       if not body.IsFixed():
           body.SetPosDt(chrono.ChVector3d(v, 0, 0))
   for vh in (truck.GetTractor(), truck.GetTrailer()):
       for axle in vh.GetAxles():
           for wheel in axle.GetWheels():
               r = wheel.GetTire().GetRadius()
               wheel.GetSpindle().SetAngVelParent(chrono.ChVector3d(0, v / r, 0))
   ```
   (Đoạn trên giả định xe ban đầu hướng theo trục x.)

## 3. Truy xuất tín hiệu thường dùng (Python)

| Tín hiệu | Cách lấy |
|---|---|
| Đầu kéo, rơ moóc | `truck.GetTractor()`, `truck.GetTrailer()`; thân rơ moóc: `truck.GetTrailer().GetChassis().GetBody()` |
| Góc hướng | `rot.GetAxisX()` rồi `atan2(y, x)`; góc gập = yaw rơ moóc − yaw đầu kéo |
| Tốc độ quay quanh trục đứng | `tractor.GetChassisBody().GetAngVelLocal().z` |
| Gia tốc tại một điểm trên thân (hệ xe) | `tractor.GetPointAcceleration(chrono.ChVector3d(x, y, z))` |
| Góc lắc ngang | `tractor.GetRoll()` |
| Hành trình và lực treo | `suspension.GetSpringDeformation(side)`, `GetSpringForce(side)`, `GetShockLength(side)`, `GetShockVelocity(side)` |
| Lực lốp, độ trượt | `tire.ReportTireForce(terrain)`, `GetLongitudinalSlip()`, `GetSlipAngle()`, `GetDeflection()` |
| Tốc độ quay bánh | `wheel.GetSpindle().GetAngVelLocal()` hoặc `suspension.GetSpindleAngVel(side)` |

Tên hàm lấy từ các header trong `src/chrono_vehicle/` của repo này. Khi không chắc một hàm có trong bản Python, kiểm tra bằng `dir(...)` hoặc `help(...)`.

## 4. Demo có dùng Kraz

- `src/demos/vehicle/wheeled_tests/demo_VEH_Test_Cornering.cpp`, `demo_VEH_Test_Accel.cpp`: chọn model `KRAZ` trong `src/demos/vehicle/WheeledVehicleModels.h`.
- `src/demos/csharp/vehicle/demo_CS_VEH_Kraz_OpenLoop.cs`, `demo_CS_VEH_Kraz_ClosedLoop.cs`: cách khởi tạo cả tổ hợp.
- Chrono 10.0.0 chưa có demo Python riêng cho Kraz. Mẫu gần nhất để viết là `src/demos/python/vehicle/demo_VEH_SteeringController.py`: thay mẫu xe trong đó bằng `veh.Kraz()`.
