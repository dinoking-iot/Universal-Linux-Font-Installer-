<div align="center">
<h1>🛡️ Universal Linux Font Installer</h1>
<p>
<img src="https://img.shields.io/badge/Platform-All_Linux_Distros-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Platform" />
<img src="https://img.shields.io/badge/Protection-Deep_UI_Anti--Spoofing-1D99F3?style=for-the-badge" alt="Protection" />
<img src="https://img.shields.io/github/v/release/dinoking-iot/universal-linux-font-installer-?style=for-the-badge&label=Version&color=blue&display_name=release"  alt="Version" />
<img src="https://img.shields.io/badge/UI-Zenity_GUI_%2B_CLI-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="UI" />
<img src="https://img.shields.io/badge/Root-Not_Required-orange?style=for-the-badge" alt="Root" />
</p>
</div>

> EN: A smart, zero-root font installer and diagnostic tool for Linux that prevents spoofed design or legacy Vietnamese (VNI/TCVN) fonts from breaking browser and desktop interfaces.

> VI: Trình cài đặt font an toàn và công cụ chẩn đoán lỗi font không cần quyền root trên Linux, ngăn chặn font thiết kế hoặc font Việt hóa cũ (VNI/TCVN) mạo danh làm hỏng giao diện trình duyệt và hệ thống.

---

📱 Screenshots / Giao diện thực tế

---

<p align="center">
<img src="./Screenshot_20261015_202931.png" width="550" alt="Universal Linux Font Installer Screenshot" />
</p>

---

📊 Technical Specs / Thông số kỹ thuật

---

• Supported Distros / Hệ điều hành: Built for BigLinux; compatible with Arch, Debian, Ubuntu, Fedora, openSUSE, and immutable systems (Tối ưu cho BigLinux; tương thích tốt với các bản phân phối phổ biến)

• Core Dependencies / Thành phần yêu cầu: Requires bash and fontconfig; optional Python 3, Zenity, and archive extractors (Yêu cầu sẵn bash và fontconfig; khuyên dùng thêm Python 3 và Zenity)

• Isolation Storage / Lưu trữ cách ly: Quarantines risky typefaces safely inside your local user folder instead of deleting them (Chuyển các bộ chữ gây lỗi vào thư mục cách ly riêng thay vì xóa vĩnh viễn)

• User Privilege / Quyền thực thi: Runs strictly inside user space with zero root access required (Chạy hoàn toàn dưới quyền người dùng cá nhân, tuyệt đối không dùng root)

---

✨ Key Highlights / Điểm nổi bật

---

• Preflight Safety Check / Kiểm tra an toàn trước khi cài: Scans internal font tables and tests system rendering rules before adding new files. (Quét cấu trúc bên trong của bộ chữ và thử nghiệm quy tắc hiển thị trước khi thêm vào máy.)

• Smart Quarantine / Cách ly thông minh: Moves problematic typefaces into a separate local folder so you can load them only for specific apps when needed. (Chuyển các bộ chữ dễ gây lỗi giao diện sang thư mục riêng để chỉ mở dùng cho từng phần mềm khi cần.)

• Automated Font Doctor / Chế độ tự động sửa lỗi: Scans existing folders, restores missing standard typefaces, and repairs browser display settings safely. (Quét toàn bộ thư mục hiện có, bổ sung các bộ chữ nền còn thiếu và khôi phục cài đặt hiển thị trình duyệt.)

• Nested Archive Support / Giải nén nhiều lớp & lọc trùng: Unpacks nested compressed files automatically, skips damaged items, and removes duplicates via hash checks. (Tự động mở các tệp nén lồng nhiều lớp, bỏ qua tệp hỏng và lọc trùng lặp bằng mã kiểm tra.)

• Bilingual GUI & CLI / Giao diện đồ họa & Dòng lệnh song ngữ: Offers native English and Vietnamese dialogs with progress bars alongside full terminal options. (Cung cấp hộp thoại song ngữ trực quan kèm thanh tiến trình và đầy đủ tùy chọn dòng lệnh.)

---

🚀 Installation Guide / Hướng dẫn cài đặt

---

1. Download & Run Once / Tải về và chạy lần đầu: Grab the latest script from the Releases section on the right sidebar, open a terminal in your folder, and run bash install_fonts.sh once to enable double-clicking. (Tải tệp kịch bản mới nhất ở mục Releases phía cột bên phải, mở dòng lệnh và chạy một lần duy nhất để tự cấp quyền nhấp đúp.)
   
2. Install or Repair / Cài đặt hoặc Sửa lỗi: Double-click the file to open the graphical picker, or pass a folder/archive path to install safely while isolating risky typefaces. (Nhấp đúp vào tệp để mở giao diện chọn bộ chữ, hoặc truyền đường dẫn thư mục để cài đặt an toàn.)

   
3. Clean Removal / Gỡ bỏ hoàn toàn: Run the script with the uninstall flag anytime to restore your original system setup cleanly. (Chạy kèm tham số gỡ bỏ bất cứ lúc nào để khôi phục nguyên trạng hệ thống.)

---

<div align="center">
<a href="https://github.com/dinoking-iot/Universal-Linux-Font-Installer-/releases/latest">
<img src="https://img.shields.io/badge/DOWNLOAD_LATEST_RELEASE-GitHub_Releases-2ea44f?style=for-the-badge&logo=github&logoColor=white" alt="Download Latest Release" />
</a>
</div>

---

🤝 Community & Feedback / Cộng đồng & Phản hồi

• Developer / Tác giả: dinoking

• Issue Reports / Báo cáo sự cố: Run diagnostic mode to check font configuration and report issues on GitHub Issues or with the community at facebook.com. (Chạy chế độ chẩn đoán để kiểm tra cấu hình và gửi báo cáo tại mục GitHub Issues hoặc nhóm hỗ trợ trên Facebook.)

If you find this project helpful, please click Star at the top to support future updates! / Nếu thấy dự án hữu ích, hãy nhấn Star ở góc trên để ủng hộ các bản cập nhật tiếp theo!
