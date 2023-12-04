 Ush bo'limda siz mavzularni o'rganasiz:
•- Modellar uchun kanonik URL manzillardan jo'natish
•- Postlar uchun SEO-do'st URL manzillarini belgilang
•- Postlar roʻyxati koʻrinishiga sahifalar qoʻshish
•- Sinfga nisbatan ko'rinishlarni egallash
•- Django bilan elektron pochta xabarlarini yuboring
•- Postlarni elektron pochta orqali almashish uchun Django orqali yuborish
•- Modellardagi shakllar yordamida postlarga sharhlar qo'shish

Ush bobda foydalanilgan barcha Python paketlari manba kodidagi __requirements.txt__ fayliga yordamida
 har bir Python paketini o'rnatish va ularni versiyasini ta'lab qilish  mumkin,
yoki __pip install -r requirements.txt__ buyrug'i bilan barcha talablarni birdaniga o'rnatishingiz mumkin.
>
Modellar uchun kanonik URL manzillardan jo'natish
Veb-saytda bir xil tarkibni ko'plab turli xil sahifalar bo'lishi mumkin. Bizning arizamizda birinchi qism
Har bir post uchun kontent ham postlar roʻyxati sahifasida, ham post uchun sahifasida koʻrsatiladi. Kanonik
URL - manba uchun afzal qilingan URL. Siz uni eng ko'p vakilining URL manzili deb o'ylashingiz mumkin
Muayyan tarkib uchun sahifa. Saytingizda postlarni ko'rgan turli xil sahifalar bo'lishi mumkin, ammo mavjud
post uchun URL sifatida belgilangan yagona URL. Kanonik URL manzillar URL manzilini manziliga manzil berilgan
sahifaning asl nusxasi. Django sizning kompyuteringizda __get_absolute_url()__ usulini qo'llash qiladi
ob'ektning kanonik URL manzilini olish uchun modellar
>
>
Ilovaning URL naqshlarida __post_detail__ URL manzilidan Post ob'ektlari uchun kanonik URL manzilini aniqlash uchun foydalanamiz. Django sizga yordam beradi turli xil URL hal funksiyalarini taqdim etadi
URL dinamiklari ravishdagi o'z nomi va manzil manzillaridan parametrlardan. Biz __reverse()__ yordam dasturidan foydalanamiz
django.urls modullash mumkin.
__reverse()__ funksiyasini import qilish va __get_absolute_url()__ qo'shish uchun blog ilovasining models.py faylini tahrirlash.
>
Olingan qator, blog:post_detail, global miqyosda ilova qilishingiz mumkin
post uchun URL manzili.

Biz
args[self.id] yordamida pozitsion argument sifatida Post obyektining identifikatorini kiritdilar.

-Keling, nashr sanasidan yuklash uchun URL o'zgartiraylik va postlarini URL manzili uchun slug.
Blog ilovasining urls.pyini tahrirlang va qatorni faylga almashtirish: