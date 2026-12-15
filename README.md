# Robot Control — Lắp ráp & Điều khiển Robot 3D

Web app cho phép người dùng lắp ráp robot 3D từ 8 nhóm linh kiện, xoay mô hình 360°, quản lý tối đa 3 robot trong Xưởng, vào Phòng tập và chia sẻ lên Bảng tin.

## Yêu cầu môi trường

- **Java 21** (Backend Spring Boot `4.2.0` + Gradle)
- **Node.js 20.19+ (nhánh 20) hoặc 22.12+** (Frontend React `18.3.1` + Vite `8` + TypeScript)

## Chạy Backend (`backend/robot_control/`)

```powershell
cd backend/robot_control
.\gradlew.bat test
.\gradlew.bat bootRun
```

- API chạy tại: `http://localhost:8080/api`
- Spring Boot đọc `JWT_SECRET` từ môi trường PowerShell. Xem [hướng dẫn backend](backend/robot_control/HELP.md) để cấu hình JWT và bật profile `dev`.
- H2 Console (khi chạy profile `dev`): `http://localhost:8080/h2-console`

## Chạy Frontend (`frontend/`)

Mở một cửa sổ PowerShell tại thư mục gốc dự án để chạy frontend song song với backend.

```powershell
cd frontend
npm run dev
npm install
```

- Giao diện chạy tại: `http://localhost:5173`
- Biến môi trường trong `frontend/.env`: `VITE_API_URL=http://localhost:8080/api`

## Kiểm tra build & lint

```powershell
# Chạy từ thư mục gốc dự án
Push-Location backend/robot_control
.\gradlew.bat test build
Pop-Location

# Frontend
npm --prefix frontend run build
npm --prefix frontend run lint
```

## Tính năng và lộ trình

Trong Builder, chọn một bộ phận rồi mở **Hình dạng** để đổi hình và chỉnh riêng chiều rộng, cao, sâu. Chọn lăng trụ để đổi số cạnh và độ thuôn. Ở slot Đầu, chọn **Đầu tròn có khuôn mặt** và đổi **Biểu cảm**. Dùng các nút **Đứng yên**, **Đi bộ** và **Tấn công** để xem robot chuyển động với vũ khí đang lắp.

**Ngực** và **Bụng** chỉnh riêng. Dùng thanh **Độ nhô vũ khí** để đưa vũ khí xa cổ tay hơn. Trong Phòng tập, đạn bắt đầu từ đầu nòng và hình nhân xuất hiện lại ở vị trí khác sau khi bị hạ.

Chọn **Lắp bộ giáp Vanguard** để trang bị mũ, ngực, bụng, tay và chân kiểu giáp cơ khí. Các món Vanguard cũng xuất hiện riêng trong từng slot để phối cùng linh kiện khác.

Bấm **Lắp bộ giáp Kestrel** để trang bị mũ trinh sát, ngực có lõi phát sáng, khung eo, giáp tay và chân vát cạnh. Các món cũng có trong từng slot để lắp riêng và đổi màu.

Trong Phòng tập, bấm vào sân để điều khiển tâm ngắm bằng chuột. Dùng nút góc nhìn trên HUD để chuyển giữa camera cao sau robot và góc nhìn thứ nhất. Khi chuột đang khóa vào sân, phím `V` đổi góc nhìn nếu chưa được gán cho hành động khác. Nhấn `Esc` để hiện con trỏ và mở **Điều khiển** nếu cần đổi phím. Xem [PLAN.md](PLAN.md) để theo dõi tiến độ và [FEATURES.md](FEATURES.md) để đọc đặc tả Phase 6.
# RB-game
