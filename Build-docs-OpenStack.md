Hướng dẫn build tài liệu docs.openstack.org

# Cài đặt môi trường và công cụ
Môi trường: 
```sh
Ubuntu 14.04
Sử dụng tài khoản root
```
- Cài đặt gói cho Tox
```sh
      apt-get install gcc gettext python-dev libxml2-dev libxslt1-dev  zlib1g-dev
```
- Cài đặt pip install 
```sh
     apt-get install python-pip
     pip install tox
```
- Tải docs từ git về 
```sh
     git clone https://github.com/openstack/openstack-manuals.git
```
- Bắt đầu build tài liệu
```sh
     cd openstack-manuals/
```
- Để build tất cả tài liệu (cài đặt, tài liệu cho user, admin ...)
```sh
     tox -e checkbuild       # build các file RTS và DocBook
      hoặc 
     tox -e docs               # build các file RTS
```

- Để build một tài liệu cụ thể
```sh
     tox -e build -- contributor-guide      # Tên tài liệu cụ thể nằm trong thư mục https://github.com/openstack/openstack-manuals/tree/master/doc
```

-Riêng việc build tài liệu cài đặt đối với từng distro sử dụng một trong các cú pháp sau
```sh
     tox -e install-guide-obs
     tox -e install-guide-ubuntu
     tox -e install-guide-debian
     tox -e install-guide-rdo
```
- Thư mục đầu ra của tài liệu sẽ nằm trong 
```sh
      /root/openstack-manuals/publish-docs/
```
# Đọc tài liệu bằng web brower

- Cài đặt apache
```sh
     apt-get -y install apache2
```
- Tạo thư mục chứa đầu ra của tài liệu ở các bước trên
```sh
     mkdir /var/www/html/docs
```
- Sao chép toàn bộ các file ở thư mục đầu ra của tài liệu, ví dụ các file đó nằm ở: /openstack-manuals/publish-docs/draft/install-guide-ubuntu
```sh
     cd /openstack-manuals/publish-docs/draft/install-guide-ubuntu
     mv * /var/www/html/docs
```

- Sau đó mở web với địa chỉ: http://dia-chi-ip/docs.

#HẾT
