index.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sticky Notes | Cute Stickers</title>

<style>
:root{
  --primary:#ff9bb8;
  --secondary:#ffe3ec;
  --accent:#e75480;
  --whatsapp:#25D366;
}

*{box-sizing:border-box}

body{
  margin:0;
  font-family:Arial, Helvetica, sans-serif;
  background:#fff7fb;
  color:#333;
}

/* HEADER */
header{
  background:linear-gradient(135deg,var(--primary),var(--secondary));
  padding:45px 20px;
  text-align:center;
}
header h1{margin:0;font-size:38px}
header p{margin-top:10px}

/* LAYOUT */
.container{
  max-width:1100px;
  margin:auto;
  padding:30px 18px;
}
h2{text-align:center;margin-bottom:22px}

/* PRODUCTS */
.products{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
  gap:22px;
}

/* PRODUCT CARD */
.product-card{
  background:#fff;
  border-radius:18px;
  padding:14px;
  position:relative;
  display:flex;
  flex-direction:column;
  box-shadow:0 6px 14px rgba(0,0,0,0.08);
}

/* BADGES */
.badge{
  position:absolute;
  top:12px;
  left:12px;
  background:var(--accent);
  color:#fff;
  font-size:12px;
  padding:4px 10px;
  border-radius:12px;
}
.badge.new{
  background:#ff4d6d;
  animation:pulse 1.3s infinite;
}
@keyframes pulse{
  0%{transform:scale(1)}
  50%{transform:scale(1.1)}
  100%{transform:scale(1)}
}

/* IMAGE SLIDER */
.slider{
  overflow:hidden;
  border-radius:14px;
}
.slider-track{
  display:flex;
  animation:slide 10s infinite;
}
.slider img{
  width:100%;
  height:200px;
  object-fit:cover;
}
@keyframes slide{
  0%{transform:translateX(0)}
  33%{transform:translateX(-100%)}
  66%{transform:translateX(-200%)}
  100%{transform:translateX(0)}
}

/* TEXT */
.product-card h3{
  margin:10px 0 4px;
  text-align:center;
}
.price{
  text-align:center;
  font-weight:bold;
  color:var(--accent);
  margin-bottom:auto;
}

/* WHATSAPP BUTTON */
.whatsapp-btn{
  background:var(--whatsapp);
  color:#fff;
  text-align:center;
  padding:11px;
  border-radius:25px;
  text-decoration:none;
  font-weight:600;
  margin-top:14px;
}

/* ABOUT */
.about{
  background:#fff;
  margin-top:45px;
  padding:26px;
  border-radius:18px;
  box-shadow:0 4px 12px rgba(0,0,0,0.06);
  text-align:center;
}

/* FOOTER */
footer{
  margin-top:55px;
  background:var(--secondary);
  text-align:center;
  padding:25px 15px;
  font-size:14px;
}
footer a{
  color:#333;
  text-decoration:none;
  font-weight:bold;
  margin:0 8px;
}
</style>
</head>

<body>

<header>
  <h1>Sticky Notes</h1>
  <p>Cute • Aesthetic • Custom Stickers 💗</p>
</header>

<div class="container">

<h2>✨ New & Limited Sticker Packs ✨</h2>

<div class="products">

<!-- Ghibli -->
<div class="product-card">
  <span class="badge new">NEW</span>
  <div class="slider">
    <div class="slider-track">
      <img src="https://i.postimg.cc/YC9fD0tF/20260208-203517.jpg">
      <img src="https://i.postimg.cc/NjM7CFgY/20260208-204043.jpg">
      <img src="https://i.postimg.cc/YC9fD0tF/20260208-203517.jpg">
    </div>
  </div>
  <h3>Cute Ghibli Sticker Pack</h3>
  <p class="price">₹36</p>
  <a class="whatsapp-btn" href="https://wa.me/919883676179?text=Hi! I want to order the Cute Ghibli Sticker Pack" target="_blank">Order on WhatsApp</a>
</div>

<!-- Cute Cat -->
<div class="product-card">
  <span class="badge">Limited stock</span>
  <div class="slider">
    <div class="slider-track">
      <img src="https://i.postimg.cc/MTrjQp8w/20260208-200802.jpg">
      <img src="https://i.postimg.cc/JndBkzWM/20260208-200851.jpg">
      <img src="https://i.postimg.cc/PJpvzntG/20260208-201321.jpg">
    </div>
  </div>
  <h3>Cute Cat Sticker Pack</h3>
  <p class="price">₹30 – ₹50</p>
  <a class="whatsapp-btn" href="https://wa.me/919883676179?text=Hi! I want to order the Cute Cat Sticker Pack" target="_blank">Order on WhatsApp</a>
</div>

<!-- Cute Animal -->
<div class="product-card">
  <span class="badge">Limited stock</span>
  <div class="slider">
    <div class="slider-track">
      <img src="https://i.postimg.cc/pVsvbcDj/20260208-195628.jpg">
      <img src="https://i.postimg.cc/j5vpTCJ7/20260208-194348.jpg">
      <img src="https://i.postimg.cc/d1JbgGD0/20260208-194546.jpg">
    </div>
  </div>
  <h3>Cute Animal Sticker Pack</h3>
  <p class="price">₹20 – ₹50</p>
  <a class="whatsapp-btn" href="https://wa.me/919883676179?text=Hi! I want to order the Cute Animal Sticker Pack" target="_blank">Order on WhatsApp</a>
</div>

<!-- Demon Slayer & Marvel -->
<div class="product-card">
  <span class="badge">Limited stock</span>
  <div class="slider">
    <div class="slider-track">
      <img src="https://i.postimg.cc/GtWqn1zJ/20260208-205121.jpg">
      <img src="https://i.postimg.cc/CKMyQjR5/20260208-204610.jpg">
      <img src="https://i.postimg.cc/wB4r4nKk/20260208-202459.jpg">
    </div>
  </div>
  <h3>Demon Slayer & Marvel Pack</h3>
  <p class="price">₹30 – ₹50</p>
  <a class="whatsapp-btn" href="https://wa.me/919883676179?text=Hi! I want to order the Demon Slayer & Marvel Sticker Pack" target="_blank">Order on WhatsApp</a>
</div>

</div>

<div class="about">
  <h2>💌 About Sticky Notes</h2>
  <p>
    Sticky Notes is a small creative sticker brand bringing you cute,
    aesthetic & customized stickers made with love ✨  
    <br><br>
    Stay tuned with us for new launches 💕
  </p>
</div>

</div>

<footer>
  <p>
    <a href="https://wa.me/919883676179">WhatsApp</a> |
    <a href="https://www.instagram.com/sticky_note_08">Instagram</a> |
    <a href="mailto:saha.vb2018@gmail.com">Email</a>
  </p>
  <p>© 2026 Sticky Notes • Made with love 💗</p>
</footer>

</body>
</html>
