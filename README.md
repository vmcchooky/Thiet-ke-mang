# Thiết Kế Hệ Thống Mạng Toàn Diện Cho Công Ty SmartTech

## 📖 Giới thiệu
Dự án này là đồ án môn học "Thiết Kế Mạng" tại Đại học Tôn Đức Thắng. Mục tiêu là xây dựng một hạ tầng mạng hiện đại, bảo mật và hiệu suất cao cho công ty SmartTech. [cite_start]Công ty sở hữu tòa nhà 3 tầng với các phòng ban chức năng (Kinh doanh, CSKH, Kỹ thuật, Ban giám đốc) và một Trung tâm dữ liệu (Data Center)[cite: 5, 232].

[cite_start]Hệ thống được thiết kế để đảm bảo hoạt động liên tục (High Availability), bảo mật cao và khả năng mở rộng 50% trong tương lai[cite: 254].

## 👥 Nhóm thực hiện (Nhóm 03)
* [cite_start]**Võ Mạnh Cường** - 52200319 [cite: 6]
* [cite_start]**Võ Thị Lan Chi** - 52200320 [cite: 6]
* **GVHD:** ThS. [cite_start]Lê Viết Thanh [cite: 6]

## 🏗 Kiến trúc & Công nghệ

### Mô hình mạng
Dự án sử dụng mô hình **Three-Tier Architecture** (Ba tầng) bao gồm:
* [cite_start]**Core Layer:** Sử dụng Switch Nexus chịu tải lớn, định tuyến tốc độ cao[cite: 117].
* **Distribution Layer:** Quản lý chính sách, định tuyến giữa các VLAN.
* [cite_start]**Access Layer:** Kết nối thiết bị đầu cuối[cite: 109].

### Công nghệ & Giao thức chính
* [cite_start]**VLAN/Trunking:** Phân chia mạng thành 5 VLAN chức năng (Kỹ thuật, CSKH, Server, Kinh doanh, Giám đốc)[cite: 260].
* [cite_start]**VXLAN:** Mở rộng mạng LAN trên nền tảng Layer 3[cite: 151].
* [cite_start]**Routing:** Sử dụng OSPF cho định tuyến động nội bộ[cite: 171].
* [cite_start]**Redundancy (Dự phòng):** VRRP/HSRP để đảm bảo gateway luôn sẵn sàng[cite: 164].
* **Security:**
    * [cite_start]Firewall Cisco ASA quản lý vùng DMZ (Web/Mail/DNS) và mạng nội bộ[cite: 416].
    * [cite_start]VPN (Site-to-Site & Remote Access) cho kết nối từ xa an toàn[cite: 190].
* [cite_start]**Cabling:** Cáp quang OM4 (Backbone) và Cat6a (Access)[cite: 340].


## 🛠 Thiết bị phần cứng (Dự kiến)

| Thiết bị | Model | Số lượng | Mục đích |
| :--- | :--- | :--- | :--- |
| **Router** | CISCO ISR4221/K9 | 1 | [cite_start]Kết nối ISP, VPN Gateway [cite: 485] |
| **Switch Core** | CISCO NEXUS 93180YC-EX | 2 | [cite_start]Chuyển mạch lõi tốc độ cao [cite: 485] |
| **Switch Access** | CISCO Catalyst 2960-X | 6 | [cite_start]Kết nối PC/Laptop tại các tầng [cite: 485] |
| **Firewall** | CISCO ASA5516-FPWR-K9 | 2 | [cite_start]Tường lửa, bảo vệ DMZ [cite: 485] |
| **Server** | Dell EMC PowerEdge R740XD | 3 | [cite_start]Máy chủ Database, Web, Mail [cite: 485] |

## 🌐 Quy hoạch IP (Subnetting)

| VLAN ID | Tên | Network | Gateway | Đối tượng |
| :--- | :--- | :--- | :--- | :--- |
| 10 | KyThuat | 10.10.10.0/24 | 10.10.10.254 | [cite_start]Phòng Kỹ thuật (Tầng 2) [cite: 489] |
| 20 | CSKH | 10.10.20.0/24 | 10.10.20.254 | [cite_start]Phòng CSKH (Tầng 1) [cite: 489] |
| 30 | TTDL | 10.10.30.0/24 | 10.10.30.254 | [cite_start]Data Center (Tầng 2) [cite: 489] |
| 40 | KinhDoanh | 10.10.40.0/24 | 10.10.40.254 | [cite_start]Phòng Kinh doanh (Tầng 1) [cite: 489] |
| 50 | GiamDoc | 10.10.50.0/24 | 10.10.50.254 | [cite_start]Lãnh đạo (Tầng 3) [cite: 489] |
| 70 | DMZ | 10.10.70.0/24 | 10.10.70.1 | [cite_start]Server công khai [cite: 489] |

## 🚀 Triển khai & Cấu hình
Tài liệu bao gồm chi tiết các dòng lệnh cấu hình (CLI) cho:
1.  [cite_start]**Switch Core & Access:** Cấu hình VLAN, Trunking, Spanning-tree[cite: 594].
2.  [cite_start]**Firewall ASA:** Cấu hình Interface (Inside/Outside/DMZ), NAT, Access Lists[cite: 527].
3.  [cite_start]**Router:** Cấu hình GRE Tunnel và IPSec VPN[cite: 587].
4.  [cite_start]**Dịch vụ:** DHCP Server trên Switch Core[cite: 597].

## 📊 Kết quả & Bảo trì
* [cite_start]Hệ thống đã được kiểm tra tính hội tụ Spanning-tree, định tuyến OSPF và khả năng cấp phát DHCP thành công[cite: 632, 695, 749].
* [cite_start]Đề xuất bảo trì định kỳ: Giám sát log, cập nhật firmware thiết bị và sao lưu cấu hình thường xuyên để đảm bảo an toàn dữ liệu[cite: 906, 917].