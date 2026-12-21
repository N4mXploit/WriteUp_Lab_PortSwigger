<img width="988" height="543" alt="image" src="https://github.com/user-attachments/assets/caed2645-1d8c-43e5-950e-6aff88a4dd24" />

# Tổng Quan

Đầu tiên ta mở Burp Suite và tiến hành crawl web để check các endpoint có thể xảy ra khi đó ta phát hiện có endpoint:

<img width="491" height="380" alt="image" src="https://github.com/user-attachments/assets/08286896-62cf-4bc4-b4ce-909eb4536134" />

parameters `filename=....` ta thấy có vẻ là path traversal</br>
Ta tiến hành send to Repeater
Mục tiêu của ta là đọc được `/etc/passwd`

# Khai Thác 

<img width="491" height="236" alt="image" src="https://github.com/user-attachments/assets/bb8ecd4b-a62d-4133-8e8c-4b1763704f4f" />

Ta tiến hành thử với payload `/../../../../etc/passwd`

<img width="493" height="231" alt="image" src="https://github.com/user-attachments/assets/56161e7b-4697-458c-9186-99e7adb78c84" />

Ta có thể thấy nó hiện mã lỗi 400 với nội dung cụ thể là: "No such file". Ta sẽ thử payload: `/etc/passwd`

<img width="988" height="401" alt="image" src="https://github.com/user-attachments/assets/92cd09c8-184b-4084-86d7-c2170df2e61d" />

Có thể thấy nó vẫn phản hồi lỗi tương tự như lần trước có vẻ như web đã lọc bỏ `/../` và đường dẫn tuyệt đối `/etc/passwd` ta thử với payload `//....//....//....//....//etc/passwd`:

<img width="988" height="543" alt="image" src="https://github.com/user-attachments/assets/9bd679c1-abfe-49fe-bf03-dd3e760e0721" />

Vậy là ta đã thành công đọc được nội dung của `/etc/passwd` lí do payload thành công là vì web không chuẩn hóa đường dẫn mà chỉ lọc non-recursion nên khi lọc đi /.. vô tình những phần còn lại của payload biến thành `/../../../../etc/passwd` bypass thành công cơ chế lọc đầu ra của web 

<img width="2536" height="1389" alt="image" src="https://github.com/user-attachments/assets/1778db24-5b2e-4506-a929-f1c692db0d5d" />

