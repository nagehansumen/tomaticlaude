# TO-MA-TI — website

Domates soslu pizza markası TO-MA-TI için mobile-first, scroll-driven marka sitesi.
Tek dosyalık statik yapı: dış JS kütüphanesi yok, build adımı yok.

---

## Dosyalar

| Dosya | Ne işe yarar |
|---|---|
| `index.html` | Sitenin tamamı. Görseller (logo, nine, kutu fotoğrafları) base64 olarak gömülü. |
| `privacy.html` | Gizlilik politikası — **taslak**, hukuk onayı gerekiyor. |
| `kvkk.html` | KVKK aydınlatma metni — **taslak**, hukuk onayı gerekiyor. |
| `404.html` | Markalı hata sayfası. |
| `vercel.json` | `cleanUrls` açık: `/privacy` ve `/kvkk` uzantısız çalışır. |

---

## Yayınlama

### Vercel
1. Klasörü olduğu gibi bir GitHub reposuna at.
2. Vercel → Add New Project → repoyu seç.
3. Framework Preset: **Other**. Build Command ve Output Directory **boş kalsın**.
4. Deploy.

Kök adres `index.html` dosyasını sunar. Build komutu tanımlarsan Vercel var olmayan bir çıktı klasörü arar ve 404 verir — bu ayarın boş kalması önemli.

### Alternatif
Netlify, Cloudflare Pages, GitHub Pages veya herhangi bir statik sunucu. Dosyaları yüklemek yeterli.

### Lokal önizleme
Dosyaya çift tıklamak yeterli. Sunucu üzerinden görmek istersen:
```
python3 -m http.server 8000
```

---

## İçeriği güncelleme (CMS'siz)

`index.html` içinde script bloğunun en başındaki iki obje tüm içeriği yönetir.

**`SITE`** — çalışma saatleri, para birimi, Instagram kullanıcı adı, rezervasyon kuralları:
```js
hours: {0:[12,23], 1:[12,23], ... 5:[12,24], 6:[12,24]}   // 0 = Pazar, [açılış, kapanış]
reservation: {maxGuests:10, slotMinutes:30, maxDaysAhead:60}
```
Saat aralıkları buradan değişir; rezervasyon slotları otomatik yeniden üretilir. Son oturum kapanıştan 1 saat önce biter.

**`MENU`** — kategoriler, filtreler ve tüm ürünler. Yeni ürün eklemek için diziye bir satır eklemek yeterli:
```js
{id:'yeni', cat:'pizza', name:'Ürün Adı', desc:'İçindekiler.', quip:'Muzip tek cümle.',
 price:480, tags:['veg','signature'], featured:true, art:'pizza', accent:'#FF3131'}
```
- `cat`: `pizza` | `drink` | `dessert`
- `tags`: `veg` | `spicy` | `signature` | `nonalc` — filtreler bunlara göre çalışır
- `featured: true` → ana sayfadaki "Öne çıkanlar" bandında görünür
- `art`: `pizza` | `glass` | `tart` — kart illüstrasyonu bu değere göre çizilir
- `accent`: illüstrasyondaki dolgu rengi

Fiyatlar şu an temsilîdir, gerçek fiyatlarla değiştirilmeli.

### Gerçek CMS'e taşımak
`SITE` ve `MENU` objeleri birebir JSON'dur. Sanity / Contentful / Supabase'e taşındığında tek yapılacak, sayfa açılışında bu iki objeyi `fetch` ile doldurup menü render fonksiyonunu tekrar çağırmak.

---

## Rezervasyon sistemi

Form şu anda **demo modda**: kayıtlar tarayıcının `localStorage` alanına yazılır, sunucuya gitmez.
Canlıya alırken değiştirilecek tek yer `saveReservation()` fonksiyonudur (script içinde `15 · REZERVASYON` bloğu).

```js
function saveReservation(payload){
  return fetch('/api/reservations', {
    method:'POST',
    headers:{'Content-Type':'application/json'},
    body: JSON.stringify(payload)
  }).then(function(r){ if(!r.ok) throw new Error('http'); return r.json(); });
}
```

Fonksiyonun gönderdiği payload:

| Alan | Tip |
|---|---|
| `full_name` | text |
| `email` | text |
| `phone` | text |
| `reservation_date` | date (YYYY-MM-DD) |
| `reservation_time` | text (HH:MM) |
| `guest_count` | int |
| `seating_preference` | text (`ic` \| `dis`) |
| `special_note` | text |
| `marketing_consent` | bool |

### Supabase tablosu

```sql
create table reservations (
  id uuid primary key default gen_random_uuid(),
  full_name text not null,
  email text not null,
  phone text not null,
  reservation_date date not null,
  reservation_time text not null,
  guest_count int not null check (guest_count between 1 and 10),
  seating_preference text not null default 'ic',
  special_note text,
  marketing_consent boolean not null default false,
  status text not null default 'pending',   -- pending | confirmed | cancelled
  created_at timestamptz not null default now()
);

alter table reservations enable row level security;

-- herkes talep oluşturabilir, kimse okuyamaz
create policy "insert_only" on reservations for insert to anon with check (true);
```

Okuma yetkisi yalnızca servis anahtarına verilmeli; masaları yönetecek ekip için ayrı bir panel gerekir.

Müsaitlik şu an sahte veriyle çalışıyor (aynı tarih hep aynı dolu saatleri gösterir). Gerçek müsaitlik için `buildSlots()` içindeki `full` kontrolü, o tarihe ait `reservations` kayıtlarını çeken bir sorguyla değiştirilmeli.

---

## Erişilebilirlik ve hareket

- Tüm scroll animasyonları `prefers-reduced-motion` ayarına uyar; kapalıyken bölümler sabit son görselleriyle gelir ve sayfa kısalır.
- Mobil menüde focus trap ve Escape ile kapanma var.
- Form hataları `aria-live` ile duyurulur, etiketler placeholder değil gerçek `<label>`.
- Dokunma alanları en az 44×44 px, form yazıları 16 px.

---

## Yayına almadan önce yapılacaklar

1. **Fontları self-host et.** Şu an Google Fonts'tan çekiliyor. Bricolage Grotesque ve Manrope'u woff2 olarak indirip subset'lemek (latin + latin-ext) Lighthouse mobil performansı için gerekli.
2. **Gerçek fiyatları gir.**
3. **Mekân fotoğraflarını ekle.** Galeri bölümünde iki kart "fotoğraf alanı" olarak işaretli; marka çekimi geldiğinde değişecek.
4. **İletişim bilgilerini güncelle.** Adres, telefon, e-posta ve `index.html` içindeki structured data (JSON-LD) şu an örnek değer taşıyor.
5. **Instagram bağlantısı.** Grid şu an illüstrasyonlu fallback ile çalışıyor; gerçek akış için Instagram Basic Display API veya CMS'ten beslenen bir grid gerekir.
6. **Yasal metinleri hukukçuya okut.** `privacy.html` ve `kvkk.html` şablondur.
7. **Open Graph görseli.** `<meta property="og:image">` şu an `/og/tomati-og.jpg` adresini gösteriyor; 1200×630 px bir görsel eklenmeli.

---

Hazırlayan: PAS Creative Studio
