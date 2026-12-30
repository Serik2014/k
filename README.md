# VIBE VIDEO

Uzbek tilidagi AI video generator interfeysi. Prompt asosida video yaratish uchun Cloudflare Pages Functions va Replicate API ishlatiladi.

## Deploy
1. GitHub branch: `vibe-video`.
2. Cloudflare Pages'da shu repo va branchni ulang. Build command bo‘sh, output directory `/`.
3. Settings → Environment variables'da `REPLICATE_API_TOKEN` ni secret qilib qo‘shing. Ixtiyoriy: `REPLICATE_MODEL` (standart: `minimax/video-01`).
4. Deploy qiling.

GitHub Pages server funksiyalarni bajarmaydi; Cloudflare Pages kerak. Tokenni frontendga yoki GitHub'ga yozmang. Model slug/input parametrlari Replicate'dagi mavjud model sxemasiga mos bo‘lishi shart. Hozircha deploy qilinmagan.
