<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Gara Hòa An - Trung Tâm Sửa Chữa &amp; Bảo Dưỡng Ô Tô Uy Tín Đà Nẵng | garahoaan.com</title>
  <meta name="description" content="Gara Hòa An (garahoaan.com) - Chuyên bảo dưỡng định kỳ, sửa chữa động cơ hộp số, gầm lái phanh, điện lạnh ô tô và cứu hộ 24/7 tại Ngũ Hành Sơn &amp; Khu đô thị FPT Đà Nẵng. Hotline: 0935 239 721." />
  <link rel="canonical" href="https://garahoaan.com/" />

  <!-- Ảnh Thumbnail Logo trang web khi chia sẻ link qua Zalo, Facebook, Messenger -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="Gara Hòa An - garahoaan.com" />
  <meta property="og:title" content="Gara Hòa An - Sửa Chữa, Bảo Dưỡng Ô Tô &amp; Cứu Hộ 24/7 Đà Nẵng" />
  <meta property="og:description" content="Bảo dưỡng định kỳ 5.000km - 40.000km, đại tu động cơ hộp số, gầm lái phanh, điện lạnh ô tô &amp; cứu hộ 24/7. Hotline: 0935 239 721." />
  <meta property="og:url" content="https://garahoaan.com/" />
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1-Vsn4XUFOtvd6H3YzqxlF1xZOMKFPxJL&amp;sz=w1000" />
  <meta property="og:image:secure_url" content="https://drive.google.com/thumbnail?id=1-Vsn4XUFOtvd6H3YzqxlF1xZOMKFPxJL&amp;sz=w1000" />
  <meta property="og:image:alt" content="Logo Gara Hòa An Đà Nẵng" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1-Vsn4XUFOtvd6H3YzqxlF1xZOMKFPxJL&amp;sz=w1000" />
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1-Vsn4XUFOtvd6H3YzqxlF1xZOMKFPxJL&amp;sz=w256" />

  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              navy: '#0F1E36',
              dark: '#0A1424',
              red: '#D9232E',
              redHover: '#B81B24',
              gold: '#F59E0B',
              light: '#F4F6F9',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Thiết lập chống tràn viền ngang tuyệt đối trên mọi thiết bị */
    *, *::before, *::after {
      box-sizing: border-box;
    }
    html, body {
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', sans-serif;
      scroll-behavior: smooth;
      background-color: #F4F6F9;
      color: #1E293B;
      margin: 0;
      padding: 0;
    }

    /* Khung chuẩn Flatsome: 95% chiều ngang màn hình máy tính */
    .flatsome-container {
      width: 95%;
      max-width: 1840px;
      margin-left: auto;
      margin-right: auto;
    }

    /* Tối ưu thanh danh mục trên máy tính: luôn viết liền trên 1 hàng, chữ nhỏ gọn, không xuống dòng */
    .desktop-nav-list {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: nowrap;
      gap: 0.25rem;
    }
    .desktop-nav-link {
      white-space: nowrap;
      font-size: 13px;
      font-weight: 600;
      letter-spacing: 0.01em;
      padding: 0.65rem 0.65rem;
      transition: all 0.2s ease;
    }
    @media (min-width: 1280px) {
      .desktop-nav-link {
        font-size: 13.5px;
        padding: 0.7rem 0.9rem;
      }
    }

    /* Thanh danh mục nhanh trang chủ: 1 hàng gọn trên desktop, cuộn ngang mượt trên mobile */
    .quick-cat-strip {
      display: flex;
      flex-wrap: nowrap;
      overflow-x: auto;
      scrollbar-width: none;
      -ms-overflow-style: none;
    }
    .quick-cat-strip::-webkit-scrollbar {
      display: none;
    }

    /* Kích thước chuẩn Banner trượt: Điện thoại 300x250, Máy tính 1920x600 */
    .hero-banner-frame {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      overflow: hidden;
    }
    @media (min-width: 768px) {
      .hero-banner-frame {
        aspect-ratio: 1920 / 600;
      }
    }

    /* Hiệu ứng sóng cho nút liên hệ nổi Zalo - Facebook - Hotline */
    @keyframes pulseRing {
      0% { transform: scale(0.95); opacity: 0.75; }
      70% { transform: scale(1.35); opacity: 0; }
      100% { transform: scale(1.35); opacity: 0; }
    }
    .contact-pulse::before {
      content: '';
      position: absolute;
      inset: 0;
      border-radius: 9999px;
      background: inherit;
      z-index: -1;
      animation: pulseRing 2s infinite;
    }

    /* Giữ tên sản phẩm gói gọn 2 dòng, không tràn khung trên mobile 2 cột */
    .product-title-clamp {
      display: -webkit-box;
      -webkit-line-clamp: 2;
      -webkit-box-orient: vertical;
      overflow: hidden;
      word-break: break-word;
    }
  </style>
</head>
<body class="antialiased selection:bg-brand-red selection:text-white">

  <!-- ==================== 1. HEADER FLATSOME (HÀNG TRÊN: LOGO + TÌM KIẾM + GIỎ HÀNG) ==================== -->
  <!-- Thiết kế sạch theo cấu trúc UX Builder Flatsome, không chứa nút Gọi ngay trên header để tránh tràn viền -->
  <header id="masthead" class="sticky top-0 z-40 bg-white shadow-sm border-b border-slate-200">
    <!-- Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng -->
    <div class="flatsome-container py-2.5 md:py-3">
      <div class="flex items-center justify-between gap-2 sm:gap-4">

        <!-- Nút mở menu trên điện thoại -->
        <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục" class="lg:hidden inline-flex items-center justify-center p-2 rounded-lg text-brand-navy hover:bg-slate-100 focus:outline-none shrink-0">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>

        <!-- Logo Gara Hòa An chỉnh gọn nhỏ lại -->
        <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group">
          <img
            src="https://drive.google.com/thumbnail?id=1-Vsn4XUFOtvd6H3YzqxlF1xZOMKFPxJL&amp;sz=w400"
            data-drive-id="1-Vsn4XUFOtvd6H3YzqxlF1xZOMKFPxJL"
            alt="Logo Gara Hòa An"
            onerror="handleDriveImageError(this, 'logo')"
            class="h-9 sm:h-10 md:h-11 w-auto max-w-[115px] sm:max-w-[135px] object-contain rounded-md"
          />
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-sm md:text-base font-extrabold tracking-tight text-brand-navy group-hover:text-brand-red transition">GARA HÒA AN</span>
            <span class="text-[11px] font-medium text-slate-500">garahoaan.com</span>
          </div>
        </a>

        <!-- Thanh tìm kiếm dịch vụ & phụ tùng -->
        <div class="flex-1 max-w-xl mx-1 sm:mx-3">
          <form id="headerSearchForm" class="relative flex items-center w-full" onsubmit="handleSearchSubmit(event)">
            <input
              id="headerSearchInput"
              type="text"
              placeholder="Tìm dịch vụ, bảo dưỡng 5.000km, thay nhớt, lọc gió..."
              oninput="filterProductsAndServices(this.value)"
              class="w-full pl-3.5 pr-10 py-2 text-xs sm:text-sm bg-slate-100 border border-slate-200 rounded-full text-slate-800 placeholder-slate-400 focus:bg-white focus:border-brand-red focus:ring-2 focus:ring-brand-red/20 focus:outline-none transition"
            />
            <button type="submit" aria-label="Tìm kiếm" class="absolute right-1.5 w-7 h-7 sm:w-8 sm:h-8 flex items-center justify-center rounded-full bg-brand-red text-white hover:bg-brand-redHover transition">
              <svg class="w-3.5 h-3.5 sm:w-4 sm:h-4" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m1.85-5.15a7 7 0 11-14 0 7 7 0 0114 0z" />
              </svg>
            </button>
          </form>
        </div>

        <!-- Nút Giỏ hàng / Phiếu dịch vụ -->
        <button
          type="button"
          onclick="toggleCartDrawer(true)"
          aria-label="Giỏ dịch vụ"
          class="relative inline-flex items-center gap-2 px-3 py-2 sm:px-3.5 sm:py-2 rounded-full bg-brand-navy text-white hover:bg-brand-red transition shrink-0 shadow-sm"
        >
          <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-1.5 6h13M10 21a1 1 0 100-2 1 1 0 000 2zm7 0a1 1 0 100-2 1 1 0 000 2z" />
          </svg>
          <span class="hidden md:inline text-xs font-semibold whitespace-nowrap">Giỏ hàng</span>
          <span id="cartCountBadge" class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 text-[11px] font-bold bg-brand-red text-white rounded-full">0</span>
        </button>

      </div>
    </div>

    <!-- Thanh Menu Chính trên Máy Tính: Viết liền trên 1 hàng, chữ nhỏ gọn, không xuống dòng -->
    <nav aria-label="Menu chính" class="hidden lg:block bg-brand-navy text-white border-t border-white/10">
      <div class="flatsome-container">
        <ul class="desktop-nav-list">
          <li><a href="#trang-chu" class="desktop-nav-link block text-white hover:text-brand-gold">Trang chủ</a></li>
          <li><a href="#gioi-thieu" class="desktop-nav-link block text-white hover:text-brand-gold">Giới thiệu</a></li>
          <li class="relative group">
            <a href="#dich-vu" class="desktop-nav-link inline-flex items-center gap-1 text-white hover:text-brand-gold">
              <span>Dịch vụ sửa chữa</span>
              <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
            </a>
            <!-- Dropdown dịch vụ -->
            <div class="invisible opacity-0 group-hover:visible group-hover:opacity-100 transition-all duration-200 absolute left-0 top-full w-72 bg-white text-slate-800 rounded-b-xl shadow-xl border border-slate-200 py-2 z-50">
              <a href="#dich-vu" onclick="selectServiceTab('bao-duong')" class="block px-4 py-2 text-xs font-semibold hover:bg-slate-50 hover:text-brand-red">Bảo dưỡng định kỳ</a>
              <a href="#dich-vu" onclick="selectServiceTab('dong-co')" class="block px-4 py-2 text-xs font-semibold hover:bg-slate-50 hover:text-brand-red">Sửa chữa Động cơ – Hộp số</a>
              <a href="#dich-vu" onclick="selectServiceTab('gam-lai')" class="block px-4 py-2 text-xs font-semibold hover:bg-slate-50 hover:text-brand-red">Sửa chữa Hệ thống Gầm – Lái – Phanh</a>
              <a href="#dich-vu" onclick="selectServiceTab('dien-lanh')" class="block px-4 py-2 text-xs font-semibold hover:bg-slate-50 hover:text-brand-red">Điện – Điện lạnh ô tô</a>
              <a href="#dich-vu" onclick="selectServiceTab('cuu-ho')" class="block px-4 py-2 text-xs font-semibold hover:bg-slate-50 hover:text-brand-red">Cứu hộ ô tô 24/7</a>
            </div>
          </li>
          <li><a href="#san-pham" class="desktop-nav-link block text-white hover:text-brand-gold">Phụ tùng &amp; Gói bảo dưỡng</a></li>
          <li><a href="#bang-gia" class="desktop-nav-link block text-white hover:text-brand-gold">Bảng giá</a></li>
          <li><a href="#hinh-anh-gara" class="desktop-nav-link block text-white hover:text-brand-gold">Hình ảnh thực tế</a></li>
          <li><a href="#tin-tuc" class="desktop-nav-link block text-white hover:text-brand-gold">Tin tức</a></li>
          <li><a href="#lien-he" class="desktop-nav-link block text-white hover:text-brand-gold">Liên hệ</a></li>
        </ul>
      </div>
    </nav>

    <!-- Menu ngăn kéo trên Điện thoại -->
    <div id="mobileMenuDrawer" class="hidden lg:hidden bg-white border-t border-slate-200 shadow-lg">
      <div class="flatsome-container py-3 space-y-1">
        <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-3 py-2 rounded-lg text-sm font-semibold text-brand-navy hover:bg-slate-100">Trang chủ</a>
        <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-3 py-2 rounded-lg text-sm font-semibold text-brand-navy hover:bg-slate-100">Giới thiệu</a>
        <div class="px-3 py-1.5">
          <div class="text-sm font-bold text-brand-red mb-1">Dịch vụ sửa chữa</div>
          <div class="pl-3 space-y-1.5 border-l-2 border-brand-red/30 text-xs font-medium text-slate-700">
            <a href="#dich-vu" onclick="selectServiceTab('bao-duong'); closeMobileMenu();" class="block py-1 hover:text-brand-red">+ Bảo dưỡng định kỳ</a>
            <a href="#dich-vu" onclick="selectServiceTab('dong-co'); closeMobileMenu();" class="block py-1 hover:text-brand-red">+ Sửa chữa Động cơ – Hộp số</a>
            <a href="#dich-vu" onclick="selectServiceTab('gam-lai'); closeMobileMenu();" class="block py-1 hover:text-brand-red">+ Sửa chữa Hệ thống Gầm – Lái – Phanh</a>
            <a href="#dich-vu" onclick="selectServiceTab('dien-lanh'); closeMobileMenu();" class="block py-1 hover:text-brand-red">+ Điện – Điện lạnh ô tô</a>
            <a href="#dich-vu" onclick="selectServiceTab('cuu-ho'); closeMobileMenu();" class="block py-1 hover:text-brand-red">+ Cứu hộ ô tô 24/7</a>
          </div>
        </div>
        <a href="#san-pham" onclick="closeMobileMenu()" class="block px-3 py-2 rounded-lg text-sm font-semibold text-brand-navy hover:bg-slate-100">Phụ tùng &amp; Gói bảo dưỡng</a>
        <a href="#bang-gia" onclick="closeMobileMenu()" class="block px-3 py-2 rounded-lg text-sm font-semibold text-brand-navy hover:bg-slate-100">Bảng giá</a>
        <a href="#hinh-anh-gara" onclick="closeMobileMenu()" class="block px-3 py-2 rounded-lg text-sm font-semibold text-brand-navy hover:bg-slate-100">Hình ảnh thực tế</a>
        <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-3 py-2 rounded-lg text-sm font-semibold text-brand-navy hover:bg-slate-100">Tin tức</a>
        <a href="#lien-he" onclick="closeMobileMenu()" class="block px-3 py-2 rounded-lg text-sm font-semibold text-brand-navy hover:bg-slate-100">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- ==================== 2. BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (DESKTOP 1920x600 / MOBILE 300x250) ==================== -->
  <!-- Đảm bảo 2 banner kích thước bằng nhau, toàn bộ chữ và hình nằm gọn bên trong, cách xa viền banner -->
  <section id="trang-chu" class="w-full bg-brand-dark">
    <div class="flatsome-container py-2.5 md:py-4">
      <div id="heroSlider" class="hero-banner-frame rounded-xl md:rounded-2xl shadow-lg bg-brand-navy select-none">

        <!-- SLIDE 1 -->
        <div class="hero-slide absolute inset-0 transition-opacity duration-700 opacity-100 z-10 flex items-center">
          <img
            src="https://drive.google.com/thumbnail?id=1_f9TrKywxkn4drfzY1YxtN8NTkAC9vx1&amp;sz=w1600"
            data-drive-id="1_f9TrKywxkn4drfzY1YxtN8NTkAC9vx1"
            alt="Gara Hòa An Đà Nẵng - Trung tâm sửa chữa bảo dưỡng ô tô"
            onerror="handleDriveImageError(this, 'banner1')"
            class="absolute inset-0 w-full h-full object-cover object-center"
          />
          <div class="absolute inset-0 bg-gradient-to-r from-[#0A1424]/95 via-[#0F1E36]/85 to-[#0F1E36]/45"></div>

          <!-- Nội dung đặt cách xa viền banner (safe padding) để không bao giờ bị cắt chữ trên cả điện thoại 300x250 và máy tính 1920x600 -->
          <div class="relative z-10 w-full h-full flex flex-col justify-center px-7 sm:px-12 md:px-20 lg:px-24 py-5 md:py-12">
            <div class="max-w-full md:max-w-2xl space-y-1.5 sm:space-y-3 md:space-y-4">
              <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-wider text-brand-gold">
                GARA HÒA AN • ĐÀ NẴNG
              </p>
              <h1 class="text-base sm:text-2xl md:text-4xl lg:text-[42px] font-extrabold text-white leading-snug md:leading-tight">
                Chăm Sóc &amp; Sửa Chữa Ô Tô Chuẩn Kỹ Thuật
              </h1>
              <p class="text-[11px] sm:text-sm md:text-base text-slate-200 leading-relaxed line-clamp-2 md:line-clamp-none">
                Bảo dưỡng định kỳ 5.000km – 40.000km, đại tu động cơ hộp số, cân chỉnh gầm lái phanh và điện lạnh chuyên sâu.
              </p>
              <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                <a href="#bao-gia-nhanh" class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 rounded-lg bg-brand-red hover:bg-brand-redHover text-white text-[11px] sm:text-sm font-bold shadow transition">
                  Nhận báo giá ngay
                </a>
                <a href="#dich-vu" class="inline-flex items-center justify-center px-3 py-1.5 sm:px-5 sm:py-2.5 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/30 text-[11px] sm:text-sm font-semibold transition">
                  Xem dịch vụ
                </a>
              </div>
            </div>
          </div>
        </div>

        <!-- SLIDE 2 -->
        <div class="hero-slide absolute inset-0 transition-opacity duration-700 opacity-0 z-0 pointer-events-none flex items-center">
          <img
            src="https://drive.google.com/thumbnail?id=1imu-9P0eEGIVicRXzyUQTLo0lXZCUHX7&amp;sz=w1600"
            data-drive-id="1imu-9P0eEGIVicRXzyUQTLo0lXZCUHX7"
            alt="Cứu hộ ô tô 24/7 Gara Hòa An Đà Nẵng"
            onerror="handleDriveImageError(this, 'banner2')"
            class="absolute inset-0 w-full h-full object-cover object-center"
          />
          <div class="absolute inset-0 bg-gradient-to-r from-[#0A1424]/95 via-[#0F1E36]/85 to-[#0F1E36]/45"></div>

          <!-- Nội dung đặt cách xa viền banner (safe padding) -->
          <div class="relative z-10 w-full h-full flex flex-col justify-center px-7 sm:px-12 md:px-20 lg:px-24 py-5 md:py-12">
            <div class="max-w-full md:max-w-2xl space-y-1.5 sm:space-y-3 md:space-y-4">
              <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-wider text-brand-gold">
                HỖ TRỢ KHẨN CẤP • CỨU HỘ 24/7
              </p>
              <h2 class="text-base sm:text-2xl md:text-4xl lg:text-[42px] font-extrabold text-white leading-snug md:leading-tight">
                3 Cơ Sở Rộng Lớn Tại Ngũ Hành Sơn &amp; FPT City
              </h2>
              <p class="text-[11px] sm:text-sm md:text-base text-slate-200 leading-relaxed line-clamp-2 md:line-clamp-none">
                Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố nhanh chóng 24/7. Phụ tùng chính hãng, minh bạch chi phí.
              </p>
              <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                <a href="tel:0935239721" class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 rounded-lg bg-brand-red hover:bg-brand-redHover text-white text-[11px] sm:text-sm font-bold shadow transition">
                  Hotline: 0935 239 721
                </a>
                <a href="#lien-he" class="inline-flex items-center justify-center px-3 py-1.5 sm:px-5 sm:py-2.5 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/30 text-[11px] sm:text-sm font-semibold transition">
                  Bản đồ 3 cơ sở
                </a>
              </div>
            </div>
          </div>
        </div>

        <!-- Nút điều hướng Trái / Phải gọn sát viền -->
        <button type="button" onclick="changeSlide(-1)" aria-label="Slide trước" class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/40 hover:bg-brand-red text-white flex items-center justify-center transition">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/></svg>
        </button>
        <button type="button" onclick="changeSlide(1)" aria-label="Slide tiếp" class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/40 hover:bg-brand-red text-white flex items-center justify-center transition">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
        </button>

        <!-- Chấm chỉ báo Slide -->
        <div class="absolute bottom-2 sm:bottom-3.5 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
          <button type="button" onclick="goToSlide(0)" aria-label="Banner 1" class="hero-dot w-5 sm:w-7 h-1.5 rounded-full bg-brand-red transition-all"></button>
          <button type="button" onclick="goToSlide(1)" aria-label="Banner 2" class="hero-dot w-2 sm:w-3 h-1.5 rounded-full bg-white/60 transition-all"></button>
        </div>

      </div>
    </div>
  </section>

  <!-- ==================== 3. THANH DANH MỤC NHANH TRANG CHỦ (CHỮ NHỎ GỌN, 1 HÀNG TRÊN MÁY TÍNH) ==================== -->
  <section class="bg-white border-b border-slate-200 shadow-xs">
    <div class="flatsome-container py-2.5 md:py-3">
      <div class="quick-cat-strip lg:grid lg:grid-cols-6 gap-2">
        <a href="#dich-vu" onclick="selectServiceTab('bao-duong')" class="shrink-0 flex items-center justify-center gap-1.5 px-3 py-2 rounded-lg bg-slate-50 hover:bg-brand-navy hover:text-white border border-slate-200 text-slate-800 transition">
          <span class="w-2 h-2 rounded-full bg-brand-red shrink-0"></span>
          <span class="text-[11px] sm:text-xs font-semibold whitespace-nowrap">Bảo dưỡng định kỳ</span>
        </a>
        <a href="#dich-vu" onclick="selectServiceTab('dong-co')" class="shrink-0 flex items-center justify-center gap-1.5 px-3 py-2 rounded-lg bg-slate-50 hover:bg-brand-navy hover:text-white border border-slate-200 text-slate-800 transition">
          <span class="w-2 h-2 rounded-full bg-brand-red shrink-0"></span>
          <span class="text-[11px] sm:text-xs font-semibold whitespace-nowrap">Động cơ – Hộp số</span>
        </a>
        <a href="#dich-vu" onclick="selectServiceTab('gam-lai')" class="shrink-0 flex items-center justify-center gap-1.5 px-3 py-2 rounded-lg bg-slate-50 hover:bg-brand-navy hover:text-white border border-slate-200 text-slate-800 transition">
          <span class="w-2 h-2 rounded-full bg-brand-red shrink-0"></span>
          <span class="text-[11px] sm:text-xs font-semibold whitespace-nowrap">Gầm – Lái – Phanh</span>
        </a>
        <a href="#dich-vu" onclick="selectServiceTab('dien-lanh')" class="shrink-0 flex items-center justify-center gap-1.5 px-3 py-2 rounded-lg bg-slate-50 hover:bg-brand-navy hover:text-white border border-slate-200 text-slate-800 transition">
          <span class="w-2 h-2 rounded-full bg-brand-red shrink-0"></span>
          <span class="text-[11px] sm:text-xs font-semibold whitespace-nowrap">Điện – Điện lạnh ô tô</span>
        </a>
        <a href="#dich-vu" onclick="selectServiceTab('cuu-ho')" class="shrink-0 flex items-center justify-center gap-1.5 px-3 py-2 rounded-lg bg-slate-50 hover:bg-brand-navy hover:text-white border border-slate-200 text-slate-800 transition">
          <span class="w-2 h-2 rounded-full bg-brand-red shrink-0"></span>
          <span class="text-[11px] sm:text-xs font-semibold whitespace-nowrap">Cứu hộ ô tô 24/7</span>
        </a>
        <a href="#bang-gia" class="shrink-0 flex items-center justify-center gap-1.5 px-3 py-2 rounded-lg bg-slate-50 hover:bg-brand-navy hover:text-white border border-slate-200 text-slate-800 transition">
          <span class="w-2 h-2 rounded-full bg-brand-gold shrink-0"></span>
          <span class="text-[11px] sm:text-xs font-semibold whitespace-nowrap">Bảng giá dịch vụ</span>
        </a>
      </div>
    </div>
  </section>

  <!-- ==================== 4. GIỚI THIỆU GARA HÒA AN ==================== -->
  <section id="gioi-thieu" class="py-8 md:py-12">
    <div class="flatsome-container">
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 p-5 sm:p-7 md:p-9">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 md:gap-8 items-center">

          <!-- Cột thông tin giới thiệu -->
          <div class="lg:col-span-7 space-y-4">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-brand-red">
              <span class="w-6 h-0.5 bg-brand-red"></span>
              <span>Giới thiệu Gara Hòa An</span>
            </div>
            <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy leading-snug">
              Hệ Thống Sửa Chữa &amp; Bảo Dưỡng Ô Tô Chuyên Nghiệp Tại Đà Nẵng
            </h2>
            <p class="text-sm sm:text-[15px] text-slate-600 leading-relaxed">
              <strong>Gara Hòa An (garahoaan.com)</strong> tự hào là địa chỉ chăm sóc, bảo dưỡng và sửa chữa ô tô tin cậy hàng đầu tại khu vực Quận Ngũ Hành Sơn và Khu đô thị FPT City Đà Nẵng. Với hệ thống 3 cơ sở khang trang, cầu nâng hiện đại, máy chẩn đoán lỗi ECU chuyên dụng cùng đội ngũ kỹ thuật viên giàu kinh nghiệm, chúng tôi cam kết mang lại sự an tâm tuyệt đối trên mọi hành trình.
            </p>

            <!-- 4 Cam kết cốt lõi (không dùng nhãn dán rườm rà) -->
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-2">
              <div class="p-3 rounded-xl bg-slate-50 border border-slate-200/70 text-center">
                <div class="text-lg sm:text-xl font-extrabold text-brand-red">3 Cơ sở</div>
                <div class="text-xs font-medium text-slate-600 mt-0.5">Tại Đà Nẵng</div>
              </div>
              <div class="p-3 rounded-xl bg-slate-50 border border-slate-200/70 text-center">
                <div class="text-lg sm:text-xl font-extrabold text-brand-navy">100%</div>
                <div class="text-xs font-medium text-slate-600 mt-0.5">Phụ tùng chuẩn</div>
              </div>
              <div class="p-3 rounded-xl bg-slate-50 border border-slate-200/70 text-center">
                <div class="text-lg sm:text-xl font-extrabold text-brand-navy">Minh bạch</div>
                <div class="text-xs font-medium text-slate-600 mt-0.5">Báo giá trước</div>
              </div>
              <div class="p-3 rounded-xl bg-slate-50 border border-slate-200/70 text-center">
                <div class="text-lg sm:text-xl font-extrabold text-brand-red">24/7</div>
                <div class="text-xs font-medium text-slate-600 mt-0.5">Cứu hộ tận nơi</div>
              </div>
            </div>

            <div class="pt-2 flex flex-wrap items-center gap-3">
              <a href="#bao-gia-nhanh" class="px-5 py-2.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs sm:text-sm font-bold transition">
                Đặt lịch bảo dưỡng
              </a>
              <a href="tel:0935239721" class="px-5 py-2.5 rounded-lg border border-brand-navy text-brand-navy hover:bg-slate-100 text-xs sm:text-sm font-bold transition">
                Tư vấn kỹ thuật: 0935 239 721
              </a>
            </div>
          </div>

          <!-- Cột hình ảnh cơ sở Gara Hòa An -->
          <div class="lg:col-span-5">
            <div class="grid grid-cols-2 gap-3">
              <div class="col-span-2 rounded-xl overflow-hidden border border-slate-200 aspect-[16/9] bg-slate-100">
                <img
                  src="https://drive.google.com/thumbnail?id=1BtfuXvUECy1jNc1ocSZb6HDzkHY4TSez&amp;sz=w1000"
                  data-drive-id="1BtfuXvUECy1jNc1ocSZb6HDzkHY4TSez"
                  alt="Không gian xưởng dịch vụ Gara Hòa An"
                  onerror="handleDriveImageError(this, 'gara')"
                  class="w-full h-full object-cover hover:scale-105 transition duration-500"
                />
              </div>
              <div class="rounded-xl overflow-hidden border border-slate-200 aspect-[4/3] bg-slate-100">
                <img
                  src="https://drive.google.com/thumbnail?id=1_f9TrKywxkn4drfzY1YxtN8NTkAC9vx1&amp;sz=w800"
                  data-drive-id="1_f9TrKywxkn4drfzY1YxtN8NTkAC9vx1"
                  alt="Khu vực tiếp nhận xe Gara Hòa An"
                  onerror="handleDriveImageError(this, 'gara')"
                  class="w-full h-full object-cover hover:scale-105 transition duration-500"
                />
              </div>
              <div class="rounded-xl overflow-hidden border border-slate-200 aspect-[4/3] bg-slate-100">
                <img
                  src="https://drive.google.com/thumbnail?id=1imu-9P0eEGIVicRXzyUQTLo0lXZCUHX7&amp;sz=w800"
                  data-drive-id="1imu-9P0eEGIVicRXzyUQTLo0lXZCUHX7"
                  alt="Trang thiết bị sửa chữa Gara Hòa An"
                  onerror="handleDriveImageError(this, 'gara')"
                  class="w-full h-full object-cover hover:scale-105 transition duration-500"
                />
              </div>
            </div>
          </div>

        </div>
      </div>
    </div>
  </section>

  <!-- ==================== 5. DỊCH VỤ SỬA CHỮA CHUYÊN SÂU (5 HẠNG MỤC CHÍNH) ==================== -->
  <section id="dich-vu" class="py-6 md:py-10">
    <div class="flatsome-container">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-3 mb-6">
        <div>
          <span class="text-xs font-bold uppercase tracking-wider text-brand-red">Hạng mục kỹ thuật</span>
          <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1">Dịch Vụ Sửa Chữa &amp; Bảo Dưỡng Ô Tô</h2>
        </div>
        <p class="text-xs sm:text-sm text-slate-500 max-w-md">
          Quy trình kiểm tra chuẩn xác, báo giá minh bạch từng hạng mục trước khi tiến hành sửa chữa.
        </p>
      </div>

      <!-- Lưới 5 dịch vụ chính theo đúng nội dung và hình ảnh thực tế -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-5 gap-4 md:gap-5">

        <!-- Dịch vụ 1: Bảo dưỡng định kỳ -->
        <article data-service-key="bao-duong" class="service-card bg-white rounded-xl border border-slate-200 shadow-xs hover:shadow-md transition flex flex-col overflow-hidden">
          <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
            <img
              src="https://drive.google.com/thumbnail?id=1a3CRD0OD18IqYnifu1aszKoBytwDypd0&amp;sz=w900"
              data-drive-id="1a3CRD0OD18IqYnifu1aszKoBytwDypd0"
              alt="Bảo dưỡng định kỳ Gara Hòa An"
              onerror="handleDriveImageError(this, 'service')"
              class="w-full h-full object-cover hover:scale-105 transition duration-500"
            />
          </div>
          <div class="p-4 flex-1 flex flex-col justify-between">
            <div>
              <h3 class="text-base font-bold text-brand-navy leading-snug">Bảo dưỡng định kỳ</h3>
              <p class="text-xs sm:text-[13px] text-slate-600 mt-2 leading-relaxed">
                Thay nhớt, lọc nhớt, lọc gió, bảo dưỡng theo cấp (5.000km, 10.000km, 40.000km...) giúp động cơ vận hành êm ái và bền bỉ.
              </p>
            </div>
            <div class="pt-4 mt-3 border-t border-slate-100 flex items-center justify-between gap-2">
              <button type="button" onclick="addToCart('Gói Bảo Dưỡng Định Kỳ (5.000km - 40.000km)', 850000, '1a3CRD0OD18IqYnifu1aszKoBytwDypd0')" class="w-full py-2 px-3 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs font-bold transition">
                Đặt lịch dịch vụ
              </button>
            </div>
          </div>
        </article>

        <!-- Dịch vụ 2: Sửa chữa Động cơ – Hộp số -->
        <article data-service-key="dong-co" class="service-card bg-white rounded-xl border border-slate-200 shadow-xs hover:shadow-md transition flex flex-col overflow-hidden">
          <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
            <img
              src="https://drive.google.com/thumbnail?id=1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX&amp;sz=w900"
              data-drive-id="1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX"
              alt="Sửa chữa Động cơ Hộp số Gara Hòa An"
              onerror="handleDriveImageError(this, 'service')"
              class="w-full h-full object-cover hover:scale-105 transition duration-500"
            />
          </div>
          <div class="p-4 flex-1 flex flex-col justify-between">
            <div>
              <h3 class="text-base font-bold text-brand-navy leading-snug">Sửa chữa Động cơ – Hộp số</h3>
              <p class="text-xs sm:text-[13px] text-slate-600 mt-2 leading-relaxed">
                Đại tu máy, sửa chữa hộp số tự động/số sàn, xử lý chảy nhớt, máy yếu, hao xăng đúng chuẩn thông số nhà sản xuất.
              </p>
            </div>
            <div class="pt-4 mt-3 border-t border-slate-100 flex items-center justify-between gap-2">
              <button type="button" onclick="addToCart('Kiểm Tra &amp; Sửa Chữa Động Cơ – Hộp Số', 1200000, '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX')" class="w-full py-2 px-3 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs font-bold transition">
                Đặt lịch dịch vụ
              </button>
            </div>
          </div>
        </article>

        <!-- Dịch vụ 3: Sửa chữa Hệ thống Gầm – Lái – Phanh -->
        <article data-service-key="gam-lai" class="service-card bg-white rounded-xl border border-slate-200 shadow-xs hover:shadow-md transition flex flex-col overflow-hidden">
          <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
            <img
              src="https://drive.google.com/thumbnail?id=1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0&amp;sz=w900"
              data-drive-id="1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0"
              alt="Sửa chữa Hệ thống Gầm Lái Phanh Gara Hòa An"
              onerror="handleDriveImageError(this, 'service')"
              class="w-full h-full object-cover hover:scale-105 transition duration-500"
            />
          </div>
          <div class="p-4 flex-1 flex flex-col justify-between">
            <div>
              <h3 class="text-base font-bold text-brand-navy leading-snug">Sửa chữa Hệ thống Gầm – Lái – Phanh</h3>
              <p class="text-xs sm:text-[13px] text-slate-600 mt-2 leading-relaxed">
                Cân chỉnh thước lái, thay phuộc giảm xóc, bảo dưỡng hệ thống phanh (thắng), thay rô-tuyn triệt tiêu tiếng kêu gầm.
              </p>
            </div>
            <div class="pt-4 mt-3 border-t border-slate-100 flex items-center justify-between gap-2">
              <button type="button" onclick="addToCart('Bảo Dưỡng Hệ Thống Gầm – Lái – Phanh', 650000, '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0')" class="w-full py-2 px-3 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs font-bold transition">
                Đặt lịch dịch vụ
              </button>
            </div>
          </div>
        </article>

        <!-- Dịch vụ 4: Điện – Điện lạnh ô tô -->
        <article data-service-key="dien-lanh" class="service-card bg-white rounded-xl border border-slate-200 shadow-xs hover:shadow-md transition flex flex-col overflow-hidden">
          <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
            <img
              src="https://drive.google.com/thumbnail?id=1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ&amp;sz=w900"
              data-drive-id="1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ"
              alt="Điện Điện lạnh ô tô Gara Hòa An"
              onerror="handleDriveImageError(this, 'service')"
              class="w-full h-full object-cover hover:scale-105 transition duration-500"
            />
          </div>
          <div class="p-4 flex-1 flex flex-col justify-between">
            <div>
              <h3 class="text-base font-bold text-brand-navy leading-snug">Điện – Điện lạnh ô tô</h3>
              <p class="text-xs sm:text-[13px] text-slate-600 mt-2 leading-relaxed">
                Sửa chữa hệ thống điều hòa (bơm gas, vệ sinh dàn lạnh), chẩn đoán lỗi bằng máy đọc lỗi chuyên dụng, sửa khởi động/máy phát.
              </p>
            </div>
            <div class="pt-4 mt-3 border-t border-slate-100 flex items-center justify-between gap-2">
              <button type="button" onclick="addToCart('Bảo Dưỡng Điều Hòa &amp; Điện Ô Tô', 550000, '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ')" class="w-full py-2 px-3 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs font-bold transition">
                Đặt lịch dịch vụ
              </button>
            </div>
          </div>
        </article>

        <!-- Dịch vụ 5: Cứu hộ ô tô 24/7 -->
        <article data-service-key="cuu-ho" class="service-card bg-white rounded-xl border border-slate-200 shadow-xs hover:shadow-md transition flex flex-col overflow-hidden">
          <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
            <img
              src="https://drive.google.com/thumbnail?id=1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514&amp;sz=w900"
              data-drive-id="1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514"
              alt="Cứu hộ ô tô 24/7 Gara Hòa An"
              onerror="handleDriveImageError(this, 'service')"
              class="w-full h-full object-cover hover:scale-105 transition duration-500"
            />
          </div>
          <div class="p-4 flex-1 flex flex-col justify-between">
            <div>
              <h3 class="text-base font-bold text-brand-navy leading-snug">Cứu hộ ô tô 24/7</h3>
              <p class="text-xs sm:text-[13px] text-slate-600 mt-2 leading-relaxed">
                Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố tận nơi tại Đà Nẵng nhanh chóng mọi khung giờ ngày đêm.
              </p>
            </div>
            <div class="pt-4 mt-3 border-t border-slate-100 flex items-center justify-between gap-2">
              <a href="tel:0935239721" class="w-full py-2 px-3 rounded-lg bg-brand-red hover:bg-brand-redHover text-white text-center text-xs font-bold transition">
                Gọi cứu hộ: 0935 239 721
              </a>
            </div>
          </div>
        </article>

      </div>
    </div>
  </section>

  <!-- ==================== 6. DANH MỤC GÓI BẢO DƯỠNG & PHỤ TÙNG CHÍNH HÃNG (2 CỘT TRÊN ĐIỆN THOẠI) ==================== -->
  <!-- Đảm bảo chia thành 2 cột trên giao diện điện thoại, tên sản phẩm gọn gàng không tràn ra ngoài, không có nhãn dán -->
  <section id="san-pham" class="py-6 md:py-10">
    <div class="flatsome-container">
      <div class="flex flex-col md:flex-row md:items-center justify-between gap-3 mb-5">
        <div>
          <span class="text-xs font-bold uppercase tracking-wider text-brand-red">Sản phẩm &amp; Gói dịch vụ</span>
          <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1">Gói Bảo Dưỡng &amp; Phụ Tùng Thay Thế</h2>
        </div>

        <!-- Bộ lọc danh mục sản phẩm gọn -->
        <div class="flex flex-wrap items-center gap-1.5 sm:gap-2">
          <button type="button" onclick="filterProductCategory('all', this)" class="prod-filter-btn active px-3 py-1.5 rounded-full text-xs font-semibold bg-brand-navy text-white transition">Tất cả</button>
          <button type="button" onclick="filterProductCategory('bao-duong', this)" class="prod-filter-btn px-3 py-1.5 rounded-full text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-navy transition">Bảo dưỡng cấp</button>
          <button type="button" onclick="filterProductCategory('dong-co', this)" class="prod-filter-btn px-3 py-1.5 rounded-full text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-navy transition">Nhớt &amp; Lọc</button>
          <button type="button" onclick="filterProductCategory('gam-lai', this)" class="prod-filter-btn px-3 py-1.5 rounded-full text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-navy transition">Gầm &amp; Phanh</button>
          <button type="button" onclick="filterProductCategory('dien-lanh', this)" class="prod-filter-btn px-3 py-1.5 rounded-full text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-navy transition">Điện &amp; Điều hòa</button>
        </div>
      </div>

      <!-- Lưới sản phẩm: 2 cột chuẩn trên điện thoại (grid-cols-2), 4-5 cột trên máy tính -->
      <div id="productGrid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4 md:gap-5">
        <!-- Render động bằng JS để đồng bộ tìm kiếm, lọc danh mục và thêm giỏ hàng -->
      </div>
    </div>
  </section>

  <!-- ==================== 7. BẢNG GIÁ DỊCH VỤ MINH BẠCH ==================== -->
  <section id="bang-gia" class="py-6 md:py-10">
    <div class="flatsome-container">
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4 sm:p-7 md:p-8">
        <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-2 mb-6">
          <div>
            <span class="text-xs font-bold uppercase tracking-wider text-brand-red">Chi phí tham khảo</span>
            <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1">Bảng Giá Bảo Dưỡng &amp; Sửa Chữa Ô Tô</h2>
          </div>
          <span class="text-xs text-slate-500">* Giá thực tế phụ thuộc dòng xe (Sedan, SUV, Bán tải) &amp; loại vật tư lựa chọn</span>
        </div>

        <div class="overflow-x-auto rounded-xl border border-slate-200">
          <table class="w-full text-left border-collapse min-w-[600px]">
            <thead>
              <tr class="bg-brand-navy text-white text-xs sm:text-sm">
                <th class="py-3 px-4 font-bold">Hạng mục dịch vụ</th>
                <th class="py-3 px-4 font-bold">Nội dung thực hiện chính</th>
                <th class="py-3 px-4 font-bold whitespace-nowrap">Đơn giá tham khảo</th>
                <th class="py-3 px-4 font-bold text-right whitespace-nowrap">Thao tác</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-200 text-xs sm:text-sm text-slate-700">
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-bold text-brand-navy">Bảo dưỡng cấp 5.000 km</td>
                <td class="py-3 px-4">Thay nhớt động cơ, vệ sinh lọc gió động cơ &amp; điều hòa, kiểm tra 18 hạng mục an toàn</td>
                <td class="py-3 px-4 font-bold text-brand-red whitespace-nowrap">650.000đ – 1.250.000đ</td>
                <td class="py-3 px-4 text-right whitespace-nowrap">
                  <button type="button" onclick="addToCart('Gói Bảo Dưỡng Cấp 5.000 km', 850000, '1a3CRD0OD18IqYnifu1aszKoBytwDypd0')" class="px-3 py-1.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold transition">Chọn gói</button>
                </td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-bold text-brand-navy">Bảo dưỡng cấp 10.000 km</td>
                <td class="py-3 px-4">Thay nhớt máy, thay lọc nhớt chính hãng, bảo dưỡng phanh 4 bánh, đảo lốp</td>
                <td class="py-3 px-4 font-bold text-brand-red whitespace-nowrap">1.100.000đ – 1.850.000đ</td>
                <td class="py-3 px-4 text-right whitespace-nowrap">
                  <button type="button" onclick="addToCart('Gói Bảo Dưỡng Cấp 10.000 km', 1350000, '1a3CRD0OD18IqYnifu1aszKoBytwDypd0')" class="px-3 py-1.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold transition">Chọn gói</button>
                </td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-bold text-brand-navy">Bảo dưỡng cấp lớn 40.000 km</td>
                <td class="py-3 px-4">Thay nhớt máy, lọc nhớt, lọc gió, lọc nhiên liệu, dầu phanh, nước làm mát, bugi &amp; siết gầm</td>
                <td class="py-3 px-4 font-bold text-brand-red whitespace-nowrap">3.800.000đ – 5.900.000đ</td>
                <td class="py-3 px-4 text-right whitespace-nowrap">
                  <button type="button" onclick="addToCart('Gói Bảo Dưỡng Cấp Lớn 40.000 km', 4200000, '1a3CRD0OD18IqYnifu1aszKoBytwDypd0')" class="px-3 py-1.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold transition">Chọn gói</button>
                </td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-bold text-brand-navy">Bảo dưỡng Gầm – Lái – Phanh</td>
                <td class="py-3 px-4">Cân chỉnh thước lái, kiểm tra phuộc giảm xóc, rô-tuyn, vệ sinh bảo dưỡng cụm phanh</td>
                <td class="py-3 px-4 font-bold text-brand-red whitespace-nowrap">450.000đ – 1.200.000đ</td>
                <td class="py-3 px-4 text-right whitespace-nowrap">
                  <button type="button" onclick="addToCart('Bảo Dưỡng Hệ Thống Gầm – Lái – Phanh', 650000, '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0')" class="px-3 py-1.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold transition">Chọn gói</button>
                </td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-bold text-brand-navy">Điện – Điện lạnh &amp; Đọc lỗi ECU</td>
                <td class="py-3 px-4">Vệ sinh dàn lạnh nội soi, nạp gas lạnh R134a chuẩn áp suất, quét lỗi máy chẩn đoán</td>
                <td class="py-3 px-4 font-bold text-brand-red whitespace-nowrap">350.000đ – 950.000đ</td>
                <td class="py-3 px-4 text-right whitespace-nowrap">
                  <button type="button" onclick="addToCart('Vệ Sinh Dàn Lạnh &amp; Nạp Gas Điều Hòa', 550000, '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ')" class="px-3 py-1.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold transition">Chọn gói</button>
                </td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-bold text-brand-navy">Cứu hộ ô tô 24/7 Đà Nẵng</td>
                <td class="py-3 px-4">Kích bình ắc quy, thay lốp dự phòng tận nơi, xe sàn trượt cẩu kéo sự cố</td>
                <td class="py-3 px-4 font-bold text-brand-red whitespace-nowrap">Từ 250.000đ</td>
                <td class="py-3 px-4 text-right whitespace-nowrap">
                  <a href="tel:0935239721" class="inline-block px-3 py-1.5 rounded-lg bg-brand-red hover:bg-brand-redHover text-white text-xs font-semibold transition">Gọi 24/7</a>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== 8. HÌNH ẢNH THỰC TẾ HOẠT ĐỘNG TẠI GARA HÒA AN ==================== -->
  <section id="hinh-anh-gara" class="py-6 md:py-10">
    <div class="flatsome-container">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-2 mb-5">
        <div>
          <span class="text-xs font-bold uppercase tracking-wider text-brand-red">Hoạt động thực tế</span>
          <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1">Hình Ảnh Thực Tế Tại Gara Hòa An</h2>
        </div>
        <p class="text-xs sm:text-sm text-slate-500">Nhấn vào từng ảnh để xem kích thước lớn</p>
      </div>

      <!-- 8 ảnh thực tế tại gara (2 cột trên điện thoại, 4 cột trên máy tính) -->
      <div class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4">
        <button type="button" onclick="openImageModal('1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', 'Kỹ thuật viên Gara Hòa An kiểm tra khoang động cơ')" class="group relative rounded-xl overflow-hidden bg-slate-200 aspect-[4/3] border border-slate-200 focus:outline-none">
          <img src="https://drive.google.com/thumbnail?id=1jExzF72wBtUtRnMLuPbChR_xIO2amiqy&amp;sz=w800" data-drive-id="1jExzF72wBtUtRnMLuPbChR_xIO2amiqy" alt="Ảnh thực tế tại Gara Hòa An 1" onerror="handleDriveImageError(this, 'gara')" class="w-full h-full object-cover group-hover:scale-105 transition duration-500" />
        </button>

        <button type="button" onclick="openImageModal('1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', 'Bảo dưỡng định kỳ và kiểm tra hệ thống gầm xe')" class="group relative rounded-xl overflow-hidden bg-slate-200 aspect-[4/3] border border-slate-200 focus:outline-none">
          <img src="https://drive.google.com/thumbnail?id=1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu&amp;sz=w800" data-drive-id="1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu" alt="Ảnh thực tế tại Gara Hòa An 2" onerror="handleDriveImageError(this, 'gara')" class="w-full h-full object-cover group-hover:scale-105 transition duration-500" />
        </button>

        <button type="button" onclick="openImageModal('19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', 'Sửa chữa chuyên sâu tại xưởng dịch vụ Gara Hòa An')" class="group relative rounded-xl overflow-hidden bg-slate-200 aspect-[4/3] border border-slate-200 focus:outline-none">
          <img src="https://drive.google.com/thumbnail?id=19FKSSFk_7mhto7FhTzZSajWCLP2X7oby&amp;sz=w800" data-drive-id="19FKSSFk_7mhto7FhTzZSajWCLP2X7oby" alt="Ảnh thực tế tại Gara Hòa An 3" onerror="handleDriveImageError(this, 'gara')" class="w-full h-full object-cover group-hover:scale-105 transition duration-500" />
        </button>

        <button type="button" onclick="openImageModal('1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB', 'Kiểm tra hệ thống phanh và thước lái bằng thiết bị hiện đại')" class="group relative rounded-xl overflow-hidden bg-slate-200 aspect-[4/3] border border-slate-200 focus:outline-none">
          <img src="https://drive.google.com/thumbnail?id=1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB&amp;sz=w800" data-drive-id="1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB" alt="Ảnh thực tế tại Gara Hòa An 4" onerror="handleDriveImageError(this, 'gara')" class="w-full h-full object-cover group-hover:scale-105 transition duration-500" />
        </button>

        <button type="button" onclick="openImageModal('1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r', 'Chẩn đoán lỗi điện tử ECU và hệ thống điện lạnh ô tô')" class="group relative rounded-xl overflow-hidden bg-slate-200 aspect-[4/3] border border-slate-200 focus:outline-none">
          <img src="https://drive.google.com/thumbnail?id=1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r&amp;sz=w800" data-drive-id="1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r" alt="Ảnh thực tế tại Gara Hòa An 5" onerror="handleDriveImageError(this, 'gara')" class="w-full h-full object-cover group-hover:scale-105 transition duration-500" />
        </button>

        <button type="button" onclick="openImageModal('1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY', 'Không gian cầu nâng phục vụ đồng thời nhiều xe tại Đà Nẵng')" class="group relative rounded-xl overflow-hidden bg-slate-200 aspect-[4/3] border border-slate-200 focus:outline-none">
          <img src="https://drive.google.com/thumbnail?id=1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY&amp;sz=w800" data-drive-id="1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY" alt="Ảnh thực tế tại Gara Hòa An 6" onerror="handleDriveImageError(this, 'gara')" class="w-full h-full object-cover group-hover:scale-105 transition duration-500" />
        </button>

        <button type="button" onclick="openImageModal('1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr', 'Thay thế phụ tùng chính hãng và kiểm tra trước khi bàn giao')" class="group relative rounded-xl overflow-hidden bg-slate-200 aspect-[4/3] border border-slate-200 focus:outline-none">
          <img src="https://drive.google.com/thumbnail?id=1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr&amp;sz=w800" data-drive-id="1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr" alt="Ảnh thực tế tại Gara Hòa An 7" onerror="handleDriveImageError(this, 'gara')" class="w-full h-full object-cover group-hover:scale-105 transition duration-500" />
        </button>

        <button type="button" onclick="openImageModal('1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN', 'Đội ngũ kỹ thuật viên tận tâm tại Gara Hòa An')" class="group relative rounded-xl overflow-hidden bg-slate-200 aspect-[4/3] border border-slate-200 focus:outline-none">
          <img src="https://drive.google.com/thumbnail?id=1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN&amp;sz=w800" data-drive-id="1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN" alt="Ảnh thực tế tại Gara Hòa An 8" onerror="handleDriveImageError(this, 'gara')" class="w-full h-full object-cover group-hover:scale-105 transition duration-500" />
        </button>
      </div>
    </div>
  </section>

  <!-- ==================== 9. DANH MỤC CÁC BÀI VIẾT & TIN TỨC KỸ THUẬT TRANG CHỦ ==================== -->
  <section id="tin-tuc" class="py-6 md:py-10">
    <div class="flatsome-container">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-2 mb-5">
        <div>
          <span class="text-xs font-bold uppercase tracking-wider text-brand-red">Cẩm nang chăm sóc xe</span>
          <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1">Tin Tức &amp; Kinh Nghiệm Bảo Dưỡng Ô Tô</h2>
        </div>
        <div class="flex items-center gap-2 text-xs font-semibold text-slate-600">
          <span class="px-2.5 py-1 rounded-md bg-white border border-slate-200">Bảo dưỡng xe</span>
          <span class="px-2.5 py-1 rounded-md bg-white border border-slate-200">Kỹ thuật ô tô</span>
          <span class="px-2.5 py-1 rounded-md bg-white border border-slate-200">Tin Gara Hòa An</span>
        </div>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-4 md:gap-6">
        <!-- Bài viết 1 -->
        <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-xs hover:shadow-md transition flex flex-col">
          <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
            <img
              src="https://drive.google.com/thumbnail?id=1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1&amp;sz=w900"
              data-drive-id="1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1"
              alt="Lịch bảo dưỡng ô tô định kỳ 5.000km 10.000km 40.000km"
              onerror="handleDriveImageError(this, 'news')"
              class="w-full h-full object-cover hover:scale-105 transition duration-500"
            />
          </div>
          <div class="p-4 sm:p-5 flex-1 flex flex-col justify-between">
            <div>
              <div class="text-[11px] font-semibold text-brand-red uppercase">Bảo dưỡng định kỳ</div>
              <h3 class="text-base sm:text-lg font-bold text-brand-navy mt-1 leading-snug">
                Lịch Bảo Dưỡng Ô Tô Định Kỳ 5.000km – 10.000km – 40.000km Cần Nhớ
              </h3>
              <p class="text-xs sm:text-sm text-slate-600 mt-2 line-clamp-3 leading-relaxed">
                Nắm rõ các mốc thay nhớt, lọc nhớt, lọc gió động cơ, lọc gió điều hòa và kiểm tra hệ thống phanh giúp xe luôn vận hành ổn định, tiết kiệm nhiên liệu và tránh hư hỏng lớn.
              </p>
            </div>
            <div class="pt-4 mt-3 border-t border-slate-100">
              <button type="button" onclick="openArticleModal(0)" class="text-xs sm:text-sm font-bold text-brand-navy hover:text-brand-red inline-flex items-center gap-1 transition">
                <span>Đọc chi tiết bài viết</span>
                <span>&rarr;</span>
              </button>
            </div>
          </div>
        </article>

        <!-- Bài viết 2 -->
        <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-xs hover:shadow-md transition flex flex-col">
          <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
            <img
              src="https://drive.google.com/thumbnail?id=1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1&amp;sz=w900"
              data-drive-id="1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1"
              alt="Dấu hiệu hệ thống gầm lái phanh cần kiểm tra"
              onerror="handleDriveImageError(this, 'news')"
              class="w-full h-full object-cover hover:scale-105 transition duration-500"
            />
          </div>
          <div class="p-4 sm:p-5 flex-1 flex flex-col justify-between">
            <div>
              <div class="text-[11px] font-semibold text-brand-red uppercase">Kỹ thuật Gầm – Lái – Phanh</div>
              <h3 class="text-base sm:text-lg font-bold text-brand-navy mt-1 leading-snug">
                6 Dấu Hiệu Nhận Biết Hệ Thống Gầm, Thước Lái Và Phanh Cần Kiểm Tra Gấp
              </h3>
              <p class="text-xs sm:text-sm text-slate-600 mt-2 line-clamp-3 leading-relaxed">
                Xe bị nhao lái, vô-lăng rung lắc, gầm phát tiếng kêu lục cục khi qua gờ giảm tốc hoặc phanh có tiếng rít là những cảnh báo quan trọng chủ xe không nên bỏ qua.
              </p>
            </div>
            <div class="pt-4 mt-3 border-t border-slate-100">
              <button type="button" onclick="openArticleModal(1)" class="text-xs sm:text-sm font-bold text-brand-navy hover:text-brand-red inline-flex items-center gap-1 transition">
                <span>Đọc chi tiết bài viết</span>
                <span>&rarr;</span>
              </button>
            </div>
          </div>
        </article>

        <!-- Bài viết 3 -->
        <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-xs hover:shadow-md transition flex flex-col">
          <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
            <img
              src="https://drive.google.com/thumbnail?id=1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI&amp;sz=w900"
              data-drive-id="1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI"
              alt="Kinh nghiệm bảo dưỡng điện lạnh điều hòa ô tô"
              onerror="handleDriveImageError(this, 'news')"
              class="w-full h-full object-cover hover:scale-105 transition duration-500"
            />
          </div>
          <div class="p-4 sm:p-5 flex-1 flex flex-col justify-between">
            <div>
              <div class="text-[11px] font-semibold text-brand-red uppercase">Điện – Điện lạnh ô tô</div>
              <h3 class="text-base sm:text-lg font-bold text-brand-navy mt-1 leading-snug">
                Cách Bảo Dưỡng Điều Hòa Ô Tô Mát Sâu, Khử Mùi Hôi &amp; Bảo Vệ Lốc Lạnh
              </h3>
              <p class="text-xs sm:text-sm text-slate-600 mt-2 line-clamp-3 leading-relaxed">
                Vệ sinh dàn lạnh nội soi định kỳ, thay lọc gió điều hòa và kiểm tra áp suất gas lạnh giúp khoang lái luôn trong lành, mát sâu dưới thời tiết nắng nóng miền Trung.
              </p>
            </div>
            <div class="pt-4 mt-3 border-t border-slate-100">
              <button type="button" onclick="openArticleModal(2)" class="text-xs sm:text-sm font-bold text-brand-navy hover:text-brand-red inline-flex items-center gap-1 transition">
                <span>Đọc chi tiết bài viết</span>
                <span>&rarr;</span>
              </button>
            </div>
          </div>
        </article>
      </div>
    </div>
  </section>

  <!-- ==================== 10. FORM YÊU CẦU BÁO GIÁ & FANPAGE FACEBOOK TRỰC TIẾP TRÊN TRANG CHỦ ==================== -->
  <section id="bao-gia-nhanh" class="py-6 md:py-10">
    <div class="flatsome-container">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">

        <!-- Cột trái (7 cột): Form Yêu Cầu Tư Vấn & Báo Giá Trang Chủ -->
        <div class="lg:col-span-7 bg-white rounded-2xl shadow-sm border border-slate-200 p-5 sm:p-7">
          <div class="mb-5">
            <span class="text-xs font-bold uppercase tracking-wider text-brand-red">Đặt lịch &amp; Báo giá miễn phí</span>
            <h2 class="text-xl sm:text-2xl font-extrabold text-brand-navy mt-1">Gửi Yêu Cầu Tư Vấn &amp; Báo Giá Nhanh</h2>
            <p class="text-xs sm:text-sm text-slate-600 mt-1">
              Điền thông tin xe bên dưới, cố vấn kỹ thuật Gara Hòa An sẽ gọi lại tư vấn và gửi bảng báo giá chi tiết trong 5 phút.
            </p>
          </div>

          <form id="quoteRequestForm" onsubmit="handleQuoteSubmit(event)" class="space-y-3.5">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên khách hàng *</label>
                <input type="text" id="quoteName" required placeholder="Nhập họ tên của bạn" class="w-full px-3.5 py-2.5 text-sm rounded-lg border border-slate-300 focus:border-brand-red focus:ring-2 focus:ring-brand-red/20 focus:outline-none" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                <input type="tel" id="quotePhone" required placeholder="Ví dụ: 0935 239 721" class="w-full px-3.5 py-2.5 text-sm rounded-lg border border-slate-300 focus:border-brand-red focus:ring-2 focus:ring-brand-red/20 focus:outline-none" />
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Dòng xe / Đời xe</label>
                <input type="text" id="quoteCar" placeholder="Ví dụ: Mazda CX-5, Toyota Vios, Ford Ranger..." class="w-full px-3.5 py-2.5 text-sm rounded-lg border border-slate-300 focus:border-brand-red focus:ring-2 focus:ring-brand-red/20 focus:outline-none" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Chọn cơ sở Gara Hòa An</label>
                <select id="quoteBranch" class="w-full px-3.5 py-2.5 text-sm rounded-lg border border-slate-300 bg-white focus:border-brand-red focus:ring-2 focus:ring-brand-red/20 focus:outline-none">
                  <option value="Cơ sở 1: Lô 26, 27, 28 Lê Văn Hiến, Ngũ Hành Sơn">Cơ sở 1: Lô 26, 27, 28 Lê Văn Hiến</option>
                  <option value="Cơ sở 2: Lô 06, Nam Kỳ Khởi Nghĩa (KĐT FPT)">Cơ sở 2: Lô 06, Nam Kỳ Khởi Nghĩa (KĐT FPT)</option>
                  <option value="Cơ sở 3: Đối diện Trạm sạc xe điện FPT, Nam Kỳ Khởi Nghĩa">Cơ sở 3: Đối diện Trạm sạc xe điện FPT</option>
                </select>
              </div>
            </div>

            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Dịch vụ cần tư vấn / báo giá</label>
              <select id="quoteService" class="w-full px-3.5 py-2.5 text-sm rounded-lg border border-slate-300 bg-white focus:border-brand-red focus:ring-2 focus:ring-brand-red/20 focus:outline-none">
                <option value="Bảo dưỡng định kỳ (5.000km, 10.000km, 40.000km...)">Bảo dưỡng định kỳ (5.000km, 10.000km, 40.000km...)</option>
                <option value="Sửa chữa Động cơ – Hộp số">Sửa chữa Động cơ – Hộp số</option>
                <option value="Sửa chữa Hệ thống Gầm – Lái – Phanh">Sửa chữa Hệ thống Gầm – Lái – Phanh</option>
                <option value="Điện – Điện lạnh ô tô">Điện – Điện lạnh ô tô</option>
                <option value="Cứu hộ ô tô 24/7">Cứu hộ ô tô 24/7</option>
              </select>
            </div>

            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Tình trạng xe / Ghi chú thêm</label>
              <textarea id="quoteNote" rows="3" placeholder="Mô tả tình trạng xe hoặc phụ tùng bạn cần báo giá..." class="w-full px-3.5 py-2 text-sm rounded-lg border border-slate-300 focus:border-brand-red focus:ring-2 focus:ring-brand-red/20 focus:outline-none"></textarea>
            </div>

            <button type="submit" class="w-full py-3 px-6 rounded-xl bg-brand-red hover:bg-brand-redHover text-white text-sm font-bold shadow transition">
              Gửi Yêu Cầu Báo Giá Ngay
            </button>
          </form>
        </div>

        <!-- Cột phải (5 cột): Fanpage Facebook Gara Hòa An trực tiếp trên trang chủ -->
        <div class="lg:col-span-5 bg-white rounded-2xl shadow-sm border border-slate-200 p-5 sm:p-7 flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between gap-2 mb-4">
              <div>
                <span class="text-xs font-bold uppercase tracking-wider text-blue-600">Kết nối mạng xã hội</span>
                <h3 class="text-lg sm:text-xl font-extrabold text-brand-navy mt-0.5">Fanpage Gara Hòa An</h3>
              </div>
              <a href="https://www.facebook.com/profile.php?id=61580010827557" target="_blank" rel="noopener noreferrer" class="px-3 py-1.5 rounded-lg bg-blue-600 hover:bg-blue-700 text-white text-xs font-bold transition shrink-0">
                Theo dõi Page
              </a>
            </div>

            <!-- Thẻ giới thiệu Fanpage trực quan + Nhúng Plugin Facebook Page -->
            <div class="rounded-xl border border-slate-200 overflow-hidden bg-slate-50">
              <div class="relative h-32 bg-brand-navy overflow-hidden">
                <img
                  src="https://drive.google.com/thumbnail?id=1BtfuXvUECy1jNc1ocSZb6HDzkHY4TSez&amp;sz=w900"
                  data-drive-id="1BtfuXvUECy1jNc1ocSZb6HDzkHY4TSez"
                  alt="Bìa Fanpage Gara Hòa An"
                  onerror="handleDriveImageError(this, 'gara')"
                  class="w-full h-full object-cover opacity-55"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-brand-navy/95 via-brand-navy/50 to-transparent"></div>
                <div class="absolute bottom-3 left-3.5 right-3.5 flex items-center gap-3">
                  <img
                    src="https://drive.google.com/thumbnail?id=1-Vsn4XUFOtvd6H3YzqxlF1xZOMKFPxJL&amp;sz=w200"
                    data-drive-id="1-Vsn4XUFOtvd6H3YzqxlF1xZOMKFPxJL"
                    alt="Avatar Fanpage Gara Hòa An"
                    onerror="handleDriveImageError(this, 'logo')"
                    class="w-12 h-12 rounded-full bg-white p-1 object-contain border-2 border-white shadow"
                  />
                  <div class="min-w-0">
                    <div class="text-sm font-extrabold text-white truncate">Gara Hòa An - Sửa Chữa Ô Tô Đà Nẵng</div>
                    <div class="text-[11px] text-slate-200 truncate">Cập nhật hình ảnh sửa chữa &amp; ưu đãi mỗi ngày</div>
                  </div>
                </div>
              </div>

              <!-- Nhúng trực tiếp Facebook Page Plugin -->
              <div class="w-full overflow-hidden bg-white">
                <iframe
                  title="Fanpage Facebook Gara Hòa An"
                  src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D61580010827557&amp;tabs=timeline&amp;width=500&amp;height=230&amp;small_header=true&amp;adapt_container_width=true&amp;hide_cover=false&amp;show_facepile=true"
                  class="w-full h-[230px] border-0 block"
                  scrolling="no"
                  frameborder="0"
                  allowfullscreen="true"
                  allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                ></iframe>
              </div>
            </div>
          </div>

          <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between gap-2 text-xs text-slate-600">
            <span>Nhắn tin tư vấn trực tiếp qua Facebook:</span>
            <a href="https://www.facebook.com/profile.php?id=61580010827557" target="_blank" rel="noopener noreferrer" class="font-bold text-blue-600 hover:underline">
              Mở Fanpage &rarr;
            </a>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- ==================== 11. HỆ THỐNG 3 CƠ SỞ & BẢN ĐỒ GOOGLE MAP TRỰC TIẾP TRÊN TRANG CHỦ ==================== -->
  <section id="lien-he" class="py-6 md:py-10">
    <div class="flatsome-container">
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-5 sm:p-7 md:p-8">
        <div class="mb-5">
          <span class="text-xs font-bold uppercase tracking-wider text-brand-red">Hệ thống chi nhánh &amp; Bản đồ chỉ đường</span>
          <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1">Địa Chỉ 3 Cơ Sở Gara Hòa An Tại Đà Nẵng</h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
          <!-- Danh sách 3 cơ sở (Nhấn để đổi vị trí bản đồ Google Map) -->
          <div class="lg:col-span-5 space-y-3 flex flex-col justify-between">
            <div class="space-y-3">
              <button type="button" onclick="selectMapBranch(0, this)" class="branch-map-btn active w-full text-left p-4 rounded-xl border-2 border-brand-red bg-red-50/40 transition">
                <div class="text-xs font-extrabold uppercase text-brand-red">Cơ sở 1 • Trụ sở chính</div>
                <div class="text-sm font-bold text-brand-navy mt-1">Lô 26, 27, 28 Lê Văn Hiến, Q. Ngũ Hành Sơn, Đà Nẵng.</div>
                <div class="text-xs text-slate-500 mt-1">Hotline: 0935 239 721 • Mở cửa: 07:30 – 18:00 (Cứu hộ 24/7)</div>
              </button>

              <button type="button" onclick="selectMapBranch(1, this)" class="branch-map-btn w-full text-left p-4 rounded-xl border border-slate-200 hover:border-brand-navy bg-slate-50/70 transition">
                <div class="text-xs font-extrabold uppercase text-brand-navy">Cơ sở 2 • Khu đô thị FPT</div>
                <div class="text-sm font-bold text-brand-navy mt-1">Lô 06, Nam Kỳ Khởi Nghĩa (Khu đô thị FPT), Đà Nẵng.</div>
                <div class="text-xs text-slate-500 mt-1">Hotline: 0935 239 721 • Bảo dưỡng nhanh, sửa chữa máy gầm điện</div>
              </button>

              <button type="button" onclick="selectMapBranch(2, this)" class="branch-map-btn w-full text-left p-4 rounded-xl border border-slate-200 hover:border-brand-navy bg-slate-50/70 transition">
                <div class="text-xs font-extrabold uppercase text-brand-navy">Cơ sở 3 • Trạm sạc FPT</div>
                <div class="text-sm font-bold text-brand-navy mt-1">Đối diện Trạm sạc xe điện FPT, đường Nam Kỳ Khởi Nghĩa, Q. Ngũ Hành Sơn, Đà Nẵng.</div>
                <div class="text-xs text-slate-500 mt-1">Hotline: 0935 239 721 • Hỗ trợ bảo dưỡng xe xăng, dầu &amp; xe điện</div>
              </button>
            </div>

            <div class="pt-2">
              <a id="openExternalMapBtn" href="https://maps.google.com/?q=Lo+26+27+28+Le+Van+Hien+Ngu+Hanh+Son+Da+Nang" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center gap-2 py-2.5 px-4 rounded-xl bg-brand-navy hover:bg-brand-red text-white text-xs sm:text-sm font-bold transition">
                <span>Mở chỉ đường trên ứng dụng Google Maps</span>
                <span>&rarr;</span>
              </a>
            </div>
          </div>

          <!-- Khung Google Map trực tiếp trên trang chủ -->
          <div class="lg:col-span-7 rounded-xl overflow-hidden border border-slate-200 min-h-[300px] sm:min-h-[360px] bg-slate-100">
            <iframe
              id="googleMapIframe"
              title="Bản đồ Google Map Gara Hòa An Đà Nẵng"
              src="https://maps.google.com/maps?q=L%C3%B4%2026%20L%C3%AA%20V%C4%83n%20Hi%E1%BA%BFn%2C%20Ng%C5%A9%20H%C3%A0nh%20S%C6%A1n%2C%20%C4%90%C3%A0%20N%E1%BA%B5ng&amp;t=&amp;z=15&amp;ie=UTF8&amp;iwloc=&amp;output=embed"
              class="w-full h-full min-h-[300px] sm:min-h-[360px] border-0 block"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== 12. FOOTER CHUẨN FLATSOME ==================== -->
  <footer class="bg-brand-dark text-slate-300 pt-10 pb-24 md:pb-12 border-t border-white/10 mt-6">
    <div class="flatsome-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-white/10">

        <!-- Cột 1: Thông tin Gara Hòa An -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://drive.google.com/thumbnail?id=1-Vsn4XUFOtvd6H3YzqxlF1xZOMKFPxJL&amp;sz=w300"
              data-drive-id="1-Vsn4XUFOtvd6H3YzqxlF1xZOMKFPxJL"
              alt="Logo Gara Hòa An"
              onerror="handleDriveImageError(this, 'logo')"
              class="h-10 w-auto bg-white p-1 rounded-md object-contain"
            />
            <div>
              <div class="text-base font-extrabold text-white">GARA HÒA AN</div>
              <div class="text-xs text-brand-gold">garahoaan.com</div>
            </div>
          </div>
          <p class="text-xs sm:text-sm text-slate-400 leading-relaxed">
            Trung tâm sửa chữa, bảo dưỡng ô tô chuyên nghiệp và cứu hộ giao thông 24/7 uy tín hàng đầu tại Đà Nẵng.
          </p>
          <div class="text-xs sm:text-sm font-bold text-white">
            Hotline / Zalo 24/7: <a href="tel:0935239721" class="text-brand-gold hover:underline">0935 239 721</a>
          </div>
        </div>

        <!-- Cột 2: Danh mục dịch vụ -->
        <div>
          <h4 class="text-sm font-bold uppercase tracking-wider text-white mb-3">Dịch vụ sửa chữa</h4>
          <ul class="space-y-2 text-xs sm:text-sm text-slate-400">
            <li><a href="#dich-vu" class="hover:text-white transition">Bảo dưỡng định kỳ (5.000km – 40.000km)</a></li>
            <li><a href="#dich-vu" class="hover:text-white transition">Sửa chữa Động cơ – Hộp số</a></li>
            <li><a href="#dich-vu" class="hover:text-white transition">Sửa chữa Hệ thống Gầm – Lái – Phanh</a></li>
            <li><a href="#dich-vu" class="hover:text-white transition">Điện – Điện lạnh ô tô</a></li>
            <li><a href="#dich-vu" class="hover:text-white transition">Cứu hộ ô tô 24/7</a></li>
          </ul>
        </div>

        <!-- Cột 3: Danh mục trang -->
        <div>
          <h4 class="text-sm font-bold uppercase tracking-wider text-white mb-3">Liên kết nhanh</h4>
          <ul class="space-y-2 text-xs sm:text-sm text-slate-400">
            <li><a href="#trang-chu" class="hover:text-white transition">Trang chủ</a></li>
            <li><a href="#gioi-thieu" class="hover:text-white transition">Giới thiệu Gara Hòa An</a></li>
            <li><a href="#bang-gia" class="hover:text-white transition">Bảng giá dịch vụ</a></li>
            <li><a href="#tin-tuc" class="hover:text-white transition">Tin tức &amp; Kinh nghiệm</a></li>
            <li><a href="#lien-he" class="hover:text-white transition">Liên hệ &amp; Bản đồ</a></li>
          </ul>
        </div>

        <!-- Cột 4: Hệ thống 3 cơ sở -->
        <div>
          <h4 class="text-sm font-bold uppercase tracking-wider text-white mb-3">Hệ thống cơ sở Đà Nẵng</h4>
          <ul class="space-y-2.5 text-xs text-slate-400 leading-relaxed">
            <li><strong class="text-white">Cơ sở 1:</strong> Lô 26, 27, 28 Lê Văn Hiến, Q. Ngũ Hành Sơn, Đà Nẵng.</li>
            <li><strong class="text-white">Cơ sở 2:</strong> Lô 06, Nam Kỳ Khởi Nghĩa (Khu đô thị FPT), Đà Nẵng.</li>
            <li><strong class="text-white">Cơ sở 3:</strong> Đối diện Trạm sạc xe điện FPT, đường Nam Kỳ Khởi Nghĩa, Q. Ngũ Hành Sơn, Đà Nẵng.</li>
          </ul>
        </div>

      </div>

      <div class="pt-6 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-500">
        <div>&copy; 2026 Gara Hòa An (garahoaan.com). Bảo lưu mọi quyền.</div>
        <div>Chăm sóc ô tô tận tâm • Uy tín tạo niềm tin</div>
      </div>
    </div>
  </footer>

  <!-- ==================== 13. CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (TƯƠNG THÍCH MOBILE & DESKTOP) ==================== -->
  <div aria-label="Liên hệ nhanh" class="fixed bottom-4 right-3 sm:bottom-6 sm:right-6 z-50 flex flex-col items-end gap-2.5 sm:gap-3">

    <!-- Nút Facebook -->
    <a
      href="https://www.facebook.com/profile.php?id=61580010827557"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Facebook Gara Hòa An"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1464CC] text-white pl-3 pr-3.5 py-2 sm:py-2.5 rounded-full shadow-lg transition transform hover:scale-105"
    >
      <svg class="w-5 h-5 shrink-0 fill-current" viewBox="0 0 24 24">
        <path d="M22 12c0-5.52-4.48-10-10-10S2 6.48 2 12c0 4.84 3.44 8.87 8 9.8V15H8v-3h2V9.5C10 7.57 11.57 6 13.5 6H16v3h-2c-.55 0-1 .45-1 1v2h3v3h-3v6.95c5.05-.5 9-4.76 9-9.95z"/>
      </svg>
      <span class="text-xs font-bold whitespace-nowrap">Facebook</span>
    </a>

    <!-- Nút Zalo -->
    <a
      href="https://zalo.me/0935239721"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Zalo 0935 239 721"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0054CC] text-white pl-3 pr-3.5 py-2 sm:py-2.5 rounded-full shadow-lg transition transform hover:scale-105"
    >
      <span class="w-5 h-5 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center shrink-0">Zalo</span>
      <span class="text-xs font-bold whitespace-nowrap">Chat Zalo</span>
    </a>

    <!-- Nút Hotline nổi bật -->
    <a
      href="tel:0935239721"
      aria-label="Gọi Hotline 0935 239 721"
      class="relative contact-pulse flex items-center gap-2 bg-brand-red hover:bg-brand-redHover text-white pl-3 pr-4 py-2.5 sm:py-3 rounded-full shadow-xl transition transform hover:scale-105"
    >
      <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="2.3" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
      </svg>
      <span class="text-xs sm:text-sm font-extrabold whitespace-nowrap">0935 239 721</span>
    </a>

  </div>

  <!-- ==================== 14. NGĂN KÉO GIỎ HÀNG / PHIẾU ĐẶT DỊCH VỤ ==================== -->
  <div id="cartDrawerOverlay" onclick="toggleCartDrawer(false)" class="hidden fixed inset-0 bg-black/50 z-50 transition-opacity"></div>
  <aside id="cartDrawer" aria-label="Giỏ dịch vụ" class="fixed top-0 right-0 h-full w-full max-w-md bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
    <div class="p-4 sm:p-5 bg-brand-navy text-white flex items-center justify-between">
      <div class="font-bold text-base">Giỏ Dịch Vụ &amp; Phụ Tùng</div>
      <button type="button" onclick="toggleCartDrawer(false)" class="p-1.5 rounded-lg hover:bg-white/10 text-white">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
      </button>
    </div>

    <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3">
      <!-- Danh sách dịch vụ đã chọn -->
    </div>

    <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
      <div class="flex items-center justify-between text-sm font-bold">
        <span class="text-slate-600">Tạm tính dự kiến:</span>
        <span id="cartTotalAmount" class="text-lg text-brand-red">0đ</span>
      </div>
      <form onsubmit="submitCartBooking(event)" class="space-y-2">
        <input type="text" id="cartCustomerName" required placeholder="Họ tên của bạn *" class="w-full px-3 py-2 text-xs sm:text-sm rounded-lg border border-slate-300 bg-white focus:border-brand-red focus:outline-none" />
        <input type="tel" id="cartCustomerPhone" required placeholder="Số điện thoại liên hệ *" class="w-full px-3 py-2 text-xs sm:text-sm rounded-lg border border-slate-300 bg-white focus:border-brand-red focus:outline-none" />
        <button type="submit" class="w-full py-2.5 px-4 rounded-xl bg-brand-red hover:bg-brand-redHover text-white text-sm font-bold transition">
          Xác nhận đặt lịch &amp; Nhận báo giá
        </button>
      </form>
    </div>
  </aside>

  <!-- ==================== 15. MODAL XEM ẢNH THỰC TẾ / ĐỌC BÀI VIẾT / THÔNG BÁO ==================== -->
  <div id="customModal" class="hidden fixed inset-0 z-50 bg-black/70 flex items-center justify-center p-4" onclick="closeCustomModal(event)">
    <div class="bg-white rounded-2xl max-w-2xl w-full overflow-hidden shadow-2xl" onclick="event.stopPropagation()">
      <div class="px-5 py-3.5 bg-brand-navy text-white flex items-center justify-between">
        <h3 id="modalTitle" class="text-sm sm:text-base font-bold truncate pr-4">Thông báo</h3>
        <button type="button" onclick="hideCustomModal()" class="p-1 rounded-lg hover:bg-white/10 text-white">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>
      <div id="modalBody" class="p-5 max-h-[75vh] overflow-y-auto text-sm text-slate-700 leading-relaxed">
      </div>
    </div>
  </div>

  <!-- ==================== JAVASCRIPT XỬ LÝ TƯƠNG TÁC ==================== -->
  <script>
    // 1. Hàm xử lý ảnh Google Drive tự động chuyển sang link dự phòng & SVG chuẩn nét nếu mạng chặn
    function handleDriveImageError(imgElement, type) {
      const driveId = imgElement.getAttribute('data-drive-id');
      const retryStage = parseInt(imgElement.getAttribute('data-retry') || '0', 10);

      if (driveId && retryStage === 0) {
        imgElement.setAttribute('data-retry', '1');
        imgElement.src = 'https://lh3.googleusercontent.com/d/' + driveId + '=w1200';
        return;
      }

      // Fallback SVG nội tuyến chất lượng cao theo đúng màu nhận diện Gara Hòa An
      if (type === 'logo') {
        imgElement.src = "data:image/svg+xml;utf8," + encodeURIComponent(
          '<svg xmlns="http://www.w3.org/2000/svg" width="220" height="72" viewBox="0 0 220 72">' +
          '<rect width="220" height="72" rx="10" fill="#0F1E36"/>' +
          '<path d="M18 46 L34 26 L72 26 L88 46 Z" fill="#D9232E"/>' +
          '<circle cx="38" cy="48" r="7" fill="#F59E0B"/>' +
          '<circle cx="70" cy="48" r="7" fill="#F59E0B"/>' +
          '<text x="98" y="36" fill="#FFFFFF" font-family="Arial,sans-serif" font-weight="800" font-size="18">HÒA AN</text>' +
          '<text x="98" y="53" fill="#F59E0B" font-family="Arial,sans-serif" font-weight="700" font-size="11">AUTO SERVICE</text>' +
          '</svg>'
        );
      } else {
        imgElement.src = "data:image/svg+xml;utf8," + encodeURIComponent(
          '<svg xmlns="http://www.w3.org/2000/svg" width="800" height="500" viewBox="0 0 800 500">' +
          '<defs><linearGradient id="g" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#0F1E36"/><stop offset="100%" stop-color="#1E293B"/></linearGradient></defs>' +
          '<rect width="800" height="500" fill="url(#g)"/>' +
          '<circle cx="400" cy="215" r="56" fill="#D9232E" opacity="0.9"/>' +
          '<text x="400" y="223" text-anchor="middle" fill="#FFFFFF" font-family="Arial,sans-serif" font-weight="800" font-size="22">GARA HÒA AN</text>' +
          '<text x="400" y="315" text-anchor="middle" fill="#E2E8F0" font-family="Arial,sans-serif" font-weight="600" font-size="20">garahoaan.com • 0935 239 721</text>' +
          '</svg>'
        );
      }
    }

    // 2. Dữ liệu sản phẩm & gói bảo dưỡng thực tế (2 cột trên điện thoại, tên gọn không tràn)
    const productsData = [
      {
        id: 'p1',
        category: 'bao-duong',
        name: 'Gói Bảo Dưỡng Cấp Nhỏ 5.000km (Thay Nhớt & Kiểm Tra)',
        price: 850000,
        driveId: '1a3CRD0OD18IqYnifu1aszKoBytwDypd0'
      },
      {
        id: 'p2',
        category: 'bao-duong',
        name: 'Gói Bảo Dưỡng Cấp Trung 10.000km (Nhớt + Lọc Nhớt)',
        price: 1350000,
        driveId: '1a3CRD0OD18IqYnifu1aszKoBytwDypd0'
      },
      {
        id: 'p3',
        category: 'bao-duong',
        name: 'Gói Bảo Dưỡng Cấp Lớn 40.000km Toàn Diện',
        price: 4200000,
        driveId: '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy'
      },
      {
        id: 'p4',
        category: 'dong-co',
        name: 'Nhớt Động Cơ Tổng Hợp Toàn Phần 5W-30 (Can 4 Lít)',
        price: 980000,
        driveId: '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX'
      },
      {
        id: 'p5',
        category: 'dong-co',
        name: 'Bộ Lọc Nhớt & Lọc Gió Động Cơ Chính Hãng Theo Xe',
        price: 420000,
        driveId: '1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr'
      },
      {
        id: 'p6',
        category: 'dong-co',
        name: 'Vệ Sinh Kim Phun, Họng Ga & Buồng Đốt Động Cơ',
        price: 650000,
        driveId: '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby'
      },
      {
        id: 'p7',
        category: 'gam-lai',
        name: 'Cân Chỉnh Thước Lái & Bảo Dưỡng Phanh 4 Bánh',
        price: 650000,
        driveId: '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0'
      },
      {
        id: 'p8',
        category: 'gam-lai',
        name: 'Bộ Má Phanh Trước Gốm Ceramic Chịu Nhiệt Cao',
        price: 1150000,
        driveId: '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB'
      },
      {
        id: 'p9',
        category: 'dien-lanh',
        name: 'Vệ Sinh Dàn Lạnh Nội Soi & Bơm Gas Điều Hòa R134a',
        price: 550000,
        driveId: '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ'
      },
      {
        id: 'p10',
        category: 'dien-lanh',
        name: 'Bình Ắc Quy Khô Ô Tô 12V-60Ah Bảo Hành Chính Hãng',
        price: 1650000,
        driveId: '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r'
      }
    ];

    let currentCategoryFilter = 'all';
    let currentSearchKeyword = '';

    function formatCurrencyVND(amount) {
      return amount.toLocaleString('vi-VN') + 'đ';
    }

    function renderProductsGrid() {
      const grid = document.getElementById('productGrid');
      const filtered = productsData.filter(item => {
        const matchCat = currentCategoryFilter === 'all' || item.category === currentCategoryFilter;
        const matchSearch = !currentSearchKeyword || item.name.toLowerCase().includes(currentSearchKeyword.toLowerCase());
        return matchCat && matchSearch;
      });

      if (filtered.length === 0) {
        grid.innerHTML = '<div class="col-span-full bg-white rounded-xl p-8 text-center text-sm text-slate-500 border border-slate-200">Không tìm thấy dịch vụ hoặc phụ tùng phù hợp. Vui lòng gọi Hotline <strong>0935 239 721</strong> để được hỗ trợ nhanh.</div>';
        return;
      }

      grid.innerHTML = filtered.map(item => `
        <div class="bg-white rounded-xl border border-slate-200 shadow-xs hover:shadow-md transition flex flex-col overflow-hidden">
          <div class="aspect-[4/3] bg-slate-100 overflow-hidden">
            <img
              src="https://drive.google.com/thumbnail?id=${item.driveId}&amp;sz=w700"
              data-drive-id="${item.driveId}"
              alt="${item.name}"
              onerror="handleDriveImageError(this, 'product')"
              class="w-full h-full object-cover hover:scale-105 transition duration-500"
            />
          </div>
          <div class="p-2.5 sm:p-4 flex-1 flex flex-col justify-between">
            <div>
              <h3 class="product-title-clamp text-xs sm:text-sm font-bold text-brand-navy leading-snug min-h-[34px] sm:min-h-[40px]">
                ${item.name}
              </h3>
              <div class="text-xs sm:text-base font-extrabold text-brand-red mt-1.5">
                ${formatCurrencyVND(item.price)}
              </div>
            </div>
            <div class="pt-2.5 mt-2 border-t border-slate-100">
              <button
                type="button"
                onclick="addToCart('${item.name.replace(/'/g, "\\'")}', ${item.price}, '${item.driveId}')"
                class="w-full py-2 px-2 sm:px-3 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-[11px] sm:text-xs font-bold transition whitespace-nowrap"
              >
                Thêm vào giỏ
              </button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function filterProductCategory(cat, btnElement) {
      currentCategoryFilter = cat;
      document.querySelectorAll('.prod-filter-btn').forEach(btn => {
        btn.classList.remove('bg-brand-navy', 'text-white');
        btn.classList.add('bg-white', 'text-slate-700', 'border', 'border-slate-200');
      });
      if (btnElement) {
        btnElement.classList.remove('bg-white', 'text-slate-700', 'border', 'border-slate-200');
        btnElement.classList.add('bg-brand-navy', 'text-white');
      }
      renderProductsGrid();
    }

    function filterProductsAndServices(keyword) {
      currentSearchKeyword = keyword.trim();
      renderProductsGrid();
    }

    function handleSearchSubmit(e) {
      e.preventDefault();
      const val = document.getElementById('headerSearchInput').value.trim();
      filterProductsAndServices(val);
      const section = document.getElementById('san-pham');
      if (section) section.scrollIntoView({ behavior: 'smooth' });
    }

    function selectServiceTab(key) {
      document.querySelectorAll('.service-card').forEach(card => {
        if (card.getAttribute('data-service-key') === key) {
          card.classList.add('ring-2', 'ring-brand-red');
        } else {
          card.classList.remove('ring-2', 'ring-brand-red');
        }
      });
    }

    // 3. Banner tự trượt (2 slides bằng nhau: Desktop 1920x600 / Mobile 300x250)
    let currentSlideIndex = 0;
    const slides = document.querySelectorAll('.hero-slide');
    const dots = document.querySelectorAll('.hero-dot');
    let slideInterval = null;

    function showSlide(index) {
      if (!slides.length) return;
      currentSlideIndex = (index + slides.length) % slides.length;
      slides.forEach((slide, i) => {
        if (i === currentSlideIndex) {
          slide.classList.remove('opacity-0', 'z-0', 'pointer-events-none');
          slide.classList.add('opacity-100', 'z-10');
        } else {
          slide.classList.remove('opacity-100', 'z-10');
          slide.classList.add('opacity-0', 'z-0', 'pointer-events-none');
        }
      });
      dots.forEach((dot, i) => {
        if (i === currentSlideIndex) {
          dot.classList.remove('w-2', 'sm:w-3', 'bg-white/60');
          dot.classList.add('w-5', 'sm:w-7', 'bg-brand-red');
        } else {
          dot.classList.remove('w-5', 'sm:w-7', 'bg-brand-red');
          dot.classList.add('w-2', 'sm:w-3', 'bg-white/60');
        }
      });
    }

    function changeSlide(step) {
      showSlide(currentSlideIndex + step);
      restartAutoSlide();
    }

    function goToSlide(idx) {
      showSlide(idx);
      restartAutoSlide();
    }

    function restartAutoSlide() {
      clearInterval(slideInterval);
      slideInterval = setInterval(() => {
        showSlide(currentSlideIndex + 1);
      }, 5000);
    }

    // Hỗ trợ vuốt cảm ứng trên điện thoại cho Banner
    let touchStartX = 0;
    const heroSliderEl = document.getElementById('heroSlider');
    if (heroSliderEl) {
      heroSliderEl.addEventListener('touchstart', e => {
        touchStartX = e.changedTouches[0].screenX;
      }, { passive: true });
      heroSliderEl.addEventListener('touchend', e => {
        const touchEndX = e.changedTouches[0].screenX;
        if (touchStartX - touchEndX > 40) changeSlide(1);
        if (touchEndX - touchStartX > 40) changeSlide(-1);
      }, { passive: true });
    }

    // 4. Giỏ hàng / Phiếu đặt dịch vụ tương tác
    let cartItems = [];

    function addToCart(name, price, driveId) {
      const existing = cartItems.find(item => item.name === name);
      if (existing) {
        existing.qty += 1;
      } else {
        cartItems.push({ name, price, driveId, qty: 1 });
      }
      updateCartUI();
      toggleCartDrawer(true);
    }

    function removeFromCart(index) {
      cartItems.splice(index, 1);
      updateCartUI();
    }

    function updateCartUI() {
      const badge = document.getElementById('cartCountBadge');
      const list = document.getElementById('cartItemsList');
      const totalEl = document.getElementById('cartTotalAmount');

      const totalCount = cartItems.reduce((sum, item) => sum + item.qty, 0);
      const totalPrice = cartItems.reduce((sum, item) => sum + item.price * item.qty, 0);

      badge.textContent = totalCount;
      totalEl.textContent = formatCurrencyVND(totalPrice);

      if (cartItems.length === 0) {
        list.innerHTML = '<div class="text-center py-10 text-xs sm:text-sm text-slate-500">Chưa có dịch vụ hoặc phụ tùng nào trong giỏ.<br/>Hãy chọn dịch vụ bảo dưỡng để đặt lịch nhanh!</div>';
        return;
      }

      list.innerHTML = cartItems.map((item, idx) => `
        <div class="flex items-center gap-3 p-2.5 rounded-xl bg-slate-50 border border-slate-200">
          <img
            src="https://drive.google.com/thumbnail?id=${item.driveId}&amp;sz=w200"
            data-drive-id="${item.driveId}"
            alt="${item.name}"
            onerror="handleDriveImageError(this, 'product')"
            class="w-14 h-14 rounded-lg object-cover shrink-0 bg-white"
          />
          <div class="flex-1 min-w-0">
            <div class="text-xs font-bold text-brand-navy line-clamp-2">${item.name}</div>
            <div class="text-xs font-semibold text-brand-red mt-1">${formatCurrencyVND(item.price)} x ${item.qty}</div>
          </div>
          <button type="button" onclick="removeFromCart(${idx})" aria-label="Xóa" class="p-1.5 text-slate-400 hover:text-brand-red">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
          </button>
        </div>
      `).join('');
    }

    function toggleCartDrawer(open) {
      const drawer = document.getElementById('cartDrawer');
      const overlay = document.getElementById('cartDrawerOverlay');
      if (open) {
        overlay.classList.remove('hidden');
        drawer.classList.remove('translate-x-full');
      } else {
        overlay.classList.add('hidden');
        drawer.classList.add('translate-x-full');
      }
    }

    function submitCartBooking(e) {
      e.preventDefault();
      const name = document.getElementById('cartCustomerName').value.trim();
      const phone = document.getElementById('cartCustomerPhone').value.trim();
      if (!name || !phone) return;

      const summary = cartItems.length
        ? cartItems.map(i => `• ${i.name} (SL: ${i.qty})`).join('<br/>')
        : '• Tư vấn kiểm tra xe tổng quát tại Gara Hòa An';

      cartItems = [];
      updateCartUI();
      toggleCartDrawer(false);
      e.target.reset();

      showCustomModal(
        'Đặt Lịch Dịch Vụ Thành Công',
        `<div class="space-y-3">
          <p class="font-semibold text-brand-navy">Cảm ơn anh/chị <strong>${name}</strong> đã đặt lịch tại <strong>Gara Hòa An</strong>!</p>
          <div class="p-3 rounded-xl bg-slate-50 border border-slate-200 text-xs space-y-1">
            <div><strong>Số điện thoại:</strong> ${phone}</div>
            <div><strong>Hạng mục đã chọn:</strong><br/>${summary}</div>
          </div>
          <p class="text-xs text-slate-600">Cố vấn kỹ thuật của Gara Hòa An sẽ liên hệ qua số <strong>${phone}</strong> trong ít phút tới. Hotline hỗ trợ 24/7: <strong class="text-brand-red">0935 239 721</strong>.</p>
        </div>`
      );
    }

    // 5. Xử lý Form Yêu cầu báo giá trang chủ
    function handleQuoteSubmit(e) {
      e.preventDefault();
      const name = document.getElementById('quoteName').value.trim();
      const phone = document.getElementById('quotePhone').value.trim();
      const car = document.getElementById('quoteCar').value.trim() || 'Chưa cập nhật';
      const branch = document.getElementById('quoteBranch').value;
      const service = document.getElementById('quoteService').value;

      e.target.reset();
      showCustomModal(
        'Đã Tiếp Nhận Yêu Cầu Báo Giá',
        `<div class="space-y-3">
          <p class="font-semibold text-brand-navy">Xin chào <strong>${name}</strong>, yêu cầu báo giá của bạn đã được gửi đến bộ phận kỹ thuật <strong>Gara Hòa An</strong>.</p>
          <div class="p-3 rounded-xl bg-slate-50 border border-slate-200 text-xs space-y-1.5">
            <div><strong>Điện thoại:</strong> ${phone}</div>
            <div><strong>Dòng xe:</strong> ${car}</div>
            <div><strong>Cơ sở đăng ký:</strong> ${branch}</div>
            <div><strong>Dịch vụ:</strong> ${service}</div>
          </div>
          <p class="text-xs text-slate-600">Chúng tôi sẽ phản hồi bảng báo giá chi tiết qua Zalo/Điện thoại ngay. Cần hỗ trợ khẩn cấp vui lòng gọi <strong class="text-brand-red">0935 239 721</strong>.</p>
        </div>`
      );
    }

    // 6. Chuyển đổi bản đồ Google Map theo 3 cơ sở tại Đà Nẵng
    const mapBranches = [
      {
        embed: 'https://maps.google.com/maps?q=L%C3%B4%2026%20L%C3%AA%20V%C4%83n%20Hi%E1%BA%BFn%2C%20Ng%C5%A9%20H%C3%A0nh%20S%C6%A1n%2C%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=15&ie=UTF8&iwloc=&output=embed',
        external: 'https://maps.google.com/?q=L%C3%B4+26,+27,+28+L%C3%AA+V%C4%83n+Hi%E1%BA%BFn,+Ng%C5%A9+H%C3%A0nh+S%C6%A1n,+%C4%90%C3%A0+N%E1%BA%B5ng'
      },
      {
        embed: 'https://maps.google.com/maps?q=L%C3%B4%2006%20Nam%20K%E1%BB%B3%20Kh%E1%BB%9Fi%20Ngh%C4%A9a%2C%20Khu%20%C4%91%C3%B4%20th%E1%BB%8B%20FPT%2C%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=15&ie=UTF8&iwloc=&output=embed',
        external: 'https://maps.google.com/?q=L%C3%B4+06,+Nam+K%E1%BB%B3+Kh%E1%BB%9Fi+Ngh%C4%A9a,+Khu+%C4%91%C3%B4+th%E1%BB%8B+FPT,+%C4%90%C3%A0+N%E1%BA%B5ng'
      },
      {
        embed: 'https://maps.google.com/maps?q=Nam%20K%E1%BB%B3%20Kh%E1%BB%9Fi%20Ngh%C4%A9a%2C%20Ng%C5%A9%20H%C3%A0nh%20S%C6%A1n%2C%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=15&ie=UTF8&iwloc=&output=embed',
        external: 'https://maps.google.com/?q=Nam+K%E1%BB%B3+Kh%E1%BB%9Fi+Ngh%C4%A9a,+Ng%C5%A9+H%C3%A0nh+S%C6%A1n,+%C4%90%C3%A0+N%E1%BA%B5ng'
      }
    ];

    function selectMapBranch(idx, btn) {
      document.querySelectorAll('.branch-map-btn').forEach(b => {
        b.classList.remove('border-2', 'border-brand-red', 'bg-red-50/40');
        b.classList.add('border', 'border-slate-200', 'bg-slate-50/70');
      });
      if (btn) {
        btn.classList.remove('border', 'border-slate-200', 'bg-slate-50/70');
        btn.classList.add('border-2', 'border-brand-red', 'bg-red-50/40');
      }
      document.getElementById('googleMapIframe').src = mapBranches[idx].embed;
      document.getElementById('openExternalMapBtn').href = mapBranches[idx].external;
    }

    // 7. Modal xem ảnh thực tế & đọc chi tiết bài viết
    const articlesContent = [
      {
        title: 'Lịch Bảo Dưỡng Ô Tô Định Kỳ 5.000km – 10.000km – 40.000km Cần Nhớ',
        driveId: '1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1',
        body: '<p class="mb-3">Bảo dưỡng định kỳ đúng mốc khuyến cáo giúp động cơ luôn đạt hiệu suất tối ưu và phát hiện sớm các chi tiết hao mòn:</p><ul class="list-disc pl-5 space-y-1.5"><li><strong>Mốc 5.000km:</strong> Thay nhớt động cơ, vệ sinh lọc gió động cơ &amp; lọc gió điều hòa, kiểm tra mức nước làm mát, dầu phanh, áp suất lốp.</li><li><strong>Mốc 10.000km:</strong> Thay nhớt máy, thay lọc nhớt mới, đảo lốp cân bằng động, kiểm tra độ dày má phanh.</li><li><strong>Mốc 40.000km:</strong> Bảo dưỡng cấp lớn gồm thay lọc nhiên liệu, bugi, dầu hộp số, dầu phanh, nước làm mát và siết lại toàn bộ gầm xe.</li></ul>'
      },
      {
        title: '6 Dấu Hiệu Nhận Biết Hệ Thống Gầm, Thước Lái Và Phanh Cần Kiểm Tra Gấp',
        driveId: '1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1',
        body: '<p class="mb-3">Hệ thống gầm, lái và phanh quyết định trực tiếp đến sự an toàn khi vận hành xe:</p><ul class="list-disc pl-5 space-y-1.5"><li>Xe bị nhao sang trái hoặc phải khi chạy trên đường thẳng.</li><li>Gầm xe phát ra tiếng kêu lục cục khi đi vào đường xấu hoặc qua gờ giảm tốc.</li><li>Phanh có tiếng kêu ken két, bàn đạp phanh rung hoặc hành trình phanh sâu bất thường.</li><li>Lốp xe mòn không đều hai bên mép trong/ngoài.</li></ul>'
      },
      {
        title: 'Cách Bảo Dưỡng Điều Hòa Ô Tô Mát Sâu, Khử Mùi Hôi & Bảo Vệ Lốc Lạnh',
        driveId: '1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI',
        body: '<p class="mb-3">Để hệ thống điều hòa ô tô hoạt động bền bỉ và không có mùi ẩm mốc:</p><ul class="list-disc pl-5 space-y-1.5"><li>Thay lọc gió điều hòa mỗi 10.000km – 15.000km.</li><li>Vệ sinh dàn lạnh bằng phương pháp nội soi chuyên dụng không cần tháo táp-lô.</li><li>Kiểm tra áp suất gas lạnh R134a và dầu lạnh định kỳ để bảo vệ lốc nén hoạt động nhẹ nhàng, tiết kiệm nhiên liệu.</li></ul>'
      }
    ];

    function openArticleModal(idx) {
      const art = articlesContent[idx];
      if (!art) return;
      showCustomModal(
        art.title,
        `<div class="space-y-4">
          <img src="https://drive.google.com/thumbnail?id=${art.driveId}&amp;sz=w900" data-drive-id="${art.driveId}" onerror="handleDriveImageError(this, 'news')" class="w-full h-56 object-cover rounded-xl" />
          ${art.body}
          <div class="pt-3 border-t border-slate-200 flex items-center justify-between">
            <span class="text-xs text-slate-500">Gara Hòa An Đà Nẵng</span>
            <a href="#bao-gia-nhanh" onclick="hideCustomModal()" class="px-4 py-2 rounded-lg bg-brand-red text-white text-xs font-bold">Đặt lịch kiểm tra xe</a>
          </div>
        </div>`
      );
    }

    function openImageModal(driveId, caption) {
      showCustomModal(
        'Hình Ảnh Thực Tế Tại Gara Hòa An',
        `<div class="space-y-3">
          <img src="https://drive.google.com/thumbnail?id=${driveId}&amp;sz=w1200" data-drive-id="${driveId}" onerror="handleDriveImageError(this, 'gara')" class="w-full max-h-[60vh] object-contain rounded-xl bg-slate-900" />
          <p class="text-xs sm:text-sm font-semibold text-brand-navy text-center">${caption}</p>
        </div>`
      );
    }

    function showCustomModal(title, htmlContent) {
      document.getElementById('modalTitle').textContent = title;
      document.getElementById('modalBody').innerHTML = htmlContent;
      document.getElementById('customModal').classList.remove('hidden');
    }

    function hideCustomModal() {
      document.getElementById('customModal').classList.add('hidden');
    }

    function closeCustomModal(e) {
      if (e.target.id === 'customModal') hideCustomModal();
    }

    // 8. Menu Mobile Toggle
    document.getElementById('mobileMenuBtn').addEventListener('click', () => {
      document.getElementById('mobileMenuDrawer').classList.toggle('hidden');
    });

    function closeMobileMenu() {
      document.getElementById('mobileMenuDrawer').classList.add('hidden');
    }

    // Khởi tạo khi trang tải xong
    window.addEventListener('DOMContentLoaded', () => {
      renderProductsGrid();
      updateCartUI();
      restartAutoSlide();
    });
  </script>
</body>
</html>
