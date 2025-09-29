5a. go to profile
![alt text](image.png)
5b. go to register
![alt text](image-1.png)
5c. login
![alt text](image-2.png)
5d. Go to profile with token
![alt text](image-3.png)
Question: Modify code to make token expried? Có thể làm token hết hạn bằng cách cấu hình thời gian sống khi tạo. Với JWT thì dùng option expiresIn (ví dụ: jwt.sign(payload, secret, { expiresIn: '1h' }) để hết hạn sau 1 giờ). Với session/cookie thì đặt maxAge trong cấu hình (ví dụ: cookie: { maxAge: 60000 } để hết hạn sau 1 phút).
