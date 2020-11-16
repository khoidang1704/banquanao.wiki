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
 

Cơ sở dữ liệu# 
-- phpMyAdmin SQL Dump
-- version 4.8.5
-- https://www.phpmyadmin.net/
--
-- MÃ¡y chá»§: 127.0.0.1
-- Thá»i gian Ä‘Ã£ táº¡o: Th10 16, 2020 lÃºc 04:41 AM
-- PhiÃªn báº£n mÃ¡y phá»¥c vá»¥: 10.1.38-MariaDB
-- PhiÃªn báº£n PHP: 7.3.4

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET AUTOCOMMIT = 0;
START TRANSACTION;
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- CÆ¡ sá»Ÿ dá»¯ liá»‡u: `banquanao`
--

-- --------------------------------------------------------

--
-- Cáº¥u trÃºc báº£ng cho báº£ng `nv4_hoadon`
--

CREATE TABLE `nv4_hoadon` (
  `id` int(11) NOT NULL,
  `ma_hoa_don` int(11) NOT NULL,
  `ma_sp` int(50) NOT NULL,
  `ten_sp` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
  `ten_kh` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
  `diachi_kh` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
  `sdt_kh` int(11) NOT NULL,
  `email_kh` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
  `ngay_mua` date NOT NULL,
  `gia_tien` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- --------------------------------------------------------

--
-- Cáº¥u trÃºc báº£ng cho báº£ng `nv4_sanpham`
--

CREATE TABLE `nv4_sanpham` (
  `id` int(50) NOT NULL,
  `ma_sp` int(50) NOT NULL,
  `ten_sp` varchar(100) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
  `hang_sp` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
  `gia_tien` int(50) NOT NULL,
  `tinh_trang` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
  `img` varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL,
  `mo_ta` varchar(250) COLLATE utf8mb4_unicode_ci NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- --------------------------------------------------------

--
-- Cáº¥u trÃºc báº£ng cho báº£ng `nv4_user`
--

CREATE TABLE `nv4_user` (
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
-- Chá»‰ má»¥c cho báº£ng `nv4_hoadon`
--
ALTER TABLE `nv4_hoadon`
  ADD PRIMARY KEY (`id`);

--
-- Chá»‰ má»¥c cho báº£ng `nv4_sanpham`
--
ALTER TABLE `nv4_sanpham`
  ADD PRIMARY KEY (`id`),
  ADD KEY `ma_sp` (`ma_sp`);

--
-- Chá»‰ má»¥c cho báº£ng `nv4_user`
--
ALTER TABLE `nv4_user`
  ADD PRIMARY KEY (`id`);

--
-- AUTO_INCREMENT cho cÃ¡c báº£ng Ä‘Ã£ Ä‘á»•
--

--
-- AUTO_INCREMENT cho báº£ng `nv4_hoadon`
--
ALTER TABLE `nv4_hoadon`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;

--
-- AUTO_INCREMENT cho báº£ng `nv4_sanpham`
--
ALTER TABLE `nv4_sanpham`
  MODIFY `id` int(50) NOT NULL AUTO_INCREMENT;

--
-- AUTO_INCREMENT cho báº£ng `nv4_user`
--
ALTER TABLE `nv4_user`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;
COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
