<img width="1494" height="994" alt="image" src="https://github.com/user-attachments/assets/05de6ddf-4fb7-485e-ac32-79c43d7180d7" />

---

# Tổng Quan

Đầu tiên ta mở Burp Suite và tiến hành crawl web để check các endpoint có thể xảy ra khi đó ta phát hiện có endpoint:

<img width="1280" height="641" alt="image" src="https://github.com/user-attachments/assets/535d030d-a9b6-46ba-b470-cd3e1d3070af" />

parameters `filename=....` ta thấy có vẻ là path traversal</br>
Ta tiến hành send to Repeater
Mục tiêu của ta là đọc được `/etc/passwd`

# Khai thác
Đầu tiên, ở tab Repeater ta thử với payload : `/../../../../etc/passwd`:

<img width="494" height="305" alt="image" src="https://github.com/user-attachments/assets/e85da34b-79ef-45a2-aedb-c50ffa4d4294" />

Kết quả ở response:

<img width="494" height="290" alt="image" src="https://github.com/user-attachments/assets/a85b8793-e918-4ee4-ad7c-b97e85a808ec" />

Có vẻ như server hiện mã lỗi 400 Bad request với lỗi cụ thể là: "No such file" 

Ta có thể thử với cách đơn giản hơn là dùng payload: `/etc/passwd`:

<img width="493" height="542" alt="image" src="https://github.com/user-attachments/assets/ca5d28b8-7d7f-4fba-9486-33fa8277b501" />

Kết quả ở respone:

<img width="494" height="545" alt="image" src="https://github.com/user-attachments/assets/4ca7668a-7b09-434e-8431-2353ff5ba8ae" />

Vậy là ta đọc được thành công file `/etc/passwd`

<img width="1270" height="699" alt="image" src="https://github.com/user-attachments/assets/7e371726-c2f3-416a-9a58-ec13718318b2" />
