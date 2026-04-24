# PazarLogic Proje Raporu

## Genel Bakış
PazarLogic, çok kanallı (omnichannel) e-ticaret yönetimini hedefleyen kapsamlı bir Next.js uygulamasıdır. İçerisinde sipariş yönetimi (OMS), stok ve ürün yönetimi, depo yönetimi (WMS), akıllı fiyatlandırma, feed optimizasyonu, B2B, yapay zeka destekli içerik ve SEO motorları gibi birçok gelişmiş e-ticaret çözüm modülü bulunmaktadır. Proje, tek bir çatı altından pazar yerlerini, lojistik operasyonlarını ve analitiği kontrol etmeyi amaçlayan bir SaaS / yönetim paneli mimarisine sahiptir.

## Kullanılan Teknolojiler (Tech Stack)
Uygulama modern web geliştirme standartlarına uygun olarak en güncel araçlarla oluşturulmuştur:
- **Framework:** Next.js (v16.1) - React (v19) tabanlı, muhtemelen App Router mimarisi ile kurulmuş (veya pages routing dinamik importlar ile kullanılmış).
- **Dil:** TypeScript
- **Stil ve Tasarım:**
  - Tailwind CSS (v4)
  - Shadcn UI (Radix UI bileşenleri üzerine kurulu erişilebilir ve özelleştirilebilir UI kütüphanesi)
  - `lucide-react` (İkonlar)
  - `framer-motion`, `tailwindcss-animate` (Animasyonlar)
- **Durum Yönetimi (State Management):**
  - `zustand` (Hafif ve hızlı global state yönetimi için - `useAppStore` ve `useLicenseStore` gibi store'lar mevcut).
- **Veri Tabanı & ORM:**
  - Prisma ORM (v6.11)
  - SQLite (Varsayılan veritabanı sağlayıcısı olarak `prisma.schema` içerisinde tanımlanmış)
- **Form ve Validasyon:**
  - `react-hook-form`
  - `zod` ve `@hookform/resolvers`
- **Tablo ve Veri Görselleştirme:**
  - `@tanstack/react-table` (Veri tabloları)
  - `recharts` (Grafikler ve analiz panelleri)
- **Diğer Öne Çıkan Araçlar:**
  - `@dnd-kit` (Sürükle bırak işlemleri)
  - `next-auth` (Kimlik doğrulama)
  - `next-intl` (Çoklu dil desteği)
  - `@tanstack/react-query` (API çağrıları ve veri senkronizasyonu)

## Klasör ve Mimari Yapısı
Projeye genel bakıldığında aşağıdaki temel klasör yapısı öne çıkmaktadır:
- `src/app/`: Next.js uygulama rotalarının (routes) bulunduğu dizindir. `page.tsx` dosyası üzerinden uygulamanın ana girişi yönetilmekte ve dinamik olarak component'ler (`dynamic` import ile) yüklenmektedir. Böylece başlangıç yükleme süresi (initial load) optimize edilmiştir.
- `src/components/`: Projenin en yoğun klasörüdür. Her bir modül (Dashboard, Orders, Products, SmartPricing, AIContentStudio, B2BManagement vs.) ayrı bir component olarak geliştirilmiştir. `ui` alt klasöründe ise Shadcn UI bileşenleri (Button, Input, Tooltip vs.) yer almaktadır.
- `src/store/`: Zustand state yönetimi yapılandırmalarını içerir. Örneğin `useAppStore.ts` menü navigasyonu, sayfa geçişleri ve sidebar durumu gibi UI durumlarını kontrol eder.
- `prisma/`: Veritabanı şema dosyasını (`schema.prisma`) barındırır.
- `public/`: Statik dosyalar, logolar ve resimler içindir.

## Veritabanı Şeması (Prisma)
Prisma şeması oldukça geniş ve detaylıdır. 50'den fazla tablo (model) bulunmaktadır. Bu modeller genel olarak şu ana kategorilere ayrılmıştır:
- **Ürün ve Stok (Product & Inventory):** `Product`, `BarcodeScan`, `StockSync`, `InventoryForecast`, vb.
- **Sipariş ve Lojistik (Orders & Logistics):** `Order`, `Shipment`, `PurchaseOrder`, `MicroExport`, vb.
- **Pazar Yeri ve Satış (Marketplace & Sales):** `SocialListing`, `BuyBoxOptimizer`, `DynamicRepricer`, `CompetitorPrices`.
- **Otomasyon ve Kurallar (Automation):** `SmartOrderRule`, `SmartAlertRule`, `ContentRule`.
- **Yapay Zeka (AI & SEO):** `AiContentJob`, vb.
- **Finans ve Kar Marjı (Finance):** `ProfitSimulation`, `TaxComplianceRule`, vb.
- **Müşteriler ve Tedarikçiler (CRM & SRM):** `Customer`, `Supplier`, `B2BManagement`.
Her bir model `storeId` alanına sahip gibi görünmekte, bu da çoklu mağaza (multi-tenant / multi-store) mimarisinin hedeflendiğini göstermektedir.

## UI ve Navigasyon
Uygulama temel olarak sol tarafta açılır-kapanır bir kenar çubuğu (Sidebar) ve üstte bir bildirim/kullanıcı çubuğundan oluşmaktadır. Sayfalar arası geçiş Next.js router yerine `zustand` ile yönetilen `currentPage` state'i üzerinden dinamik component render etme yöntemiyle yapılmaktadır (SPA hissi vermek için). Menü kategorileri (Ana Menü, İşlemler, Yapay Zeka, Sosyal Ticaret vb.) işlevlerine göre mantıksal gruplara ayrılmıştır. Ayrıca sisteme ilk girişte bir lisans doğrulama aşaması (LicenseActivation) bulunmaktadır.

## Sonuç
PazarLogic, çok detaylı düşünülmüş, zengin özellik setine sahip, modern ve yüksek performanslı bir e-ticaret yönetim paneli çözümüdür. Zustand ile state yönetimi ve Next.js dinamik importlar ile uygulamanın hızı ön planda tutulmuş, Prisma ile sağlam bir veri katmanı oluşturulmuştur.
