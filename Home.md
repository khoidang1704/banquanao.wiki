# Shop Quần Áo Thể Thao
## Fontend:
+ Menu: Trang chủ, Tìm kiếm, Thông tin khuyến mãi, Tin tức,Đăng nhập
+ Tìm kiếm sản phẩm : Hãng, Giá tiền
+ Hiển thị tất cả sản phẩm
+ Hiển thị chi tiết sản phẩm
+ Giỏ hàng
## Backend:
- Đăng ký đăng nhập
- Admin:
   + thêm, sửa, xóa sản phẩm
   + quản lý khách hàng
- Quản lý đơn hàng
_ Quản lý theo hãng
## CSDL: khách hàng, sản phẩm, hóa đơn,
 + khách hàng : id, ma_kh, ten_kh, diachi_kh, sdt_kh, email_kh
 + sản phẩm : id, masp, ten_sp, hang, gia_tien , tinh_trang, mo_ta, img
 + hóa đơn: id, ma_hoa_don, ten_sp, ten_kh, diachi_kh, sdt_kh, email_kh, ngay_mua, gia_tien 
 

# Cơ sở dữ liệu
```
-- Cáº¥u trÃºc báº£ng cho báº£ng `nv4_shop_bill`
--

CREATE TABLE `nv4_shop_bill` (
  `id` int(11) NOT NULL,
  `id_bill` varchar(10) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '' COMMENT 'mÃ£ hÃ³a Ä‘Æ¡n',
  `id_product` varchar(10) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '' COMMENT 'mÃ£ sáº£n pháº©m',
  `name_product` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '' COMMENT 'tÃªn sáº£n pháº©m',
  `name_customer` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '' COMMENT 'tÃªn khÃ¡ch hÃ ng',
  `address` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '' COMMENT 'Ä‘á»‹a chá»‰ khÃ¡ch hÃ ng',
  `phone` int(11) NOT NULL COMMENT 'sá»‘ Ä‘iá»‡n thoáº¡i khÃ¡ch hÃ ng',
  `email` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '' COMMENT 'email khÃ¡ch hÃ ng',
  `date` date NOT NULL COMMENT 'ngÃ y mua sáº£n pháº©m'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

--
-- Chá»‰ má»¥c cho cÃ¡c báº£ng Ä‘Ã£ Ä‘á»•
--

--
-- Chá»‰ má»¥c cho báº£ng `nv4_shop_bill`
--
ALTER TABLE `nv4_shop_bill`
  ADD PRIMARY KEY (`id`);

--
-- AUTO_INCREMENT cho cÃ¡c báº£ng Ä‘Ã£ Ä‘á»•
--

--
-- AUTO_INCREMENT cho báº£ng `nv4_shop_bill`
--
ALTER TABLE `nv4_shop_bill`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;
COMMIT;

-- --------------------------------------------------------

--
-- Cáº¥u trÃºc báº£ng cho báº£ng `nv4_shop_product`
--

CREATE TABLE `nv4_shop_product` (
  `id` int(11) NOT NULL,
  `id_product` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '' COMMENT 'mÃ£ sáº£n pháº©m',
  `name_product` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '' COMMENT 'tÃªn sáº£n pháº©m',
  `poduct_maker` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '' COMMENT 'hÃ£ng sáº£n pháº©m',
  `price` int(11) NOT NULL COMMENT 'giÃ¡ sáº£n pháº©m',
  `status` int(11) NOT NULL COMMENT 'tÃ¬nh tráº¡ng sáº£n pháº©m',
  `image` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL COMMENT 'áº£nh sáº£n pháº©m',
  `information` varchar(250) COLLATE utf8mb4_unicode_ci NOT NULL COMMENT 'thÃ´ng tin sáº£n pháº©m',
  `details` varchar(350) COLLATE utf8mb4_unicode_ci NOT NULL COMMENT 'thÃ´ng tin chi tiáº¿t sáº£n pháº©m'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

--
-- Chá»‰ má»¥c cho cÃ¡c báº£ng Ä‘Ã£ Ä‘á»•
--

--
-- Chá»‰ má»¥c cho báº£ng `nv4_shop_product`
--
ALTER TABLE `nv4_shop_product`
  ADD PRIMARY KEY (`id`);

--
-- AUTO_INCREMENT cho cÃ¡c báº£ng Ä‘Ã£ Ä‘á»•
--

--
-- AUTO_INCREMENT cho báº£ng `nv4_shop_product`
--
ALTER TABLE `nv4_shop_product`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;
COMMIT;
CREATE TABLE `nv4_shop_user` (
  `id` int(11) NOT NULL,
  `ma_kh` int(11) NOT NULL,
  `ten_kh` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
  `diachi_kh` varchar(100) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
  `sdt_kh` int(11) NOT NULL,
  `email_kh` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT ''
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

--
-- Chá»‰ má»¥c cho cÃ¡c báº£ng Ä‘Ã£ Ä‘á»•
--

--
-- Cáº¥u trÃºc báº£ng cho báº£ng `nv4_shop_user`
--

CREATE TABLE `nv4_shop_user` (
  `id` int(11) NOT NULL,
  `id_user` int(11) NOT NULL COMMENT 'mÃ£ khÃ¡ch hÃ ng',
  `name_customer` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '' COMMENT 'tÃªn khÃ¡ch hÃ ng',
  `adress` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '' COMMENT 'Ä‘á»‹a chá»‰ khÃ¡ch hÃ ng',
  `phone` int(11) NOT NULL COMMENT 'sá»‘ Ä‘iá»‡n thoáº¡i',
  `email` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '' COMMENT 'email khÃ¡ch hÃ ng'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

--
-- Chá»‰ má»¥c cho cÃ¡c báº£ng Ä‘Ã£ Ä‘á»•
--

--
-- Chá»‰ má»¥c cho báº£ng `nv4_shop_user`
--
ALTER TABLE `nv4_shop_user`
  ADD PRIMARY KEY (`id`);

--
-- AUTO_INCREMENT cho cÃ¡c báº£ng Ä‘Ã£ Ä‘á»•
--

--
-- AUTO_INCREMENT cho báº£ng `nv4_shop_user`
--
ALTER TABLE `nv4_shop_user`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;
COMMIT;

```