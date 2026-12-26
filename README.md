<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SecureVision Colombia | Venta e Instalación de Cámaras de Seguridad</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            brand: {
              950: '#020617',
              900: '#0f172a',
              800: '#1e293b',
              700: '#334155',
              accent: '#2563eb',
              accentHover: '#1d4ed8',
              cyan: '#06b6d4',
            },
            wa: {
              DEFAULT: '#25D366',
              hover: '#1EBE57',
              dark: '#128C7E',
            }
          }
        }
      }
    }
  </script>
  <style>
    .wa-link {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.5rem;
      font-weight: 600;
      text-decoration: none;
      transition: all 0.2s cubic-bezier(0.16, 1, 0.3, 1);
      cursor: pointer;
    }
    .wa-link--green {
      background-color: #25D366;
      color: #052e16;
      box-shadow: 0 6px 18px -6px rgba(37, 211, 102, 0.55);
    }
    .wa-link--green:hover {
      background-color: #1EBE57;
      transform: translateY(-1px);
      box-shadow: 0 10px 22px -6px rgba(37, 211, 102, 0.65);
    }

    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-6px); }
    }
    .animate-float {
      animation: floatSlow 5s ease-in-out infinite;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 font-sans antialiased selection:bg-blue-200 selection:text-slate-900">

  <!-- Barra de navegación -->
  <header class="sticky top-0 z-40 border-b border-slate-200/80 bg-white/90 backdrop-blur-md">
    <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-3.5 sm:px-6 lg:px-8">
      <a href="#inicio" class="flex items-center gap-2.5 group">
        <div class="flex h-10 w-10 items-center justify-center rounded-xl bg-slate-900 text-blue-400 shadow-sm group-hover:bg-blue-600 group-hover:text-white transition-colors">
          <svg class="h-6 w-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
            <circle cx="12" cy="11" r="3"/>
          </svg>
        </div>
        <div class="leading-tight">
          <span class="block text-base font-extrabold tracking-tight text-slate-900">SecureVision</span>
          <span class="block text-[11px] font-medium uppercase tracking-wider text-blue-600">Colombia</span>
        </div>
      </a>

      <nav class="hidden md:flex items-center gap-7 text-sm font-medium text-slate-600">
        <a href="#catalogo" class="hover:text-blue-600 transition-colors">Catálogo</a>
        <a href="#servicios" class="hover:text-blue-600 transition-colors">Instalación</a>
        <a href="#contacto" class="hover:text-blue-600 transition-colors">Cobertura</a>
        <a
          href="https://gemini.google.com/"
          target="_blank"
          rel="noopener noreferrer"
          class="inline-flex items-center gap-1.5 rounded-full bg-blue-50 px-3.5 py-1.5 text-xs font-semibold text-blue-700 ring-1 ring-inset ring-blue-600/20 hover:bg-blue-100 transition-colors cursor-pointer"
        >
          <span class="h-2 w-2 rounded-full bg-blue-600 animate-pulse"></span>
          Asesor IA
        </a>
      </nav>

      <div class="flex items-center gap-2.5">
        <a
          id="header-wa-link"
          href="https://wa.me/573001234567?text=Hola%2C%20quiero%20asesor%C3%ADa%20sobre%20c%C3%A1maras%20de%20seguridad%20e%20instalaci%C3%B3n."
          target="_blank"
          rel="noopener noreferrer"
          aria-label="Escribir por WhatsApp (abre WhatsApp)"
          class="wa-link wa-link--green rounded-xl px-4 py-2 text-xs sm:text-sm"
        >
          <svg class="h-4 w-4 shrink-0" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
            <path d="M12.04 2C6.58 2 2.13 6.45 2.13 11.91C2.13 13.66 2.59 15.36 3.45 16.86L2.05 22L7.3 20.62C8.75 21.41 10.38 21.83 12.04 21.83C17.5 21.83 21.95 17.38 21.95 11.92C21.95 9.27 20.92 6.78 19.05 4.91C17.18 3.03 14.69 2 12.04 2M12.05 3.67C14.25 3.67 16.31 4.53 17.87 6.09C19.42 7.65 20.28 9.72 20.28 11.92C20.28 16.46 16.58 20.15 12.04 20.15C10.56 20.15 9.11 19.76 7.85 19L7.55 18.83L4.43 19.65L5.26 16.61L5.06 16.29C4.24 15 3.8 13.47 3.8 11.91C3.81 7.37 7.5 3.67 12.05 3.67M8.53 7.33C8.37 7.33 8.1 7.39 7.87 7.64C7.65 7.89 7 8.5 7 9.71C7 10.93 7.89 12.1 8 12.27C8.14 12.44 9.76 14.94 12.25 16C12.84 16.27 13.3 16.42 13.66 16.53C14.25 16.72 14.79 16.69 15.22 16.63C15.7 16.56 16.68 16.03 16.89 15.45C17.1 14.87 17.1 14.38 17.04 14.27C16.97 14.17 16.81 14.11 16.56 14C16.31 13.86 15.09 13.26 14.87 13.18C14.64 13.1 14.5 13.06 14.31 13.3C14.15 13.55 13.67 14.11 13.53 14.27C13.38 14.44 13.24 14.46 13 14.34C12.74 14.21 11.94 13.95 11 13.11C10.26 12.45 9.77 11.64 9.62 11.39C9.5 11.15 9.61 11 9.73 10.89C9.84 10.78 10 10.6 10.1 10.45C10.23 10.31 10.27 10.2 10.35 10.04C10.43 9.87 10.39 9.73 10.33 9.61C10.27 9.5 9.77 8.26 9.56 7.77C9.36 7.29 9.16 7.35 9 7.34C8.86 7.34 8.7 7.33 8.53 7.33Z"/>
          </svg>
          WhatsApp
        </a>
      </div>
    </div>
  </header>

  <main>
    <!-- Hero -->
    <section id="inicio" class="relative overflow-hidden bg-slate-900 text-white">
      <div class="pointer-events-none absolute inset-0 bg-[radial-gradient(circle_at_top_right,rgba(37,99,235,0.28),transparent_48%),radial-gradient(circle_at_bottom_left,rgba(6,182,212,0.16),transparent_42%)]"></div>
      <div class="pointer-events-none absolute inset-0 opacity-[0.07]" style="background-image: linear-gradient(to right, #fff 1px, transparent 1px), linear-gradient(to bottom, #fff 1px, transparent 1px); background-size: 40px 40px;"></div>

      <div class="relative mx-auto max-w-7xl px-4 py-16 sm:px-6 sm:py-24 lg:px-8 lg:py-28">
        <div class="grid items-center gap-12 lg:grid-cols-12">
          <div class="lg:col-span-7 space-y-6">
            <div class="inline-flex items-center gap-2 rounded-full border border-blue-400/30 bg-blue-500/10 px-3.5 py-1.5 text-xs font-semibold text-blue-200 backdrop-blur-sm">
              <svg class="h-3.5 w-3.5 text-cyan-400" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
                <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
              </svg>
              Cobertura en Bogotá y principales ciudades de Colombia
            </div>

            <h1 class="text-3xl font-extrabold tracking-tight sm:text-5xl lg:text-6xl leading-[1.12]">
              Venta e Instalación Profesional de
              <span class="bg-gradient-to-r from-blue-400 via-cyan-300 to-blue-400 bg-clip-text text-transparent">
                Cámaras de Seguridad
              </span>
            </h1>

            <p class="max-w-2xl text-base text-slate-300 sm:text-lg leading-relaxed">
              Protege tu hogar, oficina, bodega o conjunto residencial con equipos CCTV HD, cámaras WiFi 360°, sistemas IP y kits DVR/NVR con visualización desde tu celular 24/7.
            </p>

            <div class="flex flex-wrap items-center gap-3.5 pt-2">
              <a
                href="#catalogo"
                class="inline-flex items-center justify-center gap-2 rounded-xl bg-blue-600 px-6 py-3.5 text-sm font-semibold text-white shadow-lg shadow-blue-600/30 hover:bg-blue-500 transition-all"
              >
                Ver catálogo
              </a>

              <a
                href="https://wa.me/573001234567?text=Hola%20SecureVision%2C%20me%20gustar%C3%ADa%20agendar%20una%20visita%20t%C3%A9cnica%20para%20cotizar%20c%C3%A1maras%20de%20seguridad."
                target="_blank"
                rel="noopener noreferrer"
                class="wa-link wa-link--green rounded-xl px-6 py-3.5 text-sm"
              >
                Agendar visita técnica
              </a>

              <a
                href="https://gemini.google.com/"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center justify-center gap-2 rounded-xl border border-slate-600 bg-slate-800/80 px-5 py-3.5 text-sm font-semibold text-white hover:bg-slate-700 hover:border-blue-400 transition-all cursor-pointer"
              >
                <svg class="h-4 w-4 text-cyan-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                  <path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"></path>
                </svg>
                Preguntar al Asistente IA
              </a>
            </div>

            <div class="grid grid-cols-3 gap-4 border-t border-slate-800 pt-7 sm:max-w-lg">
              <div>
                <p class="text-2xl font-extrabold text-white">+450</p>
                <p class="text-xs text-slate-400">Instalaciones realizadas</p>
              </div>
              <div>
                <p class="text-2xl font-extrabold text-white">12 meses</p>
                <p class="text-xs text-slate-400">Garantía real en Colombia</p>
              </div>
              <div>
                <p class="text-2xl font-extrabold text-white">24/7</p>
                <p class="text-xs text-slate-400">Monitoreo desde tu app</p>
              </div>
            </div>
          </div>

          <div class="lg:col-span-5">
            <div class="animate-float relative rounded-3xl border border-slate-700/80 bg-slate-800/60 p-6 shadow-2xl backdrop-blur-md">
              <div class="flex items-center justify-between border-b border-slate-700 pb-4 mb-5">
                <div class="flex items-center gap-2">
                  <span class="h-2.5 w-2.5 rounded-full bg-emerald-400 animate-pulse"></span>
                  <span class="text-xs font-semibold text-slate-200">Sistema CCTV Activo — 4 Canales HD</span>
                </div>
                <span class="rounded-md bg-blue-500/20 px-2 py-0.5 text-[11px] font-medium text-blue-300">EN VIVO</span>
              </div>

              <div class="grid grid-cols-2 gap-3">
                <div class="relative aspect-video overflow-hidden rounded-xl bg-gradient-to-br from-slate-700 to-slate-900 border border-slate-600/60 flex items-center justify-center">
                  <svg class="h-8 w-8 text-blue-400/70" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true">
                    <path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"/>
                    <circle cx="12" cy="13" r="4"/>
                  </svg>
                  <span class="absolute bottom-1.5 left-2 rounded bg-black/60 px-1.5 py-0.5 text-[10px] font-medium text-white">CAM 01 · Entrada</span>
                </div>
                <div class="relative aspect-video overflow-hidden rounded-xl bg-gradient-to-br from-slate-700 to-slate-900 border border-slate-600/60 flex items-center justify-center">
                  <svg class="h-8 w-8 text-cyan-400/70" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true">
                    <circle cx="12" cy="12" r="9"/>
                    <circle cx="12" cy="12" r="3"/>
                  </svg>
                  <span class="absolute bottom-1.5 left-2 rounded bg-black/60 px-1.5 py-0.5 text-[10px] font-medium text-white">CAM 02 · Parqueadero</span>
                </div>
              </div>

              <div class="mt-5 rounded-2xl border border-blue-500/30 bg-blue-950/50 p-4 flex items-center justify-between gap-3">
                <div>
                  <p class="text-xs font-semibold text-blue-200">¿No sabes qué cámara elegir?</p>
                  <p class="text-[11px] text-slate-400 mt-0.5">Consulta directo en Gemini para obtener recomendaciones precisas.</p>
                </div>
                <a
                  href="https://gemini.google.com/"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="shrink-0 rounded-lg bg-blue-600 px-3 py-2 text-xs font-semibold text-white hover:bg-blue-500 transition-colors cursor-pointer"
                >
                  Consultar IA
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Catálogo -->
    <section id="catalogo" class="scroll-mt-20 py-16 sm:py-20">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-10">
          <div class="max-w-2xl">
            <span class="text-xs font-bold uppercase tracking-wider text-blue-600">Catálogo 2026</span>
            <h2 class="mt-1 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
              Equipos y Kits de Seguridad
            </h2>
            <p class="mt-2 text-slate-600">
              Precios de referencia en pesos colombianos (COP). Haz clic en cualquier equipo para cotizarlo.
            </p>
          </div>

          <div id="catalog-filters" class="flex flex-wrap gap-2">
            <button type="button" data-filter="todos" class="filter-btn rounded-xl bg-slate-900 px-4 py-2 text-xs font-semibold text-white transition cursor-pointer">Todos</button>
            <button type="button" data-filter="hd" class="filter-btn rounded-xl bg-white border border-slate-200 px-4 py-2 text-xs font-semibold text-slate-600 hover:bg-slate-100 transition cursor-pointer">Bala / Domo HD</button>
            <button type="button" data-filter="wifi" class="filter-btn rounded-xl bg-white border border-slate-200 px-4 py-2 text-xs font-semibold text-slate-600 hover:bg-slate-100 transition cursor-pointer">WiFi 360°</button>
            <button type="button" data-filter="kits" class="filter-btn rounded-xl bg-white border border-slate-200 px-4 py-2 text-xs font-semibold text-slate-600 hover:bg-slate-100 transition cursor-pointer">Kits DVR/NVR</button>
            <button type="button" data-filter="solar" class="filter-btn rounded-xl bg-white border border-slate-200 px-4 py-2 text-xs font-semibold text-slate-600 hover:bg-slate-100 transition cursor-pointer">Solares</button>
          </div>
        </div>

        <div id="products-grid" class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3"></div>
      </div>
    </section>

    <!-- Servicios / Instalación -->
    <section id="servicios" class="scroll-mt-20 border-t border-slate-200 bg-white py-16 sm:py-20">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="max-w-2xl mb-10">
          <span class="text-xs font-bold uppercase tracking-wider text-blue-600">Instalación y Soporte</span>
          <h2 class="mt-1 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
            ¿Qué incluye nuestro servicio?
          </h2>
        </div>
        <div class="grid gap-6 md:grid-cols-3">
          <div class="rounded-2xl border border-slate-200 p-6">
            <h3 class="font-bold text-slate-900">Canalización limpia</h3>
            <p class="mt-2 text-sm text-slate-600">Cableado estructurado, tubería o canaleta estética y fuentes protegidas.</p>
          </div>
          <div class="rounded-2xl border border-slate-200 p-6">
            <h3 class="font-bold text-slate-900">Configuración remota</h3>
            <p class="mt-2 text-sm text-slate-600">Acceso desde celular, alertas de movimiento y respaldo en disco.</p>
          </div>
          <div class="rounded-2xl border border-slate-200 p-6">
            <h3 class="font-bold text-slate-900">Mantenimiento preventivo</h3>
            <p class="mt-2 text-sm text-slate-600">Limpieza de lentes, revisión de conectores y diagnóstico de discos.</p>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- Pie de página -->
  <footer id="contacto" class="bg-slate-950 text-slate-400">
    <div class="mx-auto flex max-w-7xl flex-col items-start justify-between gap-6 px-4 py-12 sm:flex-row sm:items-center sm:px-6 lg:px-8">
      <div>
        <p class="text-sm font-bold text-white">SecureVision Colombia</p>
        <p class="text-xs text-slate-400 mt-1">Bogotá y cobertura nacional · Ventas e instalación CCTV.</p>
      </div>
      <a
        href="https://wa.me/573001234567?text=Hola%20SecureVision%2C%20quiero%20cotizar%20un%20proyecto%20de%20seguridad."
        target="_blank"
        rel="noopener noreferrer"
        class="wa-link wa-link--green rounded-xl px-4 py-2.5 text-xs"
      >
        Cotizar por WhatsApp
      </a>
    </div>
  </footer>

  <!-- Botón flotante WhatsApp -->
  <a
    href="https://wa.me/573001234567?text=Hola%20SecureVision%2C%20tengo%20una%20duda%20sobre%20c%C3%A1maras%20de%20seguridad."
    target="_blank"
    rel="noopener noreferrer"
    aria-label="Escríbenos por WhatsApp"
    class="wa-link wa-link--green fixed bottom-5 left-5 z-40 h-14 w-14 rounded-full p-0 shadow-2xl sm:w-auto sm:px-5"
  >
    <svg class="h-5 w-5 shrink-0" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
      <path d="M12.04 2C6.58 2 2.13 6.45 2.13 11.91C2.13 13.66 2.59 15.36 3.45 16.86L2.05 22L7.3 20.62C8.75 21.41 10.38 21.83 12.04 21.83C17.5 21.83 21.95 17.38 21.95 11.92C21.95 9.27 20.92 6.78 19.05 4.91C17.18 3.03 14.69 2 12.04 2Z"/>
    </svg>
    <span>WhatsApp</span>
  </a>

  <!-- Botón flotante Asistente IA -->
  <a
    id="ai-fab"
    href="https://gemini.google.com/"
    target="_blank"
    rel="noopener noreferrer"
    aria-label="Abrir asistente virtual con IA"
    class="fixed bottom-5 right-5 z-40 inline-flex items-center gap-2 rounded-full bg-slate-900 px-5 h-14 text-sm font-semibold text-white shadow-2xl ring-2 ring-blue-500/40 hover:bg-blue-700 transition-all cursor-pointer"
  >
    <span class="relative flex h-3 w-3">
      <span class="absolute inline-flex h-full w-full animate-ping rounded-full bg-cyan-400 opacity-75"></span>
      <span class="relative inline-flex h-3 w-3 rounded-full bg-cyan-400"></span>
    </span>
    <span>Asistente IA</span>
  </a>

  <script>
    const WA_PHONE = '573001234567';

    function buildWhatsAppUrl(message) {
      const encoded = encodeURIComponent(String(message || '').trim());
      return `https://wa.me/${WA_PHONE}?text=${encoded}`;
    }

    function escapeHTML(str) {
      return String(str).replace(/[&<>"']/g, (char) => ({
        '&': '&amp;',
        '<': '&lt;',
        '>': '&gt;',
        '"': '&quot;',
        "'": '&#39;'
      }[char]));
    }

    function formatCOP(value) {
      return new Intl.NumberFormat('es-CO', {
        style: 'currency',
        currency: 'COP',
        maximumFractionDigits: 0
      }).format(value);
    }

    const PRODUCTS = [
      {
        id: 'bala-hd',
        category: 'hd',
        badge: 'Exterior IP67',
        name: 'Cámara Bala HD 1080p Visión Nocturna',
        price: 119000,
        description: 'Carcasa metálica resistente a lluvia y sol, visión nocturna IR de 30 metros.',
        specs: ['Full HD 1080p', 'IP67 intemperie', 'IR 30m'],
        iconColor: 'text-blue-600 bg-blue-50'
      },
      {
        id: 'wifi-360',
        category: 'wifi',
        badge: 'Más vendida',
        name: 'Cámara WiFi 360° Robotizada 2K',
        price: 189000,
        description: 'Giro horizontal/vertical desde el celular, detección inteligente de personas.',
        specs: ['Resolución 2K', 'Audio 2 vías', 'Seguimiento IA'],
        iconColor: 'text-cyan-700 bg-cyan-50'
      },
      {
        id: 'kit-dvr-4',
        category: 'kits',
        badge: 'Hogar / Local',
        name: 'Kit DVR 4 Canales Full HD + Disco 500GB',
        price: 690000,
        description: 'Incluye 4 cámaras HD (bala o domo), grabador DVR 4CH, disco duro para grabación continua.',
        specs: ['4 cámaras HD', 'DVR + 500GB', 'App móvil gratis'],
        iconColor: 'text-blue-700 bg-blue-50'
      },
      {
        id: 'solar-4g',
        category: 'solar',
        badge: 'Sin cables',
        name: 'Cámara Solar Exterior 4G / WiFi',
        price: 420000,
        description: 'Ideal para fincas, lotes o zonas sin acometida eléctrica constante.',
        specs: ['Panel solar', 'Batería integrada', 'Visión color'],
        iconColor: 'text-amber-700 bg-amber-50'
      }
    ];

    function getProductIcon(category) {
      if (category === 'wifi') {
        return `<svg class="h-8 w-8" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 12.55a11 11 0 0 1 14.08 0"/><path d="M1.42 9a16 16 0 0 1 21.16 0"/><line x1="12" y1="20" x2="12.01" y2="20"/></svg>`;
      }
      if (category === 'kits') {
        return `<svg class="h-8 w-8" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="2" y="4" width="20" height="6" rx="2"/><rect x="2" y="14" width="20" height="6" rx
