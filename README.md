# UzbCar - Toshkent 3D Avtomobil Haydash Simulyatori 🚗🇺🇿

Zamonaviy Next.js (App Router), Tailwind CSS, Three.js, React Three Fiber (@react-three/fiber), @react-three/drei va Lucide React kutubxonalari asosida yaratilgan interaktiv 3D avtomobil haydash o'yini.

---

## 🌟 Asosiy Imkoniyatlar (Key Features)

### 1. 10 ta Afsonaviy Avtomobillar (10 Iconic Cars)
- 🚘 **Chevrolet Gentra (Lacetti)** - O'zbekiston ko'chalarining mutlaq afsonasi
- 🚐 **Chevrolet Damas** - Xalq tezyurari va Toshkent marshrutkasi
- 🚙 **Chevrolet Cobalt** - Toshkent taksisi va mustahkam tulpor
- 🚗 **Daewoo Nexia 2 (DOHC)** - Klassik o'zbek sedani, yo'llar pahlavoni
- 🚙 **Chevrolet Tracker 2** - Zamonaviy shahar krossoveri va turbo kuch
- 🚙 **Chevrolet Captiva** - Katta va salobatli 7 o'rindiqli SUV
- 🏎️ **Chevrolet Malibu 2 Turbo** - Biznes klass va Toshkent ko'rki
- 🏎️ **Lamborghini Huracan EVO** - Tezlik shaytoni va superkar afsonasi (330 km/s)
- 🏎️ **BMW M5 CS** - Bavariya yirtqichi, 627 ot kuchi va drift ustasi
- 🏎️ **Mercedes-Benz E63 S AMG** - Afsonaviy AMG V8 quvvati va hashamat

### 2. 3D Interaktiv Garaj va Showroom (Car Selector)
- 3D aylanuvchi platformada mashinani 360° tomosha qilish
- Avtomobil texnik xususiyatlari (Maksimal tezlik, 0-100 tezlanish, Dvigatel quvvati)
- Kuzov rangini tanlash imkoniyati (Oq, Mokriy Asfalt, Qora, Sariq taksi, Qizil, Moviy va h.k.)
- 4 xil ob-havo va vaqt tanlovi:
  - ☀️ **Kunduzi** (Oftobli yorug' Toshkent)
  - 🌙 **Tun** (Tungi chiroqlar, projektorlar va neonlar)
  - 🌧️ **Yomg'irli** (Haqiqiy tomchilar va yaltiroq nam asfalt)
  - ❄️ **Qorli** (Yumshoq qor zarralari va qishki atmosfera)
- "O'yinni Boshlash" tugmasi, konfetti animatsiyasi va o'zbekcha maslahatlar bilan yuklanish jarayoni.

### 3. Toshkent Shahri 3D Muhiti (City Environment)
- 🗼 **Toshkent Teleminorasi (Tashkent TV Tower)** - Balandligi bo'yicha mintaqadagi eng yirik inshoot: 3 ta ulkan pylon (shtatlar), "Koinot" aylanma restorani, yuqori kuzatuv maydoni, qizil-oq shtrixli shpil va tungi miltillovchi mayoq chirog'i!
- 🏢 Toshkent City biznes markazi osmono'par binolari va oynaviy fasadlar
- 🏘️ O'zbekona ko'p qavatli turar-joy domlari ("Domlar")
- 🚇 Toshkent metro bekati yer usti kirish paviloni
- 🛣️ Katta Amir Temur va Navoiy shoh ko'chalari, Toshkent halqa yo'li (THAY), piyodalar o'tish yo'laklari (Zebra), yo'l belgilari
- 🌳 Ko'kalamzorlashtirilgan xiyobonlar, chinor va manzarali daraxtlar
- 💡 Tungi ko'cha chiroqlari va svetoforlar

### 4. Haqiqiy Fizika va Boshqaruv Mexanikasi
- Aylanuvi animatsiyali disklar va rezina shinalar
- Old g'ildiraklarning burilish burchagi (Steering angle)
- Avtomatik uzatmalar qutisi (P, R, N, 1, 2, 3, 4, 5, 6) va RPM hisoblagich
- Kuchli tormoz va qo'l tormozi (Shift/Space) yordamida haqiqiy drift
- Avarinka chiroqlari (X) va old faralar (L)
- Dinamik quvib yuruvchi kamera (Chase cam) tezlik oshganda uzoqlashadi va ko'rish maydonini (FOV) kengaytiradi. 4 xil kamera burchagi (C).

### 5. Piyoda Yurish Rejimi (Character Walk Mode)
- Istalgan vaqtda **[F]** tugmasi orqali mashinadan tushish
- Milliy sport kiyimidagi haydovchi qahramon 3D modeli (yugurish va qadam animatsiyasi)
- Shaharni piyoda aylanib tomosha qilish
- Mashina yoniga kelganda yana **[F]** bosib rulga o'tirish

### 6. O'yin Davomida Mashinani Almashtirish (Garage Modal)
- **[B]** tugmasi bosilganda xohlagan boshqa avtomobilga restart qilmasdan to'g'ridan-to'g'ri o'tish!

### 7. Web Audio API Ovoz Sintezi
- Tashqi katta audio fayllarsiz, brauzerning o'zida sof matematik Web Audio osillyatorlar orqali generatsiya qilinadigan dvigatel ovozi (RPM va tezlikka qarab ohang o'zgaradi), tormoz chirqillashi, avarinka chertilishi va klakson (Fa-fa!).

---

## 🎮 Boshqaruv Tugmalari (Controls)

| Tugma | Vazifasi |
|---|---|
| **W** yoki **↑** | Gaz (Oldinga harakatlanish) |
| **S** yoki **↓** | Tormoz / Orqaga harakatlanish |
| **A** yoki **←** | Rulni chapga burish |
| **D** yoki **→** | Rulni o'ngga burish |
| **Shift** yoki **Space** | Qo'l tormozi / Drift rejimi |
| **X** | Avarinka chiroqlarini yoqish / o'chirish |
| **F** | Mashinadan tushish / Mashinaga minish |
| **B** | Mashinani almashtirish menyusi (Garaj) |
| **C** | Kamera rejimlarini almashtirish (Chase, Close, Hood, Top) |
| **L** | Old faralarni yoqish / o'chirish |
| **H** | Signal chalish (Horn / Fa-fa!) |

---

## 🚀 Ishga Tushirish (How to Run)

Loyiha to'liq tayyor, uni quyidagi buyruq orqali ishga tushirishingiz mumkin:

```bash
npm run dev
```

Brauzerda oching: [http://localhost:3000](http://localhost:3000)
# uzbhavecaar
