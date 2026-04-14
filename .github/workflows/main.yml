<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ZenVor</title>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f8f8f8;
}

/* HERO */
.hero {
  height: 100vh;
  background: url('https://i.ibb.co/hJnSNrsc/IMG-5293.jpg') center/cover no-repeat;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  color: white;
  text-align: center;
}

.hero h1 {
  font-size: 2.5rem;
  background: rgba(0,0,0,0.5);
  padding: 10px 20px;
}

.hero button {
  padding: 12px 25px;
  margin-top: 20px;
  border: none;
  background: #ff6600;
  color: white;
  font-size: 16px;
  cursor: pointer;
}

/* PRODUCTS */
.products {
  padding: 20px;
}

.carousel {
  display: flex;
  overflow-x: auto;
  gap: 15px;
}

.card {
  min-width: 200px;
  background: white;
  border-radius: 10px;
  padding: 10px;
}

.card img {
  width: 100%;
  border-radius: 10px;
}

.card button {
  width: 100%;
  padding: 8px;
  background: black;
  color: white;
  border: none;
  margin-top: 5px;
}

/* CART */
.cart-icon {
  position: fixed;
  top: 15px;
  right: 15px;
  background: black;
  color: white;
  padding: 10px;
  border-radius: 50%;
  cursor: pointer;
}

.cart-count {
  font-size: 12px;
}

.cart {
  position: fixed;
  right: -300px;
  top: 0;
  width: 300px;
  height: 100%;
  background: white;
  padding: 15px;
  transition: 0.3s;
  overflow-y: auto;
}

.cart.open {
  right: 0;
}

/* WHATSAPP */
.whatsapp {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background: green;
  color: white;
  padding: 12px;
  border-radius: 50%;
  text-decoration: none;
}

</style>
</head>

<body>

<!-- CART ICON -->
<div class="cart-icon" onclick="toggleCart()">
🛒 <span class="cart-count" id="count">0</span>
</div>

<!-- CART -->
<div class="cart" id="cart">
<h3>Your Cart</h3>
<ul id="cartItems"></ul>

<input type="text" id="name" placeholder="Your Name" style="width:100%;margin:5px 0;">
<input type="text" id="phone" placeholder="Your Phone" style="width:100%;margin:5px 0;">

<button onclick="sendOrder()">Send Order</button>
</div>

<!-- HERO -->
<section class="hero">
<h1>ZenVor</h1>
<p>crafted in time , Fresh Finds, Best Prices</p>
<button onclick="scrollToProducts()">Shop Now</button>
</section>

<!-- PRODUCTS -->
<section class="products" id="products">
<h2>Our Products</h2>

<div class="carousel">

<div class="card">
<img src="https://i.ibb.co/3mmVdsD3/1b526604-77d1-4a1d-962a-4d0e0604fa01.jpg">
<h4>Classic Shirt</h4>
<p>₹799</p>
<button onclick="addToCart('Classic Shirt',799)">Add to Cart</button>
</div>

<div class="card">
<img src="https://i.ibb.co/Rk2Sm08J/1cf53518-678a-4fd6-933a-0a14818be55d.jpg">
<h4>Denim Jeans</h4>
<p>₹1199</p>
<button onclick="addToCart('Denim Jeans',1199)">Add to Cart</button>
</div>

<div class="card">
<img src="https://i.ibb.co/wNS0vvYr/e3814c23-024f-4002-9f57-45d160208da9.jpg">
<h4>Casual T-Shirt</h4>
<p>₹499</p>
<button onclick="addToCart('Casual T-Shirt',499)">Add to Cart</button>
</div>

<div class="card">
<img src="https://i.ibb.co/tpSJ2S27/d4fdca13-abd4-44ae-aac5-e0a841960a3f.jpg">
<h4>Stylish Jacket</h4>
<p>₹1999</p>
<button onclick="addToCart('Stylish Jacket',1999)">Add to Cart</button>
</div>

</div>
</section>

<!-- WHATSAPP -->
<a class="whatsapp" href="https://wa.me/7304746895" target="_blank">💬</a>

<script>

let cart = [];

function scrollToProducts(){
  document.getElementById("products").scrollIntoView({behavior:"smooth"});
}

function addToCart(name, price){
  cart.push({name, price});
  updateCart();
}

function updateCart(){
  document.getElementById("count").innerText = cart.length;

  let list = document.getElementById("cartItems");
  list.innerHTML = "";

  cart.forEach(item=>{
    let li = document.createElement("li");
    li.innerText = item.name + " - ₹" + item.price;
    list.appendChild(li);
  });
}

function toggleCart(){
  document.getElementById("cart").classList.toggle("open");
}

function sendOrder(){
  let name = document.getElementById("name").value;
  let phone = document.getElementById("phone").value;

  let items = cart.map(i => i.name + " ₹" + i.price).join("%0A");

  let body = `Name: ${name}%0APhone: ${phone}%0AItems:%0A${items}%0AContact: 7304746895`;

  window.location.href = `mailto:lavizion07@gmail.com?subject=New Order&body=${body}`;
}

</script>

</body>
</html>
