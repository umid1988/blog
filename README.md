# Zerosec blog

Writeup'lar, eslatmalar va yangiliklar uchun shaxsiy blog. [Astro](https://astro.build) asosida qurilgan, GitHub Pages'da ishlaydi.

Hozirgi manzil: https://umid1988.github.io/blog/

## Bo'limlar

| Bo'lim | Papka | Mazmuni |
|---|---|---|
| Writeups | `src/content/writeups/` | Bug bounty va CTF tahlillari |
| Notes | `src/content/notes/` | Texnik eslatmalar va qo'llanmalar |
| News | `src/content/news/` | Yangiliklar |

## Lokal ishga tushirish

Node.js 22.23.4 yoki undan yangi versiya kerak.

```bash
git clone https://github.com/umid1988/blog
cd blog
npm ci
npm run dev
```

Saytni yig'ish va natijani ko'rish:

```bash
npm run build
npm run preview
```

## Yangi post qo'shish

1. Writeup uchun `src/content/writeups/writeup-template.md` faylidan nusxa oling. Fayl nomi post manziliga aylanadi.
2. Fayl boshidagi maydonlarni to'ldiring. `title`, `description` va `date` majburiy.
3. Post ingliz tilida bo'lmasa, `lang` maydonini qo'shing, masalan `lang: uz`.
4. Tayyor bo'lganda `draft: false` qiling. Qoralamalar faqat `npm run dev` da ko'rinadi.

Markdown imkoniyatlari `src/content/notes/markdown-reference.md` faylida ko'rsatilgan.

## Deploy

`main` branch'ga tushgan har bir o'zgarish GitHub Actions orqali avtomatik e'lon qilinadi (`.github/workflows/deploy.yml`).
