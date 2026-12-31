# CV cá nhân của Huỳnh Minh Dũng

Mở `index.html` bằng trình duyệt để xem CV. Nội dung nằm trong `index.html`, giao diện nằm trong `styles.css` và ảnh nằm trong thư mục `assets`. Trang dùng HTML và CSS, kèm JavaScript cho menu điện thoại. Khi cần lưu PDF, bấm **Ctrl+P** và chọn **Save as PDF**.

## Đăng lên GitHub Pages

1. Tạo repository công khai tên `cv` trên GitHub. Đưa `index.html`, `styles.css`, thư mục `assets` và `.nojekyll` lên nhánh `main`. File Word gốc chứa thông tin cá nhân và được loại khỏi Git qua `.gitignore`. Nếu tải lên bằng giao diện GitHub, chỉ chọn các tệp của trang web.
2. Vào **Settings → Pages** của repository. Chọn **Deploy from a branch**, nhánh **main**, thư mục **/(root)** và bấm **Save**.
3. Khi GitHub báo triển khai thành công, mở địa chỉ trong **Settings → Pages** để duyệt bản online. Với tài khoản `MinhDungg` và repository `cv`, địa chỉ mặc định là `https://minhdungg.github.io/cv/`.

[Hướng dẫn chọn nguồn triển khai của GitHub](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Nối tên miền sau khi duyệt bản online

1. Trong **Settings → Pages** của tài khoản GitHub, thêm `huynhminhdung.id.vn` vào danh sách tên miền cần xác minh. Tạo bản ghi **TXT** tại Tino theo đúng tên và giá trị GitHub cung cấp, rồi bấm **Verify** trên GitHub.
2. Trong **Settings → Pages** của repository, điền `huynhminhdung.id.vn` vào **Custom domain** và bấm **Save**. GitHub sẽ tạo tệp `CNAME` trên Git. Nếu có bản Git trên máy, chạy `git pull` để đồng bộ tệp này.
3. Trong **Quản lý DNS** của Tino, lưu lại các bản ghi web đang dùng để có thể khôi phục. Khi sẵn sàng chuyển trang đang chạy sang GitHub Pages, thay bản ghi **A** cũ của `@` bằng bốn bản ghi dưới đây. Mỗi IP là một bản ghi. Nếu `@` có bản ghi **AAAA** trỏ về máy chủ web cũ, cập nhật hoặc bỏ bản ghi đó theo hướng dẫn GitHub.

   | Loại | Tên | Giá trị |
   | --- | --- | --- |
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |

4. Chờ **DNS check successful**, bật **Enforce HTTPS**, rồi kiểm tra `https://huynhminhdung.id.vn/` trên máy tính và điện thoại.

[Xác minh tên miền trên GitHub](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages) · [Cấu hình tên miền cho GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site) · [Quản lý DNS tại Tino](https://tino.vn/blog/docs/cach-quan-ly-dns-tren-ten-mien-tai-tino/)
