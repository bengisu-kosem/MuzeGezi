# MüzeGezi — Türkiye Müze Keşif ve Grup Gezi Planlama Sistemi

> Semantik Bilgi Yönetimi Dersi Bitirme Projesi  
> Web Tasarımı ve Kodlama Programı · Nisan 2025

Kullanıcıların Türkiye'deki müzeleri keşfedip grup gezi etkinlikleri oluşturabildiği, aynı verinin XML → HTML → RDF teknoloji katmanlarında ifade edildiği statik web uygulaması.

**Canlı Demo:** `https://<kullanici-adi>.github.io/<repo-adi>/`

---

## Proje Özeti

| Katman | Teknoloji | Dosya |
|--------|-----------|-------|
| Veri yapısı | XML + XSD | `museums.xml`, `events.xml`, `reviews.xml`, `schema.xsd` |
| Arayüz | HTML5 + CSS3 + JavaScript | `index.html` |
| Semantik veri | RDF Turtle | `data.ttl` |
| Rapor | PDF | `proje_raporu.pdf` |

**Veri seti:** 12 gerçek Türk müzesi · 12 grup gezi etkinliği · 20 kullanıcı yorumu · 400+ RDF triple

---

## Dosya Yapısı

```
muzegezi/
├── index.html          ← Ana sayfa (SPA — tek dosya)
├── museums.xml         ← Müze veritabanı
├── events.xml          ← Etkinlik veritabanı
├── reviews.xml         ← Kullanıcı yorumları
├── schema.xsd          ← XML doğrulama şeması
├── data.ttl            ← RDF semantik veri (Turtle)
├── proje_raporu.pdf    ← Detaylı proje raporu
└── README.md           ← Bu dosya
```

---

## Kurulum ve Çalıştırma

### Yöntem 1 — GitHub Pages (Önerilen)

```bash
# 1. Repoyu klonla
git clone https://github.com/<kullanici-adi>/muzegezi.git
cd muzegezi

# 2. Dosyaları GitHub'a push et
git add .
git commit -m "İlk yükleme"
git push origin main

# 3. GitHub Pages'i etkinleştir:
#    Repo → Settings → Pages → Branch: main → / (root) → Save
```

Birkaç dakika içinde `https://<kullanici-adi>.github.io/muzegezi/` adresinde yayınlanır.

### Yöntem 2 — Yerel Sunucu

`fetch()` API'si `file://` protokolünde CORS hatası verir; mutlaka bir HTTP sunucusu üzerinden çalıştırın:

```bash
# Python ile
cd muzegezi/
python3 -m http.server 8080
# → http://localhost:8080

# Node.js ile (npx gerekli)
npx serve .
# → http://localhost:3000
```

### Yöntem 3 — Okul Sunucusu

Tüm dosyaları okul tarafından sağlanan alan üzerindeki web klasörüne FTP/SFTP ile yükleyin.  
Dosyaların hepsi aynı dizinde olmalıdır.

---

## Özellikler

### Müzeler Sekmesi
- Tür ve şehir bazlı filtreleme
- Anlık arama (ad, şehir, tür, açıklama)
- Her karta tıklayınca: çalışma saatleri, açık etkinlikler, Google Maps linki
- `museums.xml` ve `data.ttl` indirme butonları

### Etkinlikler Sekmesi
- Durum filtresi (Açık / Dolu / Tamamlandı)
- Anlık kapasite doluluk çubuğu
- Oylama sayısı görüntüleme
- Her karta tıklayınca: katılımcı listesi, detaylı kapasite bilgisi

### Yorumlar Sekmesi
- 5 yıldızlı puan sistemi
- Kullanıcı avatarı (baş harfler)
- Yararli oy sayısı

---

## XML Doğrulama

```bash
pip install lxml

python3 -c "
from lxml import etree
for xml, xsd in [('museums.xml','schema.xsd'),('events.xml','schema.xsd'),('reviews.xml','schema.xsd')]:
    schema = etree.XMLSchema(etree.parse(xsd))
    doc    = etree.parse(xml)
    print('✓ GEÇERLİ' if schema.validate(doc) else '✗ HATA', xml)
"
```

---

## RDF Doğrulama

```bash
pip install rdflib

python3 -c "
from rdflib import Graph
g = Graph()
g.parse('data.ttl', format='turtle')
print(f'Toplam triple: {len(g)}')
# >> Toplam triple: 400
"
```

---

## Semantik Anotasyonlar

`index.html` RDFa 1.1 ile işaretlenmiştir:

```html
<!-- Sayfa düzeyinde vocab tanımı -->
<body vocab="https://schema.org/" typeof="WebSite">

<!-- Müze kartı RDFa -->
<div typeof="schema:Museum"
     resource="http://muzegezi.org/resource/MUZ001">
  <div property="schema:name">Anadolu Medeniyetleri Müzesi</div>
  <div property="schema:addressLocality">Ankara</div>
</div>
```

HTML `<head>` içinde RDF veri dosyasına bağlantı:

```html
<link rel="meta" type="text/turtle"
      title="MüzeGezi RDF Verisi" href="data.ttl"/>
```

---

## Kullanılan Namespace'ler

| Prefix | URI |
|--------|-----|
| `mg:` | `http://muzegezi.org/ontology#` |
| `mgr:` | `http://muzegezi.org/resource/` |
| `dc:` | `http://purl.org/dc/elements/1.1/` |
| `schema:` | `https://schema.org/` |
| `geo:` | `http://www.w3.org/2003/01/geo/wgs84_pos#` |
| `owl:` | `http://www.w3.org/2002/07/owl#` |

---

## Tarayıcı Uyumluluğu

| Tarayıcı | Destek |
|----------|--------|
| Chrome 90+ | ✓ |
| Firefox 88+ | ✓ |
| Safari 14+ | ✓ |
| Edge 90+ | ✓ |

---

## Lisans

Bu proje akademik amaçlıdır. Veriler eğitim amacıyla derlenmiştir.
