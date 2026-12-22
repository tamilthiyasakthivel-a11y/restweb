# Ex.07 Restaurant Website
## Date: 01-12-2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:

```
Index.html 

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Spice Garden | Home</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <a href="index.html" class="logo">
      <svg viewBox="0 0 100 120" class="logo-icon" aria-hidden="true">
        <path d="M50 8 C20 30 8 70 40 112 C52 118 90 90 88 55 C86 30 70 12 50 8Z" fill="currentColor"/>
        <path d="M50 20 C42 45 45 75 50 100" stroke="#fbf3e6" stroke-width="4" fill="none"/>
      </svg>
      <span class="logo-text">SPICE GARDEN</span>
    </a>
  </header>

  <nav class="main-nav">
    <a href="index.html" class="active">Home</a>
    <a href="menu.html">Menu</a>
    <a href="administration.html">Administration</a>
    <a href="contact.html">Contact Us</a>
  </nav>

  <main>
    <section class="banner">
      <h1>30% Off This Weekend</h1>
      <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse et congue massa, eu fringilla mauris. Fusce dapibus vehicula ex at ultrices. Duis at varius ligula. Integer pulvinar tempus quam, et consequat nulla viverra in. Nullam ut tortor magna. Nulla eget placerat leo. Nunc eu finibus magna, sed vulputate magna.</p>
    </section>

    <section class="cards">
      <article class="card">
        <h2>Our New Menu</h2>
        <img src="images/card1.jpg" alt="Grilled skewers">
        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse et congue massa, eu fringilla mauris. Fusce dapibus vehicula ex at ultrices. Duis at varius ligula. Integer pulvinar tempus quam, et consequat nulla viverra in. Nullam ut tortor magna. Nulla eget placerat leo. Nunc eu finibus magna, sed vulputate magna.</p>
        <a href="menu.html">See our new menu</a>
      </article>
      <article class="card">
        <h2>Book a table</h2>
        <img src="images/card2.jpg" alt="Fresh salad plate">
        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse et congue massa, eu fringilla mauris. Fusce dapibus vehicula ex at ultrices. Duis at varius ligula. Integer pulvinar tempus quam, et consequat nulla viverra in. Nullam ut tortor magna. Nulla eget placerat leo. Nunc eu finibus magna, sed vulputate magna.</p>
        <a href="contact.html">Book your table now</a>
      </article>
      <article class="card">
        <h2>Opening Hours</h2>
        <img src="images/card3.jpg" alt="Chef plating a dish">
        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse et congue massa, eu fringilla mauris. Fusce dapibus vehicula ex at ultrices.</p>
        <ul class="hours">
          <li>Mon - Fri: 2pm - 10pm</li>
          <li>Sat: 2pm - 11pm</li>
          <li>Sun: 2pm - 9pm</li>
        </ul>
      </article>
    </section>
  </main>

  <footer class="site-footer">
    <div class="footer-top">
      <div class="footer-logo"><svg viewBox="0 0 100 120" aria-hidden="true"><path d="M50 8 C20 30 8 70 40 112 C52 118 90 90 88 55 C86 30 70 12 50 8Z" fill="currentColor"/></svg></div>
      <hr>
    </div>
    <p class="credit">Designed and Developed by <span>Santosh Kumaran S</span></p>
  </footer>
</body>
</html>

menu.html

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Spice Garden | Menu</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <a href="index.html" class="logo">
      <svg viewBox="0 0 100 120" class="logo-icon" aria-hidden="true">
        <path d="M50 8 C20 30 8 70 40 112 C52 118 90 90 88 55 C86 30 70 12 50 8Z" fill="currentColor"/>
        <path d="M50 20 C42 45 45 75 50 100" stroke="#fbf3e6" stroke-width="4" fill="none"/>
      </svg>
      <span class="logo-text">SPICE GARDEN</span>
    </a>
  </header>

  <nav class="main-nav">
    <a href="index.html">Home</a>
    <a href="menu.html" class="active">Menu</a>
    <a href="administration.html">Administration</a>
    <a href="contact.html">Contact Us</a>
  </nav>

  <main>
    <h1 class="page-title">Our Menu</h1>
    <section class="grid grid-4">
      <article class="item"><img src="images/food1.jpg" alt="Chicken Biryani"><h3>Chicken Biryani</h3><p>Aromatic basmati rice with spiced chicken.</p><span class="price">₹220</span></article>
      <article class="item"><img src="images/food2.jpg" alt="Paneer Butter Masala"><h3>Paneer Butter Masala</h3><p>Cottage cheese in a creamy tomato gravy.</p><span class="price">₹180</span></article>
      <article class="item"><img src="images/food3.jpg" alt="Masala Dosa"><h3>Masala Dosa</h3><p>Crisp dosa filled with spiced potato.</p><span class="price">₹90</span></article>
      <article class="item"><img src="images/food4.jpg" alt="Butter Naan"><h3>Butter Naan</h3><p>Soft tandoor-baked bread brushed with butter.</p><span class="price">₹40</span></article>
      <article class="item"><img src="images/food5.jpg" alt="Chicken 65"><h3>Chicken 65</h3><p>Spicy deep-fried chicken bites.</p><span class="price">₹160</span></article>
      <article class="item"><img src="images/food6.jpg" alt="Veg Fried Rice"><h3>Veg Fried Rice</h3><p>Wok-tossed rice with fresh vegetables.</p><span class="price">₹120</span></article>
      <article class="item"><img src="images/food7.jpg" alt="Mutton Curry"><h3>Mutton Curry</h3><p>Slow-cooked mutton in rich masala.</p><span class="price">₹280</span></article>
      <article class="item"><img src="images/food8.jpg" alt="Tandoori Chicken"><h3>Tandoori Chicken</h3><p>Char-grilled chicken marinated in yogurt.</p><span class="price">₹250</span></article>
      <article class="item"><img src="images/food9.jpg" alt="Idli Sambar"><h3>Idli Sambar</h3><p>Steamed rice cakes with lentil stew.</p><span class="price">₹60</span></article>
      <article class="item"><img src="images/food10.jpg" alt="Gulab Jamun"><h3>Gulab Jamun</h3><p>Milk dumplings soaked in sugar syrup.</p><span class="price">₹70</span></article>
      <article class="item"><img src="images/food11.jpg" alt="Mango Lassi"><h3>Mango Lassi</h3><p>Chilled yogurt drink blended with mango.</p><span class="price">₹80</span></article>
      <article class="item"><img src="images/food12.jpg" alt="Filter Coffee"><h3>Filter Coffee</h3><p>Traditional South Indian decoction coffee.</p><span class="price">₹40</span></article>
    </section>
  </main>

  <footer class="site-footer">
    <div class="footer-top">
      <div class="footer-logo"><svg viewBox="0 0 100 120" aria-hidden="true"><path d="M50 8 C20 30 8 70 40 112 C52 118 90 90 88 55 C86 30 70 12 50 8Z" fill="currentColor"/></svg></div>
      <hr>
    </div>
    <p class="credit">Designed and Developed by <span>Santosh Kumaran S</span></p>
  </footer>
</body>
</html>

contact.html

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Spice Garden | Contact Us</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <a href="index.html" class="logo">
      <svg viewBox="0 0 100 120" class="logo-icon" aria-hidden="true">
        <path d="M50 8 C20 30 8 70 40 112 C52 118 90 90 88 55 C86 30 70 12 50 8Z" fill="currentColor"/>
        <path d="M50 20 C42 45 45 75 50 100" stroke="#fbf3e6" stroke-width="4" fill="none"/>
      </svg>
      <span class="logo-text">SPICE GARDEN</span>
    </a>
  </header>

  <nav class="main-nav">
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="administration.html">Administration</a>
    <a href="contact.html" class="active">Contact Us</a>
  </nav>

  <main>
    <h1 class="page-title">Contact Us</h1>
    <section class="contact-wrap">
      <article class="card contact-info">
        <h2>Visit Us</h2>
        <p><strong>Address:</strong><br>Spice Garden Restaurant,<br>12, Main Bazaar Road,<br>Dharmapuri, Tamil Nadu - 636701</p>
        <p><strong>Phone:</strong> <a href="tel:+919876543210">+91 98765 43210</a></p>
        <p><strong>E-mail:</strong> <a href="mailto:info@spicegarden.com">info@spicegarden.com</a></p>
        <p><strong>Hours:</strong><br>Mon - Fri: 2pm - 10pm<br>Sat: 2pm - 11pm<br>Sun: 2pm - 9pm</p>
      </article>
      <article class="card contact-form">
        <h2>Book a table</h2>
        <form action="#" method="post">
          <label for="name">Name</label>
          <input type="text" id="name" name="name" required>
          <label for="email">E-mail</label>
          <input type="email" id="email" name="email" required>
          <label for="guests">Number of guests</label>
          <input type="number" id="guests" name="guests" min="1" max="20" required>
          <label for="msg">Message</label>
          <textarea id="msg" name="msg" rows="4"></textarea>
          <button type="submit">Send Request</button>
        </form>
      </article>
    </section>
  </main>

  <footer class="site-footer">
    <div class="footer-top">
      <div class="footer-logo"><svg viewBox="0 0 100 120" aria-hidden="true"><path d="M50 8 C20 30 8 70 40 112 C52 118 90 90 88 55 C86 30 70 12 50 8Z" fill="currentColor"/></svg></div>
      <hr>
    </div>
    <p class="credit">Designed and Developed by <span>Santosh Kumaran S</span></p>
  </footer>
</body>
</html>

admin.html

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Spice Garden | Administration</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <a href="index.html" class="logo">
      <svg viewBox="0 0 100 120" class="logo-icon" aria-hidden="true">
        <path d="M50 8 C20 30 8 70 40 112 C52 118 90 90 88 55 C86 30 70 12 50 8Z" fill="currentColor"/>
        <path d="M50 20 C42 45 45 75 50 100" stroke="#fbf3e6" stroke-width="4" fill="none"/>
      </svg>
      <span class="logo-text">SPICE GARDEN</span>
    </a>
  </header>

  <nav class="main-nav">
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="administration.html" class="active">Administration</a>
    <a href="contact.html">Contact Us</a>
  </nav>

  <main>
    <h1 class="page-title">Our Administration</h1>
    <section class="grid grid-3">
      <article class="person"><img src="images/person1.jpg" alt="Rajesh Kumar"><h3>Rajesh Kumar</h3><p>Founder &amp; Managing Director</p></article>
      <article class="person"><img src="images/person2.jpg" alt="Meenakshi Sundaram"><h3>Meenakshi Sundaram</h3><p>General Manager</p></article>
      <article class="person"><img src="images/person3.jpg" alt="Arun Prakash"><h3>Arun Prakash</h3><p>Executive Chef</p></article>
      <article class="person"><img src="images/person4.jpg" alt="Priya Lakshmi"><h3>Priya Lakshmi</h3><p>Operations Head</p></article>
      <article class="person"><img src="images/person5.jpg" alt="Karthik Raja"><h3>Karthik Raja</h3><p>Restaurant Supervisor</p></article>
      <article class="person"><img src="images/person6.jpg" alt="Divya Bharathi"><h3>Divya Bharathi</h3><p>Customer Relations Manager</p></article>
    </section>
  </main>

  <footer class="site-footer">
    <div class="footer-top">
      <div class="footer-logo"><svg viewBox="0 0 100 120" aria-hidden="true"><path d="M50 8 C20 30 8 70 40 112 C52 118 90 90 88 55 C86 30 70 12 50 8Z" fill="currentColor"/></svg></div>
      <hr>
    </div>
    <p class="credit">Designed and Developed by <span>Santosh Kumaran S</span></p>
  </footer>
</body>
</html>

style.css

/* Colour scheme: Maroon (#7a1f2b), Saffron (#e8a33d), Cream (#fbf3e6), Peach (#f6dcc9), Dark Brown (#2b1215) */
:root {
  --bg: #fbf3e6;
  --primary: #7a1f2b;
  --accent: #e8a33d;
  --dark: #2b1215;
  --card: #f6dcc9;
  --text: #2b1215;
}
* { box-sizing: border-box; margin: 0; padding: 0; }
body { background: var(--bg); color: var(--text); font-family: Georgia, "Times New Roman", serif; line-height: 1.7; }
main, .main-nav, .site-footer { width: 90%; max-width: 1300px; margin: 0 auto; }

/* Header / logo */
.site-header { text-align: center; padding: 50px 0 40px; }
.logo { display: inline-flex; align-items: center; gap: 30px; color: var(--primary); text-decoration: none; }
.logo-icon { width: 100px; height: 120px; }
.logo-text { font-family: "Courier New", monospace; font-weight: bold; font-size: 3.4rem; letter-spacing: 0.25em; }

/* Navigation */
.main-nav { background: var(--dark); border-radius: 30px; display: flex; justify-content: space-between; padding: 18px 50px; margin-bottom: 40px; }
.main-nav a { color: #fff; text-decoration: none; font-family: "Courier New", monospace; font-weight: bold; font-size: 1.6rem; transition: color 0.2s; }
.main-nav a:hover, .main-nav a.active { color: var(--accent); }

/* Banner */
.banner {
  background: linear-gradient(rgba(43,18,21,0.45), rgba(43,18,21,0.45)), url("images/banner.jpg") center / cover no-repeat;
  color: #fff; border-radius: 30px; padding: 50px 30px 30px; min-height: 330px;
  display: flex; flex-direction: column; justify-content: space-between;
}
.banner h1 { font-size: 3.4rem; line-height: 1.1; }
.banner p { max-width: 1100px; font-weight: bold; }

/* Home cards */
.cards { display: grid; grid-template-columns: repeat(3, 1fr); gap: 30px; margin: 30px 0; }
.card { background: var(--card); border-radius: 40px; padding: 30px; }
.card h2 { font-size: 2.2rem; margin: 20px 0 40px; }
.card img { width: 100%; height: 330px; object-fit: cover; margin-bottom: 40px; }
.card p { margin-bottom: 25px; }
.card a { color: var(--primary); }
.hours { list-style: none; margin: 40px 0 0 70px; }

/* Inner pages */
.page-title { text-align: center; color: var(--primary); font-size: 2.6rem; margin-bottom: 30px; }
.grid { display: grid; gap: 25px; margin-bottom: 40px; }
.grid-4 { grid-template-columns: repeat(4, 1fr); }
.grid-3 { grid-template-columns: repeat(3, 1fr); }
.item, .person { background: var(--card); border-radius: 25px; padding: 20px; text-align: center; transition: transform 0.2s; }
.item:hover, .person:hover { transform: translateY(-5px); }
.item img { width: 100%; height: 190px; object-fit: cover; border-radius: 15px; margin-bottom: 12px; }
.item h3, .person h3 { color: var(--primary); }
.item p { font-size: 0.95rem; }
.price { display: inline-block; background: var(--primary); color: #fff; border-radius: 20px; padding: 2px 16px; margin-top: 8px; font-weight: bold; }
.person img { width: 180px; height: 180px; object-fit: cover; border-radius: 50%; border: 5px solid var(--accent); margin-bottom: 15px; }

/* Contact */
.contact-wrap { display: grid; grid-template-columns: 1fr 1fr; gap: 30px; margin-bottom: 40px; }
.contact-info p { margin-bottom: 18px; }
.contact-form label { display: block; font-weight: bold; margin-top: 10px; }
.contact-form input, .contact-form textarea { width: 100%; padding: 10px; border: 2px solid var(--primary); border-radius: 12px; background: #fff; font-family: inherit; }
.contact-form button { margin-top: 18px; background: var(--primary); color: #fff; border: none; border-radius: 25px; padding: 12px 30px; font-size: 1rem; cursor: pointer; }
.contact-form button:hover { background: var(--accent); color: var(--dark); }

/* Footer */
.site-footer { padding: 20px 0 30px; }
.footer-top { display: flex; align-items: center; gap: 40px; padding-left: 30px; }
.footer-logo { width: 120px; height: 135px; border: 4px solid var(--primary); display: flex; align-items: center; justify-content: center; color: var(--primary); }
.footer-logo svg { width: 55px; height: 65px; }
.footer-top hr { flex: 1; border: none; border-top: 3px solid var(--dark); align-self: flex-start; margin-top: 30px; }
.credit { text-align: center; margin-top: 50px; color: var(--primary); }
.credit span { color: #c0392b; }

/* Responsive */
@media (max-width: 1000px) {
  .cards, .grid-3, .contact-wrap { grid-template-columns: 1fr; }
  .grid-4 { grid-template-columns: repeat(2, 1fr); }
  .logo-text { font-size: 2rem; }
  .logo-icon { width: 60px; height: 72px; }
  .main-nav { flex-wrap: wrap; gap: 10px; padding: 15px 25px; }
  .main-nav a { font-size: 1.1rem; }
  .banner h1 { font-size: 2.2rem; }
}
@media (max-width: 600px) { .grid-4 { grid-template-columns: 1fr; } }

```

## OUTPUT:
<img width="1917" height="1198" alt="Screenshot 2026-12-01 200006" src="https://github.com/user-attachments/assets/efbff084-c7e9-493a-9f57-c3926b351d10" />

<img width="1917" height="1198" alt="Screenshot 2026-12-01 200019" src="https://github.com/user-attachments/assets/0987ac0b-c21a-4ab6-9669-9c51de6f085f" />

<img width="1917" height="1198" alt="Screenshot 2026-12-01 200035" src="https://github.com/user-attachments/assets/d582372f-968a-4f1f-87be-bc25c0771cd0" />


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
