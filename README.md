<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Menu Điện Tử - Cafe 84F Plus</title>
  <style>
    :root {
      --bg-dark: #14110f;
      --bg-card: #1e1916;
      --bg-pill: #2a231e;
      --accent: #d9822b;
      --accent-glow: rgba(217, 130, 43, 0.25);
      --text-main: #f5efe6;
      --text-muted: #b5a898;
      --border-subtle: rgba(255, 255, 255, 0.08);
      --zalo-blue: #0068ff;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background-color: var(--bg-dark);
      color: var(--text-main);
      line-height: 1.5;
      padding-bottom: 90px;
    }

    /* Header cố định trên cùng */
    header {
      position: sticky;
      top: 0;
      z-index: 100;
      background: rgba(20, 17, 15, 0.92);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border-subtle);
    }

    .top-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 12px 16px;
      max-width: 600px;
      margin: 0 auto;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-logo {
      width: 40px;
      height: 40px;
      border-radius: 10px;
      background: linear-gradient(135deg, #4a3525, #2b1e14);
      border: 1px solid rgba(217, 130, 43, 0.4);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 20px;
      overflow: hidden;
    }

    .brand-logo img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .brand-name {
      font-size: 18px;
      font-weight: 700;
      letter-spacing: 0.5px;
      text-transform: uppercase;
    }

    .call-btn {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      background: var(--bg-pill);
      border: 1px solid var(--border-subtle);
      color: var(--text-main);
      display: flex;
      align-items: center;
      justify-content: center;
      text-decoration: none;
      font-size: 16px;
    }

    /* Thanh danh mục trượt ngang */
    .category-nav {
      display: flex;
      gap: 8px;
      overflow-x: auto;
      padding: 8px 16px 12px;
      max-width: 600px;
      margin: 0 auto;
      scrollbar-width: none;
    }

    .category-nav::-webkit-scrollbar {
      display: none;
    }

    .cat-pill {
      flex: 0 0 auto;
      padding: 7px 14px;
      border-radius: 999px;
      background: var(--bg-pill);
      border: 1px solid var(--border-subtle);
      color: var(--text-main);
      font-size: 13px;
      font-weight: 500;
      text-decoration: none;
      transition: all 0.2s ease;
    }

    .cat-pill.active,
    .cat-pill:hover {
      background: var(--accent);
      border-color: var(--accent);
      color: #fff;
      box-shadow: 0 4px 12px var(--accent-glow);
    }

    /* Phần chào mừng */
    .hero {
      max-width: 600px;
      margin: 20px auto 16px;
      padding: 0 16px;
      text-align: center;
    }

    .status-badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 5px 14px;
      border-radius: 999px;
      background: rgba(217, 130, 43, 0.12);
      border: 1px solid rgba(217, 130, 43, 0.3);
      color: #f3b574;
      font-size: 11px;
      font-weight: 600;
      letter-spacing: 0.4px;
      margin-bottom: 12px;
    }

    .dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: #4ade80;
    }

    .hero h1 {
      font-size: 24px;
      font-weight: 700;
      margin-bottom: 8px;
      color: #fff;
    }

    .hero p {
      font-size: 14px;
      color: var(--text-muted);
      margin-bottom: 14px;
    }

    .zoom-hint {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: 10px;
      padding: 10px 14px;
      font-size: 13px;
      color: var(--text-muted);
    }

    /* Danh sách các trang menu */
    .menu-container {
      max-width: 600px;
      margin: 0 auto;
      padding: 0 16px;
      display: flex;
      flex-direction: column;
      gap: 24px;
    }

    .menu-card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: 16px;
      overflow: hidden;
      scroll-margin-top: 115px;
    }

    .card-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 12px 14px;
      border-bottom: 1px solid var(--border-subtle);
    }

    .card-title-group {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .page-num {
      background: rgba(217, 130, 43, 0.2);
      color: #f3b574;
      font-size: 12px;
      font-weight: 700;
      padding: 2px 8px;
      border-radius: 6px;
    }

    .card-title {
      font-size: 15px;
      font-weight: 600;
    }

    .zoom-icon-btn {
      width: 30px;
      height: 30px;
      border-radius: 50%;
      background: var(--bg-pill);
      border: none;
      color: var(--text-muted);
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
    }

    .image-wrapper {
      position: relative;
      cursor: zoom-in;
      background: #f6f1e7;
    }

    .image-wrapper img {
      width: 100%;
      display: block;
      height: auto;
    }

    .tap-zoom-badge {
      position: absolute;
      bottom: 12px;
      right: 12px;
      background: rgba(20, 17, 15, 0.85);
      color: #fff;
      font-size: 12px;
      padding: 6px 12px;
      border-radius: 999px;
      backdrop-filter: blur(4px);
      pointer-events: none;
    }

    .card-footer {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 12px 14px;
      font-size: 13px;
      color: var(--text-muted);
    }

    .order-link {
      color: #f3b574;
      text-decoration: none;
      font-weight: 600;
      white-space: nowrap;
      margin-left: 10px;
    }

    /* Footer cuối trang */
    footer {
      max-width: 600px;
      margin: 36px auto 0;
      padding: 28px 16px;
      text-align: center;
      border-top: 1px solid var(--border-subtle);
    }

    footer h2 {
      font-size: 18px;
      letter-spacing: 0.5px;
      margin-bottom: 8px;
    }

    footer p {
      font-size: 13px;
      color: var(--text-muted);
      margin-bottom: 18px;
    }

    .contact-pill {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      background: var(--bg-pill);
      border: 1px solid var(--border-subtle);
      color: var(--text-main);
      text-decoration: none;
      padding: 11px 16px;
      border-radius: 999px;
      font-size: 14px;
      margin-bottom: 10px;
    }

    .copyright {
      margin-top: 16px;
      font-size: 12px;
      color: #7d7265;
    }

    /* Nút Zalo nổi góc dưới */
    .floating-zalo {
      position: fixed;
      bottom: 18px;
      right: 16px;
      z-index: 150;
      display: flex;
      align-items: center;
      gap: 8px;
      background: var(--zalo-blue);
      color: #fff;
      text-decoration: none;
      padding: 10px 18px 10px 12px;
      border-radius: 999px;
      font-weight: 600;
      font-size: 14px;
      box-shadow: 0 6px 20px rgba(0, 104, 255, 0.45);
    }

    .zalo-badge {
      background: #fff;
      color: var(--zalo-blue);
      font-weight: 800;
      font-size: 12px;
      padding: 4px 7px;
      border-radius: 50%;
    }

    /* Nút cuộn lên đầu trang */
    .scroll-top {
      position: fixed;
      bottom: 72px;
      right: 16px;
      z-index: 140;
      width: 38px;
      height: 38px;
      border-radius: 50%;
      background: var(--bg-pill);
      border: 1px solid var(--border-subtle);
      color: var(--text-main);
      display: flex;
      align-items: center;
      justify-content: center;
      text-decoration: none;
      font-size: 16px;
    }

    /* Modal phóng to ảnh (Lightbox) */
    .lightbox {
      display: none;
      position: fixed;
      inset: 0;
      z-index: 999;
      background: rgba(0, 0, 0, 0.94);
      align-items: center;
      justify-content: center;
      padding: 12px;
    }

    .lightbox.open {
      display: flex;
    }

    .lightbox img {
      max-width: 100%;
      max-height: 92vh;
      border-radius: 8px;
      object-fit: contain;
    }

    .close-lightbox {
      position: fixed;
      top: 16px;
      right: 16px;
      background: rgba(255, 255, 255, 0.15);
      color: #fff;
      border: none;
      width: 38px;
      height: 38px;
      border-radius: 50%;
      font-size: 20px;
      cursor: pointer;
    }
  </style>
</head>
<body id="top">

  <!-- THANH TIÊU ĐỀ & DANH MỤC -->
  <header>
    <div class="top-bar">
      <div class="brand">
        <!-- Thay ☕ bằng <img src="logo.png" alt="Logo"> nếu bạn có file ảnh logo -->
        <div class="brand-logo">☕</div>
        <div class="brand-name">CAFE 84F PLUS</div>
      </div>
      <!-- Thay số điện thoại của quán vào tel: -->
      <a href="tel:0933044899" class="call-btn" title="Gọi đặt món">📞</a>
    </div>

    <!-- Danh mục trượt ngang (bấm vào sẽ nhảy tới đúng phần menu bên dưới) -->
    <nav class="category-nav">
      <a href="#muc-cafe" class="cat-pill active">☕ Cafe</a>
      <a href="#muc-tra-sua" class="cat-pill">🧋 Trà Sữa</a>
      <a href="#muc-tra-trai-cay" class="cat-pill">🍑 Trà Trái Cây</a>
      <a href="#muc-da-xay" class="cat-pill">🥤 Đá Xay & Cacao</a>
    </nav>
  </header>

  <!-- LỜI CHÀO MỪNG -->
  <section class="hero">
    <div class="status-badge">
      <span class="dot"></span> ĐANG MỞ CỬA • PHỤC VỤ TẠI CHỖ & MANG ĐI
    </div>
    <h1>Chào Mừng Đến Với Cafe 84F Plus</h1>
    <p>Cuộn xuống để xem trọn bộ thực đơn đồ uống & topping thơm ngon đặc trưng.</p>
    <div class="zoom-hint">
      🔍 Chạm vào bất kỳ trang menu nào để phóng to xem chi tiết giá & topping!
    </div>
  </section>

  <!-- DANH SÁCH CÁC TRANG MENU (THAY TÊN FILE ẢNH CỦA BẠN VÀO ĐÂY) -->
  <main class="menu-container">

    <!-- TRANG 01 -->
    <article class="menu-card" id="muc-cafe">
      <div class="card-header">
        <div class="card-title-group">
          <span class="page-num">01</span>
          <span class="card-title">☕ Cafe & Cacao</span>
        </div>
        <button class="zoom-icon-btn" onclick="openZoom('menu-1.jpg')">🔍</button>
      </div>
      <div class="image-wrapper" onclick="openZoom('menu-1.jpg')">
        <!-- Đặt file ảnh menu-1.jpg cùng thư mục với file index.html -->
        <img src="menu-1.jpg" alt="Menu Cafe" />
        <span class="tap-zoom-badge">🔍 Chạm để phóng to</span>
      </div>
      <div class="card-footer">
        <span>Cà phê pha máy & pha phin đậm vị</span>
        <a href="https://zalo.me/0901234567" target="_blank" class="order-link">Đặt món qua Zalo →</a>
      </div>
    </article>

    <!-- TRANG 02 -->
    <article class="menu-card" id="muc-tra-sua">
      <div class="card-header">
        <div class="card-title-group">
          <span class="page-num">02</span>
          <span class="card-title">🧋 Trà Sữa & Kem Cheese</span>
        </div>
        <button class="zoom-icon-btn" onclick="openZoom('menu-2.jpg')">🔍</button>
      </div>
      <div class="image-wrapper" onclick="openZoom('menu-2.jpg')">
        <img src="menu-2.jpg" alt="Menu Trà Sữa" />
        <span class="tap-zoom-badge">🔍 Chạm để phóng to</span>
      </div>
      <div class="card-footer">
        <span>Trà đậm vị • Topping nhà làm</span>
        <a href="https://zalo.me/0901234567" target="_blank" class="order-link">Đặt món qua Zalo →</a>
      </div>
    </article>

    <!-- TRANG 03 -->
    <article class="menu-card" id="muc-tra-trai-cay">
      <div class="card-header">
        <div class="card-title-group">
          <span class="page-num">03</span>
          <span class="card-title">🍑 Trà Trái Cây & Nước Ép</span>
        </div>
        <button class="zoom-icon-btn" onclick="openZoom('menu-3.jpg')">🔍</button>
      </div>
      <div class="image-wrapper" onclick="openZoom('menu-3.jpg')">
        <img src="menu-3.jpg" alt="Menu Trà Trái Cây" />
        <span class="tap-zoom-badge">🔍 Chạm để phóng to</span>
      </div>
      <div class="card-footer">
        <span>Trái cây tươi thanh mát giải nhiệt</span>
        <a href="https://zalo.me/0901234567" target="_blank" class="order-link">Đặt món qua Zalo →</a>
      </div>
    </article>

    <!-- TRANG 04 -->
    <article class="menu-card" id="muc-da-xay">
      <div class="card-header">
        <div class="card-title-group">
          <span class="page-num">04</span>
          <span class="card-title">🥤 Đá Xay & Món Đặc Biệt</span>
        </div>
        <button class="zoom-icon-btn" onclick="openZoom('menu-4.jpg')">🔍</button>
      </div>
      <div class="image-wrapper" onclick="openZoom('menu-4.jpg')">
        <img src="menu-4.jpg" alt="Menu Đá Xay" />
        <span class="tap-zoom-badge">🔍 Chạm để phóng to</span>
      </div>
      <div class="card-footer">
        <span>Mát lạnh sảng khoái • Giao tận nơi</span>
        <a href="https://zalo.me/0901234567" target="_blank" class="order-link">Đặt món qua Zalo →</a>
      </div>
    </article>

  </main>

  <!-- CHÂN TRANG -->
  <footer>
    <h2>CAFE 84F PLUS</h2>
    <p>Trải nghiệm hương vị đồ uống tuyệt hảo với nguồn nguyên liệu chọn lọc.</p>
    <a href="tel:0901234567" class="contact-pill">📞 Hotline phản ánh & đặt bàn: 0901 234 567</a>
    <a href="https://zalo.me/0901234567" target="_blank" class="contact-pill">💬 Liên hệ đặt món Zalo: 0901 234 567</a>
    <div class="copyright">© Cafe 84F Plus. Chúc quý khách ngon miệng!</div>
  </footer>

  <!-- NÚT LÊN ĐẦU TRANG & NÚT ZALO NỔI -->
  <a href="#top" class="scroll-top" title="Lên đầu trang">▲</a>
  <a href="https://zalo.me/0901234567" target="_blank" class="floating-zalo">
    <span class="zalo-badge">Zalo</span>
    <span>Đặt món tại đây</span>
  </a>

  <!-- KHUNG PHÓNG TO ẢNH -->
  <div class="lightbox" id="lightbox" onclick="closeZoom()">
    <button class="close-lightbox" onclick="closeZoom()">✕</button>
    <img id="lightbox-img" src="" alt="Phóng to menu" />
  </div>

  <script>
    // Đổi trạng thái nút danh mục khi bấm
    const pills = document.querySelectorAll('.cat-pill');
    pills.forEach(pill => {
      pill.addEventListener('click', () => {
        pills.forEach(p => p.classList.remove('active'));
        pill.classList.add('active');
      });
    });

    // Mở khung phóng to ảnh
    function openZoom(imgSrc) {
      const lightbox = document.getElementById('lightbox');
      const lightboxImg = document.getElementById('lightbox-img');
      lightboxImg.src = imgSrc;
      lightbox.classList.add('open');
    }

    // Đóng khung phóng to
    function closeZoom() {
      document.getElementById('lightbox').classList.remove('open');
    }
  </script>
</body>
</html>
