<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>STVC New Year Treats Mobile — จองเบเกอรี่เทศกาลปีใหม่</title>
  <!-- โหลด Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- โหลดฟอนต์ Inter และ Noto Sans Thai สำหรับภาษาไทยที่อ่านง่าย -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+Thai:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Noto Sans Thai"', 'Inter', 'sans-serif'],
          },
          colors: {
            festiveRed: {
              50: '#fff5f5',
              100: '#ffe3e3',
              500: '#d92638',
              600: '#b91c2c',
              700: '#991b22',
            },
            warmGold: {
              50: '#fffbeb',
              100: '#fef3c7',
              400: '#fbbf24',
              500: '#d97706',
              600: '#b45309',
            },
            cream: {
              50: '#fffdf9',
              100: '#fdf8ef',
            }
          }
        }
      }
    };
  </script>
  <style>
    /* ป้องกันการเลื่อนล้นในแนวนอนทุกอุปกรณ์ */
    html, body {
      max-width: 100%;
      overflow-x: hidden;
      background-color: #fffdf9;
      color: #292524;
      -webkit-tap-highlight-color: transparent;
    }

    /* ซ่อน scrollbar ของแถบตัวกรองบนมือถือแต่ยังเลื่อนได้ */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* เอาลูกศรขึ้นลงของ input[type="number"] ออกเพื่อให้กดง่ายและสะอาดตา */
    input[type="number"]::-webkit-inner-spin-button,
    input[type="number"]::-webkit-outer-spin-button {
      -webkit-appearance: none;
      margin: 0;
    }
    input[type="number"] {
      -moz-appearance: textfield;
    }

    @keyframes slideUp {
      from {
        transform: translateY(100%);
        opacity: 0.6;
      }
      to {
        transform: translateY(0);
        opacity: 1;
      }
    }

    .animate-slide-up {
      animation: slideUp 0.28s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col overflow-x-hidden bg-cream-50 text-stone-800">

  <!-- ส่วนหัวเว็บไซต์ (Mobile-First Header) -->
  <header class="sticky top-0 z-30 w-full bg-gradient-to-r from-festiveRed-700 via-festiveRed-600 to-warmGold-600 text-white shadow-md">
    <div class="max-w-3xl mx-auto px-4 py-3.5 flex items-center justify-between gap-2">
      <div class="flex items-center gap-3 min-w-0">
        <div class="w-11 h-11 shrink-0 rounded-2xl bg-white/15 backdrop-blur-sm border border-white/30 flex items-center justify-center text-2xl shadow-inner">
          🥐
        </div>
        <div class="min-w-0">
          <div class="flex items-center gap-1.5 flex-wrap">
            <span class="text-[11px] font-bold uppercase tracking-wider bg-warmGold-400 text-stone-900 px-2 py-0.5 rounded-full">
              New Year 2027
            </span>
            <span class="text-xs text-amber-100 truncate">อบสดใหม่ทุกวัน</span>
          </div>
          <h1 class="text-base sm:text-lg font-extrabold tracking-tight truncate">
            STVC New Year Treats Mobile
          </h1>
        </div>
      </div>

      <!-- ปุ่มเปิดสรุปคำสั่งจองบนแถบด้านบน -->
      <button
        id="headerSummaryBtn"
        type="button"
        onclick="openSummaryModal()"
        class="shrink-0 relative inline-flex items-center gap-1.5 bg-white text-festiveRed-700 hover:bg-amber-50 active:scale-95 transition font-bold text-xs sm:text-sm px-3.5 py-2.5 rounded-xl shadow"
        aria-label="ดูสรุปคำสั่งจอง"
      >
        <span>🧾</span>
        <span>สรุปยอด</span>
        <span id="headerBadgeCount" class="ml-0.5 bg-festiveRed-600 text-white text-xs font-extrabold px-2 py-0.5 rounded-full">
          0
        </span>
      </button>
    </div>
  </header>

  <!-- เนื้อหาหลัก -->
  <main class="flex-1 w-full max-w-3xl mx-auto px-4 pt-4 pb-44 space-y-4">

    <!-- แบนเนอร์ต้อนรับและเงื่อนไขโปรโมชันปีใหม่ -->
    <section class="w-full bg-gradient-to-br from-festiveRed-50 via-amber-50 to-warmGold-100 border border-warmGold-400/50 rounded-3xl p-4 shadow-sm">
      <div class="flex items-start justify-between gap-3">
        <div class="space-y-1">
          <p class="text-xs font-bold text-festiveRed-600 flex items-center gap-1">
            <span>🎉</span> โปรโมชันต้อนรับปีใหม่สุดพิเศษ
          </p>
          <h2 class="text-base sm:text-lg font-extrabold text-stone-900 leading-snug">
            รับจองเบเกอรี่โฮมเมด สำหรับของขวัญและงานเลี้ยง
          </h2>
          <p class="text-xs sm:text-sm text-stone-600 leading-relaxed">
            เลือกสินค้าและระบุจำนวน ระบบคำนวณส่วนลดให้อัตโนมัติทันที
          </p>
        </div>
        <span class="text-3xl shrink-0 select-none">🎁</span>
      </div>

      <!-- สรุปกติส่วนลด 3 ข้อแบบเข้าใจง่าย -->
      <div class="mt-3 grid grid-cols-1 sm:grid-cols-3 gap-2 text-xs">
        <div class="bg-white/90 border border-amber-200/80 rounded-2xl p-2.5 flex items-center gap-2">
          <span class="text-lg shrink-0">🍪</span>
          <div>
            <p class="font-bold text-stone-800">คุกกี้เนย 5 กล่องขึ้นไป</p>
            <p class="text-stone-600">ลดทันทีกล่องละ 15 บาท</p>
          </div>
        </div>
        <div class="bg-white/90 border border-amber-200/80 rounded-2xl p-2.5 flex items-center gap-2">
          <span class="text-lg shrink-0">🧺</span>
          <div>
            <p class="font-bold text-stone-800">ครบ 6 ชิ้นขึ้นไป (รวมทุกอย่าง)</p>
            <p class="text-stone-600">ลดเพิ่มอีก 40 บาท</p>
          </div>
        </div>
        <div class="bg-white/90 border border-amber-200/80 rounded-2xl p-2.5 flex items-center gap-2">
          <span class="text-lg shrink-0">✨</span>
          <div>
            <p class="font-bold text-stone-800">ยอดรวมตั้งแต่ 500 บาท</p>
            <p class="text-stone-600">ลดเพิ่มอีก 10% ทั้งบิล</p>
          </div>
        </div>
      </div>
    </section>

    <!-- ตัวกรองหมวดหมู่สินค้า (ปุ่มใหญ่ กดง่าย เลื่อนแนวนอนได้โดยไม่ล้นจอ) -->
    <section aria-label="ตัวกรองหมวดหมู่" class="w-full">
      <div id="categoryFilterBar" class="flex items-center gap-2 overflow-x-auto no-scrollbar py-1">
        <button
          type="button"
          data-category="all"
          onclick="setCategory('all')"
          class="category-btn shrink-0 px-4 py-2.5 rounded-2xl text-xs sm:text-sm font-bold transition active:scale-95 bg-festiveRed-600 text-white shadow-sm"
        >
          ✨ ทั้งหมด
        </button>
        <button
          type="button"
          data-category="cake"
          onclick="setCategory('cake')"
          class="category-btn shrink-0 px-4 py-2.5 rounded-2xl text-xs sm:text-sm font-bold transition active:scale-95 bg-white text-stone-700 border border-stone-200 hover:bg-amber-50"
        >
          🍰 เค้กและบราวนี่
        </button>
        <button
          type="button"
          data-category="cookie"
          onclick="setCategory('cookie')"
          class="category-btn shrink-0 px-4 py-2.5 rounded-2xl text-xs sm:text-sm font-bold transition active:scale-95 bg-white text-stone-700 border border-stone-200 hover:bg-amber-50"
        >
          🍪 คุกกี้และทาร์ต
        </button>
      </div>
    </section>

    <!-- กล่องติดตามสถานะเงื่อนไขส่วนลดแบบเรียลไทม์ (Conditional Logic Tracker) -->
    <section id="promoTrackerCard" class="w-full bg-white border border-stone-200/90 rounded-3xl p-4 shadow-sm space-y-3">
      <div class="flex items-center justify-between gap-2">
        <h3 class="text-sm sm:text-base font-extrabold text-stone-900 flex items-center gap-1.5">
          <span>🎯</span> สถานะสิทธิ์ส่วนลดของคุณ
        </h3>
        <button
          type="button"
          onclick="resetAllQuantities()"
          class="text-xs font-semibold text-stone-500 hover:text-festiveRed-600 underline underline-offset-2 py-1 px-2 rounded-lg transition"
        >
          ล้างจำนวนทั้งหมด
        </button>
      </div>

      <!-- รายการสถานะเงื่อนไขแต่ละข้อ -->
      <div id="promoStatusList" class="space-y-2 text-xs sm:text-sm">
        <!-- เติมด้วย JavaScript -->
      </div>
    </section>

    <!-- รายการสินค้าเบเกอรี่เทศกาลปีใหม่ -->
    <section aria-label="รายการสินค้าเบเกอรี่" class="w-full">
      <div class="flex items-center justify-between mb-2.5">
        <h2 class="text-base sm:text-lg font-extrabold text-stone-900">
          เมนูเบเกอรี่ต้อนรับปีใหม่
        </h2>
        <span id="visibleItemCount" class="text-xs font-medium text-stone-500"></span>
      </div>

      <div id="productList" class="grid grid-cols-1 gap-3.5">
        <!-- การ์ดสินค้าถูกสร้างด้วย JavaScript -->
      </div>
    </section>

  </main>

  <!-- แถบสรุปยอดด้านล่างแบบ Sticky Bottom Bar (กดง่าย ใช้งานด้วยมือเดียวบนมือถือ) -->
  <footer class="fixed bottom-0 inset-x-0 z-30 w-full bg-white/95 backdrop-blur-md border-t border-stone-200 shadow-[0_-6px_24px_rgba(0,0,0,0.08)]">
    <div class="max-w-3xl mx-auto px-4 py-3">
      <!-- แถบแจ้งเตือนสั้นๆ เมื่อมีส่วนลดใช้งานอยู่ -->
      <div id="bottomDiscountBanner" class="hidden mb-2 px-3 py-1.5 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs font-bold flex items-center justify-between">
        <span id="bottomDiscountText">ได้รับส่วนลดแล้ว!</span>
        <span id="bottomDiscountAmount" class="text-emerald-700">-฿0</span>
      </div>

      <div class="flex items-center justify-between gap-3">
        <div class="min-w-0">
          <div class="flex items-center gap-2 text-xs text-stone-500">
            <span>รวม <strong id="footerTotalQty" class="text-stone-800">0</strong> ชิ้น</span>
            <span id="footerSubtotalWrap" class="hidden line-through text-stone-400">฿0</span>
          </div>
          <div class="flex items-baseline gap-1.5">
            <span class="text-xs font-bold text-stone-600">ยอดสุทธิ</span>
            <span id="footerNetTotal" class="text-xl sm:text-2xl font-extrabold text-festiveRed-600">฿0</span>
          </div>
        </div>

        <button
          id="openSummaryBtn"
          type="button"
          onclick="openSummaryModal()"
          class="shrink-0 bg-gradient-to-r from-festiveRed-600 to-festiveRed-700 hover:from-festiveRed-700 hover:to-festiveRed-800 active:scale-95 disabled:from-stone-300 disabled:to-stone-400 disabled:cursor-not-allowed text-white font-bold text-sm sm:text-base px-5 py-3.5 rounded-2xl shadow-md transition flex items-center gap-2"
          disabled
        >
          <span>ตรวจสอบคำสั่งจอง</span>
          <span>→</span>
        </button>
      </div>
    </div>
  </footer>

  <!-- หน้าสรุปคำสั่งจอง (Order Summary Modal / Bottom Sheet) -->
  <div
    id="summaryModal"
    class="fixed inset-0 z-50 hidden items-end sm:items-center justify-center bg-stone-950/60 backdrop-blur-xs p-0 sm:p-4 overflow-y-auto"
    role="dialog"
    aria-modal="true"
    aria-labelledby="summaryModalTitle"
  >
    <div class="w-full max-w-lg bg-white rounded-t-3xl sm:rounded-3xl shadow-2xl overflow-hidden animate-slide-up max-h-[92vh] flex flex-col">
      <!-- หัวโมดอล -->
      <div class="px-5 py-4 bg-gradient-to-r from-festiveRed-700 to-festiveRed-600 text-white flex items-center justify-between">
        <div>
          <p class="text-xs text-amber-100 font-medium">STVC New Year Treats Mobile</p>
          <h3 id="summaryModalTitle" class="text-lg font-extrabold">สรุปคำสั่งจองและใบเสร็จเบื้องต้น</h3>
        </div>
        <button
          type="button"
          onclick="closeSummaryModal()"
          class="w-10 h-10 rounded-2xl bg-white/15 hover:bg-white/25 flex items-center justify-center text-lg font-bold transition"
          aria-label="ปิดหน้าสรุปคำสั่งจอง"
        >
          ✕
        </button>
      </div>

      <!-- เนื้อหาในโมดอล (เลื่อนได้) -->
      <div id="summaryModalBody" class="p-5 overflow-y-auto space-y-4 flex-1 text-sm">
        <!-- สร้างเนื้อหาด้วย JavaScript -->
      </div>

      <!-- ปุ่มด้านล่างโมดอล -->
      <div id="summaryModalFooter" class="p-4 bg-stone-50 border-t border-stone-200 flex items-center gap-3">
        <!-- สร้างปุ่มด้วย JavaScript -->
      </div>
    </div>
  </div>

  <!-- กล่องข้อความแจ้งเตือน Toast แทน alert() -->
  <div
    id="toastBox"
    class="fixed top-20 inset-x-4 z-50 pointer-events-none flex justify-center hidden"
  >
    <div id="toastInner" class="max-w-md w-full bg-stone-900 text-white text-xs sm:text-sm font-semibold px-4 py-3 rounded-2xl shadow-xl flex items-center gap-2.5">
      <span id="toastIcon">ℹ️</span>
      <span id="toastMessage">ข้อความแจ้งเตือน</span>
    </div>
  </div>

  <script>
    /**
     * ข้อมูลสินค้าเบเกอรี่เทศกาลปีใหม่ STVC
     * isButterCookie: ใช้สำหรับตรวจสอบเงื่อนไขส่วนลดคุกกี้เนย (ซื้อตั้งแต่ 5 กล่องขึ้นไป ลดกล่องละ 15 บาท)
     */
    const PRODUCTS = [
      {
        id: 'butter-cake',
        name: 'เค้กเนยสดปีใหม่ (New Year Butter Cake)',
        category: 'cake',
        price: 180,
        unit: 'ปอนด์',
        emoji: '🍰',
        badge: 'ยอดนิยม',
        isButterCookie: false,
        description: 'เนื้อเค้กเนยสดแท้หอมละมุน ตกแต่งธีมปีใหม่พร้อมโบว์ริบบิ้น'
      },
      {
        id: 'butter-cookie',
        name: 'คุกกี้เนยสดกล่องทอง (Golden Butter Cookies)',
        category: 'cookie',
        price: 95,
        unit: 'กล่อง',
        emoji: '🍪',
        badge: 'ลดกล่องละ ฿15 เมื่อซื้อ 5+ กล่อง',
        isButterCookie: true,
        description: 'คุกกี้เนยสดกรอบร่วนละลายในปาก บรรจุกล่องของขวัญสวยงาม'
      },
      {
        id: 'pineapple-tart',
        name: 'ทาร์ตสับปะรดไส้ทอง (Pineapple Tart Box)',
        category: 'cookie',
        price: 110,
        unit: 'กล่อง',
        emoji: '🥧',
        badge: 'ไส้กวนสดใหม่',
        isButterCookie: false,
        description: 'แป้งทาร์ตหอมเนย สอดไส้สับปะรดกวนรสเปรี้ยวหวานกลมกล่อม'
      },
      {
        id: 'newyear-brownie',
        name: 'บราวนี่ดาร์กช็อกโกแลตปีใหม่ (Festive Brownie)',
        category: 'cake',
        price: 120,
        unit: 'กล่อง',
        emoji: '🍫',
        badge: 'ช็อกโกแลตเข้มข้น',
        isButterCookie: false,
        description: 'บราวนี่เนื้อหนึบหน้าฟิล์ม โรยถั่วและเกล็ดน้ำตาลเทศกาลปีใหม่'
      }
    ];

    // สถานะจำนวนสินค้าที่ผู้ใช้เลือก (เก็บเป็น string หรือ number เพื่อรองรับการพิมพ์และ validation)
    const quantities = {
      'butter-cake': 1,
      'butter-cookie': 2,
      'pineapple-tart': 0,
      'newyear-brownie': 0
    };

    // ข้อความ validation รายสินค้า (หากกรอกติดลบ เป็น 0 หรือไม่ใช่ตัวเลข)
    const validationErrors = {};

    // หมวดหมู่ที่กำลังเลือก ('all' | 'cake' | 'cookie')
    let activeCategory = 'all';

    // รหัสคำสั่งจองล่าสุดเมื่อกดยืนยัน
    let confirmedOrder = null;

    /**
     * แสดงข้อความแจ้งเตือนชั่วคราว (แทน alert())
     */
    function showToast(message, type = 'info') {
      const toastBox = document.getElementById('toastBox');
      const toastInner = document.getElementById('toastInner');
      const toastIcon = document.getElementById('toastIcon');
      const toastMessage = document.getElementById('toastMessage');

      toastMessage.textContent = message;

      if (type === 'error') {
        toastInner.className = 'max-w-md w-full bg-festiveRed-600 text-white text-xs sm:text-sm font-bold px-4 py-3 rounded-2xl shadow-xl flex items-center gap-2.5 border border-festiveRed-400';
        toastIcon.textContent = '⚠️';
      } else if (type === 'success') {
        toastInner.className = 'max-w-md w-full bg-emerald-700 text-white text-xs sm:text-sm font-bold px-4 py-3 rounded-2xl shadow-xl flex items-center gap-2.5 border border-emerald-500';
        toastIcon.textContent = '🎉';
      } else {
        toastInner.className = 'max-w-md w-full bg-stone-900 text-white text-xs sm:text-sm font-semibold px-4 py-3 rounded-2xl shadow-xl flex items-center gap-2.5';
        toastIcon.textContent = 'ℹ️';
      }

      toastBox.classList.remove('hidden');
      clearTimeout(window.__toastTimer);
      window.__toastTimer = setTimeout(() => {
        toastBox.classList.add('hidden');
      }, 2800);
    }

    /**
     * จัดรูปแบบตัวเลขเป็นสกุลเงินบาท
     */
    function formatBaht(amount) {
      const safeNum = Number.isFinite(amount) ? amount : 0;
      return '฿' + safeNum.toLocaleString('th-TH', {
        minimumFractionDigits: safeNum % 1 === 0 ? 0 : 2,
        maximumFractionDigits: 2
      });
    }

    /**
     * ตรวจสอบความถูกต้องของค่าจำนวนสินค้า (Validation)
     * - ห้ามติดลบ
     * - ห้ามเป็น 0 เมื่อผู้ใช้พิมพ์หรือกดลดต่ำกว่า 0 (0 ถือว่าไม่ได้เลือกสินค้า แต่ถ้าพิมพ์ -1 หรือ 0 หรือตัวอักษร จะแจ้งเตือนชัดเจน)
     */
    function validateQuantityInput(rawValue, options = { allowZeroSilently: false }) {
      const trimmed = String(rawValue ?? '').trim();

      if (trimmed === '') {
        return {
          validQty: 0,
          isValid: true,
          errorMsg: null
        };
      }

      const num = Number(trimmed);

      if (!Number.isFinite(num) || !Number.isInteger(num)) {
        return {
          validQty: 0,
          isValid: false,
          errorMsg: 'กรุณากรอกจำนวนเป็นจำนวนเต็มเท่านั้น (ห้ามใส่ตัวอักษรหรือทศนิยม)'
        };
      }

      if (num < 0) {
        return {
          validQty: 0,
          isValid: false,
          errorMsg: 'จำนวนสินค้าต้องไม่ติดลบ ระบบปรับเป็น 0 ชิ้นแล้ว'
        };
      }

      if (num === 0 && !options.allowZeroSilently) {
        return {
          validQty: 0,
          isValid: false,
          errorMsg: 'จำนวนเป็น 0 ชิ้น — สินค้านี้จะไม่ถูกนำไปคิดเงิน'
        };
      }

      return {
        validQty: num,
        isValid: true,
        errorMsg: null
      };
    }

    /**
     * อัปเดตจำนวนสินค้าผ่านปุ่ม + / -
     */
    function stepQuantity(productId, delta) {
      const currentQty = Number.isInteger(quantities[productId]) ? quantities[productId] : 0;
      const nextQty = currentQty + delta;

      if (nextQty < 0) {
        quantities[productId] = 0;
        validationErrors[productId] = 'ไม่สามารถลดจำนวนต่ำกว่า 0 ชิ้นได้';
        showToast('จำนวนสินค้าต้องไม่ต่ำกว่า 0 ชิ้น', 'error');
        recalculateAndRender();
        return;
      }

      if (nextQty === 0) {
        quantities[productId] = 0;
        validationErrors[productId] = 'จำนวนเป็น 0 ชิ้น — สินค้านี้จะไม่ถูกคิดยอดรวม';
      } else {
        quantities[productId] = nextQty;
        delete validationErrors[productId];
      }

      recalculateAndRender();
    }

    /**
     * จัดการเมื่อผู้ใช้พิมพ์จำนวนลงในช่องกรอกตัวเลขโดยตรง
     */
    function handleDirectInput(productId, rawValue) {
      const result = validateQuantityInput(rawValue, { allowZeroSilently: false });

      if (!result.isValid) {
        quantities[productId] = result.validQty;
        validationErrors[productId] = result.errorMsg;
        showToast(result.errorMsg, 'error');
      } else {
        quantities[productId] = result.validQty;
        delete validationErrors[productId];
      }

      recalculateAndRender();
    }

    /**
     * ล้างข้อความแจ้งเตือนเฉพาะรายการ
     */
    function clearProductError(productId) {
      delete validationErrors[productId];
      recalculateAndRender();
    }

    /**
     * ล้างจำนวนสินค้าทั้งหมดเป็น 0
     */
    function resetAllQuantities() {
      PRODUCTS.forEach((p) => {
        quantities[p.id] = 0;
        delete validationErrors[p.id];
      });
      confirmedOrder = null;
      showToast('ล้างจำนวนสินค้าทั้งหมดเรียบร้อยแล้ว');
      recalculateAndRender();
    }

    /**
     * เปลี่ยนหมวดหมู่สินค้าที่แสดงผล
     */
    function setCategory(category) {
      activeCategory = category;

      document.querySelectorAll('.category-btn').forEach((btn) => {
        const isSelected = btn.getAttribute('data-category') === category;
        if (isSelected) {
          btn.className = 'category-btn shrink-0 px-4 py-2.5 rounded-2xl text-xs sm:text-sm font-bold transition active:scale-95 bg-festiveRed-600 text-white shadow-sm';
        } else {
          btn.className = 'category-btn shrink-0 px-4 py-2.5 rounded-2xl text-xs sm:text-sm font-bold transition active:scale-95 bg-white text-stone-700 border border-stone-200 hover:bg-amber-50';
        }
      });

      renderProducts();
    }

    /**
     * คำนวณยอดรวมและเงื่อนไขส่วนลดแบบ Conditional Logic
     * เงื่อนไขที่ 1: คุกกี้เนย (isButterCookie) ตั้งแต่ 5 กล่องขึ้นไป -> ลดกล่องละ 15 บาท
     * เงื่อนไขที่ 2: จำนวนชิ้นรวมทั้งหมดตั้งแต่ 6 ชิ้นขึ้นไป -> ลดเพิ่ม 40 บาท
     * เงื่อนไขที่ 3: ยอดรวมสินค้าตั้งแต่ 500 บาทขึ้นไป -> ลดเพิ่มอีก 10% (คำนวณจากยอดหลังหักส่วนลดรายชิ้น/ชิ้นรวม หรือยอดรวมตามกติกา)
     */
    function calculateOrderSummary() {
      let totalQuantity = 0;
      let butterCookieQty = 0;
      let subtotal = 0;

      const items = PRODUCTS.map((product) => {
        const raw = quantities[product.id];
        const qty = Number.isInteger(raw) && raw > 0 ? raw : 0;
        const lineTotal = qty * product.price;

        totalQuantity += qty;
        if (product.isButterCookie) {
          butterCookieQty += qty;
        }
        subtotal += lineTotal;

        return {
          ...product,
          qty,
          lineTotal
        };
      });

      // เงื่อนไขที่ 1: ซื้อคุกกี้เนยตั้งแต่ 5 กล่องขึ้นไป ลดกล่องละ 15 บาท
      const qualifiesCookieDiscount = butterCookieQty >= 5;
      const cookieDiscountPerBox = 15;
      const cookieDiscountAmount = qualifiesCookieDiscount ? butterCookieQty * cookieDiscountPerBox : 0;
      const cookieNeeded = Math.max(0, 5 - butterCookieQty);

      // เงื่อนไขที่ 2: ซื้อรวมครบ 6 ชิ้นขึ้นไป ลดเพิ่ม 40 บาท
      const qualifiesBundleDiscount = totalQuantity >= 6;
      const bundleDiscountAmount = qualifiesBundleDiscount ? 40 : 0;
      const bundleNeeded = Math.max(0, 6 - totalQuantity);

      // ยอดหลังหักส่วนลดชิ้นและส่วนลดจำนวนชิ้นรวม
      const afterFlatDiscounts = Math.max(0, subtotal - cookieDiscountAmount - bundleDiscountAmount);

      // เงื่อนไขที่ 3: ยอดรวมตั้งแต่ 500 บาทขึ้นไป ลดเพิ่ม 10%
      const qualifiesSpendDiscount = subtotal >= 500;
      const spendDiscountRate = 0.10;
      const spendDiscountAmount = qualifiesSpendDiscount ? Math.round(afterFlatDiscounts * spendDiscountRate) : 0;
      const spendNeeded = Math.max(0, 500 - subtotal);

      const totalDiscount = cookieDiscountAmount + bundleDiscountAmount + spendDiscountAmount;
      const netTotal = Math.max(0, subtotal - totalDiscount);

      return {
        items,
        totalQuantity,
        butterCookieQty,
        subtotal,
        qualifiesCookieDiscount,
        cookieDiscountAmount,
        cookieNeeded,
        qualifiesBundleDiscount,
        bundleDiscountAmount,
        bundleNeeded,
        qualifiesSpendDiscount,
        spendDiscountAmount,
        spendNeeded,
        totalDiscount,
        netTotal
      };
    }

    /**
     * วาดการ์ดรายการสินค้า
     */
    function renderProducts() {
      const productList = document.getElementById('productList');
      const visibleItemCount = document.getElementById('visibleItemCount');

      const filtered = activeCategory === 'all'
        ? PRODUCTS
        : PRODUCTS.filter((p) => p.category === activeCategory);

      visibleItemCount.textContent = `แสดง ${filtered.length} รายการ`;

      productList.innerHTML = filtered.map((product) => {
        const qty = Number.isInteger(quantities[product.id]) && quantities[product.id] >= 0
          ? quantities[product.id]
          : 0;
        const lineTotal = qty * product.price;
        const errorMsg = validationErrors[product.id];

        return `
          <article class="w-full bg-white border ${errorMsg ? 'border-festiveRed-500 ring-2 ring-festiveRed-100' : qty > 0 ? 'border-warmGold-400' : 'border-stone-200'} rounded-3xl p-4 shadow-xs transition">
            <div class="flex items-start gap-3.5">
              <!-- ไอคอนเบเกอรี่ -->
              <div class="w-16 h-16 sm:w-20 sm:h-20 shrink-0 rounded-2xl bg-gradient-to-br from-amber-50 to-festiveRed-50 border border-amber-100 flex items-center justify-center text-3xl sm:text-4xl select-none">
                ${product.emoji}
              </div>

              <!-- ข้อมูลสินค้า -->
              <div class="flex-1 min-w-0">
                <div class="flex items-start justify-between gap-2">
                  <span class="inline-block text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-warmGold-100 text-warmGold-600">
                    ${product.badge}
                  </span>
                  <span class="text-sm sm:text-base font-extrabold text-festiveRed-600 shrink-0">
                    ${formatBaht(product.price)} <span class="text-xs font-normal text-stone-500">/ ${product.unit}</span>
                  </span>
                </div>

                <h3 class="mt-1 text-sm sm:text-base font-extrabold text-stone-900 leading-snug">
                  ${product.name}
                </h3>
                <p class="mt-0.5 text-xs text-stone-500 line-clamp-2">
                  ${product.description}
                </p>
              </div>
            </div>

            <!-- แถบควบคุมจำนวนและยอดรวมของสินค้ารายการนี้ -->
            <div class="mt-3.5 pt-3 border-t border-stone-100 flex items-center justify-between gap-2 flex-wrap">
              <!-- ปุ่มลด / ช่องกรอกจำนวน / ปุ่มเพิ่ม ขนาดใหญ่กดง่ายบนมือถือ -->
              <div class="flex items-center gap-1.5">
                <button
                  type="button"
                  onclick="stepQuantity('${product.id}', -1)"
                  class="w-11 h-11 rounded-2xl bg-stone-100 hover:bg-stone-200 active:scale-95 text-stone-800 font-extrabold text-lg flex items-center justify-center transition select-none"
                  aria-label="ลดจำนวน ${product.name}"
                >
                  −
                </button>

                <input
                  type="number"
                  inputmode="numeric"
                  min="0"
                  step="1"
                  value="${qty}"
                  onchange="handleDirectInput('${product.id}', this.value)"
                  class="w-16 h-11 text-center font-extrabold text-base rounded-2xl border ${errorMsg ? 'border-festiveRed-500 bg-festiveRed-50 text-festiveRed-700' : 'border-stone-300 bg-cream-50 text-stone-900'} focus:outline-none focus:ring-2 focus:ring-festiveRed-500"
                  aria-label="จำนวน ${product.name}"
                />

                <button
                  type="button"
                  onclick="stepQuantity('${product.id}', 1)"
                  class="w-11 h-11 rounded-2xl bg-festiveRed-600 hover:bg-festiveRed-700 active:scale-95 text-white font-extrabold text-lg flex items-center justify-center shadow-xs transition select-none"
                  aria-label="เพิ่มจำนวน ${product.name}"
                >
                  +
                </button>
              </div>

              <!-- ยอดรวมเฉพาะรายการนี้ -->
              <div class="text-right">
                <span class="block text-[11px] text-stone-400">ยอดรวมรายการ</span>
                <span class="text-base font-extrabold ${lineTotal > 0 ? 'text-stone-900' : 'text-stone-400'}">
                  ${formatBaht(lineTotal)}
                </span>
              </div>
            </div>

            <!-- ข้อความแจ้งเตือน Validation หากมี -->
            ${errorMsg ? `
              <div class="mt-2.5 px-3 py-2 rounded-2xl bg-festiveRed-50 border border-festiveRed-200 text-festiveRed-700 text-xs font-bold flex items-center justify-between gap-2">
                <div class="flex items-center gap-1.5">
                  <span>⚠️</span>
                  <span>${errorMsg}</span>
                </div>
                <button
                  type="button"
                  onclick="clearProductError('${product.id}')"
                  class="text-[11px] underline shrink-0"
                >
                  ปิด
                </button>
              </div>
            ` : ''}
          </article>
        `;
      }).join('');
    }

    /**
     * วาดสถานะเงื่อนไขส่วนลด (Conditional Logic Status)
     */
    function renderPromoTracker(summary) {
      const container = document.getElementById('promoStatusList');

      const rules = [
        {
          active: summary.qualifiesCookieDiscount,
          title: 'ส่วนลดคุกกี้เนย (ซื้อ 5 กล่องขึ้นไป ลดกล่องละ ฿15)',
          activeText: `ปลดล็อกแล้ว! ซื้อคุกกี้เนย ${summary.butterCookieQty} กล่อง ลด ${formatBaht(summary.cookieDiscountAmount)}`,
          pendingText: summary.butterCookieQty === 0
            ? 'ยังไม่ได้เลือกคุกกี้เนย — เลือกเพิ่มอีก 5 กล่องเพื่อรับส่วนลด'
            : `มีคุกกี้เนย ${summary.butterCookieQty} กล่อง — ขาดอีก ${summary.cookieNeeded} กล่องเพื่อรับส่วนลด`
        },
        {
          active: summary.qualifiesBundleDiscount,
          title: 'ส่วนลดชิ้นรวมครบ 6 ชิ้น (ลดเพิ่ม ฿40)',
          activeText: `ปลดล็อกแล้ว! เลือกรวม ${summary.totalQuantity} ชิ้น ลดเพิ่ม ${formatBaht(summary.bundleDiscountAmount)}`,
          pendingText: `เลือกรวมแล้ว ${summary.totalQuantity} ชิ้น — ขาดอีก ${summary.bundleNeeded} ชิ้นเพื่อรับส่วนลด ฿40`
        },
        {
          active: summary.qualifiesSpendDiscount,
          title: 'ส่วนลดยอดซื้อตั้งแต่ ฿500 ขึ้นไป (ลดเพิ่ม 10%)',
          activeText: `ปลดล็อกแล้ว! ยอดรวมถึงเกณฑ์ ลดเพิ่ม ${formatBaht(summary.spendDiscountAmount)}`,
          pendingText: `ยอดรวม ${formatBaht(summary.subtotal)} — ขาดอีก ${formatBaht(summary.spendNeeded)} เพื่อปลดล็อกส่วนลด 10%`
        }
      ];

      container.innerHTML = rules.map((rule) => `
        <div class="p-2.5 rounded-2xl border ${rule.active ? 'bg-emerald-50/90 border-emerald-200 text-emerald-900' : 'bg-cream-100 border-stone-200/80 text-stone-700'} flex items-start gap-2.5">
          <span class="mt-0.5 text-base shrink-0">${rule.active ? '✅' : '⏳'}</span>
          <div class="min-w-0 flex-1">
            <p class="font-bold text-xs sm:text-sm">${rule.title}</p>
            <p class="text-xs mt-0.5 ${rule.active ? 'text-emerald-700 font-semibold' : 'text-stone-600'}">
              ${rule.active ? rule.activeText : rule.pendingText}
            </p>
          </div>
        </div>
      `).join('');
    }

    /**
     * อัปเดตแถบสรุปยอดด้านล่างและป้ายจำนวนบน Header
     */
    function renderStickyFooter(summary) {
      document.getElementById('headerBadgeCount').textContent = summary.totalQuantity;
      document.getElementById('footerTotalQty').textContent = summary.totalQuantity;
      document.getElementById('footerNetTotal').textContent = formatBaht(summary.netTotal);

      const subtotalWrap = document.getElementById('footerSubtotalWrap');
      const bottomDiscountBanner = document.getElementById('bottomDiscountBanner');
      const bottomDiscountText = document.getElementById('bottomDiscountText');
      const bottomDiscountAmount = document.getElementById('bottomDiscountAmount');
      const openSummaryBtn = document.getElementById('openSummaryBtn');

      if (summary.totalDiscount > 0) {
        subtotalWrap.textContent = formatBaht(summary.subtotal);
        subtotalWrap.classList.remove('hidden');

        bottomDiscountBanner.classList.remove('hidden');
        bottomDiscountText.textContent = '🎉 ใช้สิทธิ์ส่วนลดเทศกาลปีใหม่แล้ว';
        bottomDiscountAmount.textContent = `-${formatBaht(summary.totalDiscount)}`;
      } else {
        subtotalWrap.classList.add('hidden');
        bottomDiscountBanner.classList.add('hidden');
      }

      openSummaryBtn.disabled = summary.totalQuantity === 0;
    }

    /**
     * เปิดหน้าสรุปคำสั่งจอง (Modal)
     */
    function openSummaryModal() {
      const summary = calculateOrderSummary();
      if (summary.totalQuantity === 0) {
        showToast('กรุณาเลือกสินค้าอย่างน้อย 1 ชิ้นก่อนดูสรุปคำสั่งจอง', 'error');
        return;
      }

      const modal = document.getElementById('summaryModal');
      const body = document.getElementById('summaryModalBody');
      const footer = document.getElementById('summaryModalFooter');

      const selectedItems = summary.items.filter((item) => item.qty > 0);

      // หากยืนยันคำสั่งจองไปแล้ว ให้แสดงใบยืนยันพร้อมรหัสคำสั่งจอง
      if (confirmedOrder) {
        body.innerHTML = `
          <div class="text-center py-2 space-y-2">
            <div class="w-16 h-16 mx-auto rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center text-3xl">
              🎉
            </div>
            <p class="text-xs font-bold uppercase tracking-wider text-emerald-700">บันทึกคำสั่งจองสำเร็จ</p>
            <h4 class="text-xl font-extrabold text-stone-900">รหัสคำสั่งจอง: ${confirmedOrder.orderCode}</h4>
            <p class="text-xs text-stone-500">วันที่ทำรายการ: ${confirmedOrder.timestamp}</p>
          </div>

          <div class="bg-cream-100 border border-amber-200 rounded-2xl p-3.5 space-y-2">
            <p class="text-xs font-bold text-stone-700">รายการที่จอง (${confirmedOrder.totalQuantity} ชิ้น)</p>
            ${confirmedOrder.items.map((item) => `
              <div class="flex items-center justify-between text-xs sm:text-sm py-1 border-b border-amber-200/60 last:border-none">
                <span>${item.emoji} ${item.name} × ${item.qty}</span>
                <span class="font-bold">${formatBaht(item.lineTotal)}</span>
              </div>
            `).join('')}
          </div>

          <div class="bg-white border border-stone-200 rounded-2xl p-3.5 space-y-1.5 text-xs sm:text-sm">
            <div class="flex justify-between text-stone-600">
              <span>ยอดรวมก่อนลด</span>
              <span>${formatBaht(confirmedOrder.subtotal)}</span>
            </div>
            <div class="flex justify-between text-emerald-700 font-semibold">
              <span>ส่วนลดรวม</span>
              <span>-${formatBaht(confirmedOrder.totalDiscount)}</span>
            </div>
            <div class="pt-2 border-t border-stone-200 flex justify-between items-baseline">
              <span class="font-extrabold text-stone-900">ยอดชำระสุทธิ</span>
              <span class="text-xl font-extrabold text-festiveRed-600">${formatBaht(confirmedOrder.netTotal)}</span>
            </div>
          </div>
        `;

        footer.innerHTML = `
          <button
            type="button"
            onclick="startNewOrder()"
            class="flex-1 py-3.5 px-4 rounded-2xl bg-warmGold-500 hover:bg-warmGold-600 text-white font-bold text-sm transition active:scale-95"
          >
            สร้างคำสั่งจองใหม่
          </button>
          <button
            type="button"
            onclick="closeSummaryModal()"
            class="py-3.5 px-5 rounded-2xl bg-stone-200 hover:bg-stone-300 text-stone-800 font-bold text-sm transition"
          >
            ปิด
          </button>
        `;
      } else {
        body.innerHTML = `
          <div class="space-y-2.5">
            <p class="text-xs font-bold text-stone-500">รายการสินค้าที่เลือก</p>
            ${selectedItems.map((item) => `
              <div class="flex items-center justify-between gap-2 bg-cream-50 border border-stone-200/80 rounded-2xl p-3">
                <div class="min-w-0">
                  <p class="font-bold text-stone-900 text-xs sm:text-sm truncate">${item.emoji} ${item.name}</p>
                  <p class="text-xs text-stone-500">${formatBaht(item.price)} / ${item.unit} × ${item.qty}</p>
                </div>
                <span class="font-extrabold text-stone-900 text-sm shrink-0">${formatBaht(item.lineTotal)}</span>
              </div>
            `).join('')}
          </div>

          <!-- สรุปยอดและส่วนลด -->
          <div class="bg-cream-100 border border-amber-200/80 rounded-2xl p-3.5 space-y-2 text-xs sm:text-sm">
            <div class="flex justify-between text-stone-700">
              <span>ยอดรวมสินค้าทั้งหมด (${summary.totalQuantity} ชิ้น)</span>
              <span class="font-bold">${formatBaht(summary.subtotal)}</span>
            </div>

            ${summary.qualifiesCookieDiscount ? `
              <div class="flex justify-between text-emerald-700 font-semibold">
                <span>• ส่วนลดคุกกี้เนย (${summary.butterCookieQty} กล่อง × ฿15)</span>
                <span>-${formatBaht(summary.cookieDiscountAmount)}</span>
              </div>
            ` : ''}

            ${summary.qualifiesBundleDiscount ? `
              <div class="flex justify-between text-emerald-700 font-semibold">
                <span>• ส่วนลดชิ้นรวมครบ 6 ชิ้น</span>
                <span>-${formatBaht(summary.bundleDiscountAmount)}</span>
              </div>
            ` : ''}

            ${summary.qualifiesSpendDiscount ? `
              <div class="flex justify-between text-emerald-700 font-semibold">
                <span>• ส่วนลดยอดซื้อตั้งแต่ ฿500 (ลด 10%)</span>
                <span>-${formatBaht(summary.spendDiscountAmount)}</span>
              </div>
            ` : ''}

            ${summary.totalDiscount === 0 ? `
              <div class="flex justify-between text-stone-400">
                <span>ส่วนลดที่ได้รับ</span>
                <span>฿0</span>
              </div>
            ` : `
              <div class="flex justify-between text-emerald-800 font-bold pt-1 border-t border-amber-200">
                <span>ส่วนลดรวมทั้งหมด</span>
                <span>-${formatBaht(summary.totalDiscount)}</span>
              </div>
            `}

            <div class="pt-2 border-t border-amber-300 flex justify-between items-baseline">
              <span class="text-sm sm:text-base font-extrabold text-stone-900">ยอดชำระสุทธิ</span>
              <span class="text-xl sm:text-2xl font-extrabold text-festiveRed-600">${formatBaht(summary.netTotal)}</span>
            </div>
          </div>
        `;

        footer.innerHTML = `
          <button
            type="button"
            onclick="closeSummaryModal()"
            class="py-3.5 px-4 rounded-2xl bg-stone-200 hover:bg-stone-300 text-stone-800 font-bold text-sm transition"
          >
            แก้ไขรายการ
          </button>
          <button
            type="button"
            onclick="confirmBooking()"
            class="flex-1 py-3.5 px-4 rounded-2xl bg-gradient-to-r from-festiveRed-600 to-festiveRed-700 hover:from-festiveRed-700 hover:to-festiveRed-800 text-white font-extrabold text-sm sm:text-base shadow-md transition active:scale-95"
          >
            ยืนยันการจอง ✓
          </button>
        `;
      }

      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    /**
     * ปิดหน้าสรุปคำสั่งจอง
     */
    function closeSummaryModal() {
      const modal = document.getElementById('summaryModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /**
     * ยืนยันการจองและสร้างรหัสคำสั่งจองตัวอย่าง
     */
    function confirmBooking() {
      const summary = calculateOrderSummary();
      if (summary.totalQuantity === 0) {
        closeSummaryModal();
        showToast('ไม่พบรายการสินค้าในคำสั่งจอง', 'error');
        return;
      }

      const now = new Date();
      const randomDigits = Math.floor(1000 + Math.random() * 9000);
      const code = `STVC-2027-${randomDigits}`;
      const timestamp = now.toLocaleString('th-TH', {
        dateStyle: 'medium',
        timeStyle: 'short'
      });

      confirmedOrder = {
        orderCode: code,
        timestamp,
        items: summary.items.filter((i) => i.qty > 0),
        totalQuantity: summary.totalQuantity,
        subtotal: summary.subtotal,
        totalDiscount: summary.totalDiscount,
        netTotal: summary.netTotal
      };

      showToast(`ยืนยันคำสั่งจองสำเร็จ รหัส ${code}`, 'success');
      openSummaryModal();
    }

    /**
     * เริ่มคำสั่งจองใหม่
     */
    function startNewOrder() {
      confirmedOrder = null;
      closeSummaryModal();
      resetAllQuantities();
    }

    /**
     * คำนวณและอัปเดตหน้าจอทั้งหมดแบบเรียลไทม์
     */
    function recalculateAndRender() {
      const summary = calculateOrderSummary();
      renderProducts();
      renderPromoTracker(summary);
      renderStickyFooter(summary);
    }

    // ปิดโมดอลเมื่อคลิกพื้นหลังสีดำ
    document.getElementById('summaryModal').addEventListener('click', function (event) {
      if (event.target === this) {
        closeSummaryModal();
      }
    });

    // เริ่มต้นแสดงผลครั้งแรก
    recalculateAndRender();
  </script>
</body>
</html>
