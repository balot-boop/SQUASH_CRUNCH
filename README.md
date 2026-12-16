# SQUASH_CRUNCH
<img width="1024" height="683" alt="CHIPBAG" src="https://github.com/user-attachments/assets/536fe4c6-cede-4f1b-a896-3a07f62d6139" />
<img width="400" height="400" alt="DIP4" src="https://github.com/user-attachments/assets/cfaf4086-a09f-4ecf-9d06-c6b923c30e71" />
<img width="500" height="500" alt="DIP3" src="https://github.com/user-attachments/assets/2f230cce-5e22-415e-af77-90a28a6f9351" />
<img width="1024" height="1025" alt="DIP2" src="https://github.com/user-attachments/assets/1aa29466-2e22-4d9b-b409-080752990166" />
<img width="1024" height="1024" alt="DIP1" src="https://github.com/user-attachments/assets/4650d595-29e5-418a-94fe-e731de444b08" />
<img width="400" height="400" alt="CHIP7" src="https://github.com/user-attachments/assets/862691e8-d3aa-4d17-8792-11ac11beca18" />
<img width="1290" height="860" alt="CHIP6" src="https://github.com/user-attachments/assets/2d7ba92c-f3a5-49fe-a4e6-ecb7c33e1be1" />
<img width="1024" height="1024" alt="CHIP5" src="https://github.com/user-attachments/assets/63f906f6-c19e-4b14-97ea-d0a256d02c44" />
<img width="1024" height="1024" alt="CHIP4" src="https://github.com/user-attachments/assets/8526ef19-0e66-48f3-b440-dcf718c4efec" />
<img width="1179" height="860" alt="CHIP3" src="https://github.com/user-attachments/assets/8c861294-9736-4456-a76e-3f46956c51bb" />
<img width="1290" height="860" alt="CHIP2" src="https://github.com/user-attachments/assets/73cfa17b-59f0-4c85-aa7b-d2943df791aa" />
<img width="1223" height="860" alt="CHIP1" src="https://github.com/user-attachments/assets/b2b0758a-9bc5-498d-87a7-6ea09ddae597" />



<!DOCTYPE html>
<html lang="en">
<head>
  
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Squash Crunch | Crunch Different</title>
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
      
        :root {
            --primary: #F59E0B;       /* Golden Squash */
            --primary-dark: #D97706;
            --accent: #EA580C;        /* Spicy Terracotta */
            --green: #15803D;         /* Fresh Veggie Green */
            --bg-light: #FFFBEB;      /* Warm Cream */
            --bg-white: #FFFFFF;
            --text-dark: #1F2937;
            --text-muted: #4B5563;
            --shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.08);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            background-color: var(--bg-light);
            color: var(--text-dark);
            line-height: 1.6;
        }

        h1, h2, h3, .brand-font {
            font-family: 'Fredoka', sans-serif;
        }

        /* Navigation */
        nav {
            background-color: var(--bg-white);
            padding: 1rem 5%;
            position: sticky;
            top: 0;
            z-index: 1000;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
        }

        .logo {
            font-size: 1.6rem;
            font-weight: 700;
            color: var(--primary-dark);
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .nav-links {
            display: flex;
            gap: 1.5rem;
            list-style: none;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--text-dark);
            font-weight: 600;
            font-size: 0.95rem;
            transition: color 0.2s;
        }

        .nav-links a:hover {
            color: var(--accent);
        }

        /* Hero Section */
        .hero {
            padding: 4rem 5%;
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
            align-items: center;
        }

        .badge {
            display: inline-block;
            background-color: #FEF3C7;
            color: var(--primary-dark);
            padding: 0.4rem 1rem;
            border-radius: 50px;
            font-weight: 700;
            font-size: 0.85rem;
            margin-bottom: 1rem;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .hero h1 {
            font-size: 3.2rem;
            line-height: 1.15;
            color: var(--text-dark);
            margin-bottom: 1rem;
        }

        .hero h1 span {
            color: var(--accent);
        }

        .hero-subtitle {
            font-size: 1.25rem;
            font-weight: 600;
            color: var(--green);
            margin-bottom: 1rem;
        }

        .hero p {
            color: var(--text-muted);
            margin-bottom: 1.2rem;
            font-size: 1.05rem;
        }

        .cta-btn {
            display: inline-block;
            background-color: var(--accent);
            color: white;
            padding: 0.9rem 2rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 700;
            margin-top: 0.5rem;
            transition: transform 0.2s, background-color 0.2s;
            box-shadow: 0 4px 14px rgba(234, 88, 12, 0.35);
        }

        .cta-btn:hover {
            background-color: #C2410C;
            transform: translateY(-2px);
        }

        .hero-img img {
            width: 100%;
            border-radius: 24px;
            box-shadow: var(--shadow);
            object-fit: cover;
        }

        /* Section General */
        section {
            padding: 4.5rem 5%;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-header {
            text-align: center;
            max-width: 700px;
            margin: 0 auto 3rem auto;
        }

        .section-header h2 {
            font-size: 2.4rem;
            color: var(--text-dark);
            margin-bottom: 0.5rem;
        }

        .section-header p {
            color: var(--text-muted);
            font-size: 1.1rem;
        }

        /* About & Mission/Vision */
        .bg-white {
            background-color: var(--bg-white);
        }

        .about-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
            align-items: center;
            margin-bottom: 3rem;
        }

        .about-img img {
            width: 100%;
            border-radius: 20px;
            box-shadow: var(--shadow);
        }

        .mv-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 2rem;
        }

        .mv-card {
            background-color: var(--bg-light);
            padding: 2rem;
            border-radius: 18px;
            border-left: 6px solid var(--primary);
        }

        .mv-card.vision {
            border-left-color: var(--green);
        }

        .mv-card h3 {
            font-size: 1.5rem;
            margin-bottom: 0.75rem;
            color: var(--text-dark);
        }

        /* Special Features */
        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 1.5rem;
        }

        .feature-card {
            background: var(--bg-white);
            padding: 1.8rem;
            border-radius: 18px;
            box-shadow: var(--shadow);
            text-align: center;
            transition: transform 0.2s;
        }

        .feature-card:hover {
            transform: translateY(-5px);
        }

        .feature-icon {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }

        .feature-card h3 {
            font-size: 1.2rem;
            margin-bottom: 0.5rem;
        }

        /* Flavors */
        .flavors-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .flavor-card {
            background: var(--bg-light);
            border-radius: 20px;
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: transform 0.2s;
        }

        .flavor-card:hover {
            transform: translateY(-5px);
        }

        .flavor-card img {
            width: 100%;
            height: 220px;
            object-fit: cover;
        }

        .flavor-content {
            padding: 1.5rem;
        }

        .flavor-tag {
            display: inline-block;
            font-size: 0.8rem;
            font-weight: 700;
            padding: 0.25rem 0.75rem;
            border-radius: 20px;
            margin-bottom: 0.5rem;
        }

        .tag-cheese { background: #FEF3C7; color: #B45309; }
        .tag-bbq { background: #FFEDD5; color: #C2410C; }
        .tag-jalapeno { background: #DCFCE7; color: #15803D; }

        /* Dips */
        .dips-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
            gap: 1.5rem;
        }

        .dip-card {
            background: var(--bg-white);
            border-radius: 16px;
            padding: 1.2rem;
            box-shadow: var(--shadow);
            text-align: center;
        }

        .dip-card img {
            width: 100%;
            height: 160px;
            object-fit: cover;
            border-radius: 12px;
            margin-bottom: 1rem;
        }

        /* Product Details */
        .product-box {
            background: var(--bg-light);
            border-radius: 24px;
            padding: 3rem;
            display: grid;
            grid-template-columns: 1fr 1.2fr;
            gap: 3rem;
            align-items: center;
            box-shadow: var(--shadow);
        }

        .product-box img {
            width: 100%;
            border-radius: 18px;
            box-shadow: var(--shadow);
        }

        .specs-list {
            list-style: none;
            margin-top: 1.5rem;
            background: white;
            padding: 1.5rem;
            border-radius: 16px;
        }

        .specs-list li {
            padding: 0.6rem 0;
            border-bottom: 1px solid #F3F4F6;
            display: flex;
            justify-content: space-between;
            gap: 1rem;
        }

        .specs-list li:last-child {
            border-bottom: none;
        }

        .price-highlight {
            font-size: 1.3rem;
            font-weight: 700;
            color: var(--accent);
        }

        /* Why Choose & Occasions */
        .why-banner {
            background: linear-gradient(135deg, var(--primary-dark), var(--accent));
            color: white;
            border-radius: 24px;
            padding: 3.5rem;
            text-align: center;
        }

        .why-banner h2 {
            font-size: 2.3rem;
            margin-bottom: 1rem;
        }

        .occasions-pills {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 1rem;
            margin-top: 2rem;
        }

        .pill {
            background: rgba(255, 255, 255, 0.2);
            backdrop-filter: blur(5px);
            padding: 0.6rem 1.4rem;
            border-radius: 50px;
            font-weight: 600;
        }

        /* Location & CTA Footer */
        .location-card {
            background: var(--bg-white);
            padding: 2.5rem;
            border-radius: 20px;
            box-shadow: var(--shadow);
            text-align: center;
            max-width: 800px;
            margin: 0 auto 3rem auto;
        }

        footer {
            background-color: #1F2937;
            color: #F9FAFB;
            text-align: center;
            padding: 4rem 5% 2rem 5%;
        }

        footer h2 {
            color: var(--primary);
            font-size: 2.2rem;
            margin-bottom: 0.75rem;
        }

        .social-links {
            margin: 2rem 0;
            display: flex;
            justify-content: center;
            gap: 1rem;
            flex-wrap: wrap;
        }

        .social-btn {
            background-color: var(--primary);
            color: #1F2937;
            padding: 0.75rem 1.5rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 700;
            transition: opacity 0.2s;
        }

        .social-btn:hover {
            opacity: 0.9;
        }

        .copyright {
            margin-top: 2.5rem;
            padding-top: 1.5rem;
            border-top: 1px solid #374151;
            font-size: 0.9rem;
            color: #9CA3AF;
        }

        /* Mobile Responsive */
        @media (max-width: 768px) {
            .nav-links { display: none; }
            .hero, .about-grid, .mv-grid, .product-box {
                grid-template-columns: 1fr;
            }
            .hero h1 { font-size: 2.4rem; }
        }
    </style>
</head>
<body>

    <!-- Navigation -->
    <nav>
        <a href="#" class="logo">🎃 SQUASH CRUNCH</a>
        <ul class="nav-links">
            <li><a href="#about">About</a></li>
            <li><a href="#special">Why Us</a></li>
            <li><a href="#flavors">Flavors</a></li>
            <li><a href="#dips">Dips</a></li>
            <li><a href="#product">Product</a></li>
            <li><a href="#find-us">Find Us</a></li>
        </ul>
    </nav>

    <!-- Hero Section -->
    <header class="hero">
        <div class="hero-text">
            <span class="badge">Crunch Different. A Little Squash, A Lot of Flavor!</span>
            <h1>Discover a New Way to Enjoy Your <span>Favorite Snack!</span></h1>
            <p class="hero-subtitle">Who says squash can't be crunchy?</p>
            <p>Experience a unique snacking adventure with <strong>Squash Crunch</strong>, a delicious squash-based baked snack that brings together crispiness, exciting flavors, and enjoyable bites.</p>
            <p>Made with squash and transformed into golden, triangular chips, Squash Crunch offers a creative twist on your usual snack favorites.</p>
            <p><strong>Choose your flavor. Find your crunch. Enjoy every bite!</strong></p>
            <a href="#flavors" class="cta-btn">Explore Our Flavors</a>
        </div>
        <div class="hero-img">
            <!-- REPLACE WITH YOUR OWN PHOTO: images/hero-chips.jpg -->
            <img src="images/hero-chips.jpg" alt="Golden triangular Squash Crunch chips">
        </div>
    </header>

    <!-- About Section -->
    <section id="about" class="bg-white">
        <div class="container">
            <div class="section-header">
                <span class="badge">About Squash Crunch</span>
                <h2>More Than Just an Ordinary Snack!</h2>
            </div>

            <div class="about-grid">
                <div class="about-img">
                    <!-- REPLACE WITH YOUR OWN PHOTO: images/about-squash.jpg -->
                    <img src="images/about-squash.jpg" alt="Fresh squash and baked chips">
                </div>
                <div>
                    <p style="margin-bottom: 1rem;"><strong>Squash Crunch</strong> is a vegetable-based baked snack made primarily from squash, carefully prepared and shaped into thin triangular pieces before baking them to crispy perfection.</p>
                    <p style="margin-bottom: 1rem;">Created to offer something different in the snack market, Squash Crunch combines the familiar goodness of squash with the fun and satisfying experience of eating crunchy chips.</p>
                    <p>Whether you're enjoying a break, spending time with friends, or simply craving something flavorful, Squash Crunch is ready to make your snack time more exciting!</p>
                </div>
            </div>

            <div class="mv-grid">
                <div class="mv-card">
                    <h3>🎯 Our Mission</h3>
                    <p>To introduce an innovative and enjoyable snack that transforms squash into a delicious product while providing customers with exciting flavors and an alternative to conventional chips.</p>
                </div>
                <div class="mv-card vision">
                    <h3>🌟 Our Vision</h3>
                    <p>To become a recognized and trusted snack brand known for creativity, quality, and flavorful products that bring enjoyment to every customer.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- What Makes Us Special -->
    <section id="special">
        <div class="container">
            <div class="section-header">
                <span class="badge">What Makes Squash Crunch Special?</span>
                <h2>The Crunch That Makes a Difference!</h2>
            </div>

            <div class="features-grid">
                <div class="feature-card">
                    <div class="feature-icon">🎃</div>
                    <h3>1. Squash-Based Goodness</h3>
                    <p>Made primarily with squash, giving a familiar vegetable a fun and delicious twist.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">🔥</div>
                    <h3>2. Baked, Not Deep-Fried</h3>
                    <p>Our chips are baked to achieve their crispy texture, offering a different way to enjoy a crunchy snack.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">🌶️</div>
                    <h3>3. Exciting Flavor Choices</h3>
                    <p>Enjoy three delicious flavors that suit different taste preferences.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">🤝</div>
                    <h3>4. Perfect for Sharing</h3>
                    <p>A convenient snack to enjoy during breaks, gatherings, movie nights, and bonding moments.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">🥣</div>
                    <h3>5. Delicious with Every Dip</h3>
                    <p>Make every bite more exciting with our selection of dipping sauces.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Flavors Section -->
    <section id="flavors" class="bg-white">
        <div class="container">
            <div class="section-header">
                <span class="badge">Explore Our Flavors</span>
                <h2>Three Flavors. Endless Reasons to Crunch!</h2>
                <p>Which flavor matches your cravings?</p>
            </div>

            <div class="flavors-grid">
                <!-- Cheese -->
                <div class="flavor-card">
                    <!-- REPLACE WITH YOUR OWN PHOTO: images/flavor-cheese.jpg -->
                    <img src="images/flavor-cheese.jpg" alt="Cheese Squash Crunch">
                    <div class="flavor-content">
                        <span class="flavor-tag tag-cheese">Creamy, Savory & Delicious</span>
                        <h3>CHEESE</h3>
                        <p>Enjoy the familiar and satisfying taste of cheese in every crispy bite. Perfect for those who love a rich and savory flavor.</p>
                    </div>
                </div>

                <!-- Barbecue -->
                <div class="flavor-card">
                    <!-- REPLACE WITH YOUR OWN PHOTO: images/flavor-bbq.jpg -->
                    <img src="images/flavor-bbq.jpg" alt="Barbecue Squash Crunch">
                    <div class="flavor-content">
                        <span class="flavor-tag tag-bbq">Smoky & Flavorful</span>
                        <h3>BARBECUE</h3>
                        <p>Experience a delicious barbecue-inspired taste with a savory twist that makes every bite enjoyable.</p>
                    </div>
                </div>

                <!-- Spicy Jalapeno -->
                <div class="flavor-card">
                    <!-- REPLACE WITH YOUR OWN PHOTO: images/flavor-jalapeno.jpg -->
                    <img src="images/flavor-jalapeno.jpg" alt="Spicy Jalapeño Squash Crunch">
                    <div class="flavor-content">
                        <span class="flavor-tag tag-jalapeno">Bold with a Spicy Kick</span>
                        <h3>SPICY JALAPEÑO</h3>
                        <p>For those who love a little excitement, this flavor brings a spicy kick that makes snack time more adventurous.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Dips Section -->
    <section id="dips">
        <div class="container">
            <div class="section-header">
                <span class="badge">Dip Into Deliciousness</span>
                <h2>Every Crunch Deserves a Perfect Dip!</h2>
                <p>Make your Squash Crunch experience even better with our dipping options! Mix, match, and discover your favorite combination!</p>
            </div>

            <div class="dips-grid">
                <div class="dip-card">
                    <!-- REPLACE WITH YOUR OWN PHOTO: images/dip-garlic-mayo.jpg -->
                    <img src="images/dip-garlic-mayo.jpg" alt="Garlic Mayo Dip">
                    <h3>GARLIC MAYO</h3>
                    <p>A creamy dip with a delicious garlic flavor.</p>
                </div>
                <div class="dip-card">
                    <!-- REPLACE WITH YOUR OWN PHOTO: images/dip-cheese.jpg -->
                    <img src="images/dip-cheese.jpg" alt="Cheese Dip">
                    <h3>CHEESE DIP</h3>
                    <p>A rich and savory companion for your crispy chips.</p>
                </div>
                <div class="dip-card">
                    <!-- REPLACE WITH YOUR OWN PHOTO: images/dip-ketchup.jpg -->
                    <img src="images/dip-ketchup.jpg" alt="Ketchup Dip">
                    <h3>KETCHUP</h3>
                    <p>A classic, sweet, and tangy favorite.</p>
                </div>
                <div class="dip-card">
                    <!-- REPLACE WITH YOUR OWN PHOTO: images/dip-plain-mayo.jpg -->
                    <img src="images/dip-plain-mayo.jpg" alt="Plain Mayonnaise Dip">
                    <h3>PLAIN MAYONNAISE</h3>
                    <p>Smooth and creamy, perfect for a simple dipping experience.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Product Info Section -->
    <section id="product" class="bg-white">
        <div class="container">
            <div class="product-box">
                <div>
                    <!-- REPLACE WITH YOUR OWN PHOTO: images/product-pouch.jpg -->
                    <img src="images/product-pouch.jpg" alt="Squash Crunch Silver Stand-up Ziplock Pouch">
                </div>
                <div>
                    <span class="badge">Our Product</span>
                    <h2>Small Pack, Big Crunch!</h2>
                    <p style="margin-top: 0.5rem;">Squash Crunch is packed in a convenient silver metallized stand-up pouch with a ziplock feature to help keep the product properly stored after opening.</p>
                    
                    <ul class="specs-list">
                        <li><strong>Product Name:</strong> <span>Squash Crunch</span></li>
                        <li><strong>Product Type:</strong> <span>Squash-Based Baked Snack</span></li>
                        <li><strong>Shape:</strong> <span>Triangular Chips</span></li>
                        <li><strong>Available Flavors:</strong> <span>Cheese, Barbecue, Spicy Jalapeño</span></li>
                        <li><strong>Packaging:</strong> <span>Silver Metallized Stand-Up Ziplock Pouch</span></li>
                        <li><strong>Dimensions:</strong> <span>13 cm × 21 cm × 4 cm</span></li>
                        <li><strong>Retail Price:</strong> <span class="price-highlight">₱65 per pack</span></li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Why Choose & Occasions -->
    <section>
        <div class="container">
            <div class="why-banner">
                <h2>Why Choose Squash Crunch? A Different Kind of Crunch!</h2>
                <p style="max-width: 750px; margin: 1rem auto; font-size: 1.1rem;">
                    Looking for something different from your usual chips? Squash Crunch brings a creative combination of squash, crispiness, and flavorful seasonings in one convenient snack. It's a product designed for people who enjoy discovering new flavors and trying something unique.
                </p>
                <p style="font-weight: 700; font-size: 1.25rem; margin-top: 1rem;">Not your ordinary chips. It's Squash Crunch!</p>
                
                <div class="occasions-pills">
                    <span class="pill">📚 Study & Work Breaks</span>
                    <span class="pill">🎬 Movie Nights</span>
                    <span class="pill">🎉 Friend Gatherings</span>
                    <span class="pill">👨‍👩‍👧‍👦 Family Bonding</span>
                    <span class="pill">🎒 On-the-Go Snacking</span>
                </div>
            </div>
        </div>
    </section>

    <!-- Where to Find Us -->
    <section id="find-us" class="bg-white">
        <div class="container">
            <div class="location-card">
                <span class="badge">Where To Find Us</span>
                <h2>Bringing the Crunch Closer to You!</h2>
                <p style="margin: 1rem 0; font-size: 1.1rem;">Squash Crunch is based in:</p>
                <p style="font-size: 1.3rem; font-weight: 700; color: var(--accent); margin-bottom: 1rem;">
                    📍 52 Sunflower Street, Barangay Western Bicutan, Taguig City, Philippines
                </p>
                <p style="color: var(--text-muted);">
                    We aim to make our product accessible to students, young professionals, working individuals, families, and local residents who enjoy discovering new snack options.
                </p>
            </div>
        </div>
    </section>

    <!-- Footer / CTA -->
    <footer>
        <div class="container">
            <h2>LET'S GET CRUNCHING!</h2>
            <p style="font-size: 1.2rem; font-weight: 600; margin-bottom: 0.5rem;">Your Next Favorite Snack Is Waiting!</p>
            <p>Ready to experience a different kind of crunch? Explore our flavors, discover your favorite dip, and enjoy the unique taste of Squash Crunch!</p>
            
            <div class="social-links">
                <!-- Replace # with your actual Facebook, Instagram, or TikTok links -->
                <a href="#" class="social-btn">Facebook Page</a>
                <a href="#" class="social-btn">Instagram</a>
                <a href="#" class="social-btn">TikTok</a>
                <a href="mailto:your-email@example.com" class="social-btn">Email / Order Inquiry</a>
            </div>

            <p style="font-weight: 700; letter-spacing: 0.5px;">SQUASH CRUNCH – CRUNCH DIFFERENT, ENJOY EVERY BITE!</p>
            <p style="font-size: 0.9rem; color: #D1D5DB; margin-top: 0.5rem;">For inquiries and orders, contact us through our official social media pages or provided contact details.</p>

            <div class="copyright">
                &copy; 2026 Squash Crunch. All Rights Reserved.
            </div>
        </div>
    </footer>

</body>
</html>
