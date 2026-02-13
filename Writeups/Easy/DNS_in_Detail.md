# DNS_in_Detail

## 1. DNS là gì
-DNS (Domain Nam System) là một hệ thống tên miền giúp chúng ta giao tiếp với các thiết bị trên internet mà không cần những dãy số phức tạp.
-Một địa chỉ IP có dạng : 104.26.10.229 gồm 4 chữ số tư 0 đến 225 được phân cách bởi dấu chấm.
 =>>Terminal : ping tryhackme.com
 ## 2. Phân cấp miền
-TLD (Top-Level Domain) là tên miền cấp cao nhất , là phần nằm bên phải nhất của tên miền vd: .com.Có 2 loại TLD : 
    + gTLD (Generic Top Level)được dùng để cho người dùng biết mục đích của tên miền; ví dụ, .com dành cho mục đích thương mại, .org cho tổ chức, .edu cho giáo dục và .gov cho chính phủ
    + ccTLD được sử dụng cho mục đích địa lý, ví dụ, .ca cho các trang web có trụ sở tại Canada.
    + Danh sách hơn 2000 TLD:
    https://data.iana.org/TLD/tlds-alpha-by-domain.txt
- Miền cấp 2 : Lấy tryhackme.com làm ví dụ, phần .com là tên miền cấp cao nhất (TLD), còn tryhackme là tên miền cấp hai (Second Level Domain)
    + Độ dài tối đa của một tên miền con là 63
    + Kí tự không được sử dụng là _ 
- Miền phụ:Tên miền phụ nằm ở phía bên trái của tên miền cấp hai, được phân tách bằng dấu chấm; ví dụ, trong tên admin.tryhackme.com , phần admin là tên miền phụ
=>> Độ dài tối đa của tên miền là 253