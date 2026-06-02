html
<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LUSH - Fresh Handmade Cosmetics</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&family=Playfair+Display:wght@400;700&family=DM+Sans:wght@500;700&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:'Inter',sans-serif;color:#2D2D2D;background:#FAF8F5}
h1,h2,h3{font-family:'Playfair Display',serif;font-weight:700}
.container{max-width:1280px;margin:0 auto;padding:0 20px}
.btn{display:inline-block;padding:12px 24px;font-family:'DM Sans',sans-serif;font-weight:600;font-size:14px;text-transform:uppercase;border-radius:50px;border:none;cursor:pointer;text-decoration:none}
.btn-primary{background:#00694E;color:white}
.btn-secondary{background:transparent;color:#00694E;border:2px solid #00694E}
.barra-top{background:#00694E;color:white;text-align:center;padding:8px;font-size:12px}
.header{background:white;border-bottom:1px solid #E0D8D0;padding:15px 20px;display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;max-width:1280px;margin:0 auto}
.nav{display:flex;gap:20px;list-style:none;flex-wrap:wrap}
.nav a{font-family:'DM Sans',sans-serif;font-size:13px;font-weight:600;color:#2D2D2D;text-transform:uppercase;text-decoration:none}
.nav a:hover{color:#00694E}
.logo{text-align:center}
.logo-nome{font-family:'Playfair Display',serif;font-size:28px;font-weight:700;letter-spacing:2px}
.logo-sotto{font-size:10px;text-transform:uppercase;color:#999;letter-spacing:3px}
.hero{min-height:500px;display:flex;align-items:center;background:linear-gradient(135deg,#FAF8F5,#F5F0EB);padding:40px 20px}
.hero-inner{display:flex;align-items:center;gap:60px;max-width:1280px;margin:0 auto;flex-wrap:wrap}
.hero-testo{flex:1;min-width:300px}
.badge{display:inline-block;font-size:11px;font-weight:600;text-transform:uppercase;color:#00694E;background:rgba(0,105,78,0.1);padding:6px 14px;border-radius:50px;margin-bottom:16px}
.hero h1{font-size:60px;margin-bottom:16px}
.hero h1 span{color:#00694E}
.hero p{font-size:18px;color:#6B6B6B;line-height:1.6;margin-bottom:24px}
.hero-cta{display:flex;gap:12px;flex-wrap:wrap}
.prodotto-card{background:white;border-radius:16px;box-shadow:0 10px 30px rgba(0,0,0,0.1);max-width:320px;overflow:hidden}
.prodotto-img{width:320px;height:320px;background:linear-gradient(135deg,#F5F0EB,#FAF8F5);display:flex;align-items:center;justify-content:center;font-size:60px;color:white}
.prodotto-cerchio{width:150px;height:150px;border-radius:50%;background:radial-gradient(circle,#FFC145,#F5A623);display:flex;align-items:center;justify-content:center;font-size:50px}
.prodotto-info{padding:16px;text-align:center}
.prodotto-badge{display:inline-block;font-size:11px;text-transform:uppercase;color:#D4880F;background:rgba(245,166,35,0.1);padding:4px 12px;border-radius:50px;margin-bottom:8px}
.prodotto-nome{font-family:'Playfair Display',serif;font-size:18px;margin:8px 0 4px}
.prodotto-prezzo{font-family:'DM Sans',sans-serif;font-weight:700;color:#00694E;font-size:20px}
.sezione{padding:60px 20px}
.sezione-titolo{text-align:center;font-size:36px;margin-bottom:8px}
.sezione-sottotitolo{text-align:center;color:#6B6B6B;max-width:600px;margin:0 auto 40px;font-size:16px}
.grid-valori{display:grid;grid-template-columns:repeat(4,1fr);gap:20px;max-width:1280px;margin:0 auto}
.card-valore{background:white;border-radius:12px;padding:30px;text-align:center;box-shadow:0 2px 4px rgba(0,0,0,0.06)}
.cerchio-icona{width:56px;height:56px;border-radius:50%;background:#F5F0EB;display:flex;align-items:center;justify-content:center;margin:0 auto 16px;font-size:24px}
.card-valore h3{font-size:18px;margin-bottom:12px}
.card-valore p{font-size:13px;color:#6B6B6B;line-height:1.6;margin-bottom:16px}
.badge-verde{display:inline-block;font-size:11px;font-weight:600;text-transform:uppercase;padding:4px 12px;border-radius:50px;background:#00694E;color:white}
.sfondo-bianco{background:white}
.grid-prodotti{display:grid;grid-template-columns:repeat(4,1fr);gap:20px;max-width:1280px;margin:0 auto}
.card-prodotto{background:#FAF8F5;border-radius:12px;overflow:hidden;text-decoration:none;color:inherit;transition:all 0.3s}
.card-prodotto:hover{transform:translateY(-3px);box-shadow:0 4px 12px rgba(0,0,0,0.1)}
.prod-img{height:250px;background:linear-gradient(135deg,#F5F0EB,#FAF8F5);display:flex;align-items:center;justify-content:center;position:relative}
.prod-placeholder{width:70px;height:70px;border-radius:50%;background:#F5A623;display:flex;align-items:center;justify-content:center;font-size:30px;color:white}
.prod-badge{position:absolute;top:8px;left:8px;display:flex;flex-direction:column;gap:4px}
.bdg{display:inline-flex;padding:3px 8px;font-size:10px;font-weight:600;text-transform:uppercase;border-radius:50px;color:white}
.bdg-marrone{background:#8D6E63}
.bdg-verde{background:#4CAF50}
.bdg-arancio{background:#F5A623}
.bdg-rosa{background:#E91E63}
.prod-info{padding:14px}
.prod-categoria{font-size:11px;color:#999;text-transform:uppercase}
.prod-nome{font-family:'Playfair Display',serif;font-size:16px;margin:8px 0}
.prod-recensioni{display:flex;align-items:center;gap:4px;font-size:13px;margin-bottom:8px}
.stelle{color:#F5A623}
.num-recensioni{color:#999;font-size:11px}
.prod-desc{font-size:12px;color:#6B6B6B;line-height:1.5;margin-bottom:10px}
.prod-footer{display:flex;align-items:center;justify-content:space-between;padding-top:10px;border-top:1px solid #F0EBE5}
.prod-prezzo{font-family:'DM Sans',sans-serif;font-weight:700;color:#00694E;font-size:18px}
.footer{background:#2D2D2D;color:rgba(255,255,255,0.8)}
.footer-news{padding:40px 20px;border-bottom:1px solid rgba(255,255,255,0.1);display:flex;align-items:center;justify-content:space-between;gap:30px;flex-wrap:wrap;max-width:1280px;margin:0 auto}
.footer-news h3{color:white;margin-bottom:8px;font-size:18px}
.footer-news p{color:rgba(255,255,255,0.6);font-size:13px}
.news-form{display:flex;gap:8px;flex-wrap:wrap}
.news-input{padding:10px 16px;border-radius:50px;border:none;min-width:200px;font-family:'Inter',sans-serif}
.btn-arancio{background:#F5A623;color:white}
.btn-arancio:hover{background:#FFC145}
.footer-grid{display:grid;grid-template-columns:2fr 1fr 1fr 1fr;gap:30px;max-width:1280px;margin:0 auto;padding:40px 20px}
.footer-logo{font-family:'Playfair Display',serif;font-size:24px;color:white;text-decoration:none}
.footer-tag{font-size:11px;color:rgba(255,255,255,0.4);text-transform:uppercase;letter-spacing:2px;margin:4px 0 12px}
.footer-about{font-size:13px;color:rgba(255,255,255,0.6);line-height:1.6;margin-bottom:12px}
.footer-social{display:flex;gap:10px}
.footer-social a{color:rgba(255,255,255,0.6);text-decoration:none;font-size:20px}
.footer-links h4{color:white;font-size:13px;margin-bottom:12px}
.footer-links ul{list-style:none}
.footer-links li{margin-bottom:6px}
.footer-links a{color:rgba(255,255,255,0.6);font-size:13px;text-decoration:none}
.footer-bottom{text-align:center;padding:16px 20px;border-top:1px solid rgba(255,255,255,0.1);font-size:12px;color:rgba(255,255,255,0.4)}
@media(max-width:900px){
  .grid-valori,.grid-prodotti{grid-template-columns:repeat(2,1fr)}
  .hero-inner{flex-direction:column;text-align:center}
  .hero-cta{justify-content:center}
  .footer-grid{grid-template-columns:1fr 1fr}
}
@media(max-width:600px){
  .grid-valori,.grid-prodotti{grid-template-columns:1fr}
  .hero h1{font-size:36px}
  .footer-grid,.footer-news{flex-direction:column;text-align:center}
  .news-form{width:100%}
  .news-input{flex:1}
}
</style>
</head>
<body>

<div class="barra-top">✦ Spedizione gratuita per ordini sopra €50 ✦</div>

<div class="header">
<nav><ul class="nav">
<li><a href="#">Bagno</a></li>
<li><a href="#">Doccia</a></li>
<li><a href="#">Cura Corpo</a></li>
<li><a href="#">Regali</a></li>
<li><a href="#">Valori</a></li>
</ul></nav>
<div class="logo"><div class="logo-nome">LUSH</div><div class="logo-sotto">Fresh Handmade Cosmetics</div></div>
<div style="display:flex;gap:4px;font-size:18px">🔍 👤 🛒</div>
</div>

<div class="hero">
<div class="hero-inner">
<div class="hero-testo">
<span class="badge">✦ Nuova Collezione</span>
<h1>L'Arte del <span>Bagno</span></h1>
<p>Scopri le nostre iconiche bombe da bagno, realizzate a mano con ingredienti freschi e oli essenziali puri.</p>
<div class="hero-cta">
<a class="btn btn-primary" href="#">Scopri le Bombe</a>
<a class="btn btn-secondary" href="#">Esplora Bagno</a>
</div>
</div>
<div class="prodotto-card">
<div class="prodotto-img"><div class="prodotto-cerchio">✦</div></div>
<div class="prodotto-info">
<span class="prodotto-badge">★ Iconico</span>
<p class="prodotto-nome">Bomba da Bagno Intergalactic</p>
<p class="prodotto-prezzo">€8,95</p>
</div>
</div>
</div>
</div>

<div class="sezione">
<div class="sezione-titolo">Fresco, Fatto a Mano, <span style="color:#00694E">Etico</span></div>
<div class="sezione-sottotitolo">Ogni prodotto Lush nasce da ingredienti freschi, scelte etiche e un profondo rispetto per le persone, gli animali e il pianeta.</div>
<div class="grid-valori">
<div class="card-valore"><div class="cerchio-icona">✦</div><h3>Fresco e Fatto a Mano</h3><p>Prodotti realizzati a mano in piccoli lotti, con ingredienti freschi. Niente conservanti.</p><span class="badge-verde">100% Fresh</span></div>
<div class="card-valore"><div class="cerchio-icona">♻</div><h3>Sostenibilità</h3><p>Packaging ridotto al minimo, ingredienti biodegradabili. Futuro senza plastica.</p><span class="badge-verde">Eco-Friendly</span></div>
<div class="card-valore"><div class="cerchio-icona">✋</div><h3>Cruelty Free</h3><p>Non testiamo mai sugli animali. Certificati Leaping Bunny. Ingredienti etici.</p><span class="badge-verde">Leaping Bunny</span></div>
<div class="card-valore"><div class="cerchio-icona">❤</div><h3>Trasparenza Totale</h3><p>Ogni prodotto ha tracciabilità completa degli ingredienti, con storie dei fornitori.</p><span class="badge-verde">100% Trasparente</span></div>
</div>
</div>

<div class="sezione sfondo-bianco">
<div class="sezione-titolo">I Più Amati</div>
<div class="sezione-sottotitolo">I prodotti preferiti della community Lush, da scoprire e amare.</div>
<div class="grid-prodotti">
<div class="card-prodotto">
<div class="prod-img"><div class="prod-placeholder">✦</div><div class="prod-badge"><span class="bdg bdg-marrone">Naked</span><span class="bdg bdg-verde">Vegan</span></div></div>
<div class="prod-info"><span class="prod-categoria">Bagno</span><div class="prod-nome">Intergalactic</div><div class="prod-recensioni"><span class="stelle">★★★★★</span><span class="num-recensioni">(2.456)</span></div><div class="prod-desc">Vortice galattico viola.</div><div class="prod-footer"><span class="prod-prezzo">€8,95</span><button class="btn btn-primary" style="font-size:11px;padding:6px 14px">Aggiungi</button></div></div>
</div>
<div class="card-prodotto">
<div class="prod-img"><div class="prod-placeholder" style="background:radial-gradient(circle,#4FC3F7,#0288D1)">✦</div><div class="prod-badge"><span class="bdg bdg-marrone">Naked</span><span class="bdg bdg-arancio">Best Seller</span></div></div>
<div class="prod-info"><span class="prod-categoria">Bagno</span><div class="prod-nome">Tiffany</div><div class="prod-recensioni"><span class="stelle">★★★★★</span><span class="num-recensioni">(1.834)</span></div><div class="prod-desc">Esplosione turchese.</div><div class="prod-footer"><span class="prod-prezzo">€7,50</span><button class="btn btn-primary" style="font-size:11px;padding:6px 14px">Aggiungi</button></div></div>
</div>
<div class="card-prodotto">
<div class="prod-img"><div class="prod-placeholder" style="background:radial-gradient(circle,#CE93D8,#7B1FA2)">✦</div><div class="prod-badge"><span class="bdg bdg-verde">Vegan</span><span class="bdg bdg-rosa">Cruelty Free</span></div></div>
<div class="prod-info"><span class="prod-categoria">Doccia</span><div class="prod-nome">Honey I Washed...</div><div class="prod-recensioni"><span class="stelle">★★★★★</span><span class="num-recensioni">(3.210)</span></div><div class="prod-desc">Gel doccia al miele.</div><div class="prod-footer"><span class="prod-prezzo">€12,95</span><button class="btn btn-primary" style="font-size:11px;padding:6px 14px">Aggiungi</button></div></div>
</div>
<div class="card-prodotto">
<div class="prod-img"><div class="prod-placeholder" style="background:radial-gradient(circle,#A5D6A7,#388E3C)">✦</div><div class="prod-badge"><span class="bdg bdg-verde">Vegan</span><span class="bdg bdg-marrone">Plastic-Free</span></div></div>
<div class="prod-info"><span class="prod-categoria">Doccia</span><div class="prod-nome">Karma Sapone</div><div class="prod-recensioni"><span class="stelle">★★★★★</span><span class="num-recensioni">(2.876)</span></div><div class="prod-desc">Sapone solido.</div><div class="prod-footer"><span class="prod-prezzo">€6,50</span><button class="btn btn-primary" style="font-size:11px;padding:6px 14px">Aggiungi</button></div></div>
</div>
</div>
</div>

<div class="footer">
<div class="footer-news">
<div><h3>Rimani in Contatto</h3><p>Iscriviti per ricevere novità e offerte esclusive.</p></div>
<form class="news-form" onsubmit="return false">
<input type="email" class="news-input" placeholder="La tua email" required>
<button type="submit" class="btn btn-arancio">Iscriviti</button>
</form>
</div>
<div class="footer-grid">
<div>
<a href="#" class="footer-logo">LUSH</a>
<div class="footer-tag">Fresh Handmade Cosmetics</div>
<p class="footer-about">Dal 1995 creiamo cosmetici freschi, fatti a mano, con ingredienti etici e senza test sugli animali.</p>
<div class="footer-social"><a href="#" aria-label="Instagram">📷</a><a href="#" aria-label="Facebook">👍</a><a href="#" aria-label="TikTok">🎵</a></div>
</div>
<div class="footer-links"><h4>Categorie</h4><ul><li><a href="#">Bagno</a></li><li><a href="#">Doccia</a></li><li><a href="#">Cura Corpo</a></li><li><a href="#">Set Regalo</a></li></ul></div>
<div class="footer-links"><h4>Assistenza</h4><ul><li><a href="#">Spedizioni e Resi</a></li><li><a href="#">FAQ</a></li><li><a href="#">Contattaci</a></li><li><a href="#">Store Locator</a></li></ul></div>
<div class="footer-links"><h4>Chi Siamo</h4><ul><li><a href="#">I Nostri Valori</a></li><li><a href="#">Sostenibilità</a></li><li><a href="#">Lavora con Noi</a></li><li><a href="#">Press</a></li></ul></div>
</div>
<div class="footer-bottom">© 2026 LUSH Italia. Tutti i diritti riservati.</div>
</div>

</body>
</html>
