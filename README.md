
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ENP — Streetwear</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,sans-serif;background:#f7f7f5;color:#111}
a{text-decoration:none;color:inherit}
header{height:72px;padding:0 6%;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid #ddd;position:sticky;top:0;background:#f7f7f5;z-index:5}
.logo{font-size:30px;font-weight:900;letter-spacing:-2px}
nav{display:flex;gap:22px;align-items:center;font-size:11px;font-weight:bold;letter-spacing:1px}
#cart-button{border:0;background:#111;color:white;padding:12px 16px;font-weight:bold;cursor:pointer}
.hero{height:530px;background:linear-gradient(0deg,#0009,#0002),url('https://images.unsplash.com/photo-1523398002811-999ca8dec234?w=1800') center/cover;display:flex;align-items:end;padding:7%;color:white}
.hero h1{font-size:clamp(65px,13vw,140px);line-height:.85;letter-spacing:-7px}
.hero p{letter-spacing:3px;font-size:12px;margin:22px 0}
.btn{display:inline-block;background:white;color:#111;padding:15px 23px;font-size:11px;font-weight:bold;letter-spacing:1px}
.section{padding:75px 7%}
.heading{display:flex;justify-content:space-between;align-items:center;margin-bottom:30px}
.heading h2{font-size:35px;letter-spacing:-2px}
.products{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
.product img{width:100%;height:370px;object-fit:cover;background:#ddd}
.product h3{font-size:13px;margin-top:15px}
.product p{font-size:12px;color:#777;margin-top:8px}
.price{color:#111!important;font-weight:bold}
.add{width:100%;padding:14px;background:#111;color:white;border:1px solid #111;margin-top:14px;cursor:pointer;font-weight:bold;letter-spacing:1px}
.add:hover{background:#444}
.statement{background:#111;color:white;text-align:center;padding:80px 5%}
.statement h2{font-size:clamp(35px,7vw,70px)}
.statement p{color:#aaa;font-size:12px;line-height:2;margin-top:18px}
.about{display:grid;grid-template-columns:1fr 1fr;gap:40px;align-items:center}
.about img{width:100%;height:400px;object-fit:cover}
.about h2{font-size:45px;margin-bottom:20px}
.about p{color:#666;line-height:1.8;font-size:14px}
footer{background:#111;color:white;padding:50px 7%}
footer p{font-size:11px;color:#aaa;line-height:2}
footer h2{font-size:50px;margin-bottom:10px}
#cart-panel{display:none;position:fixed;z-index:10;right:0;top:0;height:100%;width:min(390px,100%);background:white;box-shadow:-5px 0 25px #0002;padding:25px;overflow:auto}
.cart-head{display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #ddd;padding-bottom:18px}
.cart-head h2{font-size:23px}
#close-cart{font-size:25px;border:0;background:none;cursor:pointer}
.cart-item{padding:18px 0;border-bottom:1px solid #ddd;display:flex;justify-content:space-between;gap:12px;font-size:13px}
.remove{border:0;background:none;text-decoration:underline;cursor:pointer;color:#777}
.total{display:flex;justify-content:space-between;font-weight:bold;margin:25px 0}
.checkout{width:100%;padding:16px;background:#111;color:white;border:0;font-weight:bold;cursor:pointer}
.empty{color:#777;font-size:13px;padding:25px 0}
@media(max-width:650px){
 header{padding:0 4%;height:65px}
 nav{gap:10px;font-size:9px}
 #cart-button{padding:10px}
 .hero{height:470px;padding:7% 5%}
 .hero h1{letter-spacing:-4px}
 .section{padding:55px 5%}
 .heading h2{font-size:27px}
 .products{grid-template-columns:repeat(2,1fr);gap:14px}
 .product img{height:245px}
 .product:last-child{display:block}
 .about{grid-template-columns:1fr}
 .about img{height:300px}
}
</style>
</head>
<body>

<header>
<a class="logo" href="#">ENP.</a>
<nav>
<a href="#shop">SHOP</a>
<a href="#about">ABOUT</a>
<button id="cart-button" onclick="openCart()">CART (<span id="count">0</span>)</button>
</nav>
</header>

<section class="hero">
<div>
<p>ESTRADA · NISPEROS · PEREZ</p>
<h1>OWN<br>YOUR<br>STYLE.</h1>
<p>NOT MADE TO FOLLOW.</p>
<a class="btn" href="#shop">SHOP COLLECTION ↗</a>
</div>
</section>

<section class="section" id="shop">
<div class="heading">
<h2>THE COLLECTION.</h2>
<small>01 — NEW ARRIVALS</small>
</div>
<div class="products">
<div class="product">
<img src="https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=700" alt="White shirt">
<h3>ENP ESSENTIAL TEE</h3>
<p>Classic fit · White</p>
<p class="price">₱850</p>
<button class="add" onclick="addToCart('ENP ESSENTIAL TEE',850)">ADD TO CART</button>
</div>
<div class="product">
<img src="https://images.unsplash.com/photo-1556821840-3a63f95609a7?w=700" alt="Black hoodie">
<h3>ENP SIGNATURE HOODIE</h3>
<p>Oversized fit · Black</p>
<p class="price">₱1,650</p>
<button class="add" onclick="addToCart('ENP SIGNATURE HOODIE',1650)">ADD TO CART</button>
</div>
<div class="product">
<img src="https://images.unsplash.com/photo-1503342217505-b0a15ec3261c?w=700" alt="Streetwear outfit">
<h3>ENP DAILY FORM</h3>
<p>Relaxed fit · Neutral</p>
<p class="price">₱1,050</p>
<button class="add" onclick="addToCart('ENP DAILY FORM',1050)">ADD TO CART</button>
</div>
</div>
</section>

<section class="statement">
<h2>MORE THAN JUST CLOTHING.</h2>
<p>A DIFFERENT PERSPECTIVE.<br>A DIFFERENT EXPRESSION.<br>THIS IS ENP.</p>
</section>

<section class="section about" id="about">
<img src="https://images.unsplash.com/photo-1529139574466-a303027c1d8b?w=900" alt="Fashion editorial">
<div>
<h2>THREE NAMES.<br>ONE VISION.</h2>
<p>ENP stands for Estrada, Nisperos, and Perez. Built from a shared vision and a passion for style, ENP represents individuality, confidence, and self-expression.</p>
</div>
</section>

<footer>
<h2>ENP.</h2>
<p>OWN YOUR STYLE. MAKE YOUR STATEMENT.</p>
<p>ESTRADA · NISPEROS · PEREZ</p>
<p>© 2026 ENP STREETWEAR</p>
</footer>

<div id="cart-panel">
<div class="cart-head">
<h2>YOUR CART</h2>
<button id="close-cart" onclick="closeCart()">×</button>
</div>
<div id="cart-items"></div>
<div class="total">
<span>TOTAL</span>
<span id="total">₱0</span>
</div>
<button class="checkout" onclick="checkout()">CONTINUE TO CHECKOUT</button>
</div>

<script>
let cart=[];

function addToCart(name,price){
cart.push({name,price});
updateCart();
openCart();
}

function updateCart(){
document.getElementById('count').textContent=cart.length;
const items=document.getElementById('cart-items');
items.innerHTML='';

if(cart.length===0){
items.innerHTML='<p class="empty">Your cart is currently empty.</p>';
}

cart.forEach((item,index)=>{
const row=document.createElement('div');
row.className='cart-item';

const details=document.createElement('span');
details.textContent=item.name+' — ₱'+item.price.toLocaleString('en-PH');

const remove=document.createElement('button');
remove.className='remove';
remove.textContent='Remove';
remove.onclick=()=>removeItem(index);

row.append(details,remove);
items.appendChild(row);
});

const total=cart.reduce((sum,item)=>sum+item.price,0);
document.getElementById('total').textContent='₱'+total.toLocaleString('en-PH');
}

function removeItem(index){
cart.splice(index,1);
updateCart();
}

function openCart(){
document.getElementById('cart-panel').style.display='block';
}

function closeCart(){
document.getElementById('cart-panel').style.display='none';
}

function checkout(){
if(cart.length===0){
alert('Your cart is empty!');
return;
}
alert('Your cart is ready! Online checkout is not connected yet. Contact ENP to place an order.');
}

updateCart();
</script>
</body>
</html>
