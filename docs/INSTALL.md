# Yêu cầu và hướng dẫn cài đặt

Hướng dẫn này cài PyChrono 10.0.0 để chạy các demo trong repo, viết cho Windows 10/11 64-bit. Trên Linux/macOS các bước tương tự (bỏ phần đường dẫn ổ D).

## 1. Yêu cầu

### Phần cứng
| Hạng mục | Tối thiểu | Ghi chú |
|---|---|---|
| Hệ điều hành | Windows 10/11 64-bit | PyChrono có bản cho linux-64, win-64, osx-arm64, linux-aarch64 |
| Dung lượng trống | **khoảng 4 GB** | ~2 GB gói tải về + ~2 GB môi trường đã giải nén |
| Ổ cài đặt | **ổ không phải ổ hệ thống (ví dụ D:)** | Gói Windows kéo theo thư viện CUDA rất lớn; cài vào ổ C dễ làm đầy ổ C và cài hỏng |
| RAM | 8 GB | Đoàn nhiều xe hoặc địa hình đất mềm cần nhiều hơn |
| Card đồ hoạ | không bắt buộc | **Bắt buộc GPU NVIDIA** nếu dùng camera, LiDAR, radar của Chrono::Sensor. IMU, GPS và động lực học xe chạy trên CPU |
| Quyền quản trị | không cần | Toàn bộ cài trong thư mục người dùng chọn |

### Phần mềm
| Phần mềm | Bắt buộc | Vai trò |
|---|---|---|
| micromamba (hoặc conda/Miniforge) | có | Cài PyChrono và các thư viện phụ thuộc |
| VS Code + extension **Python** (Microsoft) | khuyên dùng | Soạn, chạy và debug script |
| Git | khuyên dùng | Lấy repo này |
| Trình biên dịch C++ (MSVC), CMake, Eigen3, Irrlicht | chỉ khi build Chrono từ mã nguồn C++ | Không cần nếu chỉ dùng Python |

### Những gì PyChrono kéo theo khi cài
Gói `pychrono=10.0.0` cho Windows cài khoảng **167 gói** vào môi trường, gồm:
- Python 3.12, numpy, matplotlib.
- **Thư viện CUDA của NVIDIA** (libcublas, libcusparse, libcusolver, libcufft, libnpp, cuda-nvrtc…): dùng cho cảm biến GPU. Đây chỉ là thư viện nằm trong thư mục môi trường, **không phải driver** và không thay đổi driver card đồ hoạ.
- Intel MKL, OpenBLAS (đại số tuyến tính).
- Qt6/PySide6, VulkanSceneGraph, OpenSceneGraph, SDL3, Irrlicht (hiển thị 3D).
- assimp, GDAL, Boost… (đọc lưới 3D, dữ liệu địa hình).

Bản conda **không có** các module: SynChrono, ROS, FMI, Cascade, địa hình OpenCRG. Muốn dùng phải build Chrono từ mã nguồn C++.

## 2. Cài đặt bằng micromamba trên ổ D (khuyên dùng)

micromamba là một file chạy duy nhất, không cần cài, không ghi vào registry hay PATH.

1. Tải `micromamba.exe` (bản win-64) từ conda-forge hoặc trang phát hành của mamba, đặt vào ví dụ `D:\tools\micromamba.exe`.
2. Mở **Command Prompt**, đặt mọi thứ trên ổ D, kể cả file tạm:
   ```bat
   set MAMBA_ROOT_PREFIX=D:\mamba
   mkdir D:\mamba\tmp
   set TEMP=D:\mamba\tmp
   set TMP=D:\mamba\tmp
   ```
3. Tạo môi trường từ file `environment.yml` của repo (tải ~2 GB, 15–45 phút tuỳ mạng):
   ```bat
   cd D:\path\to\Tractor-semitrailer-Chrono
   D:\tools\micromamba.exe create -y -f environment.yml
   ```
4. Kiểm tra:
   ```bat
   D:\tools\micromamba.exe run -n chrono python -c "import pychrono, pychrono.vehicle as v; print(pychrono.GetChronoDataPath(), hasattr(v, 'Kraz'))"
   ```
   Kết quả đúng: in ra đường dẫn thư mục dữ liệu và `True`.

**Cách khác:** nếu đã có conda/Miniforge thì dùng `conda env create -f environment.yml`. Nên đặt `pkgs_dirs` và `envs_dirs` của conda sang ổ D trước (file `.condarc`).

## 3. Thiết lập VS Code

1. Cài extension **Python** (Microsoft), extension này đi kèm **Python Debugger**.
2. `Ctrl+Shift+P` → **Python: Select Interpreter** → chọn `D:\mamba\envs\chrono\python.exe`.
3. Chạy bằng **Run and Debug (F5)** hoặc terminal tích hợp. **Không dùng nút ▶ của extension Code Runner**: nó gọi Python mặc định của Windows và báo `ModuleNotFoundError: No module named 'pychrono'`.
4. Ví dụ `.vscode/launch.json`:
   ```json
   {
     "version": "0.2.0",
     "configurations": [
       {
         "name": "Demo: Steering controller",
         "type": "debugpy",
         "request": "launch",
         "program": "${workspaceFolder}/src/demos/python/vehicle/demo_VEH_SteeringController.py",
         "cwd": "${workspaceFolder}",
         "console": "integratedTerminal"
       }
     ]
   }
   ```

## 4. Chạy demo

```bat
D:\tools\micromamba.exe run -n chrono python src\demos\python\vehicle\demo_VEH_SteeringController.py
```

- Demo có cửa sổ 3D (Irrlicht) mở cửa sổ riêng, không nằm trong VS Code.
- Demo trong `src/demos/python/sensor/` dùng camera hoặc LiDAR cần GPU NVIDIA.
- Demo C++ (`src/demos/vehicle/...`) và C# chỉ để đọc; muốn chạy phải build Chrono từ mã nguồn đầy đủ.
- Tài liệu API đúng phiên bản: <https://api.projectchrono.org/10.0.0/>.

## 5. Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách xử lý |
|---|---|---|
| `No space left on device`, `InvalidArchiveError` khi cài | Ổ C đầy (gói tải về hoặc file tạm nằm trên ổ C) | Đặt `MAMBA_ROOT_PREFIX`, `TEMP`, `TMP` sang ổ D như mục 2; xoá thư mục cài dở trên ổ C |
| Bộ cài Miniforge chạy ở chế độ im lặng nhưng không cài được | Thường do ổ C hết chỗ | Dùng micromamba thay Miniforge |
| `ModuleNotFoundError: No module named 'pychrono'` | Chạy bằng Python khác (Code Runner, Python hệ thống) | Chọn đúng interpreter (mục 3) hoặc dùng `micromamba run -n chrono` |
| Lỗi nạp DLL khi chạy Python của môi trường mà không activate | Windows không tìm thấy `<env>\Library\bin` | Chạy qua `micromamba run -n chrono …`, hoặc thêm vào đầu script: `os.add_dll_directory(os.path.join(sys.prefix, "Library", "bin"))` |
| Hộp thoại "Error loading SDL3 library" khi gọi Python từ MATLAB (`system(...)`) | PATH của MATLAB chứa DLL trùng tên, Windows nạp nhầm | Không gọi PyChrono qua MATLAB; chạy từ terminal hoặc VS Code |
| Cảm biến camera/LiDAR báo lỗi OptiX | Không có GPU NVIDIA hoặc driver cũ | Chỉ dùng IMU/GPS, hoặc chạy trên máy có GPU NVIDIA |

## 6. Gỡ cài đặt

Xoá thư mục `D:\mamba` và file `micromamba.exe`. Không có gì được ghi vào registry hay PATH của Windows.
