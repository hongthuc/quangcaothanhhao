<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>CÔNG TY TNHH MTV TM & DV QUẢNG CÁO THANH HÀO | Thi Công Bảng Hiệu Đà Nẵng</title>
    <meta name="description" content="CÔNG TY TNHH MỘT THÀNH VIÊN THƯƠNG MẠI VÀ DỊCH VỤ QUẢNG CÁO THANH HÀO - Chuyên thiết kế, thi công bảng hiệu chữ nổi, hộp đèn, đèn LED, mặt dựng Alu tại 153 Hoàng Diệu, Hải Châu, Đà Nẵng. Hotline: 0905.262.717.">

    <!-- Ảnh thumbnail đại diện (Logo) khi chia sẻ link website trên Zalo, Facebook -->
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="quangcaothanhhao.com">
    <meta property="og:url" content="https://quangcaothanhhao.com">
    <meta property="og:title" content="Quảng Cáo Thanh Hào - Thi Công Bảng Hiệu Quảng Cáo Chuyên Nghiệp Đà Nẵng">
    <meta property="og:description" content="Chuyên bảng hiệu chữ nổi Mica, Inox, hộp đèn, LED ma trận, Neon Sign, mặt dựng Alu tại 153 Hoàng Diệu, Hải Châu, Đà Nẵng. Hotline: 0905.262.717.">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=1lf6SlpalxlrH1t6i7E6r0K410CKZ-S4f&sz=w1000">
    <meta property="og:image:width" content="1000">
    <meta property="og:image:height" content="1000">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Quảng Cáo Thanh Hào - quangcaothanhhao.com">
    <meta name="twitter:description" content="Thi công bảng hiệu quảng cáo chuyên nghiệp tại Đà Nẵng - Hotline: 0905.262.717">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1lf6SlpalxlrH1t6i7E6r0K410CKZ-S4f&sz=w1000">
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1lf6SlpalxlrH1t6i7E6r0K410CKZ-S4f&sz=w256">

    <!-- Font Inter & Tailwind CSS -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Cấu hình màu sắc thương hiệu đồng bộ logo và phong cách Flatsome -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            primary: '#C8102E',   /* Đỏ thương hiệu nổi bật chuẩn ngành quảng cáo */
                            dark: '#9B0B23',      /* Đỏ đậm hover */
                            navy: '#0F2B4D',      /* Xanh navy chuyên nghiệp */
                            gold: '#E5A00D',      /* Vàng kim nhấn */
                            light: '#F7F8FA',     /* Nền sáng Flatsome */
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Thiết lập chống tràn ngang tuyệt đối và chuẩn box-sizing */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            font-family: 'Inter', sans-serif;
            scroll-behavior: smooth;
            background-color: #ffffff;
            color: #222222;
        }

        /* Khung chứa chuẩn 98% màn hình máy tính, căn giữa không lệch phải */
        .ux-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }
        @media (min-width: 1024px) {
            .ux-container {
                width: 98%;
                max-width: 1920px;
                padding-left: 14px;
                padding-right: 14px;
            }
        }

        /* Tỷ lệ banner chuẩn yêu cầu: Mobile 300x250 | Desktop 1920x1000 */
        .hero-banner-stage {
            position: relative;
            width: 100%;
            aspect-ratio: 300 / 250;
            max-height: 420px;
            overflow: hidden;
            background-color: #0F2B4D;
        }
        @media (min-width: 768px) {
            .hero-banner-stage {
                aspect-ratio: 1920 / 1000;
                max-height: 760px;
            }
        }

        /* Hiệu ứng trượt mượt 2 banner */
        .banner-slide {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            opacity: 0;
            visibility: hidden;
            transition: opacity 0.7s ease-in-out, transform 0.7s ease-in-out;
            transform: scale(1.02);
        }
        .banner-slide.active {
            opacity: 1;
            visibility: visible;
            transform: scale(1);
            z-index: 10;
        }

        /* Chuẩn thẻ sản phẩm Flatsome */
        .flatsome-card {
            transition: box-shadow 0.25s ease, transform 0.25s ease;
        }
        .flatsome-card:hover {
            box-shadow: 0 8px 24px rgba(15, 43, 77, 0.1);
            transform: translateY(-2px);
        }
        .flatsome-card:hover .flatsome-img {
            transform: scale(1.05);
        }
        .flatsome-img {
            transition: transform 0.4s ease;
        }

        /* Nhãn giảm giá chuẩn Flatsome góc trên bên trái */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 5;
            background-color: #C8102E;
            color: #ffffff;
            font-weight: 700;
            font-size: 11px;
            line-height: 1;
            padding: 5px 7px;
            border-radius: 4px;
            box-shadow: 0 2px 6px rgba(200, 16, 46, 0.35);
        }

        /* Tiêu đề mục chuẩn Flatsome (Section Title) */
        .ux-section-title {
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #ececec;
            margin-bottom: 16px;
            padding-bottom: 8px;
        }
        .ux-section-title h2 {
            position: relative;
            font-size: 15px;
            font-weight: 700;
            text-transform: uppercase;
            color: #0F2B4D;
            margin: 0;
            padding-bottom: 8px;
            margin-bottom: -10px;
            border-bottom: 2px solid #C8102E;
            letter-spacing: 0.01em;
        }
        @media (min-width: 768px) {
            .ux-section-title h2 {
                font-size: 17px;
            }
        }

        /* Dropdown menu trên máy tính */
        .nav-dropdown-parent:hover .nav-dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }
        .nav-dropdown-menu {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
        }

        /* Ẩn thanh cuộn phụ nhưng vẫn cuộn mượt trên mobile */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* Hiệu ứng nhịp nhẹ cho nút hotline nổi */
        @keyframes pulseRing {
            0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(200, 16, 46, 0.55); }
            70% { transform: scale(1); box-shadow: 0 0 0 12px rgba(200, 16, 46, 0); }
            100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(200, 16, 46, 0); }
        }
        .hotline-pulse {
            animation: pulseRing 2s infinite;
        }
    </style>
</head>
<body class="bg-white text-gray-800 antialiased">

    <!-- ==================== HEADER CHUẨN FLATSOME (2 HÀNG) ==================== -->
    <!-- Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (KHÔNG có nút Gọi ngay, KHÔNG có thanh UX Builder) -->
    <header class="sticky top-0 z-40 bg-white shadow-sm border-b border-gray-100 w-full">
        <div class="ux-container py-2 sm:py-2.5">
            <div class="flex items-center justify-between gap-2 sm:gap-4">
                <!-- Nút mở menu trên điện thoại -->
                <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục" class="lg:hidden flex items-center justify-center w-9 h-9 rounded-lg border border-gray-200 text-brand-navy hover:bg-gray-50 shrink-0">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
                    </svg>
                </button>

                <!-- Logo công ty chỉnh gọn nhỏ -->
                <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group">
                    <img
                        src="https://drive.google.com/thumbnail?id=1lf6SlpalxlrH1t6i7E6r0K410CKZ-S4f&sz=w400"
                        data-drive-id="1lf6SlpalxlrH1t6i7E6r0K410CKZ-S4f"
                        data-fallback-text="THANH HAO"
                        onerror="handleDriveImgError(this)"
                        alt="Logo Công ty Quảng Cáo Thanh Hào"
                        class="h-9 sm:h-11 w-auto max-w-[115px] sm:max-w-[140px] object-contain rounded"
                    >
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-xs md:text-sm font-extrabold text-brand-navy tracking-tight group-hover:text-brand-primary transition-colors">QUẢNG CÁO THANH HÀO</span>
                        <span class="text-[10px] font-medium text-gray-500">quangcaothanhhao.com</span>
                    </div>
                </a>

                <!-- Thanh tìm kiếm sản phẩm -->
                <form id="headerSearchForm" class="flex-1 max-w-xl mx-1 sm:mx-3">
                    <div class="relative flex items-center w-full">
                        <input
                            id="headerSearchInput"
                            type="text"
                            placeholder="Tìm bảng hiệu, chữ nổi, hộp đèn, LED..."
                            class="w-full h-9 sm:h-10 pl-3 pr-10 text-xs sm:text-sm bg-gray-50 border border-gray-200 rounded-full focus:outline-none focus:border-brand-primary focus:bg-white transition-colors"
                        >
                        <button type="submit" aria-label="Tìm kiếm" class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-8 sm:h-8 flex items-center justify-center rounded-full bg-brand-primary text-white hover:bg-brand-dark transition-colors">
                            <svg class="w-3.5 h-3.5 sm:w-4 sm:h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m1.85-5.15a7 7 0 11-14 0 7 7 0 0114 0z"/>
                            </svg>
                        </button>
                    </div>
                </form>

                <!-- Nút Giỏ hàng chuẩn Flatsome -->
                <button id="openCartBtn" type="button" class="relative flex items-center gap-1.5 px-2.5 sm:px-3.5 h-9 sm:h-10 rounded-full border border-gray-200 bg-white hover:border-brand-primary hover:text-brand-primary transition-colors shrink-0">
                    <svg class="w-4 h-4 sm:w-5 sm:h-5 text-brand-navy" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/>
                    </svg>
                    <span class="hidden md:inline text-xs font-semibold text-gray-700">Giỏ hàng</span>
                    <span id="cartCountBadge" class="inline-flex items-center justify-center min-w-[18px] h-[18px] px-1 text-[10px] font-bold text-white bg-brand-primary rounded-full">0</span>
                </button>
            </div>
        </div>

        <!-- Hàng dưới: Thanh Danh Mục (Desktop viết liền 1 hàng gọn đẹp không xuống dòng) -->
        <nav aria-label="Danh mục chính" class="bg-brand-navy text-white border-t border-white/10">
            <div class="ux-container">
                <!-- Danh mục Máy tính: 1 hàng duy nhất, chữ gọn không xuống dòng tên danh mục -->
                <ul class="hidden lg:flex items-center justify-center flex-nowrap gap-4 xl:gap-7 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide">
                    <li class="shrink-0">
                        <a href="#trang-chu" class="whitespace-nowrap py-1 hover:text-brand-gold transition-colors">TRANG CHỦ</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#gioi-thieu" class="whitespace-nowrap py-1 hover:text-brand-gold transition-colors">GIỚI THIỆU</a>
                    </li>

                    <!-- Dropdown DỊCH VỤ / LOẠI BẢNG HIỆU -->
                    <li class="relative shrink-0 nav-dropdown-parent">
                        <a href="#dich-vu" class="whitespace-nowrap py-1 inline-flex items-center gap-1 hover:text-brand-gold transition-colors">
                            DỊCH VỤ / LOẠI BẢNG HIỆU
                            <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="nav-dropdown-menu absolute left-1/2 -translate-x-1/2 top-full pt-2.5 w-[760px] z-50">
                            <div class="bg-white text-gray-800 rounded-xl shadow-2xl border border-gray-100 p-5 grid grid-cols-3 gap-5 normal-case font-normal">
                                <div>
                                    <a href="#cat-chu-noi" class="block text-xs font-bold uppercase text-brand-primary mb-2 pb-1 border-b border-gray-100">Bảng hiệu chữ nổi</a>
                                    <ul class="space-y-1.5 text-xs text-gray-600">
                                        <li><a href="#cat-chu-noi" class="hover:text-brand-primary block">Chữ nổi Mica (có đèn / không đèn)</a></li>
                                        <li><a href="#cat-chu-noi" class="hover:text-brand-primary block">Chữ nổi Inox (vàng gương, trắng xước...)</a></li>
                                        <li><a href="#cat-chu-noi" class="hover:text-brand-primary block">Chữ nổi Tôn sơn tĩnh điện</a></li>
                                        <li><a href="#cat-chu-noi" class="hover:text-brand-primary block">Chữ nổi Alu</a></li>
                                    </ul>

                                    <a href="#cat-led-dien-tu" class="block text-xs font-bold uppercase text-brand-primary mt-4 mb-2 pb-1 border-b border-gray-100">Bảng hiệu đèn LED & Điện tử</a>
                                    <ul class="space-y-1.5 text-xs text-gray-600">
                                        <li><a href="#cat-led-dien-tu" class="hover:text-brand-primary block">Bảng hiệu LED ma trận (chạy chữ)</a></li>
                                        <li><a href="#cat-led-dien-tu" class="hover:text-brand-primary block">Đèn LED Neon Sign nghệ thuật</a></li>
                                        <li><a href="#cat-led-dien-tu" class="hover:text-brand-primary block">Màn hình LED quảng cáo</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#cat-hop-den" class="block text-xs font-bold uppercase text-brand-primary mb-2 pb-1 border-b border-gray-100">Bảng hiệu hộp đèn</a>
                                    <ul class="space-y-1.5 text-xs text-gray-600">
                                        <li><a href="#cat-hop-den" class="hover:text-brand-primary block">Hộp đèn bạt Hiflex / bạt 3M</a></li>
                                        <li><a href="#cat-hop-den" class="hover:text-brand-primary block">Hộp đèn Mica hút nổi (tròn, vuông, elip)</a></li>
                                        <li><a href="#cat-hop-den" class="hover:text-brand-primary block">Hộp đèn siêu mỏng (tranh điện)</a></li>
                                        <li><a href="#cat-hop-den" class="hover:text-brand-primary block">Hộp đèn LED vẫy</a></li>
                                    </ul>

                                    <a href="#cat-mat-dung" class="block text-xs font-bold uppercase text-brand-primary mt-4 mb-2 pb-1 border-b border-gray-100">Mặt dựng & Nội ngoại thất</a>
                                    <ul class="space-y-1.5 text-xs text-gray-600">
                                        <li><a href="#cat-mat-dung" class="hover:text-brand-primary block">Ốp mặt dựng Alu (Aluminium)</a></li>
                                        <li><a href="#cat-mat-dung" class="hover:text-brand-primary block">Vách ngăn CNC / Cắt khắc Laser</a></li>
                                        <li><a href="#cat-mat-dung" class="hover:text-brand-primary block">Tranh dán tường, decal kính văn phòng</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#cat-nganh-nghe" class="block text-xs font-bold uppercase text-brand-primary mb-2 pb-1 border-b border-gray-100">Dịch vụ theo ngành nghề</a>
                                    <ul class="space-y-1.5 text-xs text-gray-600">
                                        <li><a href="#cat-nganh-nghe" class="hover:text-brand-primary block">Bảng hiệu Spa / Thẩm mỹ viện</a></li>
                                        <li><a href="#cat-nganh-nghe" class="hover:text-brand-primary block">Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng</a></li>
                                        <li><a href="#cat-nganh-nghe" class="hover:text-brand-primary block">Bảng hiệu Shop thời trang / Showroom</a></li>
                                        <li><a href="#cat-nganh-nghe" class="hover:text-brand-primary block">Bảng hiệu Công ty / Văn phòng / Nhà xưởng</a></li>
                                    </ul>
                                    <div class="mt-4 p-3 rounded-lg bg-brand-light border border-gray-100">
                                        <p class="text-[11px] font-semibold text-brand-navy mb-1">Tư vấn & Khảo sát miễn phí</p>
                                        <p class="text-[11px] text-gray-500">Thi công trực tiếp tại xưởng Đà Nẵng, bảo hành dài hạn.</p>
                                        <a href="#bao-gia-form" class="mt-2 inline-block text-[11px] font-bold text-brand-primary hover:underline">Gửi yêu cầu báo giá &rarr;</a>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </li>

                    <!-- Dropdown DỰ ÁN ĐÃ LÀM -->
                    <li class="relative shrink-0 nav-dropdown-parent">
                        <a href="#du-an" class="whitespace-nowrap py-1 inline-flex items-center gap-1 hover:text-brand-gold transition-colors">
                            DỰ ÁN ĐÃ LÀM
                            <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="nav-dropdown-menu absolute left-0 top-full pt-2.5 w-64 z-50">
                            <ul class="bg-white text-gray-700 rounded-xl shadow-xl border border-gray-100 py-2 normal-case font-medium text-xs">
                                <li><a href="#du-an" class="block px-4 py-2 hover:bg-gray-50 hover:text-brand-primary">Bảng hiệu mặt tiền / Mặt dựng Alu</a></li>
                                <li><a href="#du-an" class="block px-4 py-2 hover:bg-gray-50 hover:text-brand-primary">Hộp đèn / LED vẫy</a></li>
                                <li><a href="#du-an" class="block px-4 py-2 hover:bg-gray-50 hover:text-brand-primary">Backdrop lễ tân / Văn phòng</a></li>
                                <li><a href="#du-an" class="block px-4 py-2 hover:bg-gray-50 hover:text-brand-primary">Chữ nổi nghệ thuật / Neon Sign</a></li>
                            </ul>
                        </div>
                    </li>

                    <li class="shrink-0">
                        <a href="#bang-gia" class="whitespace-nowrap py-1 hover:text-brand-gold transition-colors">BẢNG GIÁ</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#tin-tuc" class="whitespace-nowrap py-1 hover:text-brand-gold transition-colors">TIN TỨC</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#lien-he" class="whitespace-nowrap py-1 hover:text-brand-gold transition-colors">LIÊN HỆ</a>
                    </li>
                </ul>

                <!-- Thanh trượt danh mục nhanh trên điện thoại -->
                <div class="flex lg:hidden items-center gap-2 py-2 overflow-x-auto no-scrollbar text-[11px] font-semibold uppercase">
                    <a href="#trang-chu" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand-primary shrink-0">Trang chủ</a>
                    <a href="#gioi-thieu" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand-primary shrink-0">Giới thiệu</a>
                    <a href="#cat-chu-noi" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand-primary shrink-0">Chữ nổi</a>
                    <a href="#cat-hop-den" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand-primary shrink-0">Hộp đèn</a>
                    <a href="#cat-led-dien-tu" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand-primary shrink-0">Đèn LED</a>
                    <a href="#cat-mat-dung" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand-primary shrink-0">Mặt dựng Alu</a>
                    <a href="#cat-nganh-nghe" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand-primary shrink-0">Theo ngành nghề</a>
                    <a href="#du-an" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand-primary shrink-0">Dự án</a>
                    <a href="#bang-gia" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand-primary shrink-0">Bảng giá</a>
                    <a href="#tin-tuc" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand-primary shrink-0">Tin tức</a>
                    <a href="#lien-he" class="whitespace-nowrap px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand-primary shrink-0">Liên hệ</a>
                </div>
            </div>
        </nav>
    </header>

    <!-- ==================== NGĂN KÉO MENU ĐIỆN THOẠI ==================== -->
    <div id="mobileDrawerOverlay" class="fixed inset-0 bg-black/50 z-50 hidden opacity-0 transition-opacity duration-300"></div>
    <aside id="mobileDrawer" class="fixed top-0 left-0 h-full w-[82%] max-w-[320px] bg-white z-50 -translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between px-4 py-3 border-b border-gray-100 bg-brand-navy text-white">
            <span class="text-xs font-bold uppercase tracking-wider">Danh mục Quảng Cáo Thanh Hào</span>
            <button id="closeMobileMenuBtn" type="button" aria-label="Đóng menu" class="w-8 h-8 flex items-center justify-center rounded-lg hover:bg-white/10">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto p-4 space-y-2 text-sm">
            <a href="#trang-chu" class="mobile-nav-link block py-2 px-3 rounded-lg font-semibold text-brand-navy hover:bg-gray-50">TRANG CHỦ</a>
            <a href="#gioi-thieu" class="mobile-nav-link block py-2 px-3 rounded-lg font-semibold text-brand-navy hover:bg-gray-50">GIỚI THIỆU</a>

            <div class="border-t border-b border-gray-100 py-2">
                <p class="px-3 text-xs font-bold uppercase text-brand-primary mb-1.5">DỊCH VỤ / LOẠI BẢNG HIỆU</p>
                <a href="#cat-chu-noi" class="mobile-nav-link block py-1.5 pl-5 pr-3 text-xs font-medium text-gray-700 hover:text-brand-primary">• Bảng hiệu chữ nổi</a>
                <a href="#cat-hop-den" class="mobile-nav-link block py-1.5 pl-5 pr-3 text-xs font-medium text-gray-700 hover:text-brand-primary">• Bảng hiệu hộp đèn</a>
                <a href="#cat-led-dien-tu" class="mobile-nav-link block py-1.5 pl-5 pr-3 text-xs font-medium text-gray-700 hover:text-brand-primary">• Bảng hiệu đèn LED & Điện tử</a>
                <a href="#cat-mat-dung" class="mobile-nav-link block py-1.5 pl-5 pr-3 text-xs font-medium text-gray-700 hover:text-brand-primary">• Mặt dựng & Trang trí nội ngoại thất</a>
                <a href="#cat-nganh-nghe" class="mobile-nav-link block py-1.5 pl-5 pr-3 text-xs font-medium text-gray-700 hover:text-brand-primary">• Dịch vụ theo ngành nghề</a>
            </div>

            <a href="#du-an" class="mobile-nav-link block py-2 px-3 rounded-lg font-semibold text-brand-navy hover:bg-gray-50">DỰ ÁN ĐÃ LÀM</a>
            <a href="#bang-gia" class="mobile-nav-link block py-2 px-3 rounded-lg font-semibold text-brand-navy hover:bg-gray-50">BẢNG GIÁ</a>
            <a href="#tin-tuc" class="mobile-nav-link block py-2 px-3 rounded-lg font-semibold text-brand-navy hover:bg-gray-50">TIN TỨC</a>
            <a href="#lien-he" class="mobile-nav-link block py-2 px-3 rounded-lg font-semibold text-brand-navy hover:bg-gray-50">LIÊN HỆ</a>
        </div>
        <div class="p-4 bg-brand-light border-t border-gray-100 text-xs text-gray-600 space-y-1">
            <p class="font-bold text-brand-navy">QUẢNG CÁO THANH HÀO</p>
            <p>153 Hoàng Diệu, Hải Châu, Đà Nẵng</p>
            <p>Hotline / Zalo: <strong class="text-brand-primary">0905.262.717</strong></p>
        </div>
    </aside>

    <!-- ==================== NỘI DUNG CHÍNH ==================== -->
    <main id="trang-chu" class="w-full">

        <!-- ==================== 2 BANNER TỰ TRƯỢT 3 GIÂY (1920x1000 PC | 300x250 MOBILE) ==================== -->
        <section aria-label="Banner nổi bật" class="ux-container pt-2 sm:pt-3 pb-4">
            <div id="heroSlider" class="hero-banner-stage rounded-xl shadow-md select-none">

                <!-- BANNER 1 -->
                <div class="banner-slide active">
                    <img
                        src="https://drive.google.com/thumbnail?id=14IuGdRUfqyvIwmkcPnT9XyTtouIUMuQ9&sz=w1600"
                        data-drive-id="14IuGdRUfqyvIwmkcPnT9XyTtouIUMuQ9"
                        data-fallback-text="QUANG CAO THANH HAO DA NANG"
                        onerror="handleDriveImgError(this)"
                        alt="Banner Quảng Cáo Thanh Hào - Thi công bảng hiệu chuyên nghiệp"
                        class="w-full h-full object-cover object-center"
                    >
                    <!-- Lớp phủ gradient giúp chữ nổi bật hoàn toàn -->
                    <div class="absolute inset-0 bg-gradient-to-r from-[#0B1F3A]/92 via-[#0B1F3A]/72 to-[#0B1F3A]/35"></div>
                    <!-- Vùng an toàn cách xa viền banner trên cả điện thoại 300x250 lẫn máy tính 1920x1000 -->
                    <div class="absolute inset-0 flex items-center justify-center md:justify-start px-8 py-6 sm:px-12 sm:py-8 md:px-20 md:py-14 lg:px-28 lg:py-20">
                        <div class="max-w-full md:max-w-2xl text-center md:text-left text-white">
                            <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-brand-gold mb-1.5 sm:mb-2.5 drop-shadow">
                                QUẢNG CÁO THANH HÀO • ĐÀ NẴNG
                            </p>
                            <h1 class="text-[16px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight tracking-tight mb-2 sm:mb-3.5 drop-shadow-md">
                                THIẾT KẾ &amp; THI CÔNG BẢNG HIỆU QUẢNG CÁO TRỌN GÓI
                            </h1>
                            <p class="text-[11px] sm:text-xs md:text-base text-gray-100 leading-relaxed mb-3.5 sm:mb-6 max-w-xl mx-auto md:mx-0 drop-shadow">
                                Chữ nổi Mica, Inox 304, Hộp đèn hút nổi, Mặt dựng Alu chuẩn kỹ thuật – Xưởng gia công trực tiếp, bảo hành uy tín.
                            </p>
                            <div class="flex flex-wrap items-center justify-center md:justify-start gap-2 sm:gap-3">
                                <a href="#bao-gia-form" class="px-4 py-2 sm:px-6 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-[11px] sm:text-xs md:text-sm font-bold uppercase tracking-wide shadow-lg transition-colors">
                                    Nhận báo giá ngay
                                </a>
                                <a href="#dich-vu" class="px-4 py-2 sm:px-6 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 backdrop-blur-sm border border-white/40 text-white text-[11px] sm:text-xs md:text-sm font-semibold uppercase tracking-wide transition-colors">
                                    Xem sản phẩm
                                </a>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- BANNER 2 -->
                <div class="banner-slide">
                    <img
                        src="https://drive.google.com/thumbnail?id=1a8K3GxL-x-Hoje8dVGOHEHA-4iCdA4LW&sz=w1600"
                        data-drive-id="1a8K3GxL-x-Hoje8dVGOHEHA-4iCdA4LW"
                        data-fallback-text="THI CONG LED - NEON SIGN - MAT DUNG ALU"
                        onerror="handleDriveImgError(this)"
                        alt="Banner Quảng Cáo Thanh Hào - Đèn LED, Neon Sign, Mặt dựng Alu"
                        class="w-full h-full object-cover object-center"
                    >
                    <div class="absolute inset-0 bg-gradient-to-r from-[#5B0816]/90 via-[#0F2B4D]/75 to-[#0F2B4D]/40"></div>
                    <!-- Vùng an toàn cách xa viền banner -->
                    <div class="absolute inset-0 flex items-center justify-center md:justify-start px-8 py-6 sm:px-12 sm:py-8 md:px-20 md:py-14 lg:px-28 lg:py-20">
                        <div class="max-w-full md:max-w-2xl text-center md:text-left text-white">
                            <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-brand-gold mb-1.5 sm:mb-2.5 drop-shadow">
                                ƯU ĐÃI THI CÔNG TRỌN GÓI TẠI ĐÀ NẴNG
                            </p>
                            <h2 class="text-[16px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight tracking-tight mb-2 sm:mb-3.5 drop-shadow-md">
                                GIẢI PHÁP BẢNG HIỆU LED, NEON SIGN &amp; MẶT DỰNG ALU
                            </h2>
                            <p class="text-[11px] sm:text-xs md:text-base text-gray-100 leading-relaxed mb-3.5 sm:mb-6 max-w-xl mx-auto md:mx-0 drop-shadow">
                                Khảo sát đo đạc tận nơi miễn phí tại Hải Châu &amp; toàn TP. Đà Nẵng – Thiết kế 3D sắc nét, thi công đúng tiến độ.
                            </p>
                            <div class="flex flex-wrap items-center justify-center md:justify-start gap-2 sm:gap-3">
                                <a href="#du-an" class="px-4 py-2 sm:px-6 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-brand-gold hover:bg-amber-500 text-brand-navy text-[11px] sm:text-xs md:text-sm font-extrabold uppercase tracking-wide shadow-lg transition-colors">
                                    Xem dự án đã làm
                                </a>
                                <a href="#bang-gia" class="px-4 py-2 sm:px-6 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 backdrop-blur-sm border border-white/40 text-white text-[11px] sm:text-xs md:text-sm font-semibold uppercase tracking-wide transition-colors">
                                    Bảng giá tham khảo
                                </a>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Nút chuyển trái / phải gọn gàng sát mép ngoài vùng chữ -->
                <button id="prevSlideBtn" type="button" aria-label="Banner trước" class="absolute left-2 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-brand-primary text-white flex items-center justify-center transition-colors">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/></svg>
                </button>
                <button id="nextSlideBtn" type="button" aria-label="Banner tiếp theo" class="absolute right-2 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-brand-primary text-white flex items-center justify-center transition-colors">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
                </button>

                <!-- Chấm chỉ báo 2 banner -->
                <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" data-slide="0" aria-label="Slide 1" class="banner-dot w-6 h-2 rounded-full bg-white transition-all"></button>
                    <button type="button" data-slide="1" aria-label="Slide 2" class="banner-dot w-2.5 h-2 rounded-full bg-white/50 transition-all"></button>
                </div>
            </div>
        </section>

        <!-- ==================== KẾT QUẢ TÌM KIẾM (CHỈ HIỆN KHI NGƯỜI DÙNG TÌM KIẾM) ==================== -->
        <section id="searchResultsSection" class="ux-container py-4 hidden">
            <div class="bg-brand-light rounded-xl p-4 border border-gray-200">
                <div class="flex items-center justify-between gap-2 mb-3">
                    <h2 id="searchResultsHeading" class="text-sm sm:text-base font-bold text-brand-navy">Kết quả tìm kiếm</h2>
                    <button id="clearSearchBtn" type="button" class="text-xs font-semibold text-brand-primary hover:underline">Xóa tìm kiếm</button>
                </div>
                <div id="searchResultsGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </div>
        </section>

        <!-- ==================== THANH CHỌN NHANH DANH MỤC GỌN NHẸ TRANG CHỦ ==================== -->
        <section id="dich-vu" class="ux-container pt-2 pb-4">
            <div class="bg-brand-light border border-gray-200/80 rounded-xl p-3 sm:p-4">
                <div class="flex flex-wrap items-center justify-between gap-2 mb-2.5">
                    <span class="text-xs sm:text-sm font-bold uppercase text-brand-navy">Danh mục dịch vụ / loại bảng hiệu</span>
                    <span class="text-[11px] text-gray-500">Chọn nhanh nhóm sản phẩm</span>
                </div>
                <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-2">
                    <a href="#cat-chu-noi" class="px-3 py-2 rounded-lg bg-white border border-gray-200 hover:border-brand-primary hover:text-brand-primary text-center text-[11px] sm:text-xs font-semibold text-gray-700 transition-colors">
                        Bảng hiệu chữ nổi
                    </a>
                    <a href="#cat-hop-den" class="px-3 py-2 rounded-lg bg-white border border-gray-200 hover:border-brand-primary hover:text-brand-primary text-center text-[11px] sm:text-xs font-semibold text-gray-700 transition-colors">
                        Bảng hiệu hộp đèn
                    </a>
                    <a href="#cat-led-dien-tu" class="px-3 py-2 rounded-lg bg-white border border-gray-200 hover:border-brand-primary hover:text-brand-primary text-center text-[11px] sm:text-xs font-semibold text-gray-700 transition-colors">
                        Đèn LED &amp; Điện tử
                    </a>
                    <a href="#cat-mat-dung" class="px-3 py-2 rounded-lg bg-white border border-gray-200 hover:border-brand-primary hover:text-brand-primary text-center text-[11px] sm:text-xs font-semibold text-gray-700 transition-colors">
                        Mặt dựng &amp; Nội ngoại thất
                    </a>
                    <a href="#cat-nganh-nghe" class="col-span-2 sm:col-span-1 px-3 py-2 rounded-lg bg-white border border-gray-200 hover:border-brand-primary hover:text-brand-primary text-center text-[11px] sm:text-xs font-semibold text-gray-700 transition-colors">
                        Dịch vụ theo ngành nghề
                    </a>
                </div>
            </div>
        </section>

        <!-- ==================== CÁC DANH MỤC SẢN PHẨM CHUẨN FLATSOME (2 CỘT MOBILE / 4 CỘT PC) ==================== -->
        <div id="catalogContainer" class="ux-container space-y-8 pb-8">
            <!-- Nội dung các nhóm sản phẩm được render tự động từ dữ liệu chuẩn bên dưới -->
        </div>

        <!-- ==================== GIỚI THIỆU CÔNG TY QUẢNG CÁO THANH HÀO ==================== -->
        <section id="gioi-thieu" class="bg-brand-light border-y border-gray-100 py-8 sm:py-10">
            <div class="ux-container">
                <div class="ux-section-title">
                    <h2>Giới thiệu công ty</h2>
                    <span class="text-xs font-semibold text-brand-primary">MST: 0401697187</span>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                    <div class="lg:col-span-6 space-y-3.5 text-sm text-gray-700 leading-relaxed">
                        <h3 class="text-base sm:text-xl font-extrabold text-brand-navy leading-snug">
                            CÔNG TY TNHH MỘT THÀNH VIÊN THƯƠNG MẠI VÀ DỊCH VỤ QUẢNG CÁO THANH HÀO
                        </h3>
                        <p>
                            Với nhiều năm kinh nghiệm hoạt động trong lĩnh vực thiết kế và thi công bảng hiệu quảng cáo tại <strong>TP. Đà Nẵng</strong>, <strong>Quảng Cáo Thanh Hào</strong> sở hữu đội ngũ kỹ thuật viên tay nghề cao cùng hệ thống máy cắt CNC, Laser hiện đại, đáp ứng trọn gói từ khâu khảo sát, thiết kế 3D đến gia công và lắp đặt hoàn thiện.
                        </p>
                        <p>
                            Chúng tôi cam kết sử dụng vật tư chính hãng (Mica Đài Loan, Inox 304 chống gỉ, tấm Aluminium cao cấp, module LED siêu sáng tiết kiệm điện) với mức giá trực tiếp tại xưởng, thi công nhanh chóng và chính sách bảo hành minh bạch.
                        </p>
                        <div class="grid grid-cols-2 sm:grid-cols-3 gap-2.5 pt-2">
                            <div class="bg-white p-3 rounded-lg border border-gray-200 text-center">
                                <p class="text-lg font-extrabold text-brand-primary">10+ Năm</p>
                                <p class="text-[11px] text-gray-500 font-medium">Kinh nghiệm thi công</p>
                            </div>
                            <div class="bg-white p-3 rounded-lg border border-gray-200 text-center">
                                <p class="text-lg font-extrabold text-brand-primary">1.200+</p>
                                <p class="text-[11px] text-gray-500 font-medium">Công trình hoàn thiện</p>
                            </div>
                            <div class="col-span-2 sm:col-span-1 bg-white p-3 rounded-lg border border-gray-200 text-center">
                                <p class="text-lg font-extrabold text-brand-primary">12–24 Tháng</p>
                                <p class="text-[11px] text-gray-500 font-medium">Bảo hành tận nơi</p>
                            </div>
                        </div>
                    </div>

                    <!-- 2 Hình ảnh thực tế của công ty -->
                    <div class="lg:col-span-6 grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                        <div class="overflow-hidden rounded-xl shadow-sm border border-gray-200 bg-white">
                            <div class="aspect-[4/3] overflow-hidden">
                                <img
                                    src="https://drive.google.com/thumbnail?id=14IuGdRUfqyvIwmkcPnT9XyTtouIUMuQ9&sz=w1000"
                                    data-drive-id="14IuGdRUfqyvIwmkcPnT9XyTtouIUMuQ9"
                                    data-fallback-text="CONG TY QUANG CAO THANH HAO 1"
                                    onerror="handleDriveImgError(this)"
                                    alt="Hình ảnh Công ty Quảng Cáo Thanh Hào 1"
                                    class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                                >
                            </div>
                            <div class="p-2.5 text-center text-xs font-semibold text-brand-navy">Trụ sở &amp; Xưởng Quảng Cáo Thanh Hào</div>
                        </div>
                        <div class="overflow-hidden rounded-xl shadow-sm border border-gray-200 bg-white">
                            <div class="aspect-[4/3] overflow-hidden">
                                <img
                                    src="https://drive.google.com/thumbnail?id=1a8K3GxL-x-Hoje8dVGOHEHA-4iCdA4LW&sz=w1000"
                                    data-drive-id="1a8K3GxL-x-Hoje8dVGOHEHA-4iCdA4LW"
                                    data-fallback-text="CONG TY QUANG CAO THANH HAO 2"
                                    onerror="handleDriveImgError(this)"
                                    alt="Hình ảnh Công ty Quảng Cáo Thanh Hào 2"
                                    class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                                >
                            </div>
                            <div class="p-2.5 text-center text-xs font-semibold text-brand-navy">Đội ngũ thi công chuyên nghiệp Đà Nẵng</div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== DỰ ÁN ĐÃ LÀM ==================== -->
        <section id="du-an" class="ux-container py-8 sm:py-10">
            <div class="ux-section-title">
                <h2>Dự án đã làm</h2>
                <a href="#bao-gia-form" class="text-xs font-semibold text-brand-primary hover:underline">Tư vấn thi công &rarr;</a>
            </div>
            <div id="projectsGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
                <!-- Render 4 dự án thực tế từ JS -->
            </div>
        </section>

        <!-- ==================== BẢNG GIÁ THAM KHẢO ==================== -->
        <section id="bang-gia" class="bg-brand-light border-y border-gray-100 py-8 sm:py-10">
            <div class="ux-container">
                <div class="ux-section-title">
                    <h2>Bảng giá thi công tham khảo</h2>
                    <span class="text-xs text-gray-500">Đơn giá tại Đà Nẵng</span>
                </div>

                <div class="bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm">
                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse min-w-[540px]">
                            <thead>
                                <tr class="bg-brand-navy text-white text-xs uppercase">
                                    <th class="py-3 px-4 font-semibold">Hạng mục thi công</th>
                                    <th class="py-3 px-4 font-semibold">Quy cách vật tư chuẩn</th>
                                    <th class="py-3 px-4 font-semibold">Đơn giá tham khảo</th>
                                    <th class="py-3 px-4 font-semibold text-center">Báo giá</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-gray-100 text-xs sm:text-sm text-gray-700">
                                <tr class="hover:bg-gray-50">
                                    <td class="py-3 px-4 font-semibold text-brand-navy">Ốp mặt dựng Alu ngoài trời</td>
                                    <td class="py-3 px-4">Khung sắt mạ kẽm, tấm Alu PVDF độ dày 3mm - 4mm</td>
                                    <td class="py-3 px-4 font-bold text-brand-primary">520.000đ – 780.000đ / m²</td>
                                    <td class="py-3 px-4 text-center"><button type="button" onclick="prefillQuote('Ốp mặt dựng Alu ngoài trời')" class="px-3 py-1.5 rounded bg-brand-primary text-white text-xs font-semibold hover:bg-brand-dark">Chọn</button></td>
                                </tr>
                                <tr class="hover:bg-gray-50">
                                    <td class="py-3 px-4 font-semibold text-brand-navy">Chữ nổi Mica viền Inox 304</td>
                                    <td class="py-3 px-4">Mặt Mica Đài Loan 3mm, uốn hông Inox vàng gương, đèn LED Hàn Quốc</td>
                                    <td class="py-3 px-4 font-bold text-brand-primary">1.250.000đ – 1.850.000đ / m²</td>
                                    <td class="py-3 px-4 text-center"><button type="button" onclick="prefillQuote('Chữ nổi Mica viền Inox 304')" class="px-3 py-1.5 rounded bg-brand-primary text-white text-xs font-semibold hover:bg-brand-dark">Chọn</button></td>
                                </tr>
                                <tr class="hover:bg-gray-50">
                                    <td class="py-3 px-4 font-semibold text-brand-navy">Hộp đèn hút nổi Mica 2 mặt</td>
                                    <td class="py-3 px-4">Khung nhôm định hình, mặt Mica hút nổi, LED chiếu sáng 2 mặt</td>
                                    <td class="py-3 px-4 font-bold text-brand-primary">950.000đ – 1.450.000đ / bộ</td>
                                    <td class="py-3 px-4 text-center"><button type="button" onclick="prefillQuote('Hộp đèn hút nổi Mica 2 mặt')" class="px-3 py-1.5 rounded bg-brand-primary text-white text-xs font-semibold hover:bg-brand-dark">Chọn</button></td>
                                </tr>
                                <tr class="hover:bg-gray-50">
                                    <td class="py-3 px-4 font-semibold text-brand-navy">Hộp đèn bạt Hiflex / Bạt 3M</td>
                                    <td class="py-3 px-4">Khung sắt hộp vuông 25, in kỹ thuật số sắc nét, đèn LED tuýp/module</td>
                                    <td class="py-3 px-4 font-bold text-brand-primary">480.000đ – 1.350.000đ / m²</td>
                                    <td class="py-3 px-4 text-center"><button type="button" onclick="prefillQuote('Hộp đèn bạt Hiflex / Bạt 3M')" class="px-3 py-1.5 rounded bg-brand-primary text-white text-xs font-semibold hover:bg-brand-dark">Chọn</button></td>
                                </tr>
                                <tr class="hover:bg-gray-50">
                                    <td class="py-3 px-4 font-semibold text-brand-navy">Biển LED ma trận / Neon Sign</td>
                                    <td class="py-3 px-4">Module P10 ngoài trời hoặc dây LED Neon Silicone dẻo uốn theo file</td>
                                    <td class="py-3 px-4 font-bold text-brand-primary">1.150.000đ – 2.950.000đ / m²</td>
                                    <td class="py-3 px-4 text-center"><button type="button" onclick="prefillQuote('Biển LED ma trận / Neon Sign')" class="px-3 py-1.5 rounded bg-brand-primary text-white text-xs font-semibold hover:bg-brand-dark">Chọn</button></td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
                <p class="mt-2.5 text-[11px] sm:text-xs text-gray-500 italic">
                    * Lưu ý: Đơn giá thực tế phụ thuộc vào kích thước, độ cao lắp đặt và quy cách vật tư. Liên hệ Hotline 0905.262.717 để nhận báo giá chi tiết và ưu đãi tốt nhất.
                </p>
            </div>
        </section>

        <!-- ==================== DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC) ==================== -->
        <section id="tin-tuc" class="ux-container py-8 sm:py-10">
            <div class="ux-section-title">
                <h2>Tin tức &amp; Kinh nghiệm làm bảng hiệu</h2>
                <span class="text-xs text-gray-500">Cập nhật mới nhất</span>
            </div>
            <div id="articlesGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
                <!-- Render 4 bài viết chuyên ngành từ JS -->
            </div>
        </section>

        <!-- ==================== FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ ==================== -->
        <section id="bao-gia-form" class="bg-brand-navy py-8 sm:py-12 text-white">
            <div class="ux-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                    <div class="lg:col-span-5 space-y-3">
                        <p class="text-xs font-bold uppercase tracking-widest text-brand-gold">Hỗ trợ nhanh 24/7 tại Đà Nẵng</p>
                        <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold leading-tight">
                            Gửi Yêu Cầu Tư Vấn &amp; Báo Giá Miễn Phí
                        </h2>
                        <p class="text-xs sm:text-sm text-gray-300 leading-relaxed">
                            Quý khách chỉ cần để lại thông tin kích thước hoặc loại bảng hiệu cần thi công, đội ngũ kỹ thuật của <strong>Quảng Cáo Thanh Hào</strong> sẽ liên hệ khảo sát và gửi bản thiết kế + báo giá chi tiết nhanh nhất.
                        </p>
                        <ul class="space-y-2 text-xs sm:text-sm text-gray-200 pt-1">
                            <li class="flex items-center gap-2"><span class="w-1.5 h-1.5 rounded-full bg-brand-gold"></span> Địa chỉ: 153 Hoàng Diệu, Hải Châu, Đà Nẵng</li>
                            <li class="flex items-center gap-2"><span class="w-1.5 h-1.5 rounded-full bg-brand-gold"></span> Hotline / Zalo: <strong class="text-white">0905.262.717</strong></li>
                            <li class="flex items-center gap-2"><span class="w-1.5 h-1.5 rounded-full bg-brand-gold"></span> Website: quangcaothanhhao.com</li>
                        </ul>
                    </div>

                    <div class="lg:col-span-7">
                        <form id="quoteRequestForm" class="bg-white text-gray-800 rounded-xl p-4 sm:p-6 shadow-xl space-y-3.5">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="qName" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                                    <input id="qName" type="text" required placeholder="Nhập họ tên của bạn" class="w-full h-10 px-3 text-sm rounded-lg border border-gray-300 focus:outline-none focus:border-brand-primary">
                                </div>
                                <div>
                                    <label for="qPhone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input id="qPhone" type="tel" required placeholder="VD: 0905.xxx.xxx" class="w-full h-10 px-3 text-sm rounded-lg border border-gray-300 focus:outline-none focus:border-brand-primary">
                                </div>
                            </div>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="qService" class="block text-xs font-semibold text-gray-700 mb-1">Loại bảng hiệu quan tâm</label>
                                    <select id="qService" class="w-full h-10 px-3 text-sm rounded-lg border border-gray-300 bg-white focus:outline-none focus:border-brand-primary">
                                        <option value="Bảng hiệu chữ nổi Mica / Inox / Alu">Bảng hiệu chữ nổi Mica / Inox / Alu</option>
                                        <option value="Bảng hiệu hộp đèn hút nổi / Hiflex / Siêu mỏng">Bảng hiệu hộp đèn hút nổi / Hiflex / Siêu mỏng</option>
                                        <option value="Bảng hiệu đèn LED ma trận / Neon Sign / Màn hình LED">Bảng hiệu đèn LED ma trận / Neon Sign / Màn hình LED</option>
                                        <option value="Ốp mặt dựng Alu / Vách ngăn CNC / Tranh 3D">Ốp mặt dựng Alu / Vách ngăn CNC / Tranh 3D</option>
                                        <option value="Thi công trọn gói Spa / Cafe / Shop / Công ty">Thi công trọn gói Spa / Cafe / Shop / Công ty</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="qSize" class="block text-xs font-semibold text-gray-700 mb-1">Kích thước dự kiến (nếu có)</label>
                                    <input id="qSize" type="text" placeholder="VD: Ngang 4m x Cao 1.2m" class="w-full h-10 px-3 text-sm rounded-lg border border-gray-300 focus:outline-none focus:border-brand-primary">
                                </div>
                            </div>
                            <div>
                                <label for="qNote" class="block text-xs font-semibold text-gray-700 mb-1">Yêu cầu chi tiết &amp; Địa chỉ thi công</label>
                                <textarea id="qNote" rows="3" placeholder="Mô tả nhu cầu thiết kế, thời gian lắp đặt..." class="w-full p-3 text-sm rounded-lg border border-gray-300 focus:outline-none focus:border-brand-primary"></textarea>
                            </div>
                            <button type="submit" class="w-full h-11 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-sm font-bold uppercase tracking-wide shadow transition-colors">
                                Gửi yêu cầu báo giá ngay
                            </button>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK NGOÀI TRANG CHỦ ==================== -->
        <section id="lien-he" class="ux-container py-8 sm:py-10">
            <div class="ux-section-title">
                <h2>Bản đồ chỉ đường &amp; Fanpage Facebook</h2>
                <span class="text-xs font-semibold text-gray-500">153 Hoàng Diệu, Hải Châu, Đà Nẵng</span>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
                <!-- Cột trái: Bản đồ Google Maps trực quan ngoài trang chủ -->
                <div class="lg:col-span-7 bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm flex flex-col">
                    <div class="px-4 py-3 bg-brand-light border-b border-gray-200 flex items-center justify-between gap-2">
                        <div>
                            <h3 class="text-sm font-bold text-brand-navy">Bản đồ Công ty Quảng Cáo Thanh Hào</h3>
                            <p class="text-xs text-gray-600">153 Hoàng Diệu, Hải Châu, Đà Nẵng</p>
                        </div>
                        <a href="https://maps.google.com/?q=153+Ho%C3%A0ng+Di%E1%BB%87u,+H%E1%BA%A3i+Ch%C3%A2u,+%C4%90%C3%A0+N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer" class="shrink-0 px-3 py-1.5 rounded-lg bg-brand-navy text-white text-xs font-semibold hover:bg-brand-primary transition-colors">
                            Mở Google Maps
                        </a>
                    </div>
                    <div class="w-full h-[300px] sm:h-[360px] flex-1">
                        <iframe
                            title="Bản đồ 153 Hoàng Diệu, Hải Châu, Đà Nẵng"
                            src="https://maps.google.com/maps?q=153+Ho%C3%A0ng+Di%E1%BB%87u,+H%E1%BA%A3i+Ch%C3%A2u,+%C4%90%C3%A0+N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                            class="w-full h-full border-0"
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade">
                        </iframe>
                    </div>
                </div>

                <!-- Cột phải: Hộp Fanpage Facebook chính thức ngoài trang chủ -->
                <div class="lg:col-span-5 bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm flex flex-col">
                    <div class="px-4 py-3 bg-[#1877F2] text-white flex items-center justify-between">
                        <div class="flex items-center gap-2">
                            <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24"><path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/></svg>
                            <span class="text-sm font-bold">Fanpage Facebook</span>
                        </div>
                        <span class="text-[11px] bg-white/20 px-2 py-0.5 rounded-full">Đang hoạt động</span>
                    </div>

                    <!-- Khối hiển thị Fanpage chuẩn trực quan -->
                    <div class="relative h-36 bg-brand-navy overflow-hidden">
                        <img
                            src="https://drive.google.com/thumbnail?id=14IuGdRUfqyvIwmkcPnT9XyTtouIUMuQ9&sz=w800"
                            data-drive-id="14IuGdRUfqyvIwmkcPnT9XyTtouIUMuQ9"
                            data-fallback-text="FANPAGE QUANG CAO THANH HAO"
                            onerror="handleDriveImgError(this)"
                            alt="Ảnh bìa Fanpage Quảng Cáo Thanh Hào"
                            class="w-full h-full object-cover opacity-85"
                        >
                        <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent"></div>
                        <div class="absolute bottom-3 left-3 right-3 flex items-center gap-3">
                            <img
                                src="https://drive.google.com/thumbnail?id=1lf6SlpalxlrH1t6i7E6r0K410CKZ-S4f&sz=w256"
                                data-drive-id="1lf6SlpalxlrH1t6i7E6r0K410CKZ-S4f"
                                data-fallback-text="TH"
                                onerror="handleDriveImgError(this)"
                                alt="Avatar Fanpage"
                                class="w-12 h-12 rounded-lg bg-white p-1 object-contain border-2 border-white shadow shrink-0"
                            >
                            <div class="text-white min-w-0">
                                <p class="text-sm font-bold truncate">Quảng Cáo Thanh Hào - Đà Nẵng</p>
                                <p class="text-[11px] text-gray-200">3.8K lượt thích • Dịch vụ làm bảng hiệu</p>
                            </div>
                        </div>
                    </div>

                    <div class="p-4 flex-1 flex flex-col justify-between space-y-3">
                        <div class="space-y-2 text-xs text-gray-600">
                            <p class="leading-relaxed">
                                Theo dõi Fanpage <strong>Quảng Cáo Thanh Hào</strong> để cập nhật hàng trăm mẫu bảng hiệu chữ nổi, hộp đèn, đèn LED thực tế mới thi công mỗi tuần tại Đà Nẵng.
                            </p>
                            <div class="p-3 rounded-lg bg-gray-50 border border-gray-100 text-[11.5px] space-y-1">
                                <p class="font-semibold text-brand-navy">Bài viết mới trên Fanpage:</p>
                                <p class="text-gray-600">Hoàn thiện bảng hiệu mặt dựng Alu &amp; chữ nổi Mica sáng đèn tại Hải Châu, Đà Nẵng. Inbox nhận tư vấn miễn phí!</p>
                            </div>
                        </div>

                        <div class="grid grid-cols-2 gap-2.5 pt-1">
                            <a href="https://www.facebook.com/search/top?q=Qu%E1%BA%A3ng%20C%C3%A1o%20Thanh%20H%C3%A0o%20%C4%90%C3%A0%20N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-bold transition-colors">
                                Thích Trang
                            </a>
                            <a href="https://zalo.me/0905262717" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs font-bold transition-colors">
                                Nhắn Tin Ngay
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
    <footer class="bg-[#0B1E36] text-gray-300 pt-10 pb-6 border-t-4 border-brand-primary">
        <div class="ux-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 pb-8 border-b border-white/10 text-xs sm:text-sm">
                <!-- Cột 1: Thông tin công ty -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img
                            src="https://drive.google.com/thumbnail?id=1lf6SlpalxlrH1t6i7E6r0K410CKZ-S4f&sz=w300"
                            data-drive-id="1lf6SlpalxlrH1t6i7E6r0K410CKZ-S4f"
                            data-fallback-text="THANH HAO"
                            onerror="handleDriveImgError(this)"
                            alt="Logo Footer Quảng Cáo Thanh Hào"
                            class="h-10 w-auto max-w-[120px] object-contain bg-white rounded p-1"
                        >
                        <span class="text-xs font-extrabold text-white leading-snug">QUẢNG CÁO THANH HÀO</span>
                    </div>
                    <p class="text-xs font-semibold text-white leading-relaxed">
                        CÔNG TY TNHH MỘT THÀNH VIÊN THƯƠNG MẠI VÀ DỊCH VỤ QUẢNG CÁO THANH HÀO
                    </p>
                    <ul class="space-y-1.5 text-xs text-gray-300">
                        <li><strong>Địa chỉ:</strong> 153 Hoàng Diệu, Hải Châu, Đà Nẵng</li>
                        <li><strong>Hotline / Zalo:</strong> <a href="tel:0905262717" class="text-brand-gold font-bold hover:underline">0905.262.717</a></li>
                        <li><strong>Website:</strong> <a href="https://quangcaothanhhao.com" class="hover:text-white">quangcaothanhhao.com</a></li>
                        <li><strong>Mã số thuế:</strong> 0401697187</li>
                    </ul>
                </div>

                <!-- Cột 2: Dịch vụ bảng hiệu -->
                <div>
                    <h4 class="text-xs font-bold uppercase text-white tracking-wider mb-3 pb-1.5 border-b border-white/15">Dịch vụ bảng hiệu</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#cat-chu-noi" class="hover:text-brand-gold transition-colors">Bảng hiệu chữ nổi Mica, Inox, Tôn, Alu</a></li>
                        <li><a href="#cat-hop-den" class="hover:text-brand-gold transition-colors">Bảng hiệu hộp đèn Hiflex, Hút nổi, LED vẫy</a></li>
                        <li><a href="#cat-led-dien-tu" class="hover:text-brand-gold transition-colors">Biển LED ma trận, Neon Sign, Màn hình LED</a></li>
                        <li><a href="#cat-mat-dung" class="hover:text-brand-gold transition-colors">Ốp mặt dựng Alu, Vách ngăn CNC, Tranh 3D</a></li>
                        <li><a href="#cat-nganh-nghe" class="hover:text-brand-gold transition-colors">Bảng hiệu Spa, Quán Cafe, Shop, Công ty</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Liên kết nhanh -->
                <div>
                    <h4 class="text-xs font-bold uppercase text-white tracking-wider mb-3 pb-1.5 border-b border-white/15">Thông tin hỗ trợ</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#gioi-thieu" class="hover:text-brand-gold transition-colors">Giới thiệu Quảng Cáo Thanh Hào</a></li>
                        <li><a href="#du-an" class="hover:text-brand-gold transition-colors">Dự án đã thi công thực tế</a></li>
                        <li><a href="#bang-gia" class="hover:text-brand-gold transition-colors">Bảng giá làm bảng hiệu Đà Nẵng</a></li>
                        <li><a href="#tin-tuc" class="hover:text-brand-gold transition-colors">Tin tức &amp; Tư vấn vật liệu</a></li>
                        <li><a href="#bao-gia-form" class="hover:text-brand-gold transition-colors">Gửi yêu cầu khảo sát &amp; báo giá</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Cam kết & Giờ làm việc -->
                <div>
                    <h4 class="text-xs font-bold uppercase text-white tracking-wider mb-3 pb-1.5 border-b border-white/15">Thời gian làm việc</h4>
                    <ul class="space-y-2 text-xs">
                        <li>Thứ 2 – Thứ 7: <strong>07:30 – 18:00</strong></li>
                        <li>Chủ Nhật: <strong>Hỗ trợ tư vấn &amp; thi công theo lịch hẹn</strong></li>
                        <li class="pt-1 text-gray-400">Nhận khảo sát tận nơi khu vực Hải Châu, Thanh Khê, Sơn Trà, Ngũ Hành Sơn, Cẩm Lệ, Liên Chiểu &amp; Quảng Nam.</li>
                    </ul>
                </div>
            </div>

            <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] sm:text-xs text-gray-400">
                <p>&copy; 2026 <strong class="text-white">quangcaothanhhao.com</strong> - CÔNG TY TNHH MTV TM &amp; DV QUẢNG CÁO THANH HÀO.</p>
                <p>Thiết kế chuẩn Flatsome • Tương thích UX Builder</p>
            </div>
        </div>
    </footer>

    <!-- ==================== BỘ NÚT LIÊN HỆ NỔI BẬT (ZALO - FACEBOOK - HOTLINE) ==================== -->
    <div aria-label="Liên hệ nhanh" class="fixed right-3 bottom-4 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Zalo -->
        <a href="https://zalo.me/0905262717" target="_blank" rel="noopener noreferrer" class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-700 text-white rounded-full shadow-lg px-2.5 py-2 sm:px-3.5 sm:py-2 transition-all">
            <span class="hidden sm:inline text-xs font-bold pl-1">Zalo</span>
            <span class="w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-white text-[#0068FF] font-extrabold text-[11px] flex items-center justify-center shrink-0">Zalo</span>
        </a>

        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/search/top?q=Qu%E1%BA%A3ng%20C%C3%A1o%20Thanh%20H%C3%A0o%20%C4%90%C3%A0%20N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer" class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-700 text-white rounded-full shadow-lg px-2.5 py-2 sm:px-3.5 sm:py-2 transition-all">
            <span class="hidden sm:inline text-xs font-bold pl-1">Facebook</span>
            <span class="w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-white text-[#1877F2] flex items-center justify-center shrink-0">
                <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/></svg>
            </span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0905262717" class="hotline-pulse flex items-center gap-2 bg-brand-primary hover:bg-brand-dark text-white rounded-full shadow-xl px-2.5 py-2 sm:px-3.5 sm:py-2 transition-all">
            <span class="hidden sm:inline text-xs font-extrabold pl-1">0905.262.717</span>
            <span class="w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-white text-brand-primary flex items-center justify-center shrink-0">
                <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24"><path d="M6.62 10.79a15.053 15.053 0 006.59 6.59l2.2-2.2a1 1 0 011.01-.24c1.12.37 2.33.57 3.58.57a1 1 0 011 1V20a1 1 0 01-1 1C10.61 21 3 13.39 3 4a1 1 0 011-1h3.5a1 1 0 011 1c0 1.25.2 2.46.57 3.58a1 1 0 01-.24 1.01l-2.21 2.2z"/></svg>
            </span>
        </a>
    </div>

    <!-- ==================== NGĂN KÉO GIỎ HÀNG CHUẨN FLATSOME ==================== -->
    <div id="cartOverlay" class="fixed inset-0 bg-black/50 z-50 hidden opacity-0 transition-opacity duration-300"></div>
    <aside id="cartDrawer" class="fixed top-0 right-0 h-full w-[90%] max-w-[380px] bg-white z-50 translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between px-4 py-3.5 border-b border-gray-200 bg-brand-navy text-white">
            <h3 class="text-sm font-bold uppercase tracking-wide">Giỏ hàng dự toán</h3>
            <button id="closeCartBtn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 flex items-center justify-center rounded-lg hover:bg-white/10">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
        </div>
        <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3">
            <!-- Sản phẩm trong giỏ -->
        </div>
        <div class="p-4 border-t border-gray-200 bg-brand-light space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-gray-600">Tạm tính:</span>
                <span id="cartTotalAmount" class="text-base font-extrabold text-brand-primary">0đ</span>
            </div>
            <button id="checkoutCartBtn" type="button" class="w-full py-2.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs font-bold uppercase tracking-wide transition-colors">
                Gửi danh sách nhận báo giá
            </button>
        </div>
    </aside>

    <!-- ==================== MODAL XEM NHANH SẢN PHẨM / BÀI VIẾT / THÔNG BÁO ==================== -->
    <div id="appModal" class="fixed inset-0 bg-black/60 z-50 hidden items-center justify-center p-3 sm:p-5">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button id="closeModalBtn" type="button" aria-label="Đóng cửa sổ" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-brand-primary hover:text-white text-gray-600 flex items-center justify-center transition-colors">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
            <div id="appModalContent" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- ==================== TOAST THÔNG BÁO NHANH ==================== -->
    <div id="toastBox" class="fixed bottom-4 left-3 z-50 hidden max-w-[280px] bg-brand-navy text-white text-xs font-medium px-4 py-3 rounded-lg shadow-xl border-l-4 border-brand-gold"></div>

    <!-- ==================== SCRIPT XỬ LÝ DỮ LIỆU & TƯƠNG TÁC ==================== -->
    <script>
        /* Hàm dự phòng tải ảnh từ Google Drive đảm bảo luôn hiển thị tốt */
        function handleDriveImgError(img) {
            try {
                const driveId = img.getAttribute('data-drive-id');
                const fallbackText = img.getAttribute('data-fallback-text') || 'Quảng Cáo Thanh Hào';
                const step = parseInt(img.getAttribute('data-err-step') || '0', 10);

                if (step === 0 && driveId) {
                    img.setAttribute('data-err-step', '1');
                    img.src = 'https://lh3.googleusercontent.com/d/' + driveId;
                } else if (step === 1) {
                    img.setAttribute('data-err-step', '2');
                    img.src = 'https://placehold.co/600x600/0F2B4D/FFFFFF?text=' + encodeURIComponent(fallbackText);
                }
            } catch (err) {
                console.error('Lỗi tải ảnh dự phòng:', err);
            }
        }

        function getDriveImgUrl(id, size) {
            return 'https://drive.google.com/thumbnail?id=' + id + '&sz=w' + (size || 800);
        }

        function formatVND(amount) {
            return Number(amount).toLocaleString('vi-VN') + 'đ';
        }

        /* ==================== DỮ LIỆU DANH MỤC & SẢN PHẨM ĐẦY ĐỦ ==================== */
        const productCategories = [
            {
                id: 'cat-chu-noi',
                title: 'Bảng hiệu chữ nổi',
                subtitle: 'Gia công CNC & Laser chuẩn sắc nét',
                items: [
                    {
                        id: 'cn-1',
                        subCategory: 'Chữ nổi Mica (có đèn / không đèn)',
                        name: 'Chữ nổi mica vàng, viền inox vàng gương',
                        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                        oldPrice: 1650000,
                        price: 1390000,
                        discount: 16,
                        unit: '/m²',
                        desc: 'Mặt chữ sử dụng Mica vàng Đài Loan xuyên sáng đẹp, viền hông uốn Inox vàng gương 304 sang trọng, tích hợp đèn LED module chống nước phát sáng nổi bật ban đêm.'
                    },
                    {
                        id: 'cn-2',
                        subCategory: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
                        name: 'Chữ nổi inox vàng đồng 304',
                        driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
                        oldPrice: 2800000,
                        price: 2350000,
                        discount: 16,
                        unit: '/m²',
                        desc: 'Gia công từ tấm Inox 304 vàng đồng cao cấp chống oxy hóa tuyệt đối ngoài trời, hàn laser kín kẽ, có thể kết hợp hắt sáng chân tạo chiều sâu đẳng cấp.'
                    },
                    {
                        id: 'cn-3',
                        subCategory: 'Chữ nổi Tôn sơn tĩnh điện',
                        name: 'Chữ Tôn Sơn Tĩnh Điện',
                        driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
                        oldPrice: 1450000,
                        price: 1180000,
                        discount: 19,
                        unit: '/m²',
                        desc: 'Chữ nổi tôn dày sơn tĩnh điện bền màu chịu lực gió lớn, đặc biệt phù hợp làm bảng hiệu kích thước lớn trên nóc tòa nhà, nhà xưởng, showroom.'
                    },
                    {
                        id: 'cn-4',
                        subCategory: 'Chữ nổi Alu',
                        name: 'Chữ nổi Alu',
                        driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
                        oldPrice: 1150000,
                        price: 950000,
                        discount: 17,
                        unit: '/m²',
                        desc: 'Chữ nổi Aluminium nhẹ, cứng cáp, chống ăn mòn và chịu thời tiết khắc nghiệt miền Trung. Chi phí tối ưu cho mặt tiền công ty, cửa hàng và xưởng sản xuất.'
                    }
                ]
            },
            {
                id: 'cat-hop-den',
                title: 'Bảng hiệu hộp đèn',
                subtitle: 'Thu hút ánh nhìn cả ngày lẫn đêm',
                items: [
                    {
                        id: 'hd-1',
                        subCategory: 'Hộp đèn bạt Hiflex / bạt 3M',
                        name: 'Hộp đèn in bạt Hiflex',
                        driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
                        oldPrice: 680000,
                        price: 550000,
                        discount: 19,
                        unit: '/m²',
                        desc: 'Khung sắt hộp mạ kẽm chắc chắn, căng bạt Hiflex xuyên sáng in mực ngoài trời sắc nét, lót tôn đáy phản quang cùng hệ thống đèn LED tiết kiệm điện.'
                    },
                    {
                        id: 'hd-2',
                        subCategory: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
                        name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
                        driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                        oldPrice: 1250000,
                        price: 990000,
                        discount: 21,
                        unit: '/bộ',
                        desc: 'Hộp đèn mica hút nổi 2 mặt kích thước 40cm x 60cm, khung nhôm định hình sơn tĩnh điện, in UV trực tiếp hoặc dán decal sắc nét, ánh sáng tỏa đều cực bắt mắt.'
                    },
                    {
                        id: 'hd-3',
                        subCategory: 'Hộp đèn siêu mỏng (tranh điện)',
                        name: 'Hộp đèn siêu mỏng',
                        driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
                        oldPrice: 1450000,
                        price: 1190000,
                        discount: 18,
                        unit: '/bộ',
                        desc: 'Thiết kế khung nhôm nắp bật hoặc nam châm siêu mỏng chỉ từ 1.5cm, sử dụng tấm dẫn sáng khắc laser và phim Backlit sắc nét, dễ dàng thay đổi nội dung menu/poster.'
                    },
                    {
                        id: 'hd-4',
                        subCategory: 'Hộp đèn LED vẫy',
                        name: 'Hộp Đèn LED Vẫy',
                        driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
                        oldPrice: 1850000,
                        price: 1490000,
                        discount: 19,
                        unit: '/bộ',
                        desc: 'Biển LED vẫy 2 mặt với bóng LED ruồi 5mm siêu sáng, lập trình hiệu ứng nhấp nháy thu hút khách đi đường từ xa, chống thấm nước chuẩn lắp đặt ngoài trời.'
                    }
                ]
            },
            {
                id: 'cat-led-dien-tu',
                title: 'Bảng hiệu đèn LED & Điện tử',
                subtitle: 'Công nghệ ánh sáng hiện đại, thay đổi nội dung linh hoạt',
                items: [
                    {
                        id: 'led-1',
                        subCategory: 'Bảng hiệu LED ma trận (chạy chữ)',
                        name: 'Biển LED ma trận',
                        driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
                        oldPrice: 2450000,
                        price: 1990000,
                        discount: 19,
                        unit: '/m²',
                        desc: 'Bảng LED ma trận P10 1 màu, 3 màu hoặc Full Color chạy chữ linh hoạt, cập nhật nội dung quảng cáo và khuyến mãi dễ dàng qua điện thoại WiFi.'
                    },
                    {
                        id: 'led-2',
                        subCategory: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
                        name: 'Thi công đèn Neon Sign LED',
                        driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
                        oldPrice: 1350000,
                        price: 1090000,
                        discount: 19,
                        unit: '/bộ',
                        desc: 'Uốn chữ và logo nghệ thuật bằng dây LED Neon Silicone dẻo 12V an toàn, không tỏa nhiệt, nền Mica trong suốt sang trọng cho quán Cafe, Bar, Spa, Studio.'
                    },
                    {
                        id: 'led-3',
                        subCategory: 'Màn hình LED quảng cáo',
                        name: 'Màn hình LED quảng cáo',
                        driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
                        oldPrice: 14500000,
                        price: 12500000,
                        discount: 14,
                        unit: '/m²',
                        desc: 'Màn hình LED trình chiếu hình ảnh, video sống động sắc nét trong nhà và ngoài trời (P2.5, P3, P4, P5), độ sáng cao, tuổi thọ bền bỉ, lắp đặt trọn gói.'
                    }
                ]
            },
            {
                id: 'cat-mat-dung',
                title: 'Mặt dựng & Trang trí nội ngoại thất',
                subtitle: 'Nâng tầm không gian mặt tiền & văn phòng',
                items: [
                    {
                        id: 'md-1',
                        subCategory: 'Ốp mặt dựng Alu (Aluminium)',
                        name: 'Thi công tấm Alu',
                        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                        oldPrice: 720000,
                        price: 590000,
                        discount: 18,
                        unit: '/m²',
                        desc: 'Thi công ốp mặt dựng tấm Aluminium (Alcorest, Triều Chen...) kết cấu khung sắt mạ kẽm chuẩn kỹ thuật, phay rãnh gấp cạnh phẳng đẹp, chống thấm bền màu.'
                    },
                    {
                        id: 'md-2',
                        subCategory: 'Vách ngăn CNC / Cắt khắc Laser',
                        name: 'Vách ngăn CNC',
                        driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
                        oldPrice: 1350000,
                        price: 1120000,
                        discount: 17,
                        unit: '/m²',
                        desc: 'Cắt khắc hoa văn vách ngăn CNC trên gỗ MDF, nhựa PVC Foam, Mica với đường cắt tinh xảo, phân chia không gian thẩm mỹ cho văn phòng, nhà hàng, spa và nhà ở.'
                    },
                    {
                        id: 'md-3',
                        subCategory: 'Tranh dán tường, decal kính văn phòng',
                        name: 'Tranh Dán Tường 3D',
                        driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
                        oldPrice: 450000,
                        price: 360000,
                        discount: 20,
                        unit: '/m²',
                        desc: 'In UV tranh dán tường 3D vải lụa cao cấp và decal mờ cắt logo kính văn phòng sắc nét, màu sắc chân thực, chống ẩm mốc, thi công sạch đẹp trong ngày.'
                    }
                ]
            },
            {
                id: 'cat-nganh-nghe',
                title: 'Dịch vụ theo ngành nghề',
                subtitle: 'Thiết kế riêng phù hợp phong cách từng mô hình kinh doanh',
                items: [
                    {
                        id: 'nn-1',
                        subCategory: 'Bảng hiệu Spa / Thẩm mỹ viện',
                        name: 'Bảng Quảng Cáo Spa',
                        driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                        oldPrice: 4800000,
                        price: 3950000,
                        discount: 18,
                        unit: '/trọn gói',
                        desc: 'Thiết kế bảng hiệu Spa & Thẩm mỹ viện tinh tế, sang trọng với nền Alu hoặc lam sóng kết hợp chữ nổi Inox vàng gương hắt sáng ấm áp, tạo niềm tin tuyệt đối.'
                    },
                    {
                        id: 'nn-2',
                        subCategory: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
                        name: 'Bảng hiệu Quán Cafe',
                        driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
                        oldPrice: 4200000,
                        price: 3490000,
                        discount: 17,
                        unit: '/trọn gói',
                        desc: 'Giải pháp bảng hiệu mặt tiền, biển vẫy và đèn Neon Sign đồng bộ phong cách cho quán Cafe, Trà sữa, Nhà hàng giúp thu hút giới trẻ và khách vãng lai.'
                    },
                    {
                        id: 'nn-3',
                        subCategory: 'Bảng hiệu Shop thời trang / Showroom',
                        name: 'Bảng hiệu Shop thời trang',
                        driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
                        oldPrice: 4500000,
                        price: 3750000,
                        discount: 17,
                        unit: '/trọn gói',
                        desc: 'Thi công bảng hiệu Shop thời trang, Showroom hiện đại, nổi bật nhận diện thương hiệu với chữ nổi Mica sáng mặt và hệ thống đèn rọi chiếu sáng chuẩn thẩm mỹ.'
                    },
                    {
                        id: 'nn-4',
                        subCategory: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
                        name: 'Bảng hiệu Công ty',
                        driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
                        oldPrice: 1200000,
                        price: 950000,
                        discount: 21,
                        unit: '/bộ',
                        desc: 'Gia công bảng tên công ty Mica/Inox ăn mòn đúng chuẩn pháp lý, bảng mặt tiền văn phòng và bảng hiệu nhà xưởng cỡ lớn bền bỉ theo thời gian.'
                    }
                ]
            }
        ];

        /* ==================== DỮ LIỆU DỰ ÁN ĐÃ LÀM ==================== */
        const completedProjects = [
            {
                id: 'da-1',
                category: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
                name: 'Quán sữa chua cô Tây',
                driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
                location: 'TP. Đà Nẵng',
                desc: 'Thi công trọn gói mặt dựng Alu ngoài trời kết hợp hệ chữ nổi sáng đèn rực rỡ, giúp quán nổi bật thu hút khách hàng buổi tối.'
            },
            {
                id: 'da-2',
                category: 'Hộp đèn / LED vẫy',
                name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
                driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
                location: 'Hải Châu, Đà Nẵng',
                desc: 'Gia công và lắp đặt hệ thống bảng hộp đèn, biển vẫy chuẩn nhận diện thương hiệu doanh nghiệp quốc tế, độ hoàn thiện sắc nét.'
            },
            {
                id: 'da-3',
                category: 'Backdrop lễ tân / Văn phòng',
                name: 'Backdrop Quầy Lễ Tân',
                driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
                location: 'TP. Đà Nẵng',
                desc: 'Thiết kế thi công vách Backdrop quầy lễ tân văn phòng kết hợp logo chữ nổi sang trọng, tạo ấn tượng chuyên nghiệp ngay từ sảnh đón khách.'
            },
            {
                id: 'da-4',
                category: 'Chữ nổi nghệ thuật / Neon Sign',
                name: 'Chữ nổi nghệ thuật',
                driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
                location: 'TP. Đà Nẵng',
                desc: 'Sản xuất và lắp đặt bộ chữ nổi nghệ thuật & đèn trang trí tạo điểm nhấn check-in ấn tượng và nâng cao nhận diện thương hiệu.'
            }
        ];

        /* ==================== DỮ LIỆU BÀI VIẾT TRANG CHỦ ==================== */
        const homeArticles = [
            {
                id: 'bv-1',
                title: 'Kinh nghiệm chọn bảng hiệu chữ nổi Mica hay Inox 304 bền đẹp tại Đà Nẵng',
                date: '15/12/2026',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                excerpt: 'So sánh ưu nhược điểm, độ bền trước thời tiết nắng gió miền Trung và chi phí đầu tư giữa chữ nổi Mica và Inox 304.',
                content: 'Khi làm bảng hiệu tại khu vực ven biển như Đà Nẵng, độ bền vật liệu trước nắng gắt và hơi muối là yếu tố hàng đầu. Chữ nổi Inox 304 có khả năng chống gỉ sét vượt trội, mang vẻ đẹp sang trọng cho showroom, spa và công ty. Trong khi đó, chữ nổi Mica Đài Loan đa dạng màu sắc, khả năng xuyên sáng tốt và tối ưu chi phí. Giải pháp được ưa chuộng nhất hiện nay là kết hợp mặt Mica xuyên sáng với viền hông Inox 304 vàng gương để đạt cả độ bền lẫn hiệu ứng ánh sáng nổi bật.'
            },
            {
                id: 'bv-2',
                title: 'Vì sao hộp đèn hút nổi Mica được quán Cafe và cửa hàng ưa chuộng?',
                date: '10/12/2026',
                driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                excerpt: 'Khám phá lý do hộp đèn hút nổi 2 mặt kích thước 40x60cm giúp tăng lượng khách đi đường ghé quán hiệu quả.',
                content: 'Hộp đèn hút nổi Mica có thiết kế gọn gàng, lắp đặt vuông góc với mặt tiền giúp người đi đường từ cả hai chiều dễ dàng nhìn thấy thương hiệu của bạn từ xa. Nhờ công nghệ hút nổi định hình nhiệt kết hợp đèn LED chiếu sáng 2 mặt, sản phẩm vừa tiết kiệm điện vừa đảm bảo tính thẩm mỹ hiện đại suốt nhiều năm.'
            },
            {
                id: 'bv-3',
                title: 'Quy trình ốp mặt dựng Alu chuẩn kỹ thuật chống thấm và phẳng đẹp',
                date: '04/12/2026',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                excerpt: 'Những tiêu chuẩn về khung sắt mạ kẽm, độ dày nhôm PVDF và keo dán chuyên dụng khi thi công tấm Alu ngoài trời.',
                content: 'Để mặt dựng Alu không bị bong tróc hay phồng rộp sau mùa mưa bão, Quảng Cáo Thanh Hào luôn thi công khung xương sắt mạ kẽm hàn chắc chắn, lựa chọn tấm Alu ngoài trời (PVDF) có lớp nhôm dày từ 0.21mm trở lên, phay rãnh gấp cạnh chuẩn xác và đi keo silicon chống thấm kín toàn bộ khe nối.'
            },
            {
                id: 'bv-4',
                title: 'Cách bố trí đèn LED Neon Sign và biển LED ma trận thu hút khách ban đêm',
                date: '28/11/2026',
                driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
                excerpt: 'Gợi ý phối màu ánh sáng LED hợp lý cho cửa hàng, nhà hàng và showroom để nổi bật nhưng không gây chói mắt.',
                content: 'Ánh sáng là chìa khóa thu hút khách hàng vào buổi tối. Với không gian bên trong hoặc cửa kính, đèn LED Neon Sign 12V màu vàng ấm hoặc hồng pastel tạo cảm giác trẻ trung và điểm check-in hấp dẫn. Với mặt tiền đường lớn, biển LED ma trận chạy chữ giúp truyền tải trực tiếp chương trình khuyến mãi, số hotline và sản phẩm chủ lực đến khách hàng.'
            }
        ];

        /* Danh sách phẳng tất cả sản phẩm để hỗ trợ tìm kiếm & giỏ hàng */
        const allProducts = productCategories.flatMap(function (cat) {
            return cat.items.map(function (item) {
                return Object.assign({}, item, { categoryTitle: cat.title });
            });
        });

        /* ==================== RENDER THẺ SẢN PHẨM CHUẨN FLATSOME ==================== */
        function createFlatsomeProductCard(item) {
            return `
                <article class="flatsome-card bg-white rounded-lg border border-gray-200/90 overflow-hidden flex flex-col justify-between">
                    <div>
                        <div class="relative aspect-square bg-gray-50 overflow-hidden cursor-pointer" onclick="openProductModal('${item.id}')">
                            <span class="flatsome-sale-badge">-${item.discount}%</span>
                            <img
                                src="${getDriveImgUrl(item.driveId, 700)}"
                                data-drive-id="${item.driveId}"
                                data-fallback-text="${item.name}"
                                onerror="handleDriveImgError(this)"
                                alt="${item.name}"
                                loading="lazy"
                                class="flatsome-img w-full h-full object-cover"
                            >
                        </div>
                        <div class="p-2.5 sm:p-3">
                            <p class="text-[10px] text-gray-400 uppercase tracking-wide mb-1 leading-tight break-words">${item.subCategory}</p>
                            <h3
                                onclick="openProductModal('${item.id}')"
                                class="text-[12px] sm:text-[13px] font-medium text-gray-800 hover:text-brand-primary cursor-pointer leading-snug break-words mb-1.5"
                            >
                                ${item.name}
                            </h3>
                            <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                                <span class="text-[10.5px] sm:text-[11.5px] text-gray-400 line-through">${formatVND(item.oldPrice)}</span>
                                <span class="text-[12.5px] sm:text-[13.5px] font-bold text-brand-primary">${formatVND(item.price)}<span class="text-[10px] font-normal text-gray-500">${item.unit}</span></span>
                            </div>
                        </div>
                    </div>
                    <div class="px-2.5 pb-2.5 sm:px-3 sm:pb-3 pt-1 flex items-center gap-1.5">
                        <button
                            type="button"
                            onclick="addToCart('${item.id}')"
                            class="flex-1 py-1.5 px-2 rounded bg-brand-navy hover:bg-brand-primary text-white text-[11px] font-semibold transition-colors text-center"
                        >
                            Thêm vào giỏ
                        </button>
                        <button
                            type="button"
                            onclick="openProductModal('${item.id}')"
                            class="py-1.5 px-2 rounded border border-gray-200 hover:border-brand-primary hover:text-brand-primary text-gray-600 text-[11px] font-medium transition-colors"
                        >
                            Chi tiết
                        </button>
                    </div>
                </article>
            `;
        }

        function renderCatalog() {
            const container = document.getElementById('catalogContainer');
            container.innerHTML = productCategories.map(function (cat) {
                return `
                    <section id="${cat.id}" class="scroll-mt-28">
                        <div class="ux-section-title">
                            <h2>${cat.title}</h2>
                            <span class="hidden sm:inline text-xs text-gray-500">${cat.subtitle}</span>
                        </div>
                        <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4">
                            ${cat.items.map(createFlatsomeProductCard).join('')}
                        </div>
                    </section>
                `;
            }).join('');
        }

        function renderProjects() {
            const grid = document.getElementById('projectsGrid');
            grid.innerHTML = completedProjects.map(function (proj) {
                return `
                    <article onclick="openProjectModal('${proj.id}')" class="flatsome-card bg-white rounded-lg border border-gray-200 overflow-hidden cursor-pointer flex flex-col">
                        <div class="aspect-[4/3] bg-gray-100 overflow-hidden">
                            <img
                                src="${getDriveImgUrl(proj.driveId, 700)}"
                                data-drive-id="${proj.driveId}"
                                data-fallback-text="${proj.name}"
                                onerror="handleDriveImgError(this)"
                                alt="${proj.name}"
                                loading="lazy"
                                class="flatsome-img w-full h-full object-cover"
                            >
                        </div>
                        <div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between">
                            <div>
                                <p class="text-[10px] font-semibold uppercase text-brand-primary mb-1 break-words">${proj.category}</p>
                                <h3 class="text-[12.5px] sm:text-sm font-bold text-brand-navy leading-snug break-words">${proj.name}</h3>
                            </div>
                            <p class="mt-2 text-[11px] text-gray-500">Khu vực: ${proj.location}</p>
                        </div>
                    </article>
                `;
            }).join('');
        }

        function renderArticles() {
            const grid = document.getElementById('articlesGrid');
            grid.innerHTML = homeArticles.map(function (art) {
                return `
                    <article onclick="openArticleModal('${art.id}')" class="flatsome-card bg-white rounded-lg border border-gray-200 overflow-hidden cursor-pointer flex flex-col">
                        <div class="aspect-[16/10] bg-gray-100 overflow-hidden">
                            <img
                                src="${getDriveImgUrl(art.driveId, 600)}"
                                data-drive-id="${art.driveId}"
                                data-fallback-text="${art.title}"
                                onerror="handleDriveImgError(this)"
                                alt="${art.title}"
                                loading="lazy"
                                class="flatsome-img w-full h-full object-cover"
                            >
                        </div>
                        <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between">
                            <div>
                                <p class="text-[10px] text-gray-400 mb-1">${art.date}</p>
                                <h3 class="text-[12px] sm:text-[13px] font-bold text-brand-navy leading-snug break-words mb-1.5 hover:text-brand-primary transition-colors">${art.title}</h3>
                                <p class="hidden sm:block text-xs text-gray-600 leading-relaxed line-clamp-2">${art.excerpt}</p>
                            </div>
                            <span class="mt-2 inline-block text-[11px] font-semibold text-brand-primary">Đọc tiếp &rarr;</span>
                        </div>
                    </article>
                `;
            }).join('');
        }

        /* ==================== BANNER TỰ TRƯỢT 3 GIÂY & VUỐT CẢM ỨNG ==================== */
        let currentSlide = 0;
        let sliderTimer = null;
        const slides = document.querySelectorAll('.banner-slide');
        const dots = document.querySelectorAll('.banner-dot');

        function showSlide(index) {
            currentSlide = (index + slides.length) % slides.length;
            slides.forEach(function (slide, idx) {
                slide.classList.toggle('active', idx === currentSlide);
            });
            dots.forEach(function (dot, idx) {
                if (idx === currentSlide) {
                    dot.classList.add('w-6', 'bg-white');
                    dot.classList.remove('w-2.5', 'bg-white/50');
                } else {
                    dot.classList.remove('w-6', 'bg-white');
                    dot.classList.add('w-2.5', 'bg-white/50');
                }
            });
        }

        function startSliderAuto() {
            clearInterval(sliderTimer);
            sliderTimer = setInterval(function () {
                showSlide(currentSlide + 1);
            }, 3000);
        }

        document.getElementById('prevSlideBtn').addEventListener('click', function () {
            showSlide(currentSlide - 1);
            startSliderAuto();
        });
        document.getElementById('nextSlideBtn').addEventListener('click', function () {
            showSlide(currentSlide + 1);
            startSliderAuto();
        });
        dots.forEach(function (dot) {
            dot.addEventListener('click', function () {
                showSlide(parseInt(dot.getAttribute('data-slide'), 10));
                startSliderAuto();
            });
        });

        /* Hỗ trợ vuốt trái/phải banner trên điện thoại */
        const heroSliderEl = document.getElementById('heroSlider');
        let touchStartX = 0;
        heroSliderEl.addEventListener('touchstart', function (e) {
            touchStartX = e.changedTouches[0].screenX;
        }, { passive: true });
        heroSliderEl.addEventListener('touchend', function (e) {
            const diff = e.changedTouches[0].screenX - touchStartX;
            if (Math.abs(diff) > 40) {
                showSlide(diff > 0 ? currentSlide - 1 : currentSlide + 1);
                startSliderAuto();
            }
        }, { passive: true });

        /* ==================== TÌM KIẾM SẢN PHẨM TRỰC TIẾP ==================== */
        const searchForm = document.getElementById('headerSearchForm');
        const searchInput = document.getElementById('headerSearchInput');
        const searchSection = document.getElementById('searchResultsSection');
        const searchGrid = document.getElementById('searchResultsGrid');
        const searchHeading = document.getElementById('searchResultsHeading');

        function performSearch(keyword) {
            const q = keyword.trim().toLowerCase();
            if (!q) {
                searchSection.classList.add('hidden');
                return;
            }
            const matches = allProducts.filter(function (item) {
                return (
                    item.name.toLowerCase().includes(q) ||
                    item.subCategory.toLowerCase().includes(q) ||
                    item.categoryTitle.toLowerCase().includes(q)
                );
            });
            searchSection.classList.remove('hidden');
            searchHeading.textContent = 'Tìm thấy ' + matches.length + ' sản phẩm cho "' + keyword.trim() + '"';
            if (matches.length === 0) {
                searchGrid.innerHTML = '<p class="col-span-full text-xs sm:text-sm text-gray-500 py-4 text-center">Không tìm thấy sản phẩm phù hợp. Vui lòng thử từ khóa khác như Mica, Inox, Hộp đèn, LED, Alu...</p>';
            } else {
                searchGrid.innerHTML = matches.map(createFlatsomeProductCard).join('');
            }
            searchSection.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }

        searchForm.addEventListener('submit', function (e) {
            e.preventDefault();
            performSearch(searchInput.value);
        });
        document.getElementById('clearSearchBtn').addEventListener('click', function () {
            searchInput.value = '';
            searchSection.classList.add('hidden');
        });

        /* ==================== GIỎ HÀNG DỰ TOÁN ==================== */
        let cart = [];

        function showToast(msg) {
            const toast = document.getElementById('toastBox');
            toast.textContent = msg;
            toast.classList.remove('hidden');
            clearTimeout(window._toastTimer);
            window._toastTimer = setTimeout(function () {
                toast.classList.add('hidden');
            }, 2600);
        }

        function updateCartUI() {
            const countBadge = document.getElementById('cartCountBadge');
            const listEl = document.getElementById('cartItemsList');
            const totalEl = document.getElementById('cartTotalAmount');

            const totalQty = cart.reduce(function (sum, i) { return sum + i.qty; }, 0);
            const totalMoney = cart.reduce(function (sum, i) { return sum + i.price * i.qty; }, 0);
            countBadge.textContent = totalQty;
            totalEl.textContent = formatVND(totalMoney);

            if (cart.length === 0) {
                listEl.innerHTML = '<div class="text-center py-10 text-xs text-gray-500">Chưa có sản phẩm nào trong giỏ dự toán.<br>Hãy chọn mẫu bảng hiệu bạn quan tâm!</div>';
                return;
            }

            listEl.innerHTML = cart.map(function (item) {
                return `
                    <div class="flex gap-3 p-2.5 bg-gray-50 rounded-lg border border-gray-100">
                        <img src="${getDriveImgUrl(item.driveId, 200)}" data-drive-id="${item.driveId}" data-fallback-text="${item.name}" onerror="handleDriveImgError(this)" alt="${item.name}" class="w-14 h-14 rounded object-cover shrink-0">
                        <div class="flex-1 min-w-0">
                            <p class="text-xs font-semibold text-gray-800 leading-snug break-words">${item.name}</p>
                            <p class="text-xs font-bold text-brand-primary mt-0.5">${formatVND(item.price)} <span class="text-[10px] font-normal text-gray-400">${item.unit}</span></p>
                            <div class="flex items-center justify-between mt-1.5">
                                <div class="inline-flex items-center border border-gray-200 rounded bg-white">
                                    <button type="button" onclick="changeCartQty('${item.id}', -1)" class="px-2 py-0.5 text-xs font-bold hover:bg-gray-100">-</button>
                                    <span class="px-2 text-xs font-semibold">${item.qty}</span>
                                    <button type="button" onclick="changeCartQty('${item.id}', 1)" class="px-2 py-0.5 text-xs font-bold hover:bg-gray-100">+</button>
                                </div>
                                <button type="button" onclick="removeCartItem('${item.id}')" class="text-[11px] text-gray-400 hover:text-brand-primary">Xóa</button>
                            </div>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function addToCart(productId) {
            const product = allProducts.find(function (p) { return p.id === productId; });
            if (!product) return;
            const existing = cart.find(function (c) { return c.id === productId; });
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push(Object.assign({}, product, { qty: 1 }));
            }
            updateCartUI();
            showToast('Đã thêm "' + product.name + '" vào giỏ dự toán');
        }

        function changeCartQty(productId, delta) {
            const existing = cart.find(function (c) { return c.id === productId; });
            if (!existing) return;
            existing.qty += delta;
            if (existing.qty <= 0) {
                cart = cart.filter(function (c) { return c.id !== productId; });
            }
            updateCartUI();
        }

        function removeCartItem(productId) {
            cart = cart.filter(function (c) { return c.id !== productId; });
            updateCartUI();
        }

        /* Đóng / mở Ngăn kéo Giỏ hàng */
        const cartOverlay = document.getElementById('cartOverlay');
        const cartDrawer = document.getElementById('cartDrawer');

        function openCart() {
            cartOverlay.classList.remove('hidden');
            setTimeout(function () {
                cartOverlay.classList.remove('opacity-0');
                cartDrawer.classList.remove('translate-x-full');
            }, 10);
        }
        function closeCart() {
            cartOverlay.classList.add('opacity-0');
            cartDrawer.classList.add('translate-x-full');
            setTimeout(function () {
                cartOverlay.classList.add('hidden');
            }, 300);
        }

        document.getElementById('openCartBtn').addEventListener('click', openCart);
        document.getElementById('closeCartBtn').addEventListener('click', closeCart);
        cartOverlay.addEventListener('click', closeCart);

        document.getElementById('checkoutCartBtn').addEventListener('click', function () {
            if (cart.length === 0) {
                showToast('Vui lòng chọn ít nhất 1 sản phẩm trước khi gửi báo giá.');
                return;
            }
            const summaryText = cart.map(function (c) { return c.name + ' (SL: ' + c.qty + ')'; }).join(', ');
            document.getElementById('qNote').value = 'Yêu cầu báo giá các hạng mục: ' + summaryText;
            closeCart();
            document.getElementById('bao-gia-form').scrollIntoView({ behavior: 'smooth' });
            showToast('Đã điền danh sách giỏ hàng vào form báo giá!');
        });

        /* ==================== NGĂN KÉO MENU ĐIỆN THOẠI ==================== */
        const mobileOverlay = document.getElementById('mobileDrawerOverlay');
        const mobileDrawer = document.getElementById('mobileDrawer');

        function openMobileMenu() {
            mobileOverlay.classList.remove('hidden');
            setTimeout(function () {
                mobileOverlay.classList.remove('opacity-0');
                mobileDrawer.classList.remove('-translate-x-full');
            }, 10);
        }
        function closeMobileMenu() {
            mobileOverlay.classList.add('opacity-0');
            mobileDrawer.classList.add('-translate-x-full');
            setTimeout(function () {
                mobileOverlay.classList.add('hidden');
            }, 300);
        }
        document.getElementById('mobileMenuBtn').addEventListener('click', openMobileMenu);
        document.getElementById('closeMobileMenuBtn').addEventListener('click', closeMobileMenu);
        mobileOverlay.addEventListener('click', closeMobileMenu);
        document.querySelectorAll('.mobile-nav-link').forEach(function (link) {
            link.addEventListener('click', closeMobileMenu);
        });

        /* ==================== MODAL XEM NHANH SẢN PHẨM / DỰ ÁN / BÀI VIẾT ==================== */
        const appModal = document.getElementById('appModal');
        const appModalContent = document.getElementById('appModalContent');

        function openModal(html) {
            appModalContent.innerHTML = html;
            appModal.classList.remove('hidden');
            appModal.classList.add('flex');
        }
        function closeModal() {
            appModal.classList.add('hidden');
            appModal.classList.remove('flex');
        }
        document.getElementById('closeModalBtn').addEventListener('click', closeModal);
        appModal.addEventListener('click', function (e) {
            if (e.target === appModal) closeModal();
        });

        function openProductModal(productId) {
            const p = allProducts.find(function (item) { return item.id === productId; });
            if (!p) return;
            openModal(`
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-start">
                    <div class="relative aspect-square rounded-lg overflow-hidden bg-gray-100 border border-gray-100">
                        <span class="flatsome-sale-badge">-${p.discount}%</span>
                        <img src="${getDriveImgUrl(p.driveId, 900)}" data-drive-id="${p.driveId}" data-fallback-text="${p.name}" onerror="handleDriveImgError(this)" alt="${p.name}" class="w-full h-full object-cover">
                    </div>
                    <div class="space-y-3">
                        <p class="text-[11px] font-bold uppercase text-brand-primary">${p.categoryTitle} • ${p.subCategory}</p>
                        <h3 class="text-base sm:text-lg font-extrabold text-brand-navy leading-snug">${p.name}</h3>
                        <div class="flex items-baseline gap-2">
                            <span class="text-xs text-gray-400 line-through">${formatVND(p.oldPrice)}</span>
                            <span class="text-lg font-extrabold text-brand-primary">${formatVND(p.price)}<span class="text-xs font-normal text-gray-500">${p.unit}</span></span>
                        </div>
                        <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${p.desc}</p>
                        <ul class="text-xs text-gray-600 space-y-1 bg-brand-light p-3 rounded-lg">
                            <li>✓ Khảo sát, đo đạc &amp; tư vấn miễn phí tại Đà Nẵng</li>
                            <li>✓ Bảo hành kỹ thuật &amp; ánh sáng từ 12–24 tháng</li>
                            <li>✓ Hotline / Zalo: <strong class="text-brand-navy">0905.262.717</strong></li>
                        </ul>
                        <div class="flex gap-2 pt-1">
                            <button type="button" onclick="addToCart('${p.id}'); closeModal();" class="flex-1 py-2.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs font-bold uppercase">
                                Thêm vào giỏ
                            </button>
                            <button type="button" onclick="prefillQuote('${p.name}'); closeModal();" class="flex-1 py-2.5 rounded-lg bg-brand-navy hover:bg-slate-800 text-white text-xs font-bold uppercase">
                                Nhận báo giá
                            </button>
                        </div>
                    </div>
                </div>
            `);
        }

        function openProjectModal(projId) {
            const proj = completedProjects.find(function (item) { return item.id === projId; });
            if (!proj) return;
            openModal(`
                <div class="space-y-3.5">
                    <div class="aspect-[16/10] rounded-lg overflow-hidden bg-gray-100">
                        <img src="${getDriveImgUrl(proj.driveId, 1000)}" data-drive-id="${proj.driveId}" data-fallback-text="${proj.name}" onerror="handleDriveImgError(this)" alt="${proj.name}" class="w-full h-full object-cover">
                    </div>
                    <p class="text-xs font-bold uppercase text-brand-primary">${proj.category}</p>
                    <h3 class="text-lg font-extrabold text-brand-navy">${proj.name}</h3>
                    <p class="text-sm text-gray-600 leading-relaxed">${proj.desc}</p>
                    <div class="flex items-center justify-between pt-2 border-t border-gray-100">
                        <span class="text-xs text-gray-500">Đơn vị thi công: <strong>Quảng Cáo Thanh Hào</strong></span>
                        <button type="button" onclick="prefillQuote('Thi công mẫu tương tự dự án: ${proj.name}'); closeModal();" class="px-4 py-2 rounded-lg bg-brand-primary text-white text-xs font-bold">
                            Báo giá mẫu tương tự
                        </button>
                    </div>
                </div>
            `);
        }

        function openArticleModal(artId) {
            const art = homeArticles.find(function (item) { return item.id === artId; });
            if (!art) return;
            openModal(`
                <div class="space-y-3.5">
                    <p class="text-xs text-gray-400">Đăng ngày ${art.date} • Quảng Cáo Thanh Hào</p>
                    <h3 class="text-base sm:text-xl font-extrabold text-brand-navy leading-snug">${art.title}</h3>
                    <div class="aspect-[16/9] rounded-lg overflow-hidden bg-gray-100">
                        <img src="${getDriveImgUrl(art.driveId, 900)}" data-drive-id="${art.driveId}" data-fallback-text="${art.title}" onerror="handleDriveImgError(this)" alt="${art.title}" class="w-full h-full object-cover">
                    </div>
                    <p class="text-sm text-gray-700 leading-relaxed">${art.content}</p>
                    <div class="p-3.5 rounded-lg bg-brand-light border border-gray-200 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-2">
                        <span class="text-xs text-gray-700">Cần tư vấn chi tiết? Gọi ngay <strong class="text-brand-primary">0905.262.717</strong></span>
                        <button type="button" onclick="closeModal(); document.getElementById('bao-gia-form').scrollIntoView({behavior:'smooth'});" class="px-3.5 py-1.5 rounded bg-brand-primary text-white text-xs font-bold">Đăng ký tư vấn</button>
                    </div>
                </div>
            `);
        }

        /* Điền sẵn thông tin vào Form báo giá */
        function prefillQuote(itemName) {
            const noteEl = document.getElementById('qNote');
            noteEl.value = 'Tôi cần tư vấn & báo giá hạng mục: ' + itemName;
            document.getElementById('bao-gia-form').scrollIntoView({ behavior: 'smooth' });
            document.getElementById('qName').focus();
        }

        /* Xử lý gửi Form báo giá (không dùng alert) */
        document.getElementById('quoteRequestForm').addEventListener('submit', function (e) {
            e.preventDefault();
            const name = document.getElementById('qName').value.trim();
            const phone = document.getElementById('qPhone').value.trim();
            const service = document.getElementById('qService').value;

            openModal(`
                <div class="text-center py-4 space-y-3">
                    <div class="w-14 h-14 mx-auto rounded-full bg-green-100 text-green-600 flex items-center justify-center">
                        <svg class="w-8 h-8" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>
                    </div>
                    <h3 class="text-lg font-extrabold text-brand-navy">Đã tiếp nhận yêu cầu báo giá!</h3>
                    <p class="text-sm text-gray-600">
                        Cảm ơn anh/chị <strong>${name}</strong> (${phone}). Đội ngũ <strong>Quảng Cáo Thanh Hào</strong> đã ghi nhận nhu cầu <em>"${service}"</em> và sẽ liên hệ tư vấn sớm nhất.
                    </p>
                    <div class="pt-2 flex justify-center gap-2">
                        <a href="tel:0905262717" class="px-4 py-2 rounded-lg bg-brand-primary text-white text-xs font-bold">Gọi 0905.262.717</a>
                        <button type="button" onclick="closeModal()" class="px-4 py-2 rounded-lg border border-gray-300 text-gray-700 text-xs font-semibold">Đóng</button>
                    </div>
                </div>
            `);
            this.reset();
        });

        /* Khởi tạo toàn bộ giao diện khi tải trang */
        window.addEventListener('DOMContentLoaded', function () {
            renderCatalog();
            renderProjects();
            renderArticles();
            updateCartUI();
            startSliderAuto();
        });
    </script>
</body>
</html>
