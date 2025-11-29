# Kapda.co-<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Kapda - Fashion for the Wild at Heart</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #fff;
      color: #111;
    }
    header {
      background: #f8f8f8;
      padding: 20px;
      text-align: center;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    header h1 {
      margin: 0;
      font-size: 28px;
    }
    header p {
      margin: 5px 0 0;
      font-size: 16px;
      color: #555;
    }
    nav {
      display: flex;
      justify-content: center;
      margin: 15px 0;
    }
    nav a {
      margin: 0 15px;
      text-decoration: none;
      color: #111;
      font-weight: bold;
    }
    section {
      padding: 50px 20px;
      text-align: center;
    }
    h2 {
      font-size: 26px;
      margin-bottom: 20px;
    }
    .products {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 20px;
    }
    .product {
      border: 1px solid #ddd;
      border-radius: 10px;
      padding: 15px;
      width: 220px;
      text-align: center;
      transition: transform 0.2s;
    }
    .product:hover {
      transform: scale(1.05);
    }
    .product img {
      width: 100%;
      border-radius: 10px;
    }
    .product h3 {
      margin: 10px 0 5px;
    }
    .product p {
      margin: 5px 0 10px;
      color: #555;
    }
    .product button {
      padding: 10px 15px;
      background: #111;
      color: #fff;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
    .product button:hover {
      background: #333;
    }
    footer {
      background: #f8f8f8;
      padding: 20px;
      text-align: center;
      margin-top: 50px;
      color: #555;
    }
    /* Responsive */
    @media(max-width:768px){
      .products {
        flex-direction: column;
        align-items: center;
      }
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <h1>Kapda</h1>
    <p>Fashion for the wild at heart</p>
  </header>

  <!-- Navigation -->
  <nav>
    <a href="#home">Home</a>
    <a href="#shop">Shop</a>
    <a href="#about">About</a>
    <a href="#lookbook">Lookbook</a>
    <a href="#contact">Contact</a>
  </nav>

  <!-- Home Section -->
  <section id="home">
    <h2>Welcome to Kapda</h2>
    <p>Discover premium casual fashion and street-inspired styles crafted for your lifestyle.</p>
  </section>

  <!-- Shop Section -->
  <section id="shop">
    <h2>Shop Our Collection</h2>
    <div class="products">
      <div class="product">
        <img src="https://via.placeholder.com/220x220?text=T-Shirt" alt="T-Shirt">
        <h3>Graphic T-Shirt</h3>
        <p>₹799</p>
        <button onclick="addToCart('Graphic T-Shirt')">Add to Cart</button>
      </div>
      <div class="product">
        <img src="https://via.placeholder.com/220x220?text=Jeans" alt="Jeans">
        <h3>Relaxed Fit Jeans</h3>
        <p>₹1299</p>
        <button onclick="addToCart('Relaxed Fit Jeans')">Add to Cart</button>
      </div>
      <div class="product">
        <img src="https://via.placeholder.com/220x220?text=Hoodie" alt="Hoodie">
        <h3>Zip Hoodie</h3>
        <p>₹1499</p>
        <button onclick="addToCart('Zip Hoodie')">Add to Cart</button>
      </div>
      <div class="product">
        <img src="https://via.placeholder.com/220x220?text=Cargo" alt="Cargo Pants">
        <h3>Cargo Pants</h3>
        <p>₹1099</p>
        <button onclick="addToCart('Cargo Pants')">Add to Cart</button>
      </div>
    </div>
  </section>

  <!-- About Section -->
  <section id="about">
    <h2>About Kapda</h2>
    <p>Kapda is a modern fashion brand creating premium casual clothing and street-inspired apparel for the youth. We focus on quality, style, and individuality.</p>
  </section>

  <!-- Lookbook Section -->
  <section id="lookbook">
    <h2>Lookbook</h2>
    <div class="products">
      <div class="product"><img src="https://via.placeholder.com/220x220?text=Look1" alt="Look1"></div>
      <div class="product"><img src="https://via.placeholder.com/220x220?text=Look2" alt="Look2"></div>
      <div class="product"><img src="https://via.placeholder.com/220x220?text=Look3" alt="Look3"></div>
      <div class="product"><img src="https://via.placeholder.com/220x220?text=Look4" alt="Look4"></div>
    </div>
  </section>

  <!-- Contact Section -->
  <section id="contact">
    <h2>Contact Us</h2>
    <p>Email: info@kapda.com | Phone: +91 9876543210</p>
    <p>Address: Your City, India</p>
  </section>

  <!-- Footer -->
  <footer>
    &copy; 2025 Kapda. All rights reserved.
  </footer>

  <!-- JavaScript Add to Cart -->
  <script>
    function addToCart(productName) {
      alert(productName + " added to cart!");
    }
  </script>

</body>
</html>
