<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hotel 0771 | Changurabhata, Kushalpur Chowk, Raipur</title>
    <meta name="description" content="Hotel 0771 at Changurabhata, Kushalpur Chowk beside Dhelabai Chatrawas. Premium AC rooms in Raipur with owner and management contact details.">
    <meta name="keywords" content="Hotel 0771, Raipur hotel, Changurabhata, Kushalpur Chowk, Dhelabai Chatrawas, AC rooms, hotel management, Landline 0771-315-1881">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" rel="stylesheet">
    <style>
        :root {
            --primary: #1e40af;
            --secondary: #3b82f6;
            --accent: #f59e0b;
            --accent-dark: #d97706;
            --dark: #111827;
            --gray-900: #111827;
            --gray-800: #1f2937;
            --gray-700: #374151;
            --gray-600: #4b5563;
            --gray-500: #6b7280;
            --gray-300: #9ca3af;
            --gray-200: #e5e7eb;
            --gray-100: #f3f4f6;
            --white: #ffffff;
            --shadow: 0 20px 40px rgba(15, 23, 42, 0.1);
            --radius: 24px;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Poppins', sans-serif;
            color: var(--gray-700);
            background: #fafbff;
            overflow-x: hidden;
        }

        a {
            color: inherit;
        }

        button,
        .btn {
            font: inherit;
        }

        .header {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(18px);
            border-bottom: 1px solid rgba(148, 163, 184, 0.15);
            z-index: 999;
        }

        .nav-container {
            max-width: 1180px;
            margin: 0 auto;
            padding: 0 24px;
            height: 76px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 16px;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 12px;
            font-size: 1.5rem;
            font-weight: 800;
            letter-spacing: -0.04em;
            color: var(--primary);
            text-decoration: none;
        }

        .logo i {
            font-size: 1.8rem;
            color: var(--accent);
        }

        .nav-menu {
            display: flex;
            gap: 28px;
            list-style: none;
            align-items: center;
        }

        .nav-menu li a {
            text-decoration: none;
            font-size: 0.95rem;
            font-weight: 500;
            color: var(--gray-700);
            transition: color 0.25s ease;
        }

        .nav-menu li a:hover,
        .nav-menu li a.active {
            color: var(--primary);
        }

        .mobile-toggle {
            display: none;
            border: none;
            background: transparent;
            font-size: 1.45rem;
            color: var(--gray-700);
            cursor: pointer;
        }

        .hero {
            min-height: 100vh;
            padding-top: 100px;
            display: flex;
            align-items: center;
            justify-content: center;
            background: linear-gradient(135deg, #1e40af 0%, #2563eb 55%, #10b981 100%);
            color: #ffffff;
            position: relative;
            text-align: center;
            overflow: hidden;
        }

        .hero::after {
            content: '';
            position: absolute;
            inset: 0;
            background: radial-gradient(circle at top left, rgba(255,255,255,0.18), transparent 30%),
                        radial-gradient(circle at bottom right, rgba(255,255,255,0.14), transparent 25%);
            pointer-events: none;
        }

        .hero-content {
            position: relative;
            z-index: 1;
            max-width: 820px;
            padding: 0 24px;
        }

        .hero-badge {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            padding: 0.8rem 1.4rem;
            background: rgba(255,255,255,0.16);
            border-radius: 999px;
            font-size: 0.9rem;
            font-weight: 600;
            margin-bottom: 1.5rem;
            border: 1px solid rgba(255,255,255,0.24);
        }

        .hero-badge i {
            color: #fcd34d;
        }

        .hero-title {
            font-size: clamp(3rem, 5vw, 4.5rem);
            font-weight: 800;
            line-height: 1.02;
            margin-bottom: 1.2rem;
        }

        .hero-text {
            font-size: 1.15rem;
            max-width: 680px;
            margin: 0 auto 2.5rem;
            line-height: 1.8;
            color: rgba(255,255,255,0.95);
        }

        .cta-buttons {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 16px;
            margin-bottom: 2rem;
        }

        .btn-primary,
        .btn-secondary {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            padding: 1rem 2rem;
            border-radius: 999px;
            font-weight: 700;
            text-decoration: none;
            transition: transform 0.25s ease, box-shadow 0.25s ease;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--accent), var(--accent-dark));
            color: var(--dark);
            box-shadow: 0 18px 40px rgba(249, 115, 22, 0.28);
        }

        .btn-secondary {
            background: rgba(255,255,255,0.18);
            color: #ffffff;
            border: 1px solid rgba(255,255,255,0.32);
        }

        .btn-primary:hover,
        .btn-secondary:hover {
            transform: translateY(-3px);
        }

        .hero-highlights {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 16px;
            margin-top: 1.5rem;
        }

        .hero-highlight {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            background: rgba(255,255,255,0.16);
            padding: 0.9rem 1.2rem;
            border-radius: 999px;
            font-weight: 600;
            color: #ffffff;
        }

        .section {
            padding: 8rem 24px;
        }

        .container {
            max-width: 1180px;
            margin: 0 auto;
        }

        .section-title {
            font-size: clamp(2.4rem, 4vw, 3.4rem);
            font-weight: 800;
            text-align: center;
            margin-bottom: 1rem;
            color: var(--gray-900);
        }

        .section-subtitle {
            max-width: 760px;
            margin: 0.75rem auto 3.5rem;
            text-align: center;
            color: var(--gray-600);
            line-height: 1.8;
            font-size: 1rem;
        }

        .about-grid,
        .rooms-grid,
        .contact-grid {
            display: grid;
            gap: 2.5rem;
        }

        .about-grid {
            grid-template-columns: 1.2fr 0.8fr;
            align-items: center;
        }

        .about-text p {
            margin-bottom: 1.4rem;
            color: var(--gray-600);
            line-height: 1.8;
        }

        .about-text strong {
            color: var(--primary);
        }

        .info-card,
        .room-card,
        .contact-card {
            background: #ffffff;
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            border: 1px solid #e5e7eb;
            padding: 2rem;
        }

        .info-card {
            display: grid;
            gap: 1.3rem;
        }

        .info-card h3,
        .room-card h3,
        .contact-card h3 {
            margin-bottom: 0.9rem;
            font-size: 1.35rem;
            color: var(--gray-900);
        }

        .info-card p,
        .room-card p,
        .contact-card p {
            color: var(--gray-600);
            line-height: 1.8;
        }

        .info-list {
            list-style: none;
            display: grid;
            gap: 0.9rem;
            margin-top: 1.5rem;
            padding-left: 0;
        }

        .info-list li {
            display: flex;
            align-items: center;
            gap: 0.85rem;
            color: var(--gray-600);
            font-size: 0.98rem;
        }

        .info-list li i {
            color: var(--accent);
            min-width: 22px;
            text-align: center;
        }

        .room-card {
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .room-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 30px 50px rgba(15, 23, 42, 0.12);
        }

        .room-card h3 {
            margin-bottom: 0.8rem;
            font-size: 1.45rem;
            color: var(--gray-900);
        }

        .room-rate {
            display: inline-flex;
            align-items: baseline;
            gap: 6px;
            margin-bottom: 1rem;
            font-size: 1.8rem;
            font-weight: 800;
            color: var(--accent);
        }

        .room-rate span {
            font-size: 1rem;
            color: var(--gray-500);
            font-weight: 500;
        }

        .room-features {
            list-style: none;
            padding-left: 0;
            margin-bottom: 1.8rem;
            display: grid;
            gap: 0.8rem;
        }

        .room-features li {
            display: flex;
            align-items: center;
            gap: 0.8rem;
            color: var(--gray-600);
        }

        .room-features li i {
            color: var(--primary);
            min-width: 18px;
            text-align: center;
        }

        .room-action {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 100%;
            padding: 1rem 1.2rem;
            border-radius: 999px;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: #ffffff;
            text-decoration: none;
            font-weight: 700;
        }

        .room-action:hover {
            background: linear-gradient(135deg, #2563eb, #1e40af);
        }

        .contact-section {
            background: linear-gradient(135deg, #1e40af, #2563eb);
            color: #ffffff;
            padding: 7rem 24px;
        }

        .contact-section h2,
        .contact-section p {
            color: #ffffff;
        }

        .contact-grid {
            display: grid;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            gap: 2rem;
            margin-top: 2.5rem;
        }

        .contact-card {
            background: rgba(255,255,255,0.12);
            border: 1px solid rgba(255,255,255,0.22);
        }

        .contact-card strong {
            display: block;
            margin-bottom: 0.7rem;
            font-size: 1rem;
            color: #f8fafc;
        }

        .contact-card a {
            color: #ffffff;
            text-decoration: none;
            font-weight: 600;
        }

        .footer {
            background: #0f172a;
            color: #cbd5e1;
            padding: 3rem 24px 2rem;
            text-align: center;
        }

        .footer p {
            max-width: 780px;
            margin: 0.5rem auto 0;
            color: #94a3b8;
            line-height: 1.8;
        }

        .footer-meta {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 1rem;
            margin-top: 1.4rem;
            font-size: 0.95rem;
            color: #94a3b8;
        }

        .footer-meta span {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
        }

        @media (max-width: 1024px) {
            .about-grid,
            .contact-grid {
                grid-template-columns: 1fr;
            }
        }

        @media (max-width: 860px) {
            .nav-menu {
                display: none;
            }

            .mobile-toggle {
                display: block;
            }

            .hero {
                padding-top: 90px;
            }

            .hero-title {
                font-size: clamp(2.5rem, 10vw, 3.8rem);
            }

            .hero-text {
                font-size: 1.05rem;
            }
        }

        @media (max-width: 700px) {
            .nav-container {
                justify-content: space-between;
            }

            .hero {
                padding-top: 84px;
            }

            .cta-buttons {
                flex-direction: column;
            }

            .hero-highlights {
                flex-direction: column;
            }

            .about-grid,
            .rooms-grid {
                gap: 1.5rem;
            }
        }

        .mobile-menu {
            position: fixed;
            top: 76px;
            left: 0;
            right: 0;
            background: rgba(255,255,255,0.98);
            border-top: 1px solid rgba(148, 163, 184, 0.18);
            box-shadow: 0 20px 50px rgba(15, 23, 42, 0.08);
            display: none;
            flex-direction: column;
            padding: 1.25rem 24px 24px;
            gap: 15px;
            z-index: 998;
        }

        .mobile-menu.open {
            display: flex;
        }

        .mobile-menu a {
            color: var(--gray-900);
            font-weight: 600;
            padding: 0.9rem 0;
            border-bottom: 1px solid rgba(148, 163, 184, 0.18);
        }
    </style>
</head>
<body>
    <header class="header">
        <div class="nav-container">
            <a href="#home" class="logo">
                <i class="fas fa-hotel"></i>
                Hotel 0771
            </a>
            <nav>
                <ul class="nav-menu">
                    <li><a href="#home" class="active">Home</a></li>
                    <li><a href="#about">About</a></li>
                    <li><a href="#rooms">Rooms</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
            </nav>
            <button class="mobile-toggle" id="navToggle" aria-label="Open menu"><i class="fas fa-bars"></i></button>
        </div>
        <div class="mobile-menu" id="mobileMenu">
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#rooms">Rooms</a>
            <a href="#contact">Contact</a>
        </div>
    </header>

    <main>
        <section class="hero" id="home">
            <div class="hero-content">
                <span class="hero-badge"><i class="fas fa-map-marker-alt"></i> Changurabhata - Kushalpur Chowk</span>
                <h1 class="hero-title">Hotel 0771 Raipur</h1>
                <p class="hero-text">Comfortable, clean and affordable AC rooms beside Dhelabai Chatrawas. Book your stay at Hotel 0771 for easy access to Kushalpur Chowk and central Raipur hospitality.</p>
                <div class="cta-buttons">
                    <a href="tel:9479025907" class="btn-primary"><i class="fas fa-phone-alt"></i> Owner: 94790-25907</a>
                    <a href="#contact" class="btn-secondary"><i class="fas fa-info-circle"></i> Hotel Management: 0771-315-1881</a>
                </div>
                <div class="hero-highlights">
                    <span class="hero-highlight"><i class="fas fa-bed"></i> 10 Super Deluxe AC Rooms</span>
                    <span class="hero-highlight"><i class="fas fa-rupee-sign"></i> Starting ₹1500</span>
                    <span class="hero-highlight"><i class="fas fa-road"></i> Beside Dhelabai Chatrawas</span>
                </div>
            </div>
        </section>

        <section class="section" id="about">
            <div class="container">
                <h2 class="section-title">About Hotel 0771</h2>
                <p class="section-subtitle">A local Raipur hotel at Changurabhata, Kushalpur Chowk offering warm hospitality, secure parking and AC comfort for families, couples and business travelers.</p>
                <div class="about-grid">
                    <div class="about-text">
                        <p><strong>Hotel 0771</strong> is located at <strong>Changurabhata, Kushalpur Chowk</strong>, beside <strong>Dhelabai Chatrawas</strong>. Our hotel offers super deluxe AC rooms with modern amenities, quick check-in and friendly service.</p>
                        <p>Whether you are visiting Raipur for business or leisure, Hotel 0771 provides a calm stay with clean rooms, fast service and local support from the owner and management team.</p>
                        <ul class="info-list">
                            <li><i class="fas fa-check-circle"></i> 10 Super Deluxe AC Rooms</li>
                            <li><i class="fas fa-check-circle"></i> Easy access from Kushalpur Chowk</li>
                            <li><i class="fas fa-check-circle"></i> Owner contact: 94790-25907</li>
                            <li><i class="fas fa-check-circle"></i> Management landline: 0771-315-1881</li>
                        </ul>
                    </div>
                    <div class="info-card">
                        <h3>Hotel Location</h3>
                        <p>Hotel 0771 is ideally placed beside Dhelabai Chatrawas, making it a convenient choice for travelers arriving from Raipur city and nearby localities.</p>
                        <div class="info-list">
                            <li><i class="fas fa-location-dot"></i> Changurabhata, Kushalpur Chowk</li>
                            <li><i class="fas fa-road"></i> Beside Dhelabai Chatrawas</li>
                            <li><i class="fas fa-phone"></i> Owner: <a href="tel:9479025907">94790-25907</a></li>
                            <li><i class="fas fa-phone"></i> Landline: <a href="tel:+917771315188">0771-315-1881</a></li>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section class="section" id="rooms">
            <div class="container">
                <h2 class="section-title">Rooms & Pricing</h2>
                <p class="section-subtitle">Choose from our carefully maintained AC room options designed for comfort, quiet sleep and value.</p>
                <div class="rooms-grid">
                    <article class="room-card">
                        <h3>Super Deluxe AC Room</h3>
                        <div class="room-rate">₹1500 <span>/ night</span></div>
                        <ul class="room-features">
                            <li><i class="fas fa-check"></i> Spacious bed and clean linens</li>
                            <li><i class="fas fa-check"></i> Private bathroom with hot water</li>
                            <li><i class="fas fa-check"></i> Free Wi-Fi and TV</li>
                            <li><i class="fas fa-check"></i> Room service available</li>
                        </ul>
                        <a href="tel:9479025907" class="room-action"><i class="fas fa-phone"></i> Book Now</a>
                    </article>
                    <article class="room-card">
                        <h3>AC Double Room</h3>
                        <div class="room-rate">₹1750 <span>/ night</span></div>
                        <ul class="room-features">
                            <li><i class="fas fa-check"></i> Comfortable double bedding</li>
                            <li><i class="fas fa-check"></i> Clean private washroom</li>
                            <li><i class="fas fa-check"></i> Daily housekeeping</li>
                            <li><i class="fas fa-check"></i> Hot water 24/7</li>
                        </ul>
                        <a href="tel:9479025907" class="room-action"><i class="fas fa-phone"></i> Reserve Room</a>
                    </article>
                    <article class="room-card">
                        <h3>Family AC Room</h3>
                        <div class="room-rate">₹2200 <span>/ night</span></div>
                        <ul class="room-features">
                            <li><i class="fas fa-check"></i> Extra space for family stays</li>
                            <li><i class="fas fa-check"></i> Comfortable seating area</li>
                            <li><i class="fas fa-check"></i> Complimentary tea/coffee</li>
                            <li><i class="fas fa-check"></i> Safe and secure property</li>
                        </ul>
                        <a href="tel:9479025907" class="room-action"><i class="fas fa-phone"></i> Call to Book</a>
                    </article>
                </div>
            </div>
        </section>

        <section class="section contact-section" id="contact">
            <div class="container">
                <h2 class="section-title">Contact & Booking</h2>
                <p class="section-subtitle">Reach Hotel 0771 quickly for room availability, check-in details or local guidance in Raipur.</p>
                <div class="contact-grid">
                    <div class="contact-card">
                        <h3>Owner Contact</h3>
                        <strong>Mobile</strong>
                        <p>For bookings and quick enquiries, call the owner directly.</p>
                        <a href="tel:9479025907"><i class="fas fa-phone-alt"></i> 94790-25907</a>
                    </div>
                    <div class="contact-card">
                        <h3>Hotel Management</h3>
                        <strong>Landline</strong>
                        <p>Speak to hotel management for group bookings, longer stays and confirmation.</p>
                        <a href="tel:+917771315188"><i class="fas fa-phone"></i> 0771-315-1881</a>
                    </div>
                    <div class="contact-card">
                        <h3>Address</h3>
                        <strong>Visit us</strong>
                        <p>Hotel 0771, Changurabhata, Kushalpur Chowk beside Dhelabai Chatrawas, Raipur.</p>
                        <a href="https://www.google.com/maps/search/Changurabhata+Kushalpur+Chowk+Raipur" target="_blank" rel="noreferrer"><i class="fas fa-map-marker-alt"></i> Open in Maps</a>
                    </div>
                    <div class="contact-card">
                        <h3>Service Hours</h3>
                        <strong>Open daily</strong>
                        <p>Check-in support and booking assistance available every day.</p>
                        <a href="tel:9479025907"><i class="fas fa-clock"></i> 24/7 Booking Help</a>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <footer class="footer">
        <div class="container">
            <p>Hotel 0771 is located at Changurabhata, Kushalpur Chowk beside Dhelabai Chatrawas in Raipur. Call the owner at 94790-25907 or management at 0771-315-1881.</p>
            <div class="footer-meta">
                <span><i class="fas fa-phone"></i> Owner: 94790-25907</span>
                <span><i class="fas fa-phone"></i> Management: 0771-315-1881</span>
                <span><i class="fas fa-map-marker-alt"></i> Changurabhata, Kushalpur Chowk, Raipur</span>
            </div>
        </div>
    </footer>

    <script>
        const navToggle = document.getElementById('navToggle');
        const mobileMenu = document.getElementById('mobileMenu');

        navToggle.addEventListener('click', () => {
            mobileMenu.classList.toggle('open');
            navToggle.innerHTML = mobileMenu.classList.contains('open') ? '<i class="fas fa-times"></i>' : '<i class="fas fa-bars"></i>';
        });

        document.querySelectorAll('.mobile-menu a').forEach(link => {
            link.addEventListener('click', () => mobileMenu.classList.remove('open'));
        });
    </script>
</body>
</html>
