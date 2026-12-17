[index.html](https://github.com/user-attachments/files/36516270/index.html)
<!DOCTYPE html>
<html lang="kk">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SANGRA — Avant-Garde Gothic-Luxury Fashion House</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,500;0,600;0,700;1,400&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            sangra: {
              bg: '#FAFAFA',
              obsidian: '#0D0D0D',
              surface: '#FFFFFF',
              ink: '#0D0D0D',
              muted: '#665E5C',
              border: '#E5E5E5',
              crimson: '#7A0010',
              blood: '#9E0F21',
              wine: '#45050D',
              velvet: '#2A050A',
            }
          },
          fontFamily: {
            serif: ['"Playfair Display"', 'Georgia', 'serif'],
            sans: ['"Inter"', 'system-ui', 'sans-serif'],
          }
        }
      }
    };
  </script>
  <style>
    html { scroll-behavior: smooth; }
    body {
      background-color: #FAFAFA;
      color: #0D0D0D;
      font-family: 'Inter', sans-serif;
      -webkit-font-smoothing: antialiased;
    }
    .font-serif { font-family: 'Playfair Display', Georgia, serif; }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade { animation: fadeIn 0.45s cubic-bezier(0.22, 1, 0.36, 1) forwards; }
    .product-card:hover .img-primary { opacity: 0; }
    .product-card:hover .img-secondary { opacity: 1; transform: scale(1.035); }
    .luxury-input {
      width: 100%;
      border: 1px solid #D5CFC9;
      background: #FFFFFF;
      padding: 0.7rem 0.9rem;
      font-size: 0.875rem;
      outline: none;
      transition: border-color 0.2s, box-shadow 0.2s;
    }
    .luxury-input:focus {
      border-color: #7A0A18;
      box-shadow: 0 0 0 1px #7A0A18;
    }
    .upload-dropzone {
      border: 1px dashed #B8AFA8;
      background: #FAF8F5;
      transition: all 0.2s;
    }
    .upload-dropzone:hover {
      border-color: #7A0A18;
      background: #F4ECEA;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col selection:bg-sangra-crimson selection:text-white">

  <div id="toast-container" class="fixed bottom-6 right-6 z-[100] flex flex-col gap-2 pointer-events-none"></div>

  <header id="site-header" class="sticky top-0 z-40 bg-[#FAF8F5]/95 backdrop-blur-md border-b border-sangra-border transition-all">
    <div class="max-w-[1440px] mx-auto px-4 sm:px-8 h-16 sm:h-20 flex items-center justify-between">
      <div class="flex items-center gap-4 lg:gap-8">
        <button onclick="toggleMobileMenu(true)" class="lg:hidden p-2 -ml-2 text-sangra-ink hover:text-sangra-crimson transition" aria-label="Menu">
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="18" x2="21" y2="18"/></svg>
        </button>
        <nav class="hidden lg:flex items-center gap-7 text-[11px] uppercase tracking-[0.18em] font-medium">
          <button onclick="navigate('catalog', { mode: 'new' })" id="nav-new" class="hover:text-sangra-crimson transition py-1 border-b border-transparent"></button>
          <button onclick="navigate('catalog', { mode: 'women' })" id="nav-women" class="hover:text-sangra-crimson transition py-1 border-b border-transparent"></button>
          <button onclick="navigate('catalog', { mode: 'men' })" id="nav-men" class="hover:text-sangra-crimson transition py-1 border-b border-transparent"></button>
        </nav>
      </div>

      <button onclick="navigate('home')" class="flex items-center gap-2.5 group absolute left-1/2 -translate-x-1/2">
        <span id="header-logo-wrap" class="flex items-center gap-2">
          <svg class="w-4 h-5 text-sangra-crimson transition-transform group-hover:scale-110" viewBox="0 0 24 30" fill="currentColor">
            <path d="M12 1C12 1 2 13.5 2 20.5C2 25.7467 6.47715 29.5 12 29.5C17.5228 29.5 22 25.7467 22 20.5C22 13.5 12 1 12 1Z"/>
          </svg>
          <span id="header-logo-text" class="font-serif text-2xl sm:text-3xl tracking-[0.28em] font-semibold text-sangra-ink">SANGRA</span>
        </span>
      </button>

      <div class="flex items-center gap-2 sm:gap-4">
        <button onclick="toggleSearchOverlay(true)" class="p-2 hover:text-sangra-crimson transition" aria-label="Search" title="Search">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.3-4.3"/></svg>
        </button>
        <button onclick="toggleWishlistDrawer(true)" class="p-2 hover:text-sangra-crimson transition relative" aria-label="Wishlist" title="Wishlist">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"/></svg>
          <span id="wishlist-badge" class="hidden absolute top-0.5 right-0.5 w-4 h-4 rounded-full bg-sangra-crimson text-white text-[9px] flex items-center justify-center font-medium">0</span>
        </button>
        <button onclick="toggleCartDrawer(true)" class="p-2 hover:text-sangra-crimson transition relative" aria-label="Shopping Bag" title="Shopping Bag">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M6 2 3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4Z"/><line x1="3" y1="6" x2="21" y2="6"/><path d="M16 10a4 4 0 0 1-8 0"/></svg>
          <span id="cart-badge" class="hidden absolute top-0.5 right-0.5 w-4 h-4 rounded-full bg-sangra-obsidian text-white text-[9px] flex items-center justify-center font-medium">0</span>
        </button>
        <button onclick="navigate('admin')" class="hidden sm:inline-flex p-2 hover:text-sangra-crimson transition" aria-label="Admin" title="Admin Panel">
          <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg>
        </button>
        <div class="hidden sm:flex items-center border-l border-sangra-border pl-3 ml-1 text-[11px] tracking-[0.12em] font-medium">
          <button onclick="setLang('kz')" id="lang-kz" class="px-1.5 py-0.5 transition">KZ</button>
          <span class="text-sangra-border">/</span>
          <button onclick="setLang('ru')" id="lang-ru" class="px-1.5 py-0.5 transition">RU</button>
        </div>
      </div>
    </div>
  </header>

  <main id="app-root" class="flex-1"></main>

  <footer id="site-footer" class="bg-sangra-obsidian text-[#F4F0EC] mt-24 border-t border-sangra-wine/40"></footer>

  <div id="mobile-menu" class="fixed inset-0 z-50 hidden">
    <div onclick="toggleMobileMenu(false)" class="absolute inset-0 bg-black/60 backdrop-blur-xs"></div>
    <div class="absolute left-0 top-0 bottom-0 w-80 max-w-[85vw] bg-sangra-bg p-6 flex flex-col justify-between shadow-2xl">
      <div>
        <div class="flex items-center justify-between pb-6 border-b border-sangra-border">
          <span class="font-serif text-2xl tracking-[0.24em] font-semibold">SANGRA</span>
          <button onclick="toggleMobileMenu(false)" class="p-1.5 text-2xl leading-none hover:text-sangra-crimson">&times;</button>
        </div>
        <div class="mt-8 flex flex-col gap-5 text-sm uppercase tracking-[0.18em]">
          <button onclick="navigate('catalog',{mode:'new'});toggleMobileMenu(false)" id="mob-new" class="text-left py-1.5 border-b border-sangra-border/60"></button>
          <button onclick="navigate('catalog',{mode:'women'});toggleMobileMenu(false)" id="mob-women" class="text-left py-1.5 border-b border-sangra-border/60"></button>
          <button onclick="navigate('catalog',{mode:'men'});toggleMobileMenu(false)" id="mob-men" class="text-left py-1.5 border-b border-sangra-border/60"></button>
          <button onclick="navigate('admin');toggleMobileMenu(false)" id="mob-admin" class="text-left py-1.5 border-b border-sangra-border/60 text-sangra-crimson font-medium"></button>
        </div>
      </div>
      <div class="pt-6 border-t border-sangra-border flex items-center justify-between">
        <div class="flex items-center gap-3 text-xs tracking-[0.16em]">
          <button onclick="setLang('kz');toggleMobileMenu(false)" id="mob-lang-kz" class="px-2.5 py-1 border">KZ</button>
          <button onclick="setLang('ru');toggleMobileMenu(false)" id="mob-lang-ru" class="px-2.5 py-1 border">RU</button>
        </div>
        <span class="text-[10px] uppercase tracking-[0.16em] text-sangra-muted">Azat Aida</span>
      </div>
    </div>
  </div>

  <div id="search-overlay" class="fixed inset-0 z-50 hidden">
    <div onclick="toggleSearchOverlay(false)" class="absolute inset-0 bg-black/65 backdrop-blur-xs"></div>
    <div class="relative bg-sangra-bg border-b border-sangra-border shadow-2xl p-6 sm:p-10">
      <div class="max-w-4xl mx-auto">
        <div class="flex items-center justify-between gap-4 border-b border-sangra-obsidian pb-3">
          <input id="global-search-input" type="text" oninput="handleGlobalSearch(this.value)" class="w-full bg-transparent text-lg sm:text-2xl font-serif outline-none placeholder:text-sangra-muted/60" />
          <button onclick="toggleSearchOverlay(false)" class="text-2xl px-2 hover:text-sangra-crimson">&times;</button>
        </div>
        <div id="global-search-results" class="mt-6 grid grid-cols-2 sm:grid-cols-4 gap-4 max-h-[60vh] overflow-y-auto"></div>
      </div>
    </div>
  </div>

  <div id="wishlist-drawer" class="fixed inset-0 z-50 hidden">
    <div onclick="toggleWishlistDrawer(false)" class="absolute inset-0 bg-black/55"></div>
    <div class="absolute right-0 top-0 bottom-0 w-full max-w-md bg-sangra-bg flex flex-col shadow-2xl">
      <div class="px-6 py-5 border-b border-sangra-border flex items-center justify-between">
        <h3 id="wishlist-title" class="font-serif text-2xl tracking-wide"></h3>
        <button onclick="toggleWishlistDrawer(false)" class="text-2xl leading-none hover:text-sangra-crimson">&times;</button>
      </div>
      <div id="wishlist-items" class="flex-1 overflow-y-auto p-6 space-y-5"></div>
    </div>
  </div>

  <div id="cart-drawer" class="fixed inset-0 z-50 hidden">
    <div onclick="toggleCartDrawer(false)" class="absolute inset-0 bg-black/55"></div>
    <div class="absolute right-0 top-0 bottom-0 w-full max-w-md bg-sangra-bg flex flex-col shadow-2xl">
      <div class="px-6 py-5 border-b border-sangra-border flex items-center justify-between">
        <h3 id="cart-title" class="font-serif text-2xl tracking-wide"></h3>
        <button onclick="toggleCartDrawer(false)" class="text-2xl leading-none hover:text-sangra-crimson">&times;</button>
      </div>
      <div id="cart-items" class="flex-1 overflow-y-auto p-6 space-y-5"></div>
      <div id="cart-footer" class="p-6 border-t border-sangra-border bg-white space-y-4"></div>
    </div>
  </div>

  <div id="checkout-modal" class="fixed inset-0 z-[60] hidden flex items-center justify-center p-4">
    <div onclick="toggleCheckoutModal(false)" class="absolute inset-0 bg-black/65 backdrop-blur-xs"></div>
    <div id="checkout-content" class="relative bg-sangra-bg w-full max-w-3xl max-h-[92vh] overflow-y-auto shadow-2xl border border-sangra-border p-6 sm:p-10"></div>
  </div>

  <div id="size-guide-modal" class="fixed inset-0 z-[60] hidden flex items-center justify-center p-4">
    <div onclick="toggleSizeGuide(false)" class="absolute inset-0 bg-black/65"></div>
    <div id="size-guide-body" class="relative bg-white w-full max-w-xl p-6 sm:p-8 shadow-2xl border border-sangra-border"></div>
  </div>

  <script>
    const API_URL = 'https://script.google.com/macros/s/AKfycbwkoaWducRCjO5JKRflr6-v1VYM1rROUho4tVTxcDH4ZIbJTkayIEkNmR0JtVYkjkJq/exec';
    const WHATSAPP_PHONE = '77762516125';

    const SIZE_SPECS = {
      clothing: {
        XS: { c: '82–86', w: '62–66', h: '88–92', noteKZ: 'Қыналған силуэт', noteRU: 'Приталенный силуэт' },
        S:  { c: '86–90', w: '66–70', h: '92–96', noteKZ: 'Стандартты киім өлшемі', noteRU: 'Стандартный размер' },
        M:  { c: '90–96', w: '70–76', h: '96–102', noteKZ: 'Еркін қозғалысқа ыңғайлы', noteRU: 'Комфортная посадка' },
        L:  { c: '96–102', w: '76–82', h: '102–108', noteKZ: 'Кеңірек пішім', noteRU: 'Свободный крой' },
        XL: { c: '102–110', w: '82–90', h: '108–116', noteKZ: 'Үлкен өлшем', noteRU: 'Увеличенный размер' }
      },
      shoes: {
        '36': { cm: '23.0', noteKZ: '36 өлшем (табан 23.0 см)', noteRU: 'Размер 36 (стопа 23.0 см)' },
        '37': { cm: '23.7', noteKZ: '37 өлшем (табан 23.7 см)', noteRU: 'Размер 37 (стопа 23.7 см)' },
        '38': { cm: '24.5', noteKZ: '38 өлшем (табан 24.5 см)', noteRU: 'Размер 38 (стопа 24.5 см)' },
        '39': { cm: '25.2', noteKZ: '39 өлшем (табан 25.2 см)', noteRU: 'Размер 39 (стопа 25.2 см)' },
        '40': { cm: '26.0', noteKZ: '40 өлшем (табан 26.0 см)', noteRU: 'Размер 40 (стопа 26.0 см)' }
      }
    };

    function makeEditorialSVG({ type, subtitle, primary = '#7A0010', bg = '#0D0D0D', accent = '#C0182E' }) {
      const svg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 533"><rect width="400" height="533" fill="${bg}"/><path d="M140 130 L260 130 L285 100 L315 170 L270 250 L248 335 L200 375 L152 335 L130 250 L85 170 L115 100 Z" fill="${primary}" stroke="${accent}" stroke-width="2"/><text x="200" y="55" text-anchor="middle" fill="#EAE4DF" font-family="Georgia,serif" font-size="13" letter-spacing="6">SANGRA</text><text x="200" y="492" text-anchor="middle" fill="#EAE4DF" font-family="Georgia,serif" font-size="11" letter-spacing="3">${(subtitle || '').toUpperCase()}</text></svg>`;
      return 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(svg);
    }

    const FALLBACK_IMG = makeEditorialSVG({ type: 'corset', subtitle: 'SANGRA' });

    function normalizeImgSrc(url) {
      const s = String(url || '').trim();
      if (!s) return FALLBACK_IMG;
      if (s.startsWith('data:image/') || s.startsWith('http://') || s.startsWith('https://')) return s;
      return './' + s.replace(/^\.?\//, '');
    }

    function parseImageList(raw) {
      const text = String(raw || '').trim();
      if (!text) return [FALLBACK_IMG];
      const parts = text.split(/,\s*(?=data:image\/|https?:\/\/)/);
      const list = [];
      for (const part of parts) {
        const piece = part.trim();
        if (!piece) continue;
        if (piece.startsWith('data:image/') || piece.startsWith('http://') || piece.startsWith('https://')) {
          list.push(piece);
        } else {
          piece.split(',').map(x => x.trim()).filter(Boolean).forEach(x => list.push(normalizeImgSrc(x)));
        }
      }
      return list.length ? list : [FALLBACK_IMG];
    }

    function onImgError(img) {
      if (!img || img.dataset.fbDone === '1') return;
      img.dataset.fbDone = '1';
      img.src = FALLBACK_IMG;
    }

    const I18N = {
      kz: {
        navNew: 'Жаңа коллекция', navWomen: 'Әйелдер', navMen: 'Ерлер', navAdmin: 'Әкімшілік',
        searchPlaceholder: 'Атауы, сипаттамасы немесе материалы бойынша іздеу...',
        exploreCollection: 'Коллекцияны көру', newCollection: 'Жаңа коллекция', viewAll: 'Барлығын көру',
        womenCollection: 'Әйелдер топтамасы', menCollection: 'Ерлер топтамасы',
        womenSub: 'Құрылымды корсеттер, мүсінделген иықтар, қызыл барқыт және қара шілтер.',
        menSub: 'Асимметриялық барқыт пішім, тамшылы қызыл моншақтар және батыл силуэттер.',
        catAll: 'Барлығы', catOuterwear: 'Үстіңгі киім', catBags: 'Сөмкелер', catShoes: 'Аяқ киім', catBottoms: 'Астыңғы киім',
        filterPrice: 'Бағасы (₸)', filterSize: 'Өлшемі', resetFilters: 'Тазалау',
        noProducts: 'Таңдалған сүзгілер бойынша тауарлар табылмады.',
        newBadge: 'ЖАҢА', materials: 'Материалдар мен мата', color: 'Түсі', size: 'Өлшемі', sizeGuide: 'Өлшем кестесі',
        addToCart: 'Себетке қосу', selectSizeError: 'Себетке қосу үшін өлшемді таңдаңыз!',
        addedToCart: 'Тауар себетке қосылды', wishlistTitle: 'Таңдаулылар', wishlistEmpty: 'Таңдаулылар тізімі бос.',
        cartTitle: 'Себет', cartEmpty: 'Себетіңіз әзірге бос.', subtotal: 'Жалпы сома', checkoutBtn: 'Тапсырыс беру',
        checkoutTitle: 'Тапсырысты рәсімдеу', fullName: 'Аты-жөні', phone: 'Телефон нөмірі',
        address: 'Қала және жеткізу мекенжайы', payment: 'Төлем тәсілі',
        payCard: 'Банк картасы', payKaspi: 'Kaspi Pay / QR', payCash: 'Қолма-қол',
        notes: 'Түсініктеме', submitOrder: 'WhatsApp-қа жіберу',
        orderSuccessTitle: 'Тапсырысыңыз қабылданды!', orderSuccessText: 'Тапсырыс мәліметтері WhatsApp-қа жіберілді.',
        orderId: 'Тапсырыс нөмірі', continueShopping: 'Дүкенге оралу',
        brandStoryLabel: 'Бренд философиясы', founderLabel: 'Негізін қалаушы — Азат Аида',
        footerAbout: 'Қан бейнесі — өмірдің, күш пен еркіндіктің символына негізделген қазақстандық авторлық сән үйі.',
        footerNav: 'Навигация', footerContact: 'Байланыс', footerRights: 'Барлық құқықтар қорғалған.',
        adminTitle: 'Әкімшілік басқару панелі', adminLoginTitle: 'Әкімші ретінде кіру',
        adminLoginBtn: 'Кіру', adminLogout: 'Шығу',
        adminTabProducts: 'Тауарлар', adminTabCollections: 'Коллекциялар',
        adminTabContent: 'Баннер және логотип', adminTabOrders: 'Тапсырыстар',
        resetDemo: 'Демо деректерді қайтару', addProduct: 'Жаңа тауар қосу',
        saveChanges: 'Өзгерістерді сақтау', edit: 'Өңдеу', delete: 'Өшіру',
        uploadPhotoBtn: 'Құрылғыдан сурет жүктеу', items: 'тауар'
      },
      ru: {
        navNew: 'Новая коллекция', navWomen: 'Женщины', navMen: 'Мужчины', navAdmin: 'Админ-панель',
        searchPlaceholder: 'Поиск по названию, описанию или материалу...',
        exploreCollection: 'Смотреть коллекцию', newCollection: 'Новая коллекция', viewAll: 'Смотреть все',
        womenCollection: 'Женская коллекция', menCollection: 'Мужская коллекция',
        womenSub: 'Структурированные корсеты, скульптурные плечи, алый бархат и черное кружево.',
        menSub: 'Асимметричный бархатный крой, каплевидный бисер и смелые силуэты.',
        catAll: 'Все', catOuterwear: 'Верхняя одежда', catBags: 'Сумки', catShoes: 'Обувь', catBottoms: 'Нижняя одежда',
        filterPrice: 'Цена (₸)', filterSize: 'Размер', resetFilters: 'Сбросить',
        noProducts: 'По выбранным фильтрам товары не найдены.',
        newBadge: 'НОВОЕ', materials: 'Материалы и ткань', color: 'Цвет', size: 'Размер', sizeGuide: 'Таблица размеров',
        addToCart: 'В корзину', selectSizeError: 'Пожалуйста, выберите размер!',
        addedToCart: 'Товар добавлен в корзину', wishlistTitle: 'Избранное', wishlistEmpty: 'Список избранного пуст.',
        cartTitle: 'Корзина', cartEmpty: 'Ваша корзина пока пуста.', subtotal: 'Итого', checkoutBtn: 'Оформить заказ',
        checkoutTitle: 'Оформление заказа', fullName: 'ФИО', phone: 'Телефон',
        address: 'Город и адрес доставки', payment: 'Способ оплаты',
        payCard: 'Банковская карта', payKaspi: 'Kaspi Pay / QR', payCash: 'Наличными',
        notes: 'Комментарий', submitOrder: 'Отправить в WhatsApp',
        orderSuccessTitle: 'Заказ принят!', orderSuccessText: 'Данные заказа открыты в WhatsApp.',
        orderId: 'Номер заказа', continueShopping: 'Вернуться в магазин',
        brandStoryLabel: 'Философия бренда', founderLabel: 'Основатель — Азат Аида',
        footerAbout: 'Казахстанский авторский дом моды, вдохновленный символикой крови, жизни, силы и свободы.',
        footerNav: 'Навигация', footerContact: 'Контакты', footerRights: 'Все права защищены.',
        adminTitle: 'Панель администратора', adminLoginTitle: 'Вход для администратора',
        adminLoginBtn: 'Войти', adminLogout: 'Выйти',
        adminTabProducts: 'Товары', adminTabCollections: 'Коллекции',
        adminTabContent: 'Баннер и логотип', adminTabOrders: 'Заказы',
        resetDemo: 'Сбросить демо', addProduct: 'Добавить товар',
        saveChanges: 'Сохранить изменения', edit: 'Изменить', delete: 'Удалить',
        uploadPhotoBtn: 'Загрузить фото с устройства', items: 'товар(ов)'
      }
    };

    const DEFAULT_SITE_CONTENT = {
      logoText: 'SANGRA', logoImage: '',
      heroImage: makeEditorialSVG({ type: 'corset', subtitle: 'BLOOD OF FREEDOM' }),
      heroTitleKZ: 'SANGRA — BLOOD OF FREEDOM', heroTitleRU: 'SANGRA — BLOOD OF FREEDOM',
      heroSubtitleKZ: 'Азат Аида — Қан бейнесі, өмір, күш пен еркіндіктің символы.',
      heroSubtitleRU: 'Азат Аида — Образ крови как символ жизни, силы и свободы.',
      womenBanner: makeEditorialSVG({ type: 'velvetDress', subtitle: "WOMEN'S COLLECTION", primary: '#5E0713', accent: '#A81529' }),
      menBanner: makeEditorialSVG({ type: 'asymJacket', subtitle: "MEN'S COLLECTION", primary: '#7A0010', accent: '#C0182E' }),
      storyTitleKZ: 'SANGRA — ерекшеленуден қорықпайтындар үшін',
      storyTitleRU: 'SANGRA — для тех, кто не боится выделяться',
      storyBodyKZ: 'Азат Аида негізін қалаған SANGRA сән брендінің тұжырымдамасы қан бейнесімен байланысты — ол өмірдің, күш пен еркіндіктің символы.',
      storyBodyRU: 'Концепция бренда SANGRA, основанного Азат Аидой, связана с образом крови — символом жизни, силы и свободы.'
    };

    const DEFAULT_COLLECTIONS = [
      { id: 'fw26', nameKZ: 'BLOOD OF FREEDOM 2026', nameRU: 'BLOOD OF FREEDOM 2026', season: '2026' },
      { id: 'nocturne', nameKZ: 'Velvet Nocturne', nameRU: 'Velvet Nocturne', season: 'Archive' }
    ];

    const DEFAULT_PRODUCTS = [
      {
        id: 'p1', gender: 'women', category: 'outerwear', isNew: true, price: 295000,
        nameKZ: 'Dripping Crimson Corset Jacket', nameRU: 'Dripping Crimson Corset Jacket',
        descKZ: 'Желбіреген биік жағасы, тамшылы қызыл моншақтармен кестеленген корсеті бар сәндік жакет.',
        descRU: 'Драматичный жакет с высоким воланом и вышивкой в виде капель алого бисера.',
        materialsKZ: '100% жібек барқыт, қолдан тігілген моншақтар', materialsRU: '100% шелковый бархат, ручная расшивка бисером',
        sizes: ['XS', 'S', 'M', 'L'], colors: ['Crimson', 'Ivory'],
        images: [makeEditorialSVG({ type: 'corset', subtitle: 'DRIPPING CRIMSON CORSET' })]
      },
      {
        id: 'p2', gender: 'women', category: 'shoes', isNew: true, price: 175000,
        nameKZ: 'Crimson Pointed Lace-Up Heels', nameRU: 'Crimson Pointed Lace-Up Heels',
        descKZ: 'Үшкір тұмсықты, жіңішке өкшелі және баулы қою қызыл туфли.',
        descRU: 'Остроносые туфли глубокого красного цвета на тонком каблуке с акцентной шнуровкой.',
        materialsKZ: '100% табиғи былғары және барқыт', materialsRU: '100% натуральная кожа и бархат',
        sizes: ['36', '37', '38', '39', '40'], colors: ['Crimson', 'Burgundy'],
        images: [makeEditorialSVG({ type: 'heels', subtitle: 'CRIMSON LACE-UP HEELS' })]
      }
    ];

    const loadLS = (k, d) => { try { const v = localStorage.getItem('sangra_' + k); return v ? JSON.parse(v) : d; } catch { return d; } };
    const saveLS = (k, v) => { try { localStorage.setItem('sangra_' + k, JSON.stringify(v)); } catch {} };

    const state = {
      lang: loadLS('lang', 'kz'),
      view: 'home',
      catalogMode: 'new',
      activeProductId: null,
      editingProductId: null,
      adminTab: 'products',
      products: loadLS('products', DEFAULT_PRODUCTS),
      collections: loadLS('collections', DEFAULT_COLLECTIONS),
      cart: loadLS('cart', []),
      wishlist: loadLS('wishlist', []),
      orders: loadLS('orders', []),
      siteContent: loadLS('siteContent', DEFAULT_SITE_CONTENT),
      adminAuthed: sessionStorage.getItem('sangra_admin') === '1',
      filters: { category: 'all', maxPrice: 400000, size: '' }
    };

    const t = k => (I18N[state.lang] && I18N[state.lang][k]) || k;
    const formatPrice = n => Number(n || 0).toLocaleString('ru-RU') + ' ₸';

    function showToast(msg, isErr = false) {
      const box = document.getElementById('toast-container');
      const el = document.createElement('div');
      el.className = `px-5 py-3 text-xs tracking-wider text-white shadow-lg ${isErr ? 'bg-sangra-crimson' : 'bg-sangra-obsidian'}`;
      el.textContent = msg;
      box.appendChild(el);
      setTimeout(() => el.remove(), 2600);
    }

    async function syncFromSheet() {
      try {
        const res = await fetch(API_URL, { method: 'GET' });
        const data = await res.json();
        if (data && Array.isArray(data.products) && data.products.length) {
          const existingMap = new Map(state.products.map(x => [String(x.id), x]));
          state.products = data.products.map(p => {
            const old = existingMap.get(String(p.id)) || {};
            const rawCat = String(p.category || '');
            const catPart = (rawCat.split('/')[1] || rawCat || 'outerwear').trim().toLowerCase();
            const parsedImgs = p.image ? parseImageList(p.image) : ((old.images && old.images.length) ? old.images : [FALLBACK_IMG]);
            return {
              id: String(p.id),
              gender: rawCat.toLowerCase().includes('men') ? 'men' : 'women',
              category: catPart,
              isNew: true,
              price: Number(p.price || 0),
              nameKZ: p.name_kz || old.nameKZ || p.name_ru || p.id,
              nameRU: p.name_ru || old.nameRU || p.name_kz || p.id,
              descKZ: p.desc_kz || p.desc || old.descKZ || '',
              descRU: p.desc_ru || p.desc || old.descRU || '',
              materialsKZ: p.materials_kz || old.materialsKZ || '',
              materialsRU: p.materials_ru || old.materialsRU || '',
              sizes: (p.sizes || 'XS, S, M, L').split(',').map(s => s.trim()).filter(Boolean),
              colors: ['Crimson', 'Black'],
              images: parsedImgs
            };
          });
          saveLS('products', state.products);
          renderAll();
        }
      } catch (e) {
        console.warn('Sheet sync skipped:', e.message);
      }
    }

    function setLang(l) { state.lang = l; saveLS('lang', l); renderAll(); }
    function navigate(view, opts = {}) {
      state.view = view;
      if (opts.mode) { state.catalogMode = opts.mode; state.filters = { category: 'all', maxPrice: 400000, size: '' }; }
      if (opts.productId) state.activeProductId = opts.productId;
      window.scrollTo({ top: 0, behavior: 'smooth' });
      renderAll();
    }

    function toggleMobileMenu(show) { document.getElementById('mobile-menu').classList.toggle('hidden', !show); }
    function toggleSearchOverlay(show) {
      document.getElementById('search-overlay').classList.toggle('hidden', !show);
      if (show) { document.getElementById('global-search-input').placeholder = t('searchPlaceholder'); handleGlobalSearch(''); }
    }
    function handleGlobalSearch(q) {
      const box = document.getElementById('global-search-results');
      const term = (q || '').trim().toLowerCase();
      const found = state.products.filter(p => (p.nameKZ + ' ' + p.nameRU + ' ' + p.descKZ + ' ' + p.descRU).toLowerCase().includes(term));
      box.innerHTML = found.slice(0, 8).map(productCardHTML).join('') || `<p class="col-span-full text-sm text-sangra-muted py-6">${t('noProducts')}</p>`;
    }

    function toggleWishlist(id, e) {
      if (e) e.stopPropagation();
      const idx = state.wishlist.indexOf(id);
      if (idx >= 0) state.wishlist.splice(idx, 1); else state.wishlist.push(id);
      saveLS('wishlist', state.wishlist);
      renderAll();
    }
    function toggleWishlistDrawer(show) {
      document.getElementById('wishlist-drawer').classList.toggle('hidden', !show);
      if (show) {
        document.getElementById('wishlist-title').textContent = t('wishlistTitle');
        const list = state.products.filter(p => state.wishlist.includes(p.id));
        document.getElementById('wishlist-items').innerHTML = list.length ? list.map(productCardHTML).join('') : `<p class="text-sm text-sangra-muted text-center py-12">${t('wishlistEmpty')}</p>`;
      }
    }

    function addToCart(productId, size, color = 'Crimson', qty = 1) {
      if (!size) { showToast(t('selectSizeError'), true); return; }
      const existing = state.cart.find(i => i.productId === productId && i.size === size && i.color === color);
      if (existing) existing.qty += Number(qty || 1);
      else state.cart.push({ productId, size, color, qty: Number(qty || 1) });
      saveLS('cart', state.cart);
      renderChrome();
      showToast(t('addedToCart'));
    }
    function removeCartItem(i) { state.cart.splice(i, 1); saveLS('cart', state.cart); renderChrome(); renderCartDrawer(); }
    function toggleCartDrawer(show) { document.getElementById('cart-drawer').classList.toggle('hidden', !show); if (show) renderCartDrawer(); }
    function renderCartDrawer() {
      document.getElementById('cart-title').textContent = t('cartTitle');
      const subtotal = state.cart.reduce((s, item) => {
        const p = state.products.find(x => x.id === item.productId);
        return s + (p ? p.price * item.qty : 0);
      }, 0);
      document.getElementById('cart-items').innerHTML = state.cart.length
        ? state.cart.map((item, idx) => {
            const p = state.products.find(x => x.id === item.productId);
            if (!p) return '';
            return `<div class="flex gap-4 border-b border-sangra-border pb-4">
              <img src="${normalizeImgSrc(p.images[0])}" onerror="onImgError(this)" class="w-20 h-24 object-cover bg-sangra-obsidian" />
              <div class="flex-1 flex flex-col justify-between">
                <div><h4 class="text-sm font-medium">${state.lang === 'kz' ? p.nameKZ : p.nameRU}</h4><p class="text-xs text-sangra-muted">${t('size')}: ${item.size} × ${item.qty}</p></div>
                <div class="flex justify-between items-center"><span class="text-sm font-medium">${formatPrice(p.price * item.qty)}</span><button onclick="removeCartItem(${idx})" class="text-xs text-sangra-crimson hover:underline">${t('delete')}</button></div>
              </div>
            </div>`;
          }).join('')
        : `<p class="text-sm text-sangra-muted text-center py-12">${t('cartEmpty')}</p>`;
      document.getElementById('cart-footer').innerHTML = state.cart.length
        ? `<div class="flex justify-between items-center text-sm"><span class="uppercase tracking-[0.14em] text-sangra-muted text-xs">${t('subtotal')}</span><span class="font-serif text-2xl font-semibold">${formatPrice(subtotal)}</span></div>
           <button onclick="toggleCartDrawer(false);toggleCheckoutModal(true)" class="w-full py-3.5 bg-sangra-obsidian text-white text-xs uppercase tracking-[0.2em] hover:bg-sangra-crimson transition">${t('checkoutBtn')}</button>`
        : '';
    }

    function toggleSizeGuide(show, productId = null) {
      const modal = document.getElementById('size-guide-modal');
      modal.classList.toggle('hidden', !show);
      if (!show) return;

      const p = state.products.find(x => x.id === (productId || state.activeProductId));
      const sizes = (p && p.sizes && p.sizes.length) ? p.sizes : ['XS', 'S', 'M', 'L'];
      const titleName = p ? (state.lang === 'kz' ? p.nameKZ : p.nameRU) : '';
      const isShoes = p?.category === 'shoes' || sizes.some(s => /^\d{2}$/.test(s));
      const isOneSize = sizes.length === 1 && /one\s*size/i.test(sizes[0]);

      let rowsHtml = '';
      if (isOneSize) {
        rowsHtml = `<p class="text-sm text-sangra-muted">${state.lang === 'kz' ? 'Бұл бұйым әмбебап (ONE SIZE) өлшемде тігілген.' : 'Данная модель представлена в универсальном размере (ONE SIZE).'}</p>`;
      } else if (isShoes) {
        rowsHtml = `
          <table class="w-full text-xs sm:text-sm text-left border-collapse">
            <thead><tr class="border-b border-sangra-obsidian uppercase tracking-wider text-[11px]"><th class="py-2">${t('size')}</th><th class="py-2">CM</th><th class="py-2">${state.lang === 'kz' ? 'Сипаттама' : 'Примечание'}</th></tr></thead>
            <tbody class="divide-y divide-sangra-border">
              ${sizes.map(sz => {
                const info = SIZE_SPECS.shoes[sz] || { cm: '—', noteKZ: 'Аяқ киім өлшемі', noteRU: 'Размер обуви' };
                return `<tr><td class="py-2.5 font-medium">${sz}</td><td>${info.cm} см</td><td>${state.lang === 'kz' ? info.noteKZ : info.noteRU}</td></tr>`;
              }).join('')}
            </tbody>
          </table>`;
      } else {
        rowsHtml = `
          <table class="w-full text-xs sm:text-sm text-left border-collapse">
            <thead><tr class="border-b border-sangra-obsidian uppercase tracking-wider text-[11px]"><th class="py-2">${t('size')}</th><th class="py-2">Chest</th><th class="py-2">Waist</th><th class="py-2">Hips</th></tr></thead>
            <tbody class="divide-y divide-sangra-border">
              ${sizes.map(sz => {
                const info = SIZE_SPECS.clothing[sz] || { c: '—', w: '—', h: '—', noteKZ: '', noteRU: '' };
                return `<tr><td class="py-2.5 font-medium">${sz}</td><td>${info.c}</td><td>${info.w}</td><td>${info.h}</td></tr>`;
              }).join('')}
            </tbody>
          </table>`;
      }

      document.getElementById('size-guide-body').innerHTML = `
        <div class="flex items-center justify-between border-b border-sangra-border pb-4 mb-5">
          <div>
            <h3 class="font-serif text-2xl">${t('sizeGuide')}</h3>
            ${titleName ? `<p class="text-xs text-sangra-crimson mt-1">${titleName}</p>` : ''}
          </div>
          <button onclick="toggleSizeGuide(false)" class="text-2xl leading-none">&times;</button>
        </div>
        ${rowsHtml}`;
    }

    function toggleCheckoutModal(show) { document.getElementById('checkout-modal').classList.toggle('hidden', !show); if (show) renderCheckoutForm(); }
    function renderCheckoutForm() {
      const subtotal = state.cart.reduce((s, item) => {
        const p = state.products.find(x => x.id === item.productId);
        return s + (p ? p.price * item.qty : 0);
      }, 0);
      document.getElementById('checkout-content').innerHTML = `
        <div class="flex items-center justify-between border-b border-sangra-border pb-4 mb-6">
          <h2 class="font-serif text-3xl">${t('checkoutTitle')}</h2>
          <button onclick="toggleCheckoutModal(false)" class="text-2xl hover:text-sangra-crimson">&times;</button>
        </div>
        <form onsubmit="submitOrder(event)" class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <div class="space-y-4">
            <div><label class="block text-[11px] uppercase tracking-wider mb-1">${t('fullName')} *</label><input name="name" required class="luxury-input" /></div>
            <div><label class="block text-[11px] uppercase tracking-wider mb-1">${t('phone')} *</label><input name="phone" required placeholder="+7 (7__) ___-__-__" class="luxury-input" /></div>
            <div><label class="block text-[11px] uppercase tracking-wider mb-1">${t('address')} *</label><input name="address" required class="luxury-input" /></div>
            <div><label class="block text-[11px] uppercase tracking-wider mb-1">${t('payment')}</label><select name="payment" class="luxury-input"><option value="Kaspi">${t('payKaspi')}</option><option value="Card">${t('payCard')}</option><option value="Cash">${t('payCash')}</option></select></div>
            <div><label class="block text-[11px] uppercase tracking-wider mb-1">${t('notes')}</label><textarea name="notes" rows="2" class="luxury-input"></textarea></div>
          </div>
          <div class="bg-white border border-sangra-border p-5 flex flex-col justify-between">
            <div>
              <h4 class="text-xs uppercase tracking-[0.18em] border-b border-sangra-border pb-3 mb-4">${t('cartTitle')} (${state.cart.reduce((a,b)=>a+b.qty,0)})</h4>
              <div class="space-y-3 max-h-56 overflow-y-auto">${state.cart.map(i => { const p = state.products.find(x => x.id === i.productId); return p ? `<div class="flex justify-between text-xs"><span>${state.lang==='kz'?p.nameKZ:p.nameRU} (${i.size}) ×${i.qty}</span><span class="font-medium">${formatPrice(p.price*i.qty)}</span></div>` : ''; }).join('')}</div>
            </div>
            <div class="border-t border-sangra-border pt-4 mt-6 space-y-4">
              <div class="flex justify-between items-center"><span class="text-xs uppercase tracking-wider text-sangra-muted">${t('subtotal')}</span><span class="font-serif text-2xl font-semibold">${formatPrice(subtotal)}</span></div>
              <button type="submit" class="w-full py-3.5 bg-sangra-crimson text-white text-xs uppercase tracking-[0.2em] hover:bg-sangra-obsidian transition">${t('submitOrder')}</button>
            </div>
          </div>
        </form>`;
    }

    function consumeOrderedSizesOnly(cartItems) {
      cartItems.forEach(item => {
        const prod = state.products.find(p => p.id === item.productId);
        if (!prod || !Array.isArray(prod.sizes)) return;
        const idx = prod.sizes.indexOf(item.size);
        if (idx !== -1) {
          prod.sizes.splice(idx, 1);
        }
      });
      saveLS('products', state.products);
    }

    function submitOrder(e) {
      e.preventDefault();
      const fd = new FormData(e.target);
      const orderId = 'SG-' + Math.floor(100000 + Math.random() * 900000);
      const total = state.cart.reduce((s, item) => { const p = state.products.find(x => x.id === item.productId); return s + (p ? p.price * item.qty : 0); }, 0);
      const items = state.cart.map(i => { const p = state.products.find(x => x.id === i.productId); return { productId: i.productId, name: p ? (p.nameKZ || p.nameRU) : i.productId, size: i.size, qty: i.qty }; });
      state.orders.unshift({ id: orderId, date: new Date().toLocaleString(), customer: fd.get('name'), phone: fd.get('phone'), address: fd.get('address'), payment: fd.get('payment'), notes: fd.get('notes'), total, status: 'New', items });
      saveLS('orders', state.orders);

      consumeOrderedSizesOnly(items);

      const lines = items.map((c, idx) => `${idx + 1}. ${c.name} | Өлшем: ${c.size} | ×${c.qty}`);
      const msg = [`Сәлеметсіз бе, SANGRA! Жаңа тапсырыс (${orderId}):`, '', ...lines, '', `Жалпы: ${formatPrice(total)}`, `Клиент: ${fd.get('name')}`, `Телефон: ${fd.get('phone')}`, `Мекенжай: ${fd.get('address')}`, `Төлем: ${fd.get('payment')}`, `Түсініктеме: ${fd.get('notes') || '-'}`].join('\n');
      window.open(`https://wa.me/${WHATSAPP_PHONE}?text=${encodeURIComponent(msg)}`, '_blank');

      state.cart = []; saveLS('cart', state.cart); renderAll();
      document.getElementById('checkout-content').innerHTML = `<div class="text-center py-10 space-y-4"><div class="w-12 h-12 mx-auto rounded-full bg-sangra-crimson text-white flex items-center justify-center text-xl">✓</div><h2 class="font-serif text-3xl">${t('orderSuccessTitle')}</h2><p class="text-sm text-sangra-muted max-w-md mx-auto">${t('orderSuccessText')}</p><p class="text-xs uppercase tracking-[0.2em] bg-white border border-sangra-border inline-block px-5 py-2.5">${t('orderId')}: <strong class="text-sangra-crimson">${orderId}</strong></p><div class="pt-4"><button onclick="toggleCheckoutModal(false);navigate('home')" class="px-8 py-3 bg-sangra-obsidian text-white text-xs uppercase tracking-[0.2em] hover:bg-sangra-crimson transition">${t('continueShopping')}</button></div></div>`;
    }

    function productCardHTML(p) {
      const liked = state.wishlist.includes(p.id);
      const name = state.lang === 'kz' ? p.nameKZ : p.nameRU;
      const img1 = normalizeImgSrc(p.images && p.images[0]);
      const img2 = normalizeImgSrc((p.images && p.images[1]) || img1);
      return `
        <article onclick="navigate('product',{productId:'${p.id}'})" class="product-card group cursor-pointer flex flex-col">
          <div class="relative aspect-[3/4] overflow-hidden bg-sangra-obsidian mb-3">
            <img src="${img1}" onerror="onImgError(this)" alt="${name}" class="img-primary w-full h-full object-cover transition duration-500" />
            <img src="${img2}" onerror="onImgError(this)" alt="${name}" class="img-secondary absolute inset-0 w-full h-full object-cover opacity-0 transition duration-700" />
            ${p.isNew ? `<span class="absolute top-3 left-3 bg-sangra-crimson text-white text-[9px] uppercase tracking-[0.18em] px-2.5 py-1">${t('newBadge')}</span>` : ''}
            <button onclick="toggleWishlist('${p.id}', event)" class="absolute top-3 right-3 w-8 h-8 rounded-full bg-white/90 hover:bg-white flex items-center justify-center transition shadow-xs" aria-label="Wishlist"><svg width="14" height="14" viewBox="0 0 24 24" fill="${liked ? '#7A0A18' : 'none'}" stroke="${liked ? '#7A0A18' : '#121010'}" stroke-width="1.7"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"/></svg></button>
          </div>
          <h3 class="text-sm font-medium group-hover:text-sangra-crimson transition truncate">${name}</h3>
          <p class="text-xs text-sangra-muted mt-0.5">${formatPrice(p.price)}</p>
        </article>`;
    }

    function renderHome() {
      const sc = state.siteContent;
      const featuredItems = state.products.slice(0, 4);
      return `
        <div class="animate-fade">
          <section class="relative w-full h-[78vh] min-h-[520px] max-h-[820px] overflow-hidden bg-sangra-obsidian">
            <img src="${normalizeImgSrc(sc.heroImage)}" onerror="onImgError(this)" class="w-full h-full object-cover opacity-90" alt="SANGRA Hero" />
            <div class="absolute inset-0 bg-gradient-to-t from-sangra-obsidian via-sangra-obsidian/35 to-transparent"></div>
            <div class="absolute inset-0 flex flex-col items-center justify-end text-center text-white px-6 pb-16 sm:pb-24">
              <p class="text-[11px] uppercase tracking-[0.35em] text-white bg-sangra-crimson px-4 py-1 mb-5 font-medium">${sc.logoText || 'SANGRA'} · FW 26/27</p>
              <h1 class="font-serif text-4xl sm:text-6xl lg:text-7xl tracking-[0.08em] font-medium max-w-4xl leading-[1.08]">${state.lang === 'kz' ? sc.heroTitleKZ : sc.heroTitleRU}</h1>
              <p class="text-sm sm:text-base text-white/85 max-w-xl mt-4 font-light">${state.lang === 'kz' ? sc.heroSubtitleKZ : sc.heroSubtitleRU}</p>
              <button onclick="navigate('catalog',{mode:'new'})" class="mt-8 px-10 py-3.5 bg-white text-sangra-obsidian text-xs uppercase tracking-[0.22em] hover:bg-sangra-crimson hover:text-white transition duration-300">${t('exploreCollection')}</button>
            </div>
          </section>

          <div class="border-b border-sangra-border bg-white">
            <div class="max-w-[1440px] mx-auto px-4 sm:px-8 py-3.5 flex flex-wrap items-center justify-center gap-6 sm:gap-10 text-[11px] uppercase tracking-[0.2em]">
              <button onclick="navigate('catalog',{mode:'new'})" class="hover:text-sangra-crimson transition">${t('navNew')}</button>
              <button onclick="navigate('catalog',{mode:'women'})" class="hover:text-sangra-crimson transition">${t('navWomen')}</button>
              <button onclick="navigate('catalog',{mode:'men'})" class="hover:text-sangra-crimson transition">${t('navMen')}</button>
              <button onclick="toggleCartDrawer(true)" class="hover:text-sangra-crimson transition">${t('cartTitle')}</button>
              <a href="https://wa.me/${WHATSAPP_PHONE}" target="_blank" class="text-sangra-crimson hover:underline">WhatsApp</a>
            </div>
          </div>

          <section class="max-w-[1440px] mx-auto px-4 sm:px-8 pt-20">
            <div class="flex flex-col sm:flex-row sm:items-end justify-between border-b border-sangra-border pb-4 mb-8 gap-3">
              <div><span class="text-[10px] uppercase tracking-[0.25em] text-sangra-crimson">${t('newBadge')} · FW 26/27</span><button onclick="navigate('catalog',{mode:'new'})" class="block font-serif text-3xl sm:text-4xl hover:text-sangra-crimson transition mt-1">${t('newCollection')}</button></div>
              <button onclick="navigate('catalog',{mode:'new'})" class="text-xs uppercase tracking-[0.2em] border-b border-sangra-obsidian pb-0.5 hover:text-sangra-crimson hover:border-sangra-crimson transition self-start sm:self-auto">${t('viewAll')} →</button>
            </div>
            <div class="grid grid-cols-2 lg:grid-cols-4 gap-5 sm:gap-7">${featuredItems.map(productCardHTML).join('')}</div>
          </section>

          <section class="max-w-[1440px] mx-auto px-4 sm:px-8 pt-20">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6 sm:gap-8">
              <div onclick="navigate('catalog',{mode:'women'})" class="group relative aspect-[4/5] overflow-hidden cursor-pointer bg-sangra-obsidian"><img src="${normalizeImgSrc(sc.womenBanner)}" onerror="onImgError(this)" class="w-full h-full object-cover opacity-90 group-hover:scale-105 transition duration-700" /><div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/15 to-transparent"></div><div class="absolute bottom-8 left-8 right-8 text-white"><h2 class="font-serif text-3xl sm:text-5xl tracking-wide">${t('womenCollection')}</h2><p class="text-xs sm:text-sm text-white/80 mt-2 max-w-sm">${t('womenSub')}</p><span class="inline-block mt-5 text-[11px] uppercase tracking-[0.22em] border-b border-white pb-1">${t('viewAll')}</span></div></div>
              <div onclick="navigate('catalog',{mode:'men'})" class="group relative aspect-[4/5] overflow-hidden cursor-pointer bg-sangra-obsidian"><img src="${normalizeImgSrc(sc.menBanner)}" onerror="onImgError(this)" class="w-full h-full object-cover opacity-90 group-hover:scale-105 transition duration-700" /><div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/15 to-transparent"></div><div class="absolute bottom-8 left-8 right-8 text-white"><h2 class="font-serif text-3xl sm:text-5xl tracking-wide">${t('menCollection')}</h2><p class="text-xs sm:text-sm text-white/80 mt-2 max-w-sm">${t('menSub')}</p><span class="inline-block mt-5 text-[11px] uppercase tracking-[0.22em] border-b border-white pb-1">${t('viewAll')}</span></div></div>
            </div>
          </section>

          <section class="max-w-4xl mx-auto px-6 pt-24 text-center">
            <div class="w-px h-12 bg-sangra-crimson mx-auto mb-6"></div>
            <p class="text-[11px] uppercase tracking-[0.3em] text-sangra-crimson mb-3">${t('brandStoryLabel')}</p>
            <h2 class="font-serif text-3xl sm:text-5xl leading-tight mb-6">${state.lang === 'kz' ? sc.storyTitleKZ : sc.storyTitleRU}</h2>
            <p class="text-sm sm:text-base text-sangra-muted leading-relaxed font-light">${state.lang === 'kz' ? sc.storyBodyKZ : sc.storyBodyRU}</p>
            <p class="text-xs uppercase tracking-[0.24em] mt-8 font-medium">${t('founderLabel')}</p>
          </section>
        </div>`;
    }

    function applyCatalogFilter(key, val) { state.filters[key] = val; renderAll(); }
    function renderCatalog() {
      let list = state.catalogMode === 'new' ? state.products : state.products.filter(p => p.gender === state.catalogMode);
      if (state.filters.category !== 'all') list = list.filter(p => p.category === state.filters.category);
      if (state.filters.size) list = list.filter(p => (p.sizes || []).includes(state.filters.size));
      list = list.filter(p => Number(p.price || 0) <= Number(state.filters.maxPrice || 400000));
      const title = state.catalogMode === 'women' ? t('womenCollection') : state.catalogMode === 'men' ? t('menCollection') : t('newCollection');
      const cats = [['all', t('catAll')], ['outerwear', t('catOuterwear')], ['bags', t('catBags')], ['shoes', t('catShoes')], ['bottoms', t('catBottoms')]];
      return `
        <div class="max-w-[1440px] mx-auto px-4 sm:px-8 pt-12 animate-fade">
          <div class="flex flex-wrap items-end justify-between border-b border-sangra-border pb-4 mb-6 gap-4">
            <h1 class="font-serif text-4xl">${title}</h1>
            <span class="text-xs uppercase tracking-wider text-sangra-muted">${list.length} ${t('items')}</span>
          </div>
          <div class="flex flex-wrap items-center justify-between gap-4 bg-white border border-sangra-border p-4 mb-8">
            <div class="flex flex-wrap gap-2">${cats.map(([id, lbl]) => `<button onclick="applyCatalogFilter('category','${id}')" class="px-3.5 py-1.5 text-xs uppercase tracking-wider border ${state.filters.category===id?'bg-sangra-obsidian text-white border-sangra-obsidian':'border-sangra-border hover:border-sangra-obsidian'}">${lbl}</button>`).join('')}</div>
            <div class="flex flex-wrap items-center gap-4 text-xs">
              <label class="flex items-center gap-2">${t('filterPrice')}: <strong>${formatPrice(state.filters.maxPrice)}</strong><input type="range" min="50000" max="400000" step="10000" value="${state.filters.maxPrice}" oninput="applyCatalogFilter('maxPrice', this.value)" class="accent-sangra-crimson" /></label>
              <select onchange="applyCatalogFilter('size', this.value)" class="luxury-input py-1.5 text-xs w-auto"><option value="">${t('filterSize')}</option>${['XS','S','M','L','XL','36','37','38','39','40','ONE SIZE'].map(s => `<option value="${s}" ${state.filters.size===s?'selected':''}>${s}</option>`).join('')}</select>
              <button onclick="state.filters={category:'all',maxPrice:400000,size:''};renderAll()" class="underline text-sangra-crimson">${t('resetFilters')}</button>
            </div>
          </div>
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-5 sm:gap-7">${list.length ? list.map(productCardHTML).join('') : `<p class="col-span-full text-center text-sm text-sangra-muted py-12">${t('noProducts')}</p>`}</div>
        </div>`;
    }

    function pickDetailSizeBtn(btn, sz) {
      const sel = document.getElementById('detail-size');
      if (sel) sel.value = sz;
      document.querySelectorAll('.detail-size-chip').forEach(el => {
        el.className = 'detail-size-chip px-3.5 py-2 text-xs uppercase tracking-wider border border-sangra-border hover:border-sangra-obsidian transition';
      });
      btn.className = 'detail-size-chip px-3.5 py-2 text-xs uppercase tracking-wider border bg-sangra-obsidian text-white border-sangra-obsidian transition';
    }

    function renderProductDetail() {
      const p = state.products.find(x => x.id === state.activeProductId);
      if (!p) return renderHome();
      const name = state.lang === 'kz' ? p.nameKZ : p.nameRU;
      const desc = state.lang === 'kz' ? p.descKZ : p.descRU;
      const mats = state.lang === 'kz' ? p.materialsKZ : p.materialsRU;
      const sizes = p.sizes && p.sizes.length ? p.sizes : ['XS', 'S', 'M', 'L'];
      const firstSize = sizes[0];
      return `
        <div class="max-w-6xl mx-auto px-4 sm:px-8 pt-12 animate-fade">
          <button onclick="navigate('catalog',{mode:'new'})" class="text-xs uppercase tracking-[0.18em] mb-6 hover:text-sangra-crimson">← ${t('viewAll')}</button>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-10">
            <div class="aspect-[3/4] bg-sangra-obsidian overflow-hidden"><img src="${normalizeImgSrc(p.images[0])}" onerror="onImgError(this)" class="w-full h-full object-cover" /></div>
            <div class="flex flex-col justify-center space-y-5">
              <h1 class="font-serif text-4xl">${name}</h1>
              <p class="font-serif text-2xl text-sangra-crimson">${formatPrice(p.price)}</p>
              <p class="text-sm text-sangra-muted leading-relaxed">${desc}</p>
              ${mats ? `<p class="text-xs text-sangra-muted"><strong class="text-sangra-ink uppercase tracking-wider">${t('materials')}:</strong> ${mats}</p>` : ''}
              <div>
                <div class="flex justify-between items-center max-w-sm mb-2">
                  <label class="text-xs uppercase tracking-wider">${t('size')}</label>
                  <button type="button" onclick="toggleSizeGuide(true, '${p.id}')" class="text-[11px] underline text-sangra-crimson">${t('sizeGuide')}</button>
                </div>
                <div class="flex flex-wrap gap-2 max-w-sm">
                  ${sizes.map((s, idx) => `<button type="button" onclick="pickDetailSizeBtn(this, '${s}')" class="detail-size-chip px-3.5 py-2 text-xs uppercase tracking-wider border ${idx === 0 ? 'bg-sangra-obsidian text-white border-sangra-obsidian' : 'border-sangra-border hover:border-sangra-obsidian'} transition">${s}</button>`).join('')}
                </div>
                <select id="detail-size" class="hidden">${sizes.map(s => `<option value="${s}">${s}</option>`).join('')}</select>
              </div>
              <div class="flex flex-wrap gap-3 pt-2">
                <button onclick="addToCart('${p.id}', document.getElementById('detail-size').value || '${firstSize}', 'Crimson', 1)" class="px-10 py-3.5 bg-sangra-obsidian text-white text-xs uppercase tracking-[0.2em] hover:bg-sangra-crimson transition">${t('addToCart')}</button>
                <button onclick="addToCart('${p.id}', document.getElementById('detail-size').value || '${firstSize}', 'Crimson', 1);toggleCheckoutModal(true)" class="px-8 py-3.5 bg-sangra-crimson text-white text-xs uppercase tracking-[0.2em] hover:bg-sangra-obsidian transition">${t('submitOrder')}</button>
              </div>
            </div>
          </div>
        </div>`;
    }

    function readFileAsDataUrl(file) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onload = () => resolve(reader.result);
        reader.onerror = () => reject(new Error('Оқу қатесі'));
        reader.readAsDataURL(file);
      });
    }

    async function handleLocalImageUpload(input, targetId) {
      const files = Array.from(input.files || []);
      const target = document.getElementById(targetId);
      if (!files.length || !target) return;

      try {
        const list = [];
        for (const f of files) {
          list.push(await readFileAsDataUrl(f));
        }
        target.value = input.multiple && target.value.trim()
          ? target.value.trim() + ', ' + list.join(', ')
          : list.join(', ');
        showToast(`${t('uploadPhotoBtn')} (${files.length})`);
      } catch (e) {
        showToast('Сурет оқылмады', true);
      } finally {
        input.value = '';
      }
    }

    function handleAdminLogin(e) {
      e.preventDefault();
      const fd = new FormData(e.target);
      if (fd.get('user') === 'admin' && fd.get('pass') === 'sangra2026') {
        state.adminAuthed = true; sessionStorage.setItem('sangra_admin', '1'); renderAll();
      } else { showToast('Қате логин немесе құпиясөз', true); }
    }
    function adminLogout() { state.adminAuthed = false; sessionStorage.removeItem('sangra_admin'); renderAll(); }
    function resetDemoData() {
      state.products = [...DEFAULT_PRODUCTS];
      state.siteContent = { ...DEFAULT_SITE_CONTENT };
      state.collections = [...DEFAULT_COLLECTIONS];
      saveLS('products', state.products); saveLS('siteContent', state.siteContent); saveLS('collections', state.collections);
      renderAll(); showToast(t('resetDemo'));
    }

    async function saveProductAdmin(e) {
      e.preventDefault();
      const fd = new FormData(e.target);
      const id = (fd.get('id') || '').trim() || ('sg_' + Date.now());
      const rawImgs = (fd.get('images') || '').trim();
      const imgs = parseImageList(rawImgs);

      const obj = {
        id,
        gender: fd.get('gender') || 'women',
        category: fd.get('category') || 'outerwear',
        isNew: Boolean(fd.get('isNew')),
        price: Number(fd.get('price') || 0),
        nameKZ: (fd.get('nameKZ') || '').trim(),
        nameRU: (fd.get('nameRU') || '').trim(),
        descKZ: (fd.get('descKZ') || '').trim(),
        descRU: (fd.get('descRU') || '').trim(),
        materialsKZ: (fd.get('materialsKZ') || '').trim(),
        materialsRU: (fd.get('materialsRU') || '').trim(),
        sizes: (fd.get('sizes') || 'XS, S, M, L').split(',').map(s => s.trim()).filter(Boolean),
        colors: ['Crimson', 'Black'],
        images: imgs.length ? imgs : [FALLBACK_IMG]
      };
      const idx = state.products.findIndex(x => x.id === id);
      if (idx > -1) state.products[idx] = obj; else state.products.unshift(obj);
      saveLS('products', state.products);
      state.editingProductId = null;
      showToast(t('saveChanges'));
      renderAll();

      try {
        await fetch(API_URL, {
          method: 'POST',
          mode: 'no-cors',
          body: JSON.stringify({
            action: 'upsert',
            product: {
              id: obj.id,
              name_kz: obj.nameKZ,
              name_ru: obj.nameRU,
              desc_kz: obj.descKZ,
              desc_ru: obj.descRU,
              materials_kz: obj.materialsKZ,
              materials_ru: obj.materialsRU,
              price: obj.price,
              category: `${obj.gender} / ${obj.category}`,
              sizes: obj.sizes.join(', '),
              image: obj.images[0] || '',
              desc: obj.descKZ || obj.descRU
            }
          })
        });
      } catch (err) { console.warn('Sheet save error:', err.message); }
    }

    async function deleteProductAdmin(id) {
      state.products = state.products.filter(x => x.id !== id);
      saveLS('products', state.products);
      showToast(t('delete'));
      renderAll();
      try { await fetch(API_URL, { method: 'POST', mode: 'no-cors', body: JSON.stringify({ action: 'delete', id }) }); } catch {}
    }

    function saveContentAdmin(e) {
      e.preventDefault();
      const fd = new FormData(e.target);
      Object.keys(DEFAULT_SITE_CONTENT).forEach(k => { state.siteContent[k] = fd.get(k); });
      saveLS('siteContent', state.siteContent);
      showToast(t('saveChanges')); renderAll();
    }
    function addCollectionAdmin(e) {
      e.preventDefault();
      const fd = new FormData(e.target);
      state.collections.push({ id: 'c' + Date.now(), nameKZ: fd.get('nameKZ'), nameRU: fd.get('nameRU'), season: fd.get('season') });
      saveLS('collections', state.collections); showToast(t('saveChanges')); renderAll();
    }
    function deleteCollectionAdmin(id) { state.collections = state.collections.filter(c => c.id !== id); saveLS('collections', state.collections); renderAll(); }

    function renderAdmin() {
      if (!state.adminAuthed) {
        return `<div class="max-w-md mx-auto px-6 py-24 animate-fade"><div class="bg-white border border-sangra-border p-8 shadow-sm"><h1 class="font-serif text-3xl text-center mb-2">${t('adminLoginTitle')}</h1><p class="text-[11px] text-center text-sangra-muted uppercase tracking-wider mb-6">Demo: admin / sangra2026</p><form onsubmit="handleAdminLogin(event)" class="space-y-4"><input name="user" placeholder="Username" required class="luxury-input" /><input name="pass" type="password" placeholder="Password" required class="luxury-input" /><button type="submit" class="w-full py-3 bg-sangra-obsidian text-white text-xs uppercase tracking-[0.2em] hover:bg-sangra-crimson transition">${t('adminLoginBtn')}</button></form></div></div>`;
      }
      const editP = state.editingProductId ? state.products.find(x => x.id === state.editingProductId) : null;
      return `
        <div class="max-w-[1360px] mx-auto px-4 sm:px-8 pt-10 animate-fade">
          <div class="flex flex-wrap items-center justify-between gap-4 border-b border-sangra-border pb-5 mb-8">
            <h1 class="font-serif text-3xl sm:text-4xl">${t('adminTitle')}</h1>
            <div class="flex items-center gap-3">
              <button onclick="resetDemoData()" class="px-4 py-2 border border-sangra-border text-[11px] uppercase tracking-wider hover:border-sangra-crimson">${t('resetDemo')}</button>
              <button onclick="adminLogout()" class="px-4 py-2 bg-sangra-obsidian text-white text-[11px] uppercase tracking-wider">${t('adminLogout')}</button>
            </div>
          </div>

          <div class="flex flex-wrap gap-2 mb-8">
            ${[['products', t('adminTabProducts')], ['collections', t('adminTabCollections')], ['content', t('adminTabContent')], ['orders', `${t('adminTabOrders')} (${state.orders.length})`]]
              .map(([id, label]) => `<button onclick="state.adminTab='${id}';renderAll()" class="px-5 py-2.5 text-xs uppercase tracking-[0.16em] border ${state.adminTab === id ? 'bg-sangra-crimson text-white border-sangra-crimson' : 'bg-white border-sangra-border hover:border-sangra-obsidian'}">${label}</button>`).join('')}
          </div>

          ${state.adminTab === 'products' ? `
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
              <form onsubmit="saveProductAdmin(event)" class="lg:col-span-7 bg-white border border-sangra-border p-6 space-y-4 h-fit">
                <h3 class="font-serif text-2xl">${editP ? t('edit') : t('addProduct')}</h3>
                <input type="hidden" name="id" value="${editP ? editP.id : ''}" />

                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                  <div class="bg-[#FAF8F5] border border-sangra-border p-3.5 space-y-3">
                    <div class="text-[11px] font-semibold uppercase tracking-[0.18em] text-sangra-crimson">Қазақша (KZ)</div>
                    <input name="nameKZ" required value="${editP ? editP.nameKZ : ''}" placeholder="Атауы (KZ)" class="luxury-input" />
                    <textarea name="descKZ" rows="2" required placeholder="Сипаттамасы (KZ)" class="luxury-input">${editP ? editP.descKZ : ''}</textarea>
                    <input name="materialsKZ" value="${editP ? editP.materialsKZ : ''}" placeholder="Материалы (KZ)" class="luxury-input" />
                  </div>

                  <div class="bg-[#FAF8F5] border border-sangra-border p-3.5 space-y-3">
                    <div class="text-[11px] font-semibold uppercase tracking-[0.18em] text-sangra-crimson">Орысша (RU)</div>
                    <input name="nameRU" required value="${editP ? editP.nameRU : ''}" placeholder="Название (RU)" class="luxury-input" />
                    <textarea name="descRU" rows="2" required placeholder="Описание (RU)" class="luxury-input">${editP ? editP.descRU : ''}</textarea>
                    <input name="materialsRU" value="${editP ? editP.materialsRU : ''}" placeholder="Материал (RU)" class="luxury-input" />
                  </div>
                </div>

                <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
                  <select name="gender" class="luxury-input">
                    <option value="women" ${editP?.gender==='women'?'selected':''}>Women</option>
                    <option value="men" ${editP?.gender==='men'?'selected':''}>Men</option>
                  </select>
                  <select name="category" class="luxury-input">
                    <option value="outerwear" ${editP?.category==='outerwear'?'selected':''}>Outerwear</option>
                    <option value="bags" ${editP?.category==='bags'?'selected':''}>Bags</option>
                    <option value="shoes" ${editP?.category==='shoes'?'selected':''}>Shoes</option>
                    <option value="bottoms" ${editP?.category==='bottoms'?'selected':''}>Bottoms</option>
                  </select>
                  <input name="price" type="number" required value="${editP ? editP.price : ''}" placeholder="Бағасы ₸" class="luxury-input" />
                  <input name="sizes" value="${editP ? editP.sizes.join(', ') : 'XS, S, M, L, XL'}" placeholder="XS, S, M, L" class="luxury-input" />
                </div>

                <div class="space-y-2">
                  <input id="admin-prod-images" name="images" required value="${editP ? editP.images.join(', ') : ''}" placeholder="Сурет сілтемесі (мысалы: photo.jpg немесе https://...) немесе төменнен жүктеңіз" class="luxury-input text-xs" />
                  <label class="upload-dropzone flex items-center justify-center gap-2 py-2.5 px-3 text-xs uppercase tracking-wider text-sangra-crimson cursor-pointer">
                    <span>${t('uploadPhotoBtn')} (2+)</span>
                    <input type="file" accept="image/*" multiple class="hidden" onchange="handleLocalImageUpload(this, 'admin-prod-images')" />
                  </label>
                </div>

                <label class="inline-flex items-center gap-2 text-xs"><input type="checkbox" name="isNew" ${editP?.isNew?'checked':''} class="accent-sangra-crimson" /> New Collection</label>
                <div class="flex gap-2">
                  <button type="submit" class="flex-1 py-3 bg-sangra-obsidian text-white text-xs uppercase tracking-widest hover:bg-sangra-crimson transition">${t('saveChanges')}</button>
                  ${editP ? `<button type="button" onclick="state.editingProductId=null;renderAll()" class="px-4 py-3 border border-sangra-border text-xs uppercase">Cancel</button>` : ''}
                </div>
              </form>

              <div class="lg:col-span-5 space-y-3">
                ${state.products.map(p => `
                  <div class="bg-white border border-sangra-border p-3 flex items-center gap-4">
                    <img src="${normalizeImgSrc(p.images[0])}" onerror="onImgError(this)" class="w-14 h-18 object-cover bg-sangra-obsidian" />
                    <div class="flex-1 min-w-0">
                      <p class="text-sm font-medium truncate">${p.nameKZ} / ${p.nameRU}</p>
                      <p class="text-xs text-sangra-muted">${p.gender.toUpperCase()} · ${p.category} · ${formatPrice(p.price)}</p>
                    </div>
                    <div class="flex gap-2">
                      <button onclick="state.editingProductId='${p.id}';renderAll()" class="px-3 py-1.5 border border-sangra-border text-[11px] uppercase hover:border-sangra-obsidian">${t('edit')}</button>
                      <button onclick="deleteProductAdmin('${p.id}')" class="px-3 py-1.5 border border-sangra-crimson text-sangra-crimson text-[11px] uppercase hover:bg-sangra-crimson hover:text-white">${t('delete')}</button>
                    </div>
                  </div>`).join('')}
              </div>
            </div>` : ''}

          ${state.adminTab === 'content' ? `
            <form onsubmit="saveContentAdmin(event)" class="bg-white border border-sangra-border p-6 max-w-4xl space-y-5">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label class="block text-[10px] uppercase tracking-wider text-sangra-muted mb-1">Logo Text</label>
                  <input name="logoText" value="${state.siteContent.logoText || 'SANGRA'}" class="luxury-input" />
                </div>
                <div>
                  <label class="block text-[10px] uppercase tracking-wider text-sangra-muted mb-1">Logo Image (optional)</label>
                  <div class="flex gap-2">
                    <input id="admin-logo-img" name="logoImage" value="${state.siteContent.logoImage || ''}" class="luxury-input text-xs" />
                    <label class="px-3 py-2 border border-sangra-crimson text-sangra-crimson text-[10px] uppercase cursor-pointer flex items-center whitespace-nowrap">Upload<input type="file" accept="image/*" class="hidden" onchange="handleLocalImageUpload(this,'admin-logo-img')"/></label>
                  </div>
                </div>
              </div>

              <div>
                <label class="block text-[10px] uppercase tracking-wider text-sangra-muted mb-1">Басты баннер суреті (Hero Banner)</label>
                <div class="flex gap-2">
                  <input id="admin-hero-img" name="heroImage" value="${state.siteContent.heroImage}" class="luxury-input text-xs" />
                  <label class="px-3 py-2 border border-sangra-crimson text-sangra-crimson text-[10px] uppercase cursor-pointer flex items-center whitespace-nowrap">Upload<input type="file" accept="image/*" class="hidden" onchange="handleLocalImageUpload(this,'admin-hero-img')"/></label>
                </div>
              </div>

              <div class="grid grid-cols-1 md:grid-cols-2 gap-5 pt-2 border-t border-sangra-border">
                <div class="bg-[#FAF8F5] border border-sangra-border p-4 space-y-2">
                  <label class="block text-[11px] font-semibold uppercase tracking-wider text-sangra-crimson">Әйелдер коллекциясы суреті (Women Banner)</label>
                  <div class="flex gap-2">
                    <input id="admin-women-img" name="womenBanner" value="${state.siteContent.womenBanner}" class="luxury-input text-xs" />
                    <label class="px-3 py-2 border border-sangra-crimson text-sangra-crimson text-[10px] uppercase cursor-pointer flex items-center whitespace-nowrap bg-white">Upload<input type="file" accept="image/*" class="hidden" onchange="handleLocalImageUpload(this,'admin-women-img')"/></label>
                  </div>
                  <img src="${normalizeImgSrc(state.siteContent.womenBanner)}" onerror="onImgError(this)" class="w-full h-36 object-cover bg-sangra-obsidian mt-2" />
                </div>

                <div class="bg-[#FAF8F5] border border-sangra-border p-4 space-y-2">
                  <label class="block text-[11px] font-semibold uppercase tracking-wider text-sangra-crimson">Ерлер коллекциясы суреті (Men Banner)</label>
                  <div class="flex gap-2">
                    <input id="admin-men-img" name="menBanner" value="${state.siteContent.menBanner}" class="luxury-input text-xs" />
                    <label class="px-3 py-2 border border-sangra-crimson text-sangra-crimson text-[10px] uppercase cursor-pointer flex items-center whitespace-nowrap bg-white">Upload<input type="file" accept="image/*" class="hidden" onchange="handleLocalImageUpload(this,'admin-men-img')"/></label>
                  </div>
                  <img src="${normalizeImgSrc(state.siteContent.menBanner)}" onerror="onImgError(this)" class="w-full h-36 object-cover bg-sangra-obsidian mt-2" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div><label class="text-[10px] uppercase tracking-wider text-sangra-muted">Hero Title (KZ)</label><input name="heroTitleKZ" value="${state.siteContent.heroTitleKZ}" class="luxury-input" /></div>
                <div><label class="text-[10px] uppercase tracking-wider text-sangra-muted">Hero Title (RU)</label><input name="heroTitleRU" value="${state.siteContent.heroTitleRU}" class="luxury-input" /></div>
                <div><label class="text-[10px] uppercase tracking-wider text-sangra-muted">Hero Subtitle (KZ)</label><input name="heroSubtitleKZ" value="${state.siteContent.heroSubtitleKZ}" class="luxury-input" /></div>
                <div><label class="text-[10px] uppercase tracking-wider text-sangra-muted">Hero Subtitle (RU)</label><input name="heroSubtitleRU" value="${state.siteContent.heroSubtitleRU}" class="luxury-input" /></div>
                <div><label class="text-[10px] uppercase tracking-wider text-sangra-muted">Story Title (KZ)</label><input name="storyTitleKZ" value="${state.siteContent.storyTitleKZ}" class="luxury-input" /></div>
                <div><label class="text-[10px] uppercase tracking-wider text-sangra-muted">Story Title (RU)</label><input name="storyTitleRU" value="${state.siteContent.storyTitleRU}" class="luxury-input" /></div>
                <div><label class="text-[10px] uppercase tracking-wider text-sangra-muted">Story Body (KZ)</label><textarea name="storyBodyKZ" rows="2" class="luxury-input">${state.siteContent.storyBodyKZ}</textarea></div>
                <div><label class="text-[10px] uppercase tracking-wider text-sangra-muted">Story Body (RU)</label><textarea name="storyBodyRU" rows="2" class="luxury-input">${state.siteContent.storyBodyRU}</textarea></div>
              </div>

              <button type="submit" class="px-8 py-3 bg-sangra-obsidian text-white text-xs uppercase tracking-[0.2em] hover:bg-sangra-crimson transition">${t('saveChanges')}</button>
            </form>` : ''}

          ${state.adminTab === 'collections' ? `
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
              <form onsubmit="addCollectionAdmin(event)" class="bg-white border border-sangra-border p-6 space-y-3 h-fit"><h3 class="font-serif text-2xl mb-2">+ Collection</h3><input name="nameKZ" required placeholder="Атауы (KZ)" class="luxury-input" /><input name="nameRU" required placeholder="Название (RU)" class="luxury-input" /><input name="season" required placeholder="Season" class="luxury-input" /><button type="submit" class="w-full py-3 bg-sangra-obsidian text-white text-xs uppercase tracking-widest">${t('saveChanges')}</button></form>
              <div class="space-y-3">${state.collections.map(c => `<div class="bg-white border border-sangra-border p-4 flex items-center justify-between"><div><p class="font-medium text-sm">${c.nameKZ} / ${c.nameRU}</p><p class="text-xs text-sangra-muted">${c.season}</p></div><button onclick="deleteCollectionAdmin('${c.id}')" class="text-xs text-sangra-crimson hover:underline">${t('delete')}</button></div>`).join('')}</div>
            </div>` : ''}

          ${state.adminTab === 'orders' ? `
            <div class="space-y-4">${state.orders.length ? state.orders.map(o => `<div class="bg-white border border-sangra-border p-5 flex justify-between gap-4"><div><p class="font-medium text-sm">${o.id} · ${o.customer} (${o.phone})</p><p class="text-xs text-sangra-muted mt-1">${o.address} · ${o.payment}</p></div><span class="font-serif text-xl">${formatPrice(o.total)}</span></div>`).join('') : `<p class="text-sm text-sangra-muted py-12 text-center">No orders yet.</p>`}</div>` : ''}
        </div>`;
    }

    function renderChrome() {
      document.getElementById('nav-new').textContent = t('navNew');
      document.getElementById('nav-women').textContent = t('navWomen');
      document.getElementById('nav-men').textContent = t('navMen');
      document.getElementById('mob-new').textContent = t('navNew');
      document.getElementById('mob-women').textContent = t('navWomen');
      document.getElementById('mob-men').textContent = t('navMen');
      document.getElementById('mob-admin').textContent = t('navAdmin');
      const cb = document.getElementById('cart-badge');
      const cc = state.cart.reduce((a, b) => a + b.qty, 0);
      cb.textContent = cc; cb.classList.toggle('hidden', cc === 0);
      const wb = document.getElementById('wishlist-badge');
      wb.textContent = state.wishlist.length; wb.classList.toggle('hidden', state.wishlist.length === 0);
      document.getElementById('lang-kz').className = `px-1.5 py-0.5 ${state.lang === 'kz' ? 'text-sangra-crimson font-semibold' : 'text-sangra-muted'}`;
      document.getElementById('lang-ru').className = `px-1.5 py-0.5 ${state.lang === 'ru' ? 'text-sangra-crimson font-semibold' : 'text-sangra-muted'}`;
      document.getElementById('site-footer').innerHTML = `
        <div class="max-w-[1440px] mx-auto px-4 sm:px-8 py-14 grid grid-cols-1 md:grid-cols-3 gap-10">
          <div><div class="font-serif text-2xl tracking-[0.25em] mb-3">${state.siteContent.logoText || 'SANGRA'}</div><p class="text-xs text-white/65 max-w-sm leading-relaxed">${t('footerAbout')}</p></div>
          <div><div class="text-[11px] uppercase tracking-[0.22em] text-white/50 mb-4">${t('footerNav')}</div><div class="flex flex-col items-start gap-2.5 text-xs uppercase tracking-[0.16em]"><button onclick="navigate('home')" class="hover:text-sangra-blood transition">Басты бет</button><button onclick="navigate('catalog',{mode:'new'})" class="hover:text-sangra-blood transition">${t('navNew')}</button><button onclick="navigate('catalog',{mode:'women'})" class="hover:text-sangra-blood transition">${t('navWomen')}</button><button onclick="navigate('catalog',{mode:'men'})" class="hover:text-sangra-blood transition">${t('navMen')}</button><button onclick="navigate('admin')" class="hover:text-sangra-blood transition">${t('navAdmin')}</button></div></div>
          <div><div class="text-[11px] uppercase tracking-[0.22em] text-white/50 mb-4">${t('footerContact')}</div><div class="text-xs text-white/80 space-y-2"><div>${t('founderLabel')}</div><div>WhatsApp: <a href="https://wa.me/${WHATSAPP_PHONE}" target="_blank" class="underline hover:text-sangra-blood">+7 (776) 251-61-25</a></div><div>Алматы, Қазақстан</div></div></div>
        </div>`;
    }

    function renderAll() {
      renderChrome();
      const root = document.getElementById('app-root');
      if (state.view === 'home') root.innerHTML = renderHome();
      else if (state.view === 'catalog') root.innerHTML = renderCatalog();
      else if (state.view === 'product') root.innerHTML = renderProductDetail();
      else if (state.view === 'admin') root.innerHTML = renderAdmin();
    }

    window.addEventListener('DOMContentLoaded', () => {
      renderAll();
      syncFromSheet();
    });
  </script>
</body>
</html>
