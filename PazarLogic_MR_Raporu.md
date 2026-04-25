# PazarLogic - Tam Kapsamlı Klasör ve Dosya Ağacı Raporu (MR)

Aşağıda, PazarLogic reposunun en ince detayına kadar çıkarılmış, hiçbir klasörün atlanmadığı, tam kapsamlı mimari MR'ı bulunmaktadır.

## 1. Eksiksiz Klasör Ağacı

```text
.
├── .env
├── .gitignore
├── Caddyfile
├── components.json
├── eslint.config.mjs
├── kurulum.bat
├── next-env.d.ts
├── next.config.ts
├── package.json
├── postcss.config.mjs
├── prisma/
│   ├── migrations/
│   │   ├── 20260422001929_init/
│   │   │   └── migration.sql
│   │   └── migration_lock.toml
│   ├── schema.prisma
│   └── seed.ts
├── public/
│   ├── logo.svg
│   └── robots.txt
├── rapor.md
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   ├── ab-testing/route.ts
│   │   │   ├── advertising/route.ts
│   │   │   ├── ai-content/route.ts
│   │   │   ├── ai-seo/route.ts
│   │   │   ├── audit/route.ts
│   │   │   ├── auth/route.ts
│   │   │   ├── automation/
│   │   │   │   ├── [id]/route.ts
│   │   │   │   └── route.ts
│   │   │   ├── b2b/route.ts
│   │   │   ├── barcode/route.ts
│   │   │   ├── brand-protection/route.ts
│   │   │   ├── bulk/route.ts
│   │   │   ├── bundles/route.ts
│   │   │   ├── buy-box/route.ts
│   │   │   ├── campaigns/route.ts
│   │   │   ├── carrier-rates/route.ts
│   │   │   ├── category-mappings/route.ts
│   │   │   ├── competitor-prices/route.ts
│   │   │   ├── content-rules/route.ts
│   │   │   ├── customers/route.ts
│   │   │   ├── dashboard/route.ts
│   │   │   ├── dropshipping/route.ts
│   │   │   ├── email-campaigns/route.ts
│   │   │   ├── feed-quality/route.ts
│   │   │   ├── feed-templates/
│   │   │   │   ├── [id]/route.ts
│   │   │   │   └── route.ts
│   │   │   ├── feeds/route.ts
│   │   │   ├── fulfillment/route.ts
│   │   │   ├── integrations/
│   │   │   │   ├── route.ts
│   │   │   │   └── setup/route.ts
│   │   │   ├── inventory-forecast/route.ts
│   │   │   ├── invoices/route.ts
│   │   │   ├── jobs/route.ts
│   │   │   ├── license/route.ts
│   │   │   ├── listing-quality/route.ts
│   │   │   ├── live-chat/route.ts
│   │   │   ├── micro-exports/route.ts
│   │   │   ├── multi-currency/route.ts
│   │   │   ├── notifications/route.ts
│   │   │   ├── orders/route.ts
│   │   │   ├── performance/route.ts
│   │   │   ├── price-history/route.ts
│   │   │   ├── price-rules/route.ts
│   │   │   ├── product-launches/route.ts
│   │   │   ├── products/route.ts
│   │   │   ├── profit-simulator/route.ts
│   │   │   ├── purchase-orders/route.ts
│   │   │   ├── reports/route.ts
│   │   │   ├── repricer/route.ts
│   │   │   ├── returns/route.ts
│   │   │   ├── roi/route.ts
│   │   │   ├── shipments/route.ts
│   │   │   ├── smart-alerts/route.ts
│   │   │   ├── smart-rules/route.ts
│   │   │   ├── social/route.ts
│   │   │   ├── stock-sync/route.ts
│   │   │   ├── stock-sync-log/route.ts
│   │   │   ├── stores/route.ts
│   │   │   ├── suppliers/route.ts
│   │   │   ├── tax-compliance/route.ts
│   │   │   ├── warehouses/route.ts
│   │   │   └── webhooks/route.ts
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── components/
│   │   ├── AbTesting.tsx
│   │   ├── Advertising.tsx
│   │   ├── AiContentStudio.tsx
│   │   ├── AiSeo.tsx
│   │   ├── AuditLog.tsx
│   │   ├── Auth.tsx
│   │   ├── Automation.tsx
│   │   ├── B2BManagement.tsx
│   │   ├── BarcodeScanner.tsx
│   │   ├── BrandProtection.tsx
│   │   ├── BundleManagement.tsx
│   │   ├── BuyBoxOptimizer.tsx
│   │   ├── Campaigns.tsx
│   │   ├── CarrierRates.tsx
│   │   ├── CompetitorPrices.tsx
│   │   ├── ContentRules.tsx
│   │   ├── Customers.tsx
│   │   ├── Dashboard.tsx
│   │   ├── DataAutomation.tsx
│   │   ├── Dropshipping.tsx
│   │   ├── DynamicRepricer.tsx
│   │   ├── EmailCampaigns.tsx
│   │   ├── FeedOptimizer.tsx
│   │   ├── FeedTemplates.tsx
│   │   ├── FulfillmentPipeline.tsx
│   │   ├── IntegrationModal.tsx
│   │   ├── InventoryForecast.tsx
│   │   ├── Invoices.tsx
│   │   ├── LicenseActivation.tsx
│   │   ├── ListingQuality.tsx
│   │   ├── LiveChat.tsx
│   │   ├── MicroExport.tsx
│   │   ├── MultiCurrency.tsx
│   │   ├── NotificationCenter.tsx
│   │   ├── Orders.tsx
│   │   ├── PerformanceScorecard.tsx
│   │   ├── Pricing.tsx
│   │   ├── ProductFeeds.tsx
│   │   ├── ProductLaunchCalendar.tsx
│   │   ├── Products.tsx
│   │   ├── ProfitSimulator.tsx
│   │   ├── PurchaseOrders.tsx
│   │   ├── ROIProfit.tsx
│   │   ├── Reports.tsx
│   │   ├── Returns.tsx
│   │   ├── Settings.tsx
│   │   ├── Shipments.tsx
│   │   ├── Sidebar.tsx
│   │   ├── SmartAlerts.tsx
│   │   ├── SmartOrderRules.tsx
│   │   ├── SmartPricing.tsx
│   │   ├── SocialCommerce.tsx
│   │   ├── StockSync.tsx
│   │   ├── Suppliers.tsx
│   │   ├── TaxCompliance.tsx
│   │   ├── WarehouseManagement.tsx
│   │   ├── Webhooks.tsx
│   │   └── ui/
│   │       ├── avatar.tsx
│   │       ├── badge.tsx
│   │       ├── button.tsx
│   │       ├── card.tsx
│   │       ├── checkbox.tsx
│   │       ├── dialog.tsx
│   │       ├── dropdown-menu.tsx
│   │       ├── input.tsx
│   │       ├── label.tsx
│   │       ├── progress.tsx
│   │       ├── scroll-area.tsx
│   │       ├── select.tsx
│   │       ├── separator.tsx
│   │       ├── sheet.tsx
│   │       ├── switch.tsx
│   │       ├── table.tsx
│   │       ├── tabs.tsx
│   │       ├── textarea.tsx
│   │       ├── tooltip.tsx
│   │       └── use-toast.ts
│   ├── lib/
│   │   ├── db.test.ts
│   │   ├── db.ts
│   │   ├── integrations/
│   │   │   ├── AdapterFactory.ts
│   │   │   ├── adapters/
│   │   │   │   └── TrendyolAdapter.ts
│   │   │   └── types.ts
│   │   ├── utils.ts
│   │   └── workers/
│   │       └── cron.ts
│   └── store/
│       ├── useAppStore.ts
│       └── useLicenseStore.ts
├── start.bat
├── tailwind.config.ts
└── tsconfig.json
```

## 2. Kök Dizin ve Yapılandırma Dosyaları (Root Config & DNA)

Uygulamanın çalışması için gerekli tüm konfigürasyon dosyalarıdır:

- **`.env`**: Çevresel değişkenlerin (Environment Variables) tutulduğu dosya (örn: Veritabanı URL'si, JWT secret).
- **`.gitignore`**: Git tarafından takip edilmeyecek dosya ve klasörleri belirler (örn: `node_modules`, build çıktıları).
- **`Caddyfile`**: Projenin sunucu tarafında HTTP/2 ve otomatik SSL/HTTPS desteği ile çalıştırılması için Caddy Web Server konfigürasyonu.
- **`components.json`**: Shadcn UI bileşenlerinin yapılandırma dosyasıdır (Hangi dizine kurulacakları, tailwind değişkenleri vb.).
- **`eslint.config.mjs`**: ESLint kurallarının bulunduğu flat config dosyasıdır. Kod standartlarını ve hataları denetler.
- **`kurulum.bat` / `start.bat`**: Windows ortamında projeyi kolayca kurmak ve başlatmak için yazılmış batch scriptleridir.
- **`next-env.d.ts`**: Next.js tiplerinin TypeScript projesinde geçerli olmasını sağlayan otomatik oluşturulmuş deklarasyon dosyasıdır.
- **`next.config.ts`**: Next.js'in çekirdek konfigürasyon dosyası. CORS ayarları, build seçenekleri (örn: `output: "standalone"`), ve geliştirici alan adı izinlerini içerir.
- **`package.json`**: Projenin bağımlılıklarını (dependencies), Next.js, Radix UI, Prisma vb. kütüphane versiyonlarını ve çalıştırılabilir komut scriptlerini (`dev`, `build`, `db:push`) barındırır.
- **`postcss.config.mjs`**: TailwindCSS için gerekli PostCSS eklentilerini (plugins) yapılandırır.
- **`tailwind.config.ts`**: Tailwind CSS tema, font, renk ve plugin ayarlarının bulunduğu özelleştirme dosyasıdır.
- **`tsconfig.json`**: TypeScript derleyicisinin (compiler) davranışını ve kurallarını belirleyen ana yapılandırma dosyasıdır.
- **`rapor.md`**: Önceden oluşturulmuş, projenin eski yapısal raporudur.

## 3. Genel Klasörlerin İşlevleri

### `prisma/` - Veritabanı Katmanı
- **`schema.prisma`**: Veritabanı tablolarını, ilişkilerini ve alan tiplerini (Product, Order, Customer vb. 50'den fazla tablo) Prisma ORM modeli olarak tanımlayan uygulamanın "Veri Şeması".
- **`seed.ts`**: Veritabanına başlangıç (dummy) verilerini yüklemek için kullanılan scripttir.
- **`migrations/`**: Veritabanı yapısında yapılan geçmiş değişikliklerin versiyonlanmış (SQL dosyaları) hallerini tutar.

### `public/` - Statik Dosyalar
- **`logo.svg`**: Uygulamanın statik SVG logosu.
- **`robots.txt`**: Arama motoru botlarının siteyi nasıl tarayacağını belirleyen SEO dosyası.

### `src/` - Kaynak Kod Dizini (Core App)

#### `src/app/` - Routing (Next.js App Router)
Next.js uygulaması için router ve sayfa hiyerarşisinin belirlendiği ana yer.
- **`globals.css`**: Tailwind direktiflerinin (`@tailwind base;` vb.) eklendiği tüm uygulamada geçerli global stil dosyasıdır.
- **`layout.tsx`**: Tüm sayfaları saran ana HTML iskeletini oluşturur (`<html>`, `<body>`, Fontlar). Aynı zamanda uygulamanın arka plan `cron` işlemlerini sunucu tarafında başlatır.
- **`page.tsx`**: Uygulamanın ana giriş noktasıdır. Kullanıcının Zustand durumuna (`useAppStore` -> `currentPage`) bağlı olarak hangi e-ticaret modülü komponentinin (örn: `Orders`, `Dashboard`) dinamik olarak ekranda render edileceğini kontrol eden Single-Page-Application (SPA) hissi veren ana sarmalayıcı (wrapper).

#### `src/app/api/` - Backend API Servisleri (BFF - Backend For Frontend)
Her bir modül için CRUD işlemlerinin yapıldığı ve dış veri alışverişinin sağlandığı Next.js Route Handler dosyalarıdır (örn: `GET`, `POST` fonksiyonları içerir).
*Her bir API route dosyasının karşılık geldiği modül Modül İndeksi bölümünde eşleştirilmiştir.*

#### `src/components/` - Frontend Kullanıcı Arayüzü (React Bileşenleri)
Tüm uygulamanın frontend sayfaları ve bloklarının bulunduğu ana yerdir. Sayfalama Next.js router yerine buradaki componentlerin dinamik yüklenmesiyle yapılır.
*Her bir Component dosyasının karşılık geldiği modül Modül İndeksi bölümünde eşleştirilmiştir.*

#### `src/components/ui/` - Temel Arayüz Bileşenleri (Shadcn UI)
`button.tsx`, `input.tsx`, `dialog.tsx`, `table.tsx` vb. gibi projedeki buton, tablo, form elemanları gibi tekrar kullanılabilir temel "atomik" UI bileşenlerinin (genellikle Radix UI üzerine Tailwind ile) tanımlandığı klasördür.

#### `src/lib/` - Yardımcı Araçlar ve Çekirdek Servisler
- **`db.ts`**: Prisma ORM Client'ın tüm projede tekil (singleton) olarak kullanılmasını sağlayan veritabanı bağlantı servisidir.
- **`db.test.ts`**: Veritabanı bağlantılarının ve fonksiyonlarının doğruluğunu sınayan test dosyasıdır.
- **`utils.ts`**: Sınıf (class) birleştirme (clsx, tailwind-merge) vb. gibi genel geçer yardımcı fonksiyonların bulunduğu dosyadır.
- **`workers/cron.ts`**: Uygulamanın arka plan görevlerini (zamanlanmış işlemler) başlatan mekanizma.
- **`integrations/`**:
  - **`AdapterFactory.ts`**: İlgili pazar yeri entegrasyonu (Trendyol vb.) için Factory pattern ile doğru adaptörü oluşturan tasarım kalıbı sınıfı.
  - **`types.ts`**: Adaptörlerin uyması gereken TypeScript arayüzlerini (interfaces) tanımlar.
  - **`adapters/TrendyolAdapter.ts`**: Trendyol'un API'sine bağlanıp stok, sipariş, ürün çeken özel entegrasyon mantığının (adapter) yazıldığı dosyadır.

#### `src/store/` - Global State Yönetimi (Zustand)
- **`useAppStore.ts`**: Sayfalar arası geçişi (`currentPage`), uygulamanın kenar çubuğunun (Sidebar) açık/kapalı durumunu tutan merkezi state dosyasıdır.
- **`useLicenseStore.ts`**: Kullanıcının uygulamayı kullanabilmesi için gerekli lisansın aktif olup olmadığını kontrol eden state mekanizmasıdır.


## 4. Modül Bazlı Dizin (Module Index - İş Mantığı Eşleştirmesi)

PazarLogic uygulamasında bulunan fiziksel API rotaları ve Component dosyaları, fonksiyonel olarak aşağıdaki e-ticaret iş mantığı modüllerine göre gruplandırılmıştır:

**1. Sipariş Yönetimi ve Operasyon (OMS - Order Management System)**
Siparişlerin alınması, kurallara bağlanması, kargo, fatura ve iade işlemlerinin yönetilmesi.
- **Siparişler:** `src/app/api/orders`, `src/components/Orders.tsx`
- **Sipariş Kuralları:** `src/app/api/smart-rules`, `src/components/SmartOrderRules.tsx`
- **Faturalar:** `src/app/api/invoices`, `src/components/Invoices.tsx`
- **Gönderiler (Kargo):** `src/app/api/shipments`, `src/components/Shipments.tsx`
- **Kargo Fiyatları:** `src/app/api/carrier-rates`, `src/components/CarrierRates.tsx`
- **İadeler:** `src/app/api/returns`, `src/components/Returns.tsx`
- **Fulfillment & Süreç:** `src/app/api/fulfillment`, `src/components/FulfillmentPipeline.tsx`

**2. Ürün ve İçerik Yönetimi (PIM - Product Information Management)**
Ürünlerin yönetilmesi, listeleme kalitesi, kategoriler ve AI destekli ürün verisi optimizasyonu.
- **Ürünler:** `src/app/api/products`, `src/components/Products.tsx`
- **Listeleme Kalitesi:** `src/app/api/listing-quality`, `src/components/ListingQuality.tsx`
- **İçerik Kuralları:** `src/app/api/content-rules`, `src/components/ContentRules.tsx`
- **Toplu İşlemler:** `src/app/api/bulk`
- **Kategori Eşleme:** `src/app/api/category-mappings`
- **AI İçerik Stüdyosu:** `src/app/api/ai-content`, `src/components/AiContentStudio.tsx`
- **Barkod Okuyucu:** `src/app/api/barcode`, `src/components/BarcodeScanner.tsx`
- **Bundle (Paket) Yönetimi:** `src/app/api/bundles`, `src/components/BundleManagement.tsx`
- **Ürün Lansman Takvimi:** `src/app/api/product-launches`, `src/components/ProductLaunchCalendar.tsx`

**3. Stok ve Depo Yönetimi (WMS - Warehouse Management System)**
Depoların yönetimi, stokların senkronizasyonu, tahminler ve tedarik süreçleri.
- **Depolar:** `src/app/api/warehouses`, `src/components/WarehouseManagement.tsx`
- **Stok Senkronizasyonu:** `src/app/api/stock-sync`, `src/app/api/stock-sync-log`, `src/components/StockSync.tsx`
- **Stok/Envanter Tahmini:** `src/app/api/inventory-forecast`, `src/components/InventoryForecast.tsx`
- **Satınalma Siparişleri (PO):** `src/app/api/purchase-orders`, `src/components/PurchaseOrders.tsx`
- **Tedarikçiler:** `src/app/api/suppliers`, `src/components/Suppliers.tsx`
- **Dropshipping:** `src/app/api/dropshipping`, `src/components/Dropshipping.tsx`

**4. Fiyatlandırma, Rekabet ve Finans (Pricing & Finance)**
Akıllı fiyatlandırma algoritmaları, rakip analizi, kar simülasyonları ve çoklu para birimi.
- **Akıllı Fiyatlandırma:** `src/app/api/smart-rules`, `src/components/SmartPricing.tsx` (Fiyat kurallarıyla ilişkili)
- **Fiyat Kuralları:** `src/app/api/price-rules`
- **Fiyat Geçmişi:** `src/app/api/price-history`
- **Dinamik Fiyatlandırıcı (Repricer):** `src/app/api/repricer`, `src/components/DynamicRepricer.tsx`
- **Rakip Fiyatları:** `src/app/api/competitor-prices`, `src/components/CompetitorPrices.tsx`
- **BuyBox Optimizasyonu:** `src/app/api/buy-box`, `src/components/BuyBoxOptimizer.tsx`
- **ROI ve Kar Marjı:** `src/app/api/roi`, `src/components/ROIProfit.tsx`
- **Kar Simülatörü:** `src/app/api/profit-simulator`, `src/components/ProfitSimulator.tsx`
- **Çoklu Para Birimi:** `src/app/api/multi-currency`, `src/components/MultiCurrency.tsx`
- **Fiyatlandırma UI:** `src/components/Pricing.tsx`

**5. Pazar Yeri & Feed Yönetimi (Marketplace & Feeds)**
Veri formatlarının pazar yerlerine (Google, Meta, Amazon vb.) uygun hale getirilmesi.
- **Feed Yönetimi:** `src/app/api/feeds`, `src/components/ProductFeeds.tsx`
- **Feed Şablonları:** `src/app/api/feed-templates`, `src/components/FeedTemplates.tsx`
- **Feed Optimizasyonu & Kalite:** `src/app/api/feed-quality`, `src/components/FeedOptimizer.tsx`

**6. Pazarlama, Satış Artırıcı ve SEO (Marketing & Sales)**
Kampanyalar, sosyal medya ticareti, e-posta, reklam yönetimi ve arama motoru optimizasyonu.
- **Kampanyalar:** `src/app/api/campaigns`, `src/components/Campaigns.tsx`
- **E-posta Kampanyaları:** `src/app/api/email-campaigns`, `src/components/EmailCampaigns.tsx`
- **Sosyal Ticaret:** `src/app/api/social`, `src/components/SocialCommerce.tsx`
- **AI SEO Yönetimi:** `src/app/api/ai-seo`, `src/components/AiSeo.tsx`
- **Reklam Yönetimi:** `src/app/api/advertising`, `src/components/Advertising.tsx`
- **A/B Testleri:** `src/app/api/ab-testing`, `src/components/AbTesting.tsx`

**7. Müşteri İlişkileri ve Destek (CRM)**
Müşteri verileri, iletişim kanalları ve B2B yönetimi.
- **Müşteriler:** `src/app/api/customers`, `src/components/Customers.tsx`
- **B2B Yönetimi:** `src/app/api/b2b`, `src/components/B2BManagement.tsx`
- **Canlı Destek / Chat:** `src/app/api/live-chat`, `src/components/LiveChat.tsx`

**8. Entegrasyon, Otomasyon ve Ayarlar (Core Settings & Integrations)**
Mağaza ayarları, entegrasyonlar, arka plan görevleri ve otomasyon.
- **Entegrasyonlar:** `src/app/api/integrations`, `src/components/IntegrationModal.tsx`, `src/lib/integrations/`
- **Mağazalar:** `src/app/api/stores`
- **Ayarlar:** `src/components/Settings.tsx`
- **Otomasyon (İş Akışları):** `src/app/api/automation`, `src/components/Automation.tsx`, `src/components/DataAutomation.tsx`
- **Webhook'lar:** `src/app/api/webhooks`, `src/components/Webhooks.tsx`
- **İşler (Jobs):** `src/app/api/jobs`
- **Kimlik Doğrulama:** `src/app/api/auth`, `src/components/Auth.tsx`

**9. Analiz, Güvenlik ve Raporlama (Analytics & Security)**
Satış analizi, gösterge paneli, marka güvenliği ve loglar.
- **Dashboard:** `src/app/api/dashboard`, `src/components/Dashboard.tsx`
- **Performans Karnesi:** `src/app/api/performance`, `src/components/PerformanceScorecard.tsx`
- **Raporlar:** `src/app/api/reports`, `src/components/Reports.tsx`
- **Denetim Logu (Audit):** `src/app/api/audit`, `src/components/AuditLog.tsx`
- **Marka Koruma:** `src/app/api/brand-protection`, `src/components/BrandProtection.tsx`

**10. Özel Çözümler ve Vergi (Specialized Modules)**
Vergi, gümrük uyumu, mikro ihracat ve bildirim sistemleri.
- **Vergi ve Uyumluluk:** `src/app/api/tax-compliance`, `src/components/TaxCompliance.tsx`
- **Mikro İhracat:** `src/app/api/micro-exports`, `src/components/MicroExport.tsx`
- **Akıllı Bildirimler (Alerts):** `src/app/api/smart-alerts`, `src/components/SmartAlerts.tsx`
- **Bildirim Merkezi:** `src/app/api/notifications`, `src/components/NotificationCenter.tsx`
- **Lisans:** `src/app/api/license`, `src/components/LicenseActivation.tsx`
