C1 -- Việc đến hạn hôm nay
1. Hàm dueToday đã sửa
Thay hàm dueToday cũ trong starter/script.js bằng:
function dueToday(tasks, now) {
  const today = todayLocal(now);

  return tasks.filter(t => !t.done && t.due === today);
}
Không sửa tasks, todayLocal() hoặc overdue() vì đây là phần mã nền
được yêu cầu giữ nguyên.
2. Phân tích từng dòng sai trong bản agent
Dòng 1
const today = now.toISOString().slice(0, 10);
Sai vì toISOString() luôn chuyển thời điểm sang múi giờ UTC trước khi
lấy ngày. Nếu giờ địa phương và UTC đang thuộc hai ngày khác nhau, hàm
có thể xác định nhầm ngày hôm nay; vì vậy kết quả không đúng ở mọi múi
giờ. Cần dùng todayLocal(now) để lấy ngày theo múi giờ của máy.
Dòng 2
return tasks.filter(t => t.due === today);
Sai vì điều kiện chỉ so sánh ngày đến hạn mà không loại những việc đã
hoàn thành. Do đó, việc T5 (đến hạn ngày 07/12 nhưng đã hoàn thành) vẫn
bị trả về. Cần thêm !t.done để chỉ lấy việc chưa hoàn thành.
3. Kết quả mong đợi
  Thời điểm theo giờ máy   Công việc đến hạn hôm nay
  09:00 ngày 07/12/2026    T2
06:30 ngày 08/12/2026    T4, T6
4. Tự kiểm tra
Mở terminal tại thư mục C1 (thư mục có file kiem_tra.js) và chạy:
node kiem_tra.js
Nếu báo Cannot find module ...\kiem_tra.js, hãy kiểm tra lại vị trí
giải nén: file kiem_tra.js phải nằm trong thư mục C1, không phải
trong starter. Giữ thư mục C1 và cong_cu cạnh nhau như hướng dẫn
của đề.