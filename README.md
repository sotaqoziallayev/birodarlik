# Birodarlik majmuasi — lid sayti

Sergeli, Quruvchilar metrosi yonidagi kadastri tayyor uylar uchun aksiya sahifasi (31-dekabrgacha).

**Sayt:** https://sotaqoziallayev.github.io/birodarlik/

## Nimalar bor
- Aksiya taklifi va 31-dekabrgacha taymer
- To'lov shartlari, sovg'alar (Chevrolet Malibu, maishiy texnika)
- Haqiqiy dron suratlari, kontaktlar
- Lid formasi: ism, telefon, xonalar soni, to'lov turi + UTM teglari

## Lidlar qayerga tushadi
Forma ma'lumotlari Google Sheets'dagi **"Birodarlik — lidlar"** jadvaliga (varaq: `Lidlar`) avtomatik yoziladi.
Buni jadvalga ulangan Apps Script loyihasi (**"Birodarlik lid qabul qilgich"**) bajaradi.

## Sozlamalar
Hammasi `index.html` oxiridagi `CONFIG` blokida:

| Kalit | Nima |
|---|---|
| `SHEETS_URL` | Apps Script web app havolasi (lidlar shu yerga yuboriladi) |
| `DEADLINE` | Aksiya tugash vaqti |
| `PHONE`, `ADDRESS`, `HOURS` | Kontaktlar |
| `MAP_URL`, `INSTAGRAM_URL`, `TELEGRAM_URL` | Havolalar |

O'zgartirish: GitHub'da `index.html` → qalam belgisi → `CONFIG`ni tahrirlang → **Commit changes**. Sayt 1–2 daqiqada yangilanadi.

## Apps Script'ni qayta e'lon qilish
Skript kodini o'zgartirsangiz: Apps Script → **Deploy → Manage deployments** → qalam → Version: **New version** → **Deploy**. Havola o'zgarmaydi.

## Reklama
Reklama havolalariga UTM qo'shing, masalan:
`?utm_source=instagram&utm_medium=cpc&utm_campaign=malibu`
