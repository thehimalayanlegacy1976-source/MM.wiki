<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>The Himalayan Legacy — Store</title>
  <meta name="description" content="The Himalayan Legacy — premium masalas & multigrain atta. Shop authentic Himalayan flavors." />
  <!-- Open Graph (social share) -->
  <meta property="og:title" content="The Himalayan Legacy" />
  <meta property="og:description" content="Authentic Himalayan masalas & flours. Healthy, aromatic, crafted with mountain spice." />
  <meta property="og:type" content="website" />

  <style>
    /* Simple, elegant, brand-friendly CSS for quick launch */
    :root{--accent:#7b291f;--accent-2:#f2cfa7;--bg:#fffaf6;--muted:#6b6b6b}
    *{box-sizing:border-box}
    body{font-family:Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;margin:0;background:var(--bg);color:#111}
    header{background:linear-gradient(90deg,rgba(123,41,31,0.06), rgba(123,41,31,0.04));padding:22px 18px;display:flex;align-items:center;justify-content:space-between;gap:12px}
    .brand{display:flex;align-items:center;gap:12px}
    .logo{width:56px;height:56px;border-radius:12px;background:linear-gradient(135deg,var(--accent),#a44a3f);display:flex;align-items:center;justify-content:center;color:#fff;font-weight:700;font-size:14px}
    .brand h1{margin:0;font-size:18px}
    nav{display:flex;gap:12px;align-items:center}
    nav a{color:#111;text-decoration:none;font-weight:600}
    .cta{background:var(--accent);color:#fff;padding:10px 14px;border-radius:10px;text-decoration:none}

    .hero{padding:36px 18px;display:grid;grid-template-columns:1fr;gap:18px;align-items:center}
    .hero-inner{display:flex;flex-direction:column;gap:14px;max-width:900px;margin:0 auto}
    .eyebrow{color:var(--accent);font-weight:700}
    .headline{font-size:28px;line-height:1.05;margin:0}
    .sub{color:var(--muted);max-width:720px}
    .hero-actions{display:flex;gap:12px;flex-wrap:wrap}
    .btn{background:var(--accent);color:white;padding:12px 16px;border-radius:10px;text-decoration:none;font-weight:700}
    .btn-outline{background:transparent;border:2px solid var(--accent);color:var(--accent);padding:10px 14px;border-radius:10px;font-weight:700}

    .products{max-width:1100px;margin:20px auto;padding:0 18px;display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:18px}
    .card{background:white;border-radius:14px;padding:12px;box-shadow:0 6px 20px rgba(17,17,17,0.06);display:flex;flex-direction:column;gap:8px}
    .img{height:180px;border-radius:10px;background:linear-gradient(135deg,var(--accent-2),#fff);display:flex;align-items:center;justify-content:center;color:var(--accent);font-weight:700}
    .pname{font-weight:800}
    .pdesc{color:var(--muted);font-size:13px}
    .price{font-weight:800;margin-top:6px}
    .buy{margin-top:auto;display:flex;gap:8px}
    .buy button{flex:1;padding:10px;border-radius:10px;border:0;background:linear-gradient(90deg,var(--accent),#a94b3f);color:#fff;font-weight:700}
    .buy .wishlist{background:transparent;border:1px solid #eee;padding:10px;border-radius:10px}

    .cart-btn{position:fixed;right:18px;bottom:18px;background:var(--accent);color:#fff;padding:12px 14px;border-radius:999px;box-shadow:0 8px 26px rgba(0,0,0,0.12);font-weight:700}

    footer{padding:26px 18px;background:#fff;margin-top:26px;border-top:1px solid #f2e9e6}
    .footer-inner{max-width:1100px;margin:0 auto;display:flex;justify-content:space-between;gap:18px;align-items:center}

    /* small screens */
    @media(min-width:760px){
      .hero{grid-template-columns:1fr 420px}
      .headline{font-size:40px}
    }
  </style>
</head>
<body>
  <!--
    QUICK NOTES:
    - Replace image placeholders (data-img attributes) with your product images.
    - To make this a working store (payments), integrate a gateway like Razorpay / Instamojo / Stripe and replace the demo checkout flow.
    - If you want a Shopify theme/zip, tell me and I'll prepare a Shopify-compatible Liquid skeleton next.
  -->

  <header>
    <div class="brand">
      <div class="logo">THL</div>
      <div>
        <h1>The Himalayan Legacy</h1>
        <div style="font-size:12px;color:var(--muted)">Authentic masalas & multigrain atta</div>
      </div>
    </div>
    <nav>
      <a href="#products">Products</a>
      <a href="#about">About</a>
      <a class="cta" href="#contact">Contact</a>
    </nav>
  </header>

  <main>
    <section class="hero">
      <div class="hero-inner">
        <div class="eyebrow">NEW • Authentic • Small-batch</div>
        <h2 class="headline">Real mountain spices. Real flavor. No nonsense.</h2>
        <p class="sub">The Himalayan Legacy brings carefully blended masalas and wholesome multigrain atta — handcrafted recipes inspired by Himalayan kitchens. Fresh aroma, bold taste, and packaging that honors our mountain roots.</p>
        <div class="hero-actions">
          <a class="btn" href="#products">Shop Now</a>
          <a class="btn-outline" href="#about">Learn More</a>
        </div>
        <div style="margin-top:8px;color:var(--muted);font-size:13px">Free shipping on orders above ₹599 within India</div>
      </div>
      <div style="display:flex;align-items:center;justify-content:center">
        <div style="width:420px;max-width:92%;background:linear-gradient(180deg,#fff,#fff);padding:16px;border-radius:16px;box-shadow:0 16px 48px rgba(17,17,17,0.06)">
          <div style="background:linear-gradient(135deg, #fceadf, #fff);padding:14px;border-radius:12px;display:flex;gap:12px;align-items:center">
            <div style="width:110px;height:110px;border-radius:10px;background:url('https://via.placeholder.com/220x220.png?text=Your+Product') center/cover"></div>
            <div>
              <div style="font-weight:800">Himalayan Garam Masala</div>
              <div style="color:var(--muted);font-size:13px">Aromatic blend for curries & gravies</div>
              <div style="margin-top:10px;font-weight:800">₹199</div>
              <div style="margin-top:12px;display:flex;gap:8px">
                <a class="btn" href="#" onclick="addToCart('p1')">Buy</a>
                <a href="#" class="btn-outline">View</a>
              </div>
            </div>
          </div>
          <div style="margin-top:12px;font-size:13px;color:var(--muted)">Use code <strong>HIMALAYAN10</strong> for 10% off (first 48 hours)</div>
        </div>
      </div>
    </section>

    <section id="products" class="products" aria-label="Products">
      <!-- product cards: replace data-img with your images -->

      <div class="card" data-id="p1">
        <div class="img" data-img>Image<br>Garam Masala</div>
        <div class="pname">Himalayan Garam Masala — 100g</div>
        <div class="pdesc">Warm, aromatic blend — perfect for dals & curries.</div>
        <div class="price">₹199</div>
        <div class="buy">
          <button onclick="addToCart('p1')">Add to cart</button>
          <button class="wishlist">♡</button>
        </div>
      </div>

      <div class="card" data-id="p2">
        <div class="img" data-img>Image<br>Chili Flakes</div>
        <div class="pname">Mountain Chilli Flakes — 50g</div>
        <div class="pdesc">Spicy kick with Himalayan heat.</div>
        <div class="price">₹129</div>
        <div class="buy">
          <button onclick="addToCart('p2')">Add to cart</button>
          <button class="wishlist">♡</button>
        </div>
      </div>

      <div class="card" data-id="p3">
        <div class="img" data-img>Image<br>Multigrain Atta</div>
        <div class="pname">Multigrain Atta — 1kg</div>
        <div class="pdesc">Wholesome, fiber-rich atta for daily rotis.</div>
        <div class="price">₹249</div>
        <div class="buy">
          <button onclick="addToCart('p3')">Add to cart</button>
          <button class="wishlist">♡</button>
        </div>
      </div>

      <div class="card" data-id="p4">
        <div class="img" data-img>Image<br>Kitchen Masala</div>
        <div class="pname">Everyday Kitchen Masala — 200g</div>
        <div class="pdesc">Balanced spice mix for everyday cooking.</div>
        <div class="price">₹169</div>
        <div class="buy">
          <button onclick="addToCart('p4')">Add to cart</button>
          <button class="wishlist">♡</button>
        </div>
      </div>

    </section>

    <section id="about" style="max-width:1100px;margin:24px auto;padding:0 18px;">
      <div style="display:flex;gap:18px;align-items:center;flex-wrap:wrap">
        <div style="flex:1;min-width:260px">
          <h3>About The Himalayan Legacy</h3>
          <p style="color:var(--muted)">We work with village spice producers across the Himalayan foothills. Small-batch roasting, no artificial flavors, and packaging that keeps freshness intact.</p>
          <ul style="color:var(--muted)">
            <li>Cold-roasted for aroma</li>
            <li>Plastic-free inner pouch option</li>
            <li>Certified small-batch producers</li>
          </ul>
        </div>
        <div style="width:320px;min-width:220px">
          <div style="background:#fff;padding:14px;border-radius:12px;box-shadow:0 10px 30px rgba(17,17,17,0.05)">
            <div style="font-weight:800">Subscribe & Save</div>
            <div style="color:var(--muted);margin-top:8px">Get 10% off every month — new recipes & early launches.</div>
            <div style="margin-top:12px;display:flex;gap:8px"><input id="email" placeholder="Your email" style="flex:1;padding:10px;border-radius:8px;border:1px solid #eee" /><button class="btn" onclick="subscribe()">Subscribe</button></div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <button class="cart-btn" onclick="openCart()">Cart (<span id="cart-count">0</span>)</button>

  <footer>
    <div class="footer-inner">
      <div>
        <div style="font-weight:800">The Himalayan Legacy</div>
        <div style="color:var(--muted);font-size:13px">Made with ❤️ in India</div>
      </div>
      <div style="color:var(--muted);font-size:13px">© <span id="year"></span> The Himalayan Legacy</div>
    </div>
  </footer>

  <!-- Simple cart & demo checkout (no payments). Replace window.checkout() with real gateway integration. -->
  <script>
    const PRODUCTS = {
      p1:{id:'p1',name:'Himalayan Garam Masala — 100g',price:199},
      p2:{id:'p2',name:'Mountain Chilli Flakes — 50g',price:129},
      p3:{id:'p3',name:'Multigrain Atta — 1kg',price:249},
      p4:{id:'p4',name:'Everyday Kitchen Masala — 200g',price:169}
    };

    function saveCart(cart){localStorage.setItem('thl_cart',JSON.stringify(cart))}
    function loadCart(){return JSON.parse(localStorage.getItem('thl_cart')||'{}')}

    function updateCartCount(){const cart=loadCart();let count=0;for(let k in cart)count+=cart[k];document.getElementById('cart-count').innerText=count}
    updateCartCount();

    function addToCart(pid){const cart=loadCart();cart[pid]=(cart[pid]||0)+1;saveCart(cart);updateCartCount();alert(PRODUCTS[pid].name+" added to cart")}

    function openCart(){const cart=loadCart();const items=Object.keys(cart);if(items.length===0){alert('Cart empty');return}
      let html='Your order:\n\n';let total=0;items.forEach(id=>{const qty=cart[id];const p=PRODUCTS[id];html+=p.name+" x"+qty+" — ₹"+(p.price*qty)+"\n";total+=p.price*qty});html+='\nTotal: ₹'+total+'\n\nProceed to checkout?';
      if(confirm(html)) demoCheckout(total);
    }

    function demoCheckout(total){
      // Demo checkout: replace this with real gateway call (Razorpay/Instamojo/Stripe)
      const name=prompt('Enter name for order');
      if(!name) return alert('Checkout cancelled');
      alert('Thank you '+name+" — your order of ₹"+total+" is placed (demo). We'll contact you via email/phone.)");
      localStorage.removeItem('thl_cart');updateCartCount();
    }

    function subscribe(){const email=document.getElementById('email').value.trim();if(!email.includes('@')){alert('Enter a valid email');return}alert('Subscribed: '+email+' (demo).');document.getElementById('email').value=''}

    // small helper: replace placeholders with actual images if provided as data-img attr
    document.querySelectorAll('[data-img]').forEach(el=>{
      const ph=document.createElement('div');
      ph.style.width='100%';ph.style.height='100%';ph.style.display='flex';ph.style.alignItems='center';ph.style.justifyContent='center';ph.style.color='var(--accent)';ph.innerText=el.innerText||'Image';
      el.innerHTML='';el.appendChild(ph);
    })

    document.getElementById('year').innerText=new Date().getFullYear();
  </script>
</body>
</html>
