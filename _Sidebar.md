<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KAMZ LOGISTICS | Cross-Border Transport Solutions</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        :root {
            --primary: #1a3a5f;
            --secondary: #e63946;
            --accent: #f4a261;
            --light: #f1faee;
            --dark: #1d3557;
        }

        body {
            background-color: #f9f9f9;
            color: #333;
            line-height: 1.6;
        }

        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header Styles */
        header {
            background-color: var(--primary);
            color: white;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .header-top {
            background-color: var(--dark);
            padding: 8px 0;
            font-size: 14px;
        }

        .header-top .container {
            display: flex;
            justify-content: space-between;
        }

        .header-top a {
            color: white;
            text-decoration: none;
        }

        .header-main {
            padding: 15px 0;
        }

        .header-main .container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .logo-img {
            height: 70px;
            display: flex;
            align-items: center;
        }

        .logo-img img {
            height: 100%;
            width: auto;
            max-width: 180px;
        }

        .logo-text {
            display: flex;
            flex-direction: column;
        }

        .logo-text h1 {
            font-size: 28px;
            font-weight: 700;
            line-height: 1;
        }

        .kamz {
            color: #e63946;
        }

        .logistics {
            color: #1a73e8;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .logo-text p {
            font-size: 12px;
            opacity: 0.8;
            margin-top: 2px;
            color: white;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 25px;
        }

        nav a {
            text-decoration: none;
            color: white;
            font-weight: 500;
            transition: color 0.3s;
            position: relative;
        }

        nav a:hover {
            color: var(--accent);
        }

        nav a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background-color: var(--accent);
            transition: width 0.3s;
        }

        nav a:hover::after {
            width: 100%;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(26, 58, 95, 0.85), rgba(29, 53, 87, 0.9)), url('https://images.unsplash.com/photo-1544627836-5fda46e16d32?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80') center/cover no-repeat;
            color: white;
            padding: 100px 0;
            text-align: center;
        }

        .hero h2 {
            font-size: 42px;
            margin-bottom: 20px;
        }

        .hero p {
            font-size: 18px;
            max-width: 700px;
            margin: 0 auto 30px;
        }

        .btn {
            display: inline-block;
            background-color: var(--accent);
            color: white;
            padding: 12px 30px;
            border-radius: 4px;
            text-decoration: none;
            font-weight: 600;
            transition: background-color 0.3s, transform 0.3s;
        }

        .btn:hover {
            background-color: #e6893e;
            transform: translateY(-3px);
        }

        /* Services Section */
        .section-title {
            text-align: center;
            margin: 60px 0 40px;
            font-size: 32px;
            color: var(--primary);
            position: relative;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 3px;
            background-color: var(--accent);
        }

        .services {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 25px;
            margin-bottom: 60px;
        }

        .service-card {
            background: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .service-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);
        }

        .service-img {
            height: 180px;
            background-color: var(--light);
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            position: relative;
        }

        .service-img img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .service-img i {
            font-size: 50px;
            color: var(--primary);
        }

        .service-info {
            padding: 20px;
        }

        .service-info h3 {
            margin-bottom: 10px;
            color: var(--primary);
        }

        /* Routes Section */
        .routes {
            background-color: var(--light);
            padding: 60px 0;
            margin: 60px 0;
        }

        .route-countries {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            gap: 20px;
            margin-top: 40px;
        }

        .country {
            text-align: center;
            width: 200px;
        }

        .country-flag {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            background-color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 15px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            font-size: 40px;
        }

        .country h3 {
            color: var(--primary);
            margin-bottom: 5px;
        }

        /* Truck Gallery */
        .truck-gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-bottom: 60px;
        }

        .truck-card {
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            transition: transform 0.3s;
        }

        .truck-card:hover {
            transform: scale(1.03);
        }

        .truck-img {
            height: 200px;
            background-color: #ddd;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary);
            font-size: 50px;
        }

        .truck-info {
            padding: 15px;
            background: white;
        }

        .truck-info h3 {
            color: var(--primary);
            margin-bottom: 5px;
        }

        /* Truck Range Section */
        .truck-range {
            background-color: var(--primary);
            color: white;
            padding: 60px 0;
            text-align: center;
        }

        .truck-range .section-title {
            color: white;
        }

        .truck-range .section-title::after {
            background-color: var(--accent);
        }

        .range-container {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 30px;
            margin-top: 40px;
            flex-wrap: wrap;
        }

        .range-item {
            background: rgba(255, 255, 255, 0.1);
            padding: 20px;
            border-radius: 8px;
            width: 180px;
        }

        .range-item i {
            font-size: 40px;
            margin-bottom: 15px;
            color: var(--accent);
        }

        .range-item h3 {
            font-size: 24px;
            margin-bottom: 10px;
        }

        /* Inquiry Form */
        .inquiry {
            background-color: var(--primary);
            color: white;
            padding: 60px 0;
        }

        .inquiry .section-title {
            color: white;
        }

        .inquiry .section-title::after {
            background-color: var(--accent);
        }

        .form-container {
            max-width: 700px;
            margin: 0 auto;
            background: rgba(255, 255, 255, 0.1);
            padding: 30px;
            border-radius: 8px;
            backdrop-filter: blur(10px);
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
        }

        .form-control {
            width: 100%;
            padding: 12px 15px;
            border: none;
            border-radius: 4px;
            background: rgba(255, 255, 255, 0.9);
            font-size: 16px;
        }

        .form-row {
            display: flex;
            gap: 15px;
        }

        .form-row .form-group {
            flex: 1;
        }

        textarea.form-control {
            min-height: 120px;
            resize: vertical;
        }

        .submit-btn {
            background-color: var(--accent);
            color: white;
            border: none;
            padding: 12px 30px;
            border-radius: 4px;
            font-weight: 600;
            cursor: pointer;
            transition: background-color 0.3s;
            width: 100%;
            font-size: 16px;
        }

        .submit-btn:hover {
            background-color: #e6893e;
        }

        /* Footer */
        footer {
            background-color: var(--dark);
            color: white;
            padding: 50px 0 20px;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 30px;
            margin-bottom: 40px;
        }

        .footer-column h3 {
            font-size: 18px;
            margin-bottom: 20px;
            position: relative;
            padding-bottom: 10px;
        }

        .footer-column h3::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: 0;
            width: 40px;
            height: 2px;
            background-color: var(--accent);
        }

        .footer-column ul {
            list-style: none;
        }

        .footer-column ul li {
            margin-bottom: 10px;
        }

        .footer-column a {
            color: #ccc;
            text-decoration: none;
            transition: color 0.3s;
        }

        .footer-column a:hover {
            color: white;
        }

        .social-icons {
            display: flex;
            gap: 15px;
            margin-top: 20px;
        }

        .social-icons a {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 36px;
            height: 36px;
            background-color: rgba(255,255,255,0.1);
            border-radius: 50%;
            transition: background-color 0.3s;
        }

        .social-icons a:hover {
            background-color: var(--accent);
        }

        .footer-bottom {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid rgba(255,255,255,0.1);
            font-size: 14px;
            color: #ccc;
        }

        /* Image Fallback Styles */
        .image-fallback {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100%;
            width: 100%;
            background: linear-gradient(135deg, var(--secondary) 0%, var(--primary) 100%);
            color: white;
            text-align: center;
            padding: 10px;
        }

        .image-fallback i {
            font-size: 40px;
            margin-bottom: 10px;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .header-main .container {
                flex-direction: column;
                gap: 15px;
            }

            nav ul {
                gap: 15px;
            }

            .hero h2 {
                font-size: 32px;
            }

            .hero p {
                font-size: 16px;
            }

            .form-row {
                flex-direction: column;
                gap: 0;
            }
            
            .range-container {
                flex-direction: column;
            }
            
            .logo {
                flex-direction: column;
                text-align: center;
            }
        }

        @media (max-width: 576px) {
            .header-top .container {
                flex-direction: column;
                gap: 5px;
                text-align: center;
            }

            nav ul {
                flex-wrap: wrap;
                justify-content: center;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="header-top">
            <div class="container">
                <div>South Africa: <a href="tel:+27671506338">+27 67 150 6338</a> / <a href="tel:+27630481855">+27 63 048 1855</a> | Zambia: <a href="tel:+260963253507">+26 09 632 53507</a></div>
                <div><a href="mailto:gilbert@kamzlogistics.co.za">gilbert@kamzlogistics.co.za</a></div>
            </div>
        </div>
        <div class="header-main">
            <div class="container">
                <div class="logo">
                    <div class="logo-img">
                        <!-- KAMZ Logo - will show fallback if image not found -->
                        <img src="images/kamz-logo.png" alt="KAMZ LOGISTICS" onerror="this.style.display='none'; document.getElementById('logo-fallback').style.display='flex';">
                        <div id="logo-fallback" class="image-fallback" style="display: none;">
                            <i class="fas fa-truck-moving"></i>
                            <div>KAMZ LOGISTICS</div>
                        </div>
                    </div>
                    <div class="logo-text">
                        <h1><span class="kamz">KAMZ</span> <span class="logistics">LOGISTICS</span></h1>
                        <p>Creating Classy Connection Worldwide</p>
                    </div>
                </div>
                <nav>
                    <ul>
                        <li><a href="#">Home</a></li>
                        <li><a href="#">Services</a></li>
                        <li><a href="#">Routes</a></li>
                        <li><a href="#">Fleet</a></li>
                        <li><a href="#">About Us</a></li>
                        <li><a href="#">Contact</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <h2>Cross-Border Logistics Solutions</h2>
            <p>Reliable transport services connecting South Africa, Zambia, DRC Congo, and Malawi with our modern Volvo fleet ranging from 1T to 34T trucks</p>
            <a href="#inquiry" class="btn">Request a Quote</a>
        </div>
    </section>

    <!-- Services Section -->
    <section class="container">
        <h2 class="section-title">Our Services</h2>
        <div class="services">
            <div class="service-card">
                <div class="service-img">
                    <!-- Freight transport image with fallback -->
                    <img src="images/freight-transport.jpg" alt="Freight Transport - KAMZ LOGISTICS" onerror="this.style.display='none'; document.getElementById('freight-fallback').style.display='flex';">
                    <div id="freight-fallback" class="image-fallback" style="display: none;">
                        <i class="fas fa-shipping-fast"></i>
                        <div>Freight Transport</div>
                    </div>
                </div>
                <div class="service-info">
                    <h3>Freight Transport</h3>
                    <p>Efficient and reliable cargo transportation across borders with specialized handling for various goods.</p>
                </div>
            </div>
            <div class="service-card">
                <div class="service-img">
                    <i class="fas fa-border-all"></i>
                </div>
                <div class="service-info">
                    <h3>Cross-Border Solutions</h3>
                    <p>Expertise in customs clearance and documentation for seamless border crossings.</p>
                </div>
            </div>
            <div class="service-card">
                <div class="service-img">
                    <!-- Warehousing image with fallback -->
                    <img src="images/warehousing.jpg" alt="Warehousing - KAMZ LOGISTICS" onerror="this.style.display='none'; document.getElementById('warehouse-fallback').style.display='flex';">
                    <div id="warehouse-fallback" class="image-fallback" style="display: none;">
                        <i class="fas fa-warehouse"></i>
                        <div>Warehousing</div>
                    </div>
                </div>
                <div class="service-info">
                    <h3>Warehousing</h3>
                    <p>Secure storage facilities in strategic locations across our operational countries.</p>
                </div>
            </div>
            <div class="service-card">
                <div class="service-img">
                    <i class="fas fa-boxes"></i>
                </div>
                <div class="service-info">
                    <h3>Supply Chain Management</h3>
                    <p>End-to-end logistics solutions tailored to your business requirements.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Routes Section -->
    <section class="routes">
        <div class="container">
            <h2 class="section-title">Our Cross-Border Routes</h2>
            <div class="route-countries">
                <div class="country">
                    <div class="country-flag">
                        <i class="fas fa-flag"></i>
                    </div>
                    <h3>South Africa</h3>
                    <p>Johannesburg, Durban, Cape Town</p>
                </div>
                <div class="country">
                    <div class="country-flag">
                        <i class="fas fa-flag"></i>
                    </div>
                    <h3>Zambia</h3>
                    <p>Lusaka, Ndola, Livingstone</p>
                </div>
                <div class="country">
                    <div class="country-flag">
                        <i class="fas fa-flag"></i>
                    </div>
                    <h3>DRC Congo</h3>
                    <p>Lubumbashi, Kolwezi, Kinshasa</p>
                </div>
                <div class="country">
                    <div class="country-flag">
                        <i class="fas fa-flag"></i>
                    </div>
                    <h3>Malawi</h3>
                    <p>Lilongwe, Blantyre, Mzuzu</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Truck Range Section -->
    <section class="truck-range">
        <div class="container">
            <h2 class="section-title">Our Truck Range (1T - 34T)</h2>
            <div class="range-container">
                <div class="range-item">
                    <i class="fas fa-truck-pickup"></i>
                    <h3>1T - 5T</h3>
                    <p>Light trucks for small deliveries and urban transport</p>
                </div>
                <div class="range-item">
                    <i class="fas fa-truck"></i>
                    <h3>5T - 15T</h3>
                    <p>Medium trucks for regional distribution</p>
                </div>
                <div class="range-item">
                    <i class="fas fa-truck-moving"></i>
                    <h3>15T - 25T</h3>
                    <p>Heavy trucks for cross-border transport</p>
                </div>
                <div class="range-item">
                    <i class="fas fa-truck-loading"></i>
                    <h3>25T - 34T</h3>
                    <p>Extra heavy trucks for maximum payload</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Truck Gallery -->
    <section class="container">
        <h2 class="section-title">Our Volvo Fleet</h2>
        <div class="truck-gallery">
            <div class="truck-card">
                <div class="truck-img">
                    <i class="fas fa-truck"></i>
                </div>
                <div class="truck-info">
                    <h3>Volvo FH16 (25T-34T)</h3>
                    <p>Heavy-duty trucks for long-haul transport with maximum payload capacity.</p>
                </div>
            </div>
            <div class="truck-card">
                <div class="truck-img">
                    <i class="fas fa-truck"></i>
                </div>
                <div class="truck-info">
                    <h3>Volvo FMX (15T-25T)</h3>
                    <p>Robust construction trucks designed for challenging terrains.</p>
                </div>
            </div>
            <div class="truck-card">
                <div class="truck-img">
                    <i class="fas fa-truck"></i>
                </div>
                <div class="truck-info">
                    <h3>Volvo FE (5T-15T)</h3>
                    <p>Versatile medium-duty trucks for regional distribution.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Inquiry Form -->
    <section class="inquiry" id="inquiry">
        <div class="container">
            <h2 class="section-title">Request Rate Information</h2>
            <div class="form-container">
                <form id="inquiryForm">
                    <div class="form-row">
                        <div class="form-group">
                            <label for="name">Full Name</label>
                            <input type="text" id="name" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label for="company">Company</label>
                            <input type="text" id="company" class="form-control">
                        </div>
                    </div>
                    <div class="form-row">
                        <div class="form-group">
                            <label for="email">Email Address</label>
                            <input type="email" id="email" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label for="phone">Phone Number</label>
                            <input type="tel" id="phone" class="form-control" required>
                        </div>
                    </div>
                    <div class="form-row">
                        <div class="form-group">
                            <label for="origin">Origin Country</label>
                            <select id="origin" class="form-control" required>
                                <option value="">Select Origin</option>
                                <option value="south-africa">South Africa</option>
                                <option value="zambia">Zambia</option>
                                <option value="drc">DRC Congo</option>
                                <option value="malawi">Malawi</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label for="destination">Destination Country</label>
                            <select id="destination" class="form-control" required>
                                <option value="">Select Destination</option>
                                <option value="south-africa">South Africa</option>
                                <option value="zambia">Zambia</option>
                                <option value="drc">DRC Congo</option>
                                <option value="malawi">Malawi</option>
                            </select>
                        </div>
                    </div>
                    <div class="form-group">
                        <label for="cargo">Cargo Details</label>
                        <textarea id="cargo" class="form-control" placeholder="Describe your cargo, dimensions, weight, and any special requirements"></textarea>
                    </div>
                    <div class="form-group">
                        <label for="truck-size">Preferred Truck Size</label>
                        <select id="truck-size" class="form-control">
                            <option value="">Select Truck Size</option>
                            <option value="1t-5t">1T - 5T (Light)</option>
                            <option value="5t-15t">5T - 15T (Medium)</option>
                            <option value="15t-25t">15T - 25T (Heavy)</option>
                            <option value="25t-34t">25T - 34T (Extra Heavy)</option>
                        </select>
                    </div>
                    <button type="submit" class="submit-btn">Request Quote</button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3><span class="kamz">KAMZ</span> <span class="logistics">LOGISTICS</span></h3>
                    <p>Your trusted partner for cross-border logistics in Southern Africa since 2010.</p>
                    <div class="social-icons">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-linkedin-in"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                    </div>
                </div>
                <div class="footer-column">
                    <h3>Quick Links</h3>
                    <ul>
                        <li><a href="#">Home</a></li>
                        <li><a href="#">Services</a></li>
                        <li><a href="#">Routes</a></li>
                        <li><a href="#">Fleet</a></li>
                        <li><a href="#">About Us</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>Our Services</h3>
                    <ul>
                        <li><a href="#">Freight Transport</a></li>
                        <li><a href="#">Cross-Border Solutions</a></li>
                        <li><a href="#">Warehousing</a></li>
                        <li><a href="#">Supply Chain Management</a></li>
                        <li><a href="#">Customs Clearance</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>Contact Info</h3>
                    <ul>
                        <li><i class="fas fa-map-marker-alt"></i> 123 Logistics Park, Johannesburg, SA</li>
                        <li><i class="fas fa-phone"></i> South Africa: +27 67 150 6338 / +27 63 048 1855</li>
                        <li><i class="fas fa-phone"></i> Zambia: +26 09 632 53507</li>
                        <li><i class="fas fa-envelope"></i> gilbert@kamzlogistics.co.za</li>
                        <li><i class="fas fa-clock"></i> Mon-Fri: 8am-5pm SAT</li>
                    </ul>
                </div>
            </div>
            <div class="footer-bottom">
                <p>&copy; 2023 <span class="kamz">KAMZ</span> <span class="logistics">LOGISTICS</span>. All rights reserved. | Cross-Border Transport Specialists</p>
            </div>
        </div>
    </footer>

    <script>
        // Form submission handler
        document.getElementById('inquiryForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            // Get form values
            const name = document.getElementById('name').value;
            const email = document.getElementById('email').value;
            const origin = document.getElementById('origin').value;
            const destination = document.getElementById('destination').value;
            const truckSize = document.getElementById('truck-size').value;
            
            // In a real implementation, you would send this data to a server
            // For now, we'll just show an alert
            alert(Thank you ${name}! Your rate inquiry from ${origin} to ${destination} with ${truckSize} truck has been received. We will contact you at ${email} shortly.);
            
            // Reset form
            this.reset();
        });
    </script>
</body>
</html>