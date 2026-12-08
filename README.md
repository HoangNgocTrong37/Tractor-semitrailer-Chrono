# Tractor-semitrailer-Chrono

Bản rút gọn của [Project Chrono](https://github.com/projectchrono/chrono), **phiên bản 10.0.0** (tag `10.0.0`). Repo chỉ giữ những phần liên quan trực tiếp tới đối tượng nghiên cứu: xe đầu kéo – sơ mi rơ moóc (Kraz 64431 + Krone Dry Liner), cùng mâm kéo, lốp, hệ thống treo, mặt đường, bộ lái và cảm biến.

Các phần khác của Chrono được lược bỏ: xe bánh xích, chất lỏng (FSI), vật liệu hạt (DEM/CRM), robot, các mẫu xe khác.

> **Repo này dùng để đọc và tham khảo mã, không để build.** Mô phỏng vẫn chạy bằng PyChrono 10.0.0 cài đầy đủ (xem mục "Chạy mô phỏng"). Các file được chép nguyên văn từ tag `10.0.0`, giữ nguyên đường dẫn gốc để dễ đối chiếu với repo Chrono đầy đủ.

## Nội dung

### Mô hình xe đầu kéo – sơ mi rơ moóc
| Đường dẫn | Nội dung |
|---|---|
| `src/chrono_models/vehicle/kraz/` | Toàn bộ mô hình Kraz: `Kraz` (tổ hợp), `Kraz_tractor_*` (đầu kéo 3 trục: chassis, treo trước/sau, lái, truyền lực, động cơ, hộp số, phanh, bánh, lốp), `Kraz_trailer_*` (sơ mi rơ moóc 3 trục) |
| `data/vehicle/longhaul/` | Lưới 3D của Kraz/Krone và nguồn thông số (`README.md`) |

### Lớp nền Chrono::Vehicle liên quan
| Đường dẫn | Nội dung |
|---|---|
| `src/chrono_vehicle/chassis/ChChassisConnectorFifthWheel.*` | **Mâm kéo** (khớp các-đăng: cho pitch và yaw, khoá roll) |
| `src/chrono_vehicle/chassis/ChChassisConnectorTorsion.*`, `ChChassisConnectorHitch.*` | Các kiểu khớp nối chassis thay thế |
| `src/chrono_vehicle/chassis/ChassisConnectorFifthWheel.*` | Mâm kéo định nghĩa bằng JSON |
| `src/chrono_vehicle/wheeled_vehicle/ChWheeledTrailer.*`, `vehicle/WheeledTrailer.*` | Lớp rơ moóc (C++ và JSON) |
| `src/chrono_vehicle/wheeled_vehicle/suspension/` | Treo nhíp: `ChLeafspringAxle`, `ChToeBarLeafspringAxle` (Kraz đang dùng), `ChSAELeafspringAxle` (chi tiết hơn) |
| `src/chrono_vehicle/wheeled_vehicle/tire/` | Lốp `ChTMeasyTire` (Kraz đang dùng), `ChPac02Tire` / `Pac02Tire` (Magic Formula, đọc file `.tir`) |
| `src/chrono_vehicle/wheeled_vehicle/Ch{WheeledVehicle,Axle,Wheel,Tire,Suspension,Steering}.h` | Giao diện truy xuất trạng thái: lực lốp, hành trình treo, tốc độ bánh… |
| `src/chrono_vehicle/Ch{Vehicle,Chassis,Driver,Terrain,SubsysDefs}.h` | Giao diện chung của xe |
| `src/chrono_vehicle/driver/` | `ChPathFollowerDriver`, `ChPathFollowerACCDriver` (bám quỹ đạo, ACC) |
| `src/chrono_vehicle/utils/ChVehiclePath.*` | Quỹ đạo mẫu: chuyển làn kép, vòng tròn… |
| `src/chrono_vehicle/terrain/` | `RigidTerrain` (mặt đường cứng, lưới, ảnh độ cao), `SCMTerrain.h` (đất mềm) |
| `src/chrono/utils/ChFilters.*` | Bộ lọc và đánh giá rung động theo ISO 2631 |

### Cảm biến (Chrono::Sensor)
| Đường dẫn | Nội dung |
|---|---|
| `src/chrono_sensor/sensors/ChIMUSensor.*`, `ChGPSSensor.*` | Gia tốc kế, con quay, la bàn từ, GPS (chạy trên CPU) |
| `src/chrono_sensor/sensors/ChLidarSensor.h`, `ChCameraSensor.h` | LiDAR, camera (cần GPU) |
| `src/chrono_sensor/sensors/ChNoiseModel.h`, `ChSensor.h` | Mô hình nhiễu cảm biến, lớp cơ sở |

### Demo
| Đường dẫn | Nội dung |
|---|---|
| `src/demos/python/vehicle/demo_VEH_SteeringController.py` | Vòng lặp mô phỏng Python với bộ lái bám quỹ đạo |
| `src/demos/python/vehicle/demo_VEH_TwoCars.py` | Nhiều xe trong cùng một mô phỏng (nền cho đoàn xe) |
| `src/demos/python/vehicle/demo_VEH_TrailerJSON.py` | Xe kéo rơ moóc định nghĩa bằng JSON |
| `src/demos/python/vehicle/demo_VEH_MAN_10t.py` | Xe tải nhiều trục |
| `src/demos/python/vehicle/demo_VEH_RigidTerrain.py`, `demo_VEH_DeformableSoil.py` | Mặt đường cứng nhiều đoạn; đất mềm |
| `src/demos/python/vehicle/demo_VEH_TireTestRig.py` | Bệ thử lốp: lấy đường đặc tính lực lốp |
| `src/demos/python/vehicle/demo_VEH_SuspensionTestRig.py` | Bệ thử treo |
| `src/demos/python/sensor/demo_SEN_{sensors,lidar,camera,HMMWV}.py` | IMU/GPS, LiDAR, camera, cảm biến gắn trên xe |
| `src/demos/vehicle/wheeled_tests/demo_VEH_Test_{Cornering,Accel,ISO2631_Ride}.cpp` | Bài thử vào cua, tăng tốc, độ êm dịu (chọn model `KRAZ` trong `WheeledVehicleModels.h`) |
| `src/demos/vehicle/terrain/demo_VEH_RigidTerrain_WheeledVehicle.cpp` | Xe trên mặt đường cứng |
| `src/demos/sensor/demo_SEN_{GPSIMU,lidar}.cpp` | Cảm biến (C++) |
| `src/demos/csharp/vehicle/demo_CS_VEH_Kraz_{OpenLoop,ClosedLoop}.cs` | Ví dụ khởi tạo tổ hợp Kraz dễ đọc nhất |

## Chạy mô phỏng

- **Yêu cầu hệ thống, cài đặt, thiết lập VS Code, lỗi thường gặp:** xem [`docs/INSTALL.md`](docs/INSTALL.md). Tóm tắt: cần khoảng 4 GB trống trên ổ không phải ổ hệ thống; GPU NVIDIA chỉ bắt buộc khi dùng camera/LiDAR.
- **Đặc điểm và hạn chế của mô hình Kraz, cách lấy tín hiệu:** xem [`docs/KRAZ_MODEL_NOTES.md`](docs/KRAZ_MODEL_NOTES.md).

Cài nhanh bằng file môi trường của repo (PyChrono 10.0.0, đã gồm dữ liệu và các module vehicle, sensor, irrlicht):

```
micromamba create -f environment.yml        # hoặc: conda env create -f environment.yml
micromamba run -n chrono python src/demos/python/vehicle/demo_VEH_SteeringController.py
```

Tài liệu API đúng phiên bản: <https://api.projectchrono.org/10.0.0/>. Chương nên đọc: `vehicle_overview.html`, `vehicle_chassis.html`, `wheeled_tire.html`, `wheeled_suspension.html`, `vehicle_terrain.html`, `vehicle_driver.html`.

## Giấy phép

Mã Chrono được phân phối theo giấy phép BSD-3 của Project Chrono (xem `LICENSE`). Các file trong repo này giữ nguyên thông báo bản quyền gốc.
