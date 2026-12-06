<p align="center">
  <img src=".github/assets/readme-banner.webp" alt="Bạn bán hàng, Bonbon đồng hành. Kinh doanh nhẹ nhàng, vận hành thông minh." width="100%">
</p>

# Bonbon

Bonbon là nền tảng đặt món dành cho các quán ăn trong khu dân cư nhỏ như chung cư hay khu công nghiệp. Khách đặt món từ những quán ở ngay gần nhà, quán tự giao trong bán kính của mình, và nền tảng thu hoa hồng thấp hơn các ứng dụng giao đồ ăn lớn.

Đây là repo tổng của dự án. Mã nguồn được tách thành các repo con và gắn vào đây qua git submodules: [bonbon-backend](https://github.com/JzangTran/bonbon-backend) chứa API viết bằng Spring Boot, [bonbon-web](https://github.com/JzangTran/bonbon-web) chứa trang đặt món, kênh người bán và trang quản trị viết bằng React, [bonbon-mobile](https://github.com/JzangTran/bonbon-mobile) chứa ứng dụng cho khách hàng và người bán viết bằng React Native, còn [bonbon-design](https://github.com/JzangTran/bonbon-design) là design system dùng chung. Repo tổng giữ thêm cấu hình triển khai trong `deploy/` và bộ test end-to-end trong `e2e/`.

Để bắt đầu, clone repo kèm các submodule rồi chạy `setup.sh` để cài các lệnh quản lý submodule:

```sh
git clone --recurse-submodules https://github.com/JzangTran/bonbon.git
cd bonbon && bash setup.sh
```

Hướng dẫn cài đặt môi trường, cách chạy từng phần, kiến trúc hệ thống và quy trình đóng góp được trình bày đầy đủ trong [Wiki](https://github.com/JzangTran/bonbon/wiki). Dự án do [@JzangTran](https://github.com/JzangTran) phát triển và duy trì.
