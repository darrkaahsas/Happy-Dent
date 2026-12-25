# Happy Dent Smile Care – Website

Ek hi file ki website: `index.html`. CSS, JavaScript, icons aur photos sab isi ke andar hain. Koi install ya build nahi chahiye.

## Kholna
ZIP extract karo aur `index.html` ko Chrome me kholo. (Sirf Google Fonts ke liye internet chahiye.)

## Free me live karna

**Netlify:** app.netlify.com/drop kholo aur extract kiya hua folder drag karke chhod do.

**GitHub Pages:**
1. Nayi repository banao.
2. `index.html` upload karo.
3. Settings → Pages → Branch `main` → Save.

## Number badalna
`index.html` me `<script>` ke shuru me:

```js
const CLINIC_WHATSAPP = "917415115979";   // 91 + 10 digit
const CLINIC_PHONE = "074151 15979";      // call aur screen par dikhne wala number
```

Buttons me likha number page khulte hi inhi do lines se update ho jata hai.

## Patient reviews jodna
Website me koi nakli review nahi hai. Asli patient ki permission lekar `REVIEWS` list me jodo:

```js
const REVIEWS = [
  { name: "Patient ka naam", place: "Seoni", stars: 5, text: "Unke apne shabd" },
];
```

2 ya zyada review hone par left/right arrows apne aap aa jayenge.

## Services badalna
`SERVICES` list me naam jodo ya hatao. Cards, tabs aur dono forms apne aap update honge. Heading "All 20 Treatments" ko bhi haath se badalna.

## Photo badalna
Nayi photo `index.html` ke saath hi rakho (alag folder nahi). Phir us `<img>` ke `src="data:..."` ko `src="photo-ka-naam.jpg"` kar do. Upload karte waqt photo bhi saath me upload karo.

## Form kaise kaam karta hai
Form ka data kisi server par save nahi hota. WhatsApp me ready message khulta hai aur patient ko **Send** dabana hota hai. Slot tabhi pakka hai jab clinic reply kare.

## Live karne se pehle doctor se confirm karo
- [ ] Phone / WhatsApp number 074151 15979 sahi hai
- [ ] Timing: roz 9:00 AM – 9:30 PM
- [ ] Saari 20 services clinic me hoti hain
- [ ] Laser aur Digital X-Ray machine clinic me hai, aur "painless" likhna theek hai
- [ ] Doctor ka naam aur degree: Dr. Swati Thakur, BDS
- [ ] Spelling: "Aravat" ya "Airavat" Building (Instagram post me "Airavat" hai)
- [ ] Photos (certificate wali photo me dikh rahe vyakti samet) website par lagane ki permission
- [ ] Before/After patient photos tabhi lagao jab patient ki likhit permission ho (abhi nahi lagayi)
