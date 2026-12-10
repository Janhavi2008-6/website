# Ex.05 Restaurant Website
# Date:09/12/2026
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
# admin.html
```
<header>
    <div class="logo">🌿 Sangeetha Restaurant</div>

    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Our Menu</a>
        <a href="administration.html">About Us</a>
        <a href="contact.html">Contact</a>
        <a href="contact.html" class="book-btn">Book a Table</a>
    </nav>
</header>
```
# contact.html
```
<footer>
    <div class="footer-logo">Sangeetha's Restaurant</div>
    <div class="footer-line"></div>
    <p>Freshness in Every Bite</p>
</footer>

<div class="credit">
    Designed and Developed by <span>Janhavi</span>
</div>
```
# index.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sangeetha Restaurant| Home</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <div class="logo">Sangeetha Restaurant</div>

    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Our Menu</a>
        <a href="administration.html">About Us</a>
        <a href="contact.html">Contact</a>
        <a href="contact.html" class="book-btn">Book a Table</a>
    </nav>
</header>

<main class="container">

    <section class="hero">
        <div class="hero-content">

            <span class="tagline">
                FRESH FLAVOURS, EVERY DAY
            </span>

            <h1>
                A Taste of<br>
                Homemade Food
            </h1>

            <p>
                Discover delicious food, fresh ingredients,
                and unforgettable moments at Sangeetha Restaurant.
                From Indian Cuisine to Italian and Asian
                favourites, every dish is made with care.
            </p>

            <a href="menu.html" class="primary-btn">
                Explore Our Menu
            </a>

        </div>
    </section>

    <section class="section-heading">
        <span>DISCOVER Sangeetha Restaurant</span>
        <h2>Flavour of Home Made food</h2>
    </section>

    <section class="cards">

        <article class="card">

            <img
                src="https://images.unsplash.com/photo-1540189549336-e6e99c3679fe?w=800"
                alt="Fresh colourful food"
            >

            <div class="card-content">

                <h3>Fresh From Our Kitchen</h3>

                <p>
                    Enjoy a wonderful selection of freshly
                    prepared dishes made with seasonal
                    ingredients. From colourful salads to
                    delicious main courses, every meal is
                    made with care.
                </p>

                <a href="menu.html">
                    Discover Our Menu →
                </a>

            </div>
        </article>

        <article class="card">

            <img
                src="https://images.unsplash.com/photo-1544025162-d76694265947?w=800"
                alt="Delicious grilled food"
            >

            <div class="card-content">

                <h3>Reserve Your Table</h3>

                <p>
                    Make your next meal memorable.
                    Whether it is a family gathering,
                    a casual lunch, or a special celebration,
                    we have the perfect place for you.
                </p>

                <a href="contact.html">
                    Book Your Table →
                </a>

            </div>
        </article>

        <article class="card">

            <img
                src="https://images.unsplash.com/photo-1556911220-bff31c812dba?w=800"
                alt="Chef preparing food"
            >

            <div class="card-content">

                <h3>Visit Our Restaurant</h3>

                <p>
                    Step into a warm and welcoming space
                    where delicious food meets friendly
                    service. We look forward to making
                    your visit special.
                </p>

                <p>
                    Monday – Friday: 12 PM – 10 PM<br>
                    Saturday: 12 PM – 11 PM<br>
                    Sunday: 12 PM – 9 PM
                </p>

                <a href="contact.html">
                    Contact Us →
                </a>

            </div>
        </article>

    </section>

</main>

<footer>
    <div class="footer-logo">Sangeetha Restaurant</div>
    <div class="footer-line"></div>
    <p>Freshness in Every Bite</p>
</footer>

<div class="credit">
    Designed and Developed by <span>Janhavi</span>
</div>

</body>
</html>
```
# menu.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sangeetha Restaurant | Menu</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <div class="logo">Sangeetha Restaurant</div>

    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Our Menu</a>
        <a href="administration.html">About Us</a>
        <a href="contact.html">Contact</a>
        <a href="contact.html" class="book-btn">Book a Table</a>
    </nav>
</header>

<main class="container">

    <section class="page-heading">
        <span>EXPLORE OUR FLAVOURS</span>
        <h1>Our Delicious Menu</h1>
        <p>
            A world of flavours, freshly prepared
            just for you.
        </p>
    </section>

    <section class="menu-items">

        <!-- Indian Cuisine -->

        <article class="food">
            <img src="https://images.unsplash.com/photo-1567188040759-fb8a883dc6d8?w=700" alt="Paneer Tikka">
            <div class="food-info">
                <h3>Paneer Tikka</h3>
                <p>Indian Cuisine | Spiced grilled paneer.</p>
                <div class="food-bottom">
                    <span class="price">₹249</span>
                </div>
            </div>
        </article>

        <article class="food">
            <img src="https://images.unsplash.com/photo-1567337710282-00832b415979?w=700" alt="Masala Dosa">
            <div class="food-info">
                <h3>Masala Dosa</h3>
                <p>South Indian | Crispy dosa with potato filling.</p>
                <div class="food-bottom">
                    <span class="price">₹179</span>
                </div>
            </div>
        </article>

        <article class="food">
            <img src="https://images.unsplash.com/photo-1603894584373-5ac82b2ae398?w=700" alt="Butter Chicken">
            <div class="food-info">
                <h3>Butter Chicken</h3>
                <p>Indian Cuisine | Creamy tomato chicken curry.</p>
                <div class="food-bottom">
                    <span class="price">₹329</span>
                </div>
            </div>
        </article>

        <!-- Chinese Cuisine -->

        <article class="food">
            <img src="https://images.unsplash.com/photo-1585032226651-759b368d7246?w=700" alt="Hakka Noodles">
            <div class="food-info">
                <h3>Hakka Noodles</h3>
                <p>Chinese Cuisine | Stir-fried noodles.</p>
                <div class="food-bottom">
                    <span class="price">₹219</span>
                </div>
            </div>
        </article>

        <article class="food">
            <img src="https://images.unsplash.com/photo-1563245372-f21724e3856d?w=700" alt="Dumplings">
            <div class="food-info">
                <h3>Veg Dumplings</h3>
                <p>Chinese Cuisine | Steamed vegetable dumplings.</p>
                <div class="food-bottom">
                    <span class="price">₹199</span>
                </div>
            </div>
        </article>

        <article class="food">
            <img src="https://images.unsplash.com/photo-1512058564366-18510be2db19?w=700" alt="Fried Rice">
            <div class="food-info">
                <h3>Veg Fried Rice</h3>
                <p>Asian Cuisine | Wok-tossed vegetable rice.</p>
                <div class="food-bottom">
                    <span class="price">₹199</span>
                </div>
            </div>
        </article>

        <!-- Italian Cuisine -->

        <article class="food">
            <img src="https://images.unsplash.com/photo-1473093295043-cdd812d0e601?w=700" alt="Italian Pasta">
            <div class="food-info">
                <h3>Alfredo Pasta</h3>
                <p>Italian Cuisine | Creamy white sauce pasta.</p>
                <div class="food-bottom">
                    <span class="price">₹279</span>
                </div>
            </div>
        </article>

        <article class="food">
            <img src="https://images.unsplash.com/photo-1574071318508-1cdbab80d002?w=700" alt="Margherita Pizza">
            <div class="food-info">
                <h3>Margherita Pizza</h3>
                <p>Italian Cuisine | Classic cheese pizza.</p>
                <div class="food-bottom">
                    <span class="price">₹299</span>
                </div>
            </div>
        </article>

        <article class="food">
            <img src="https://images.unsplash.com/photo-1576402187878-974f70c890a5?w=700" alt="Lasagna">
            <div class="food-info">
                <h3>Veg Lasagna</h3>
                <p>Italian Cuisine | Baked pasta with cheese.</p>
                <div class="food-bottom">
                    <span class="price">₹319</span>
                </div>
            </div>
        </article>

        <!-- Continental and Desserts -->

        <article class="food">
            <img src="https://images.unsplash.com/photo-1540189549336-e6e99c3679fe?w=700" alt="Greek Salad">
            <div class="food-info">
                <h3>Greek Salad</h3>
                <p>Continental | Fresh and healthy salad.</p>
                <div class="food-bottom">
                    <span class="price">₹229</span>
                </div>
            </div>
        </article>

        <article class="food">
            <img src="https://images.unsplash.com/photo-1606313564200-e75d5e30476c?w=700" alt="Chocolate Brownie">
            <div class="food-info">
                <h3>Chocolate Brownie</h3>
                <p>Dessert | Rich chocolate delight.</p>
                <div class="food-bottom">
                    <span class="price">₹149</span>
                </div>
            </div>
        </article>

        <article class="food">
            <img src="https://images.unsplash.com/photo-1488477181946-6428a0291777?w=700" alt="Cheesecake">
            <div class="food-info">
                <h3>Classic Cheesecake</h3>
                <p>Dessert | Smooth and creamy cheesecake.</p>
                <div class="food-bottom">
                    <span class="price">₹189</span>
                </div>
            </div>
        </article>

    </section>

</main>

<footer>
    <div class="footer-logo">Sangeetha Restaurant</div>
    <div class="footer-line"></div>
    <p>Freshness in Every Bite</p>
</footer>

<div class="credit">
    Designed and Developed by <span>Janhavi</span>
</div>

</body>
</html>
```

# OUTPUT:
![alt text](33.jpeg)
![alt text](44.jpeg)
![alt text](55.jpeg)
![alt text](66.jpeg)
![alt text](<WhatsApp Image 2026-12-10 at 10.04.37 AM.jpeg>)

# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
