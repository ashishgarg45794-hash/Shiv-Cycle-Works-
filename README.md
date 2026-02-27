# Shiv-Cycle-Works-
I am the best
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Shiv Cycle Works | Ride the Power</title>
    <link
        href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&family=Orbitron:wght@500;700;900&display=swap"
        rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link rel="stylesheet" href="style.css">
</head>

<body>
    <!-- Preloader -->
    <div id="preloader">
        <div class="loader-wheel">
            <i class="fas fa-cog fa-spin"></i>
        </div>
    </div>

    <!-- Navbar -->
    <nav id="navbar">
        <div class="container nav-content">
            <a href="#" class="logo">SHIV <span>WORKS</span></a>
            <ul class="nav-links">
                <li><a href="#hero">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#cycles">Cycles</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="#why-us">Why Us</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
            <div class="menu-toggle">
                <i class="fas fa-bars"></i>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="hero">
        <div class="hero-bg" style="background-image: url('images/hero_background_1772173911374.png');"></div>
        <div class="hero-overlay"></div>
        <div class="container hero-content text-center">
            <h1 class="glitch" data-text="RIDE THE POWER">RIDE THE POWER</h1>
            <p class="subtitle fade-in-up">Unleash Ultimate Performance, Strength, and Speed.</p>
            <a href="#cycles" class="btn btn-glow fade-in-up delay-1">Explore Cycles</a>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="section">
        <div class="container">
            <div class="about-grid">
                <div class="about-text reveal">
                    <h2 class="section-title">Fuel Your <span class="text-green">Adrenaline</span></h2>
                    <p>At Shiv Cycle Works, we don't just build cycles; we forge machines of absolute power. Designed
                        for the relentless, crafted for the fearless. Quality and trust are engineered into every gear,
                        pedal, and frame.</p>
                    <div class="stats">
                        <div class="stat-item">
                            <i class="fas fa-tools stat-icon text-gold"></i>
                            <h3 class="counter" data-target="15">0</h3>
                            <p>Years Experience</p>
                        </div>
                        <div class="stat-item">
                            <i class="fas fa-bicycle stat-icon text-green"></i>
                            <h3 class="counter" data-target="5000">0</h3>
                            <p>Cycles Delivered</p>
                        </div>
                    </div>
                </div>
                <div class="about-image reveal delay-1">
                    <div class="image-frame">
                        <img src="images/mountain_cycle_1772173936989.png" alt="Engineering Excellence">
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Our Cycles Section -->
    <section id="cycles" class="section bg-darker">
        <div class="container text-center">
            <h2 class="section-title reveal">Our <span class="text-gold">Machines</span></h2>
            <div class="cards-grid">
                <!-- Mountain Cycle -->
                <div class="cycle-card reveal">
                    <div class="card-image">
                        <img src="images/mountain_cycle_1772173936989.png" alt="Mountain Cycle">
                        <div class="card-overlay">
                            <a href="#contact" class="btn btn-buy">Buy Now</a>
                        </div>
                    </div>
                    <div class="card-content">
                        <h3>Mountain Beast</h3>
                        <p>Dominate any terrain with aggressive shocks and sturdy build.</p>
                        <span class="price">₹12,499</span>
                    </div>
                </div>
                <!-- Road Cycle -->
                <div class="cycle-card reveal delay-1">
                    <div class="card-image">
                        <img src="images/road_cycle_1772173956388.png" alt="Road Cycle">
                        <div class="card-overlay">
                            <a href="#contact" class="btn btn-buy">Buy Now</a>
                        </div>
                    </div>
                    <div class="card-content">
                        <h3>Aero Speedster</h3>
                        <p>Aerodynamic carbon frame designed for ultimate asphalt speed.</p>
                        <span class="price">₹14,999</span>
                    </div>
                </div>
                <!-- Kids Cycle -->
                <div class="cycle-card reveal delay-2">
                    <div class="card-image">
                        <img src="images/kids_cycle_1772173978286.png" alt="Kids Cycle">
                        <div class="card-overlay">
                            <a href="#contact" class="btn btn-buy">Buy Now</a>
                        </div>
                    </div>
                    <div class="card-content">
                        <h3>Young Shredder</h3>
                        <p>Start them young with dynamic styling and safety features.</p>
                        <span class="price">₹5,499</span>
                    </div>
                </div>
                <!-- Disc Brake Cycle -->
                <div class="cycle-card reveal delay-3">
                    <div class="card-image">
                        <img src="images/disc_brake_cycle_1772183913200.png" alt="Disc Brake Cycle">
                        <div class="card-overlay">
                            <a href="#contact" class="btn btn-buy">Buy Now</a>
                        </div>
                    </div>
                    <div class="card-content">
                        <h3>Disc Brake Pro</h3>
                        <p>High-performance disc brakes for ultimate stopping power in all conditions.</p>
                        <span class="price">₹10,999</span>
                    </div>
                </div>
                <!-- BMX Cycle -->
                <div class="cycle-card reveal delay-4">
                    <div class="card-image">
                        <img src="images/bmx_cycle_1772183951003.png" alt="BMX Cycle">
                        <div class="card-overlay">
                            <a href="#contact" class="btn btn-buy">Buy Now</a>
                        </div>
                    </div>
                    <div class="card-content">
                        <h3>Street BMX</h3>
                        <p>Rugged and lightweight frame built for stunts and urban riding.</p>
                        <span class="price">₹7,499</span>
                    </div>
                </div>
                <!-- Electric Cycle -->
                <div class="cycle-card reveal delay-5">
                    <div class="card-image">
                        <img src="images/electric_cycle_1772183971343.png" alt="Electric Cycle">
                        <div class="card-overlay">
                            <a href="#contact" class="btn btn-buy">Buy Now</a>
                        </div>
                    </div>
                    <div class="card-content">
                        <h3>E-Bike Commuter</h3>
                        <p>Futuristic tech with pedal assist for effortless and speedy commutes.</p>
                        <span class="price">₹34,999</span>
                    </div>
                </div>
                <!-- Kids Cycle (Dynamic) -->
                <div class="cycle-card reveal delay-6">
                    <div class="card-image">
                        <img src="images/kids_cycle_2_1772183934220.png" alt="Dynamic Kids Cycle">
                        <div class="card-overlay">
                            <a href="#contact" class="btn btn-buy">Buy Now</a>
                        </div>
                    </div>
                    <div class="card-content">
                        <h3>Junior Racer</h3>
                        <p>Stylish kids segment with advanced safety and glowing accents.</p>
                        <span class="price">₹4,999</span>
                    </div>
                </div>
                <!-- Fat Tire Cycle -->
                <div class="cycle-card reveal delay-7">
                    <div class="card-image">
                        <img src="images/fat_tire_cycle_1772183989569.png" alt="Fat Tire Cycle">
                        <div class="card-overlay">
                            <a href="#contact" class="btn btn-buy">Buy Now</a>
                        </div>
                    </div>
                    <div class="card-content">
                        <h3>Fat Tire Explorer</h3>
                        <p>Extreme grip and stability to conquer snow, sand, and mud.</p>
                        <span class="price">₹18,499</span>
                    </div>
                </div>
                <!-- Hybrid Cycle -->
                <div class="cycle-card reveal delay-8">
                    <div class="card-image">
                        <img src="images/hybrid_cycle_1772184008650.png" alt="Hybrid Cycle">
                        <div class="card-overlay">
                            <a href="#contact" class="btn btn-buy">Buy Now</a>
                        </div>
                    </div>
                    <div class="card-content">
                        <h3>City Hybrid</h3>
                        <p>The perfect blend of road speed and mountain resilience.</p>
                        <span class="price">₹11,999</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services" class="section">
        <div class="container text-center">
            <h2 class="section-title reveal">Performance <span class="text-green">Services</span></h2>
            <div class="services-grid">
                <div class="service-box reveal">
                    <div class="icon-wrapper">
                        <i class="fas fa-wrench"></i>
                    </div>
                    <h3>Pro Repair</h3>
                    <p>Expert diagnostics and tuning to keep your machine flawless.</p>
                </div>
                <div class="service-box reveal delay-1">
                    <div class="icon-wrapper highlight-gold">
                        <i class="fas fa-magic"></i>
                    </div>
                    <h3>Custom Mods</h3>
                    <p>Upgrade aesthetics and performance to match your aggressive style.</p>
                </div>
                <div class="service-box reveal delay-2">
                    <div class="icon-wrapper">
                        <i class="fas fa-helmet-safety"></i>
                    </div>
                    <h3>Premium Accessories</h3>
                    <p>Gear up with top-tier helmets, lights, and performance apparel.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Why Choose Us -->
    <section id="why-us" class="section bg-darker">
        <div class="container">
            <div class="why-grid">
                <div class="why-image reveal">
                    <img src="images/road_cycle_1772173956388.png" alt="Why us cycle">
                </div>
                <div class="why-text">
                    <h2 class="section-title reveal">Why <span class="text-gold">Choose Us</span></h2>
                    <ul class="feature-list">
                        <li class="reveal delay-1">
                            <i class="fas fa-bolt text-green"></i>
                            <div>
                                <h4>Unmatched Speed</h4>
                                <p>Engineered for minimal drag and maximum velocity.</p>
                            </div>
                        </li>
                        <li class="reveal delay-2">
                            <i class="fas fa-shield-alt text-gold"></i>
                            <div>
                                <h4>Rugged Durability</h4>
                                <p>Built with aerospace-grade materials to withstand the extreme.</p>
                            </div>
                        </li>
                        <li class="reveal delay-3">
                            <i class="fas fa-star text-green"></i>
                            <div>
                                <h4>Premium Aesthetics</h4>
                                <p>Stand out with striking dark designs and neon glowing accents.</p>
                            </div>
                        </li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="section">
        <div class="container">
            <div class="contact-wrapper reveal">
                <div class="contact-info">
                    <h2>Ready to <span class="text-green">Dominate?</span></h2>
                    <p>Hit us up for custom builds, expert repairs, or just to talk gear.</p>
                    <div class="info-item">
                        <i class="fas fa-user text-gold"></i>
                        <span>Ashish Garg</span>
                    </div>
                    <div class="info-item">
                        <i class="fas fa-phone-alt text-green"></i>
                        <span>9306950502</span>
                    </div>
                    <div class="info-item">
                        <i class="fas fa-envelope text-gold"></i>
                        <span>Ashishgarg45794@gmail.com</span>
                    </div>
                </div>
                <form id="contactForm" class="contact-form">
                    <div class="form-group">
                        <input type="text" id="name" placeholder="YOUR NAME" required>
                    </div>
                    <div class="form-group">
                        <input type="email" id="email" placeholder="YOUR EMAIL" required>
                    </div>
                    <div class="form-group">
                        <textarea id="message" rows="5" placeholder="YOUR MESSAGE" required></textarea>
                    </div>
                    <button type="submit" class="btn btn-glow w-100">SEND MESSAGE <i
                            class="fas fa-paper-plane"></i></button>
                    <div id="formStatus" class="form-status"></div>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container footer-content">
            <div class="footer-brand">
                <h2>SHIV <span class="text-green">CYCLE WORKS</span></h2>
                <p>Ride the Power. Rule the Road.</p>
            </div>
            <div class="social-links">
                <a href="#"><i class="fab fa-instagram"></i></a>
                <a href="#"><i class="fab fa-twitter"></i></a>
                <a href="#"><i class="fab fa-youtube"></i></a>
            </div>
        </div>
        <div class="footer-bottom">
            <p>&copy; 2026 Shiv Cycle Works. All Rights Reserved.</p>
        </div>
    </footer>

    <script src="script.js"></script>
</body>

</html>
document.addEventListener('DOMContentLoaded', () => {
    // Preloader
    const preloader = document.getElementById('preloader');
    setTimeout(() => {
        document.body.classList.add('loaded');
    }, 500); // Short delay for effect

    // Mobile Menu Toggle
    const menuToggle = document.querySelector('.menu-toggle');
    const navLinks = document.querySelector('.nav-links');

    if (menuToggle && navLinks) {
        menuToggle.addEventListener('click', () => {
            navLinks.classList.toggle('active');
            const icon = menuToggle.querySelector('i');
            if (navLinks.classList.contains('active')) {
                icon.classList.remove('fa-bars');
                icon.classList.add('fa-times');
            } else {
                icon.classList.remove('fa-times');
                icon.classList.add('fa-bars');
            }
        });

        // Close menu when link clicked
        navLinks.querySelectorAll('a').forEach(link => {
            link.addEventListener('click', () => {
                navLinks.classList.remove('active');
                menuToggle.querySelector('i').classList.replace('fa-times', 'fa-bars');
            });
        });
    }

    // Sticky Navbar
    const navbar = document.getElementById('navbar');
    window.addEventListener('scroll', () => {
        if (window.scrollY > 50) {
            navbar.classList.add('scrolled');
        } else {
            navbar.classList.remove('scrolled');
        }
    });

    // Scroll Reveal Animation (Intersection Observer)
    const reveals = document.querySelectorAll('.reveal');
    
    const revealOptions = {
        threshold: 0.15,
        rootMargin: "0px 0px -50px 0px"
    };

    const revealOnScroll = new IntersectionObserver(function(entries, observer) {
        entries.forEach(entry => {
            if (!entry.isIntersecting) {
                return;
            } else {
                entry.target.classList.add('active');
                // observer.unobserve(entry.target); // keep animating or run once? Let's keep it one time for performance.
                observer.unobserve(entry.target);
            }
        });
    }, revealOptions);

    reveals.forEach(reveal => {
        revealOnScroll.observe(reveal);
    });

    // Animated Counters
    const counters = document.querySelectorAll('.counter');
    const counterOptions = {
        threshold: 0.5
    };

    const counterObserver = new IntersectionObserver(function(entries, observer) {
        entries.forEach(entry => {
            if (entry.isIntersecting) {
                const counter = entry.target;
                const target = +counter.getAttribute('data-target');
                const duration = 2000; // ms
                const increment = target / (duration / 16); // 60fps

                let current = 0;
                const updateCounter = () => {
                    current += increment;
                    if (current < target) {
                        counter.innerText = Math.ceil(current) + "+";
                        requestAnimationFrame(updateCounter);
                    } else {
                        counter.innerText = target + "+";
                    }
                };

                updateCounter();
                observer.unobserve(counter);
            }
        });
    }, counterOptions);

    counters.forEach(counter => {
        counterObserver.observe(counter);
    });

    // Contact Form Validation
    const contactForm = document.getElementById('contactForm');
    const formStatus = document.getElementById('formStatus');

    if (contactForm) {
        contactForm.addEventListener('submit', (e) => {
            e.preventDefault();
            
            const name = document.getElementById('name').value;
            const email = document.getElementById('email').value;
            const message = document.getElementById('message').value;

            if (name && email && message) {
                // Simulate sending
                const btn = contactForm.querySelector('button');
                const originalText = btn.innerHTML;
                btn.innerHTML = '<i class="fas fa-spinner fa-spin"></i> SENDING...';
                btn.disabled = true;

                setTimeout(() => {
                    formStatus.innerText = "MESSAGE SENT SUCCESSFULLY. PREPARE TO DOMINATE.";
                    formStatus.className = "form-status success";
                    contactForm.reset();
                    btn.innerHTML = originalText;
                    btn.disabled = false;
                    
                    setTimeout(() => {
                        formStatus.style.display = 'none';
                    }, 5000);
                }, 1500);
            }
        });
    }
});

:root {
    --bg-base: #0f1016;
    /* Deep Charcoal Blue */
    --bg-darker: #08090b;
    /* Almost Black */
    --bg-card: #181922;
    /* Slightly Lighter Dark Card */
    --neon-green: #9d4edd;
    /* Vibrant Purple */
    --neon-green-glow: rgba(157, 78, 221, 0.4);
    --gold: #ffb703;
    /* Rich Gold */
    --gold-glow: rgba(255, 183, 3, 0.4);
    --text-main: #f8f9fa;
    /* Off White */
    --text-muted: #adb5bd;
    /* Slate Gray */
    --font-heading: 'Orbitron', sans-serif;
    --font-body: 'Inter', sans-serif;
    --transition: all 0.3s ease;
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
    font-family: var(--font-body);
    background-color: var(--bg-base);
    color: var(--text-main);
    line-height: 1.6;
    overflow-x: hidden;
}

/* Preloader */
#preloader {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100vh;
    background: var(--bg-base);
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 9999;
    transition: opacity 0.5s ease;
}

.loader-wheel i {
    font-size: 4rem;
    color: var(--neon-green);
    text-shadow: 0 0 20px var(--neon-green-glow);
}

body.loaded #preloader {
    opacity: 0;
    pointer-events: none;
}

/* Typography & Utility */
h1,
h2,
h3,
h4,
.logo,
.price {
    font-family: var(--font-heading);
    text-transform: uppercase;
    letter-spacing: 1px;
}

.text-green {
    color: var(--neon-green);
    text-shadow: 0 0 10px var(--neon-green-glow);
}

.text-gold {
    color: var(--gold);
    text-shadow: 0 0 10px var(--gold-glow);
}

.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}

.text-center {
    text-align: center;
}

.section {
    padding: 100px 0;
}

.bg-darker {
    background-color: var(--bg-darker);
}

.section-title {
    font-size: 2.5rem;
    margin-bottom: 50px;
    position: relative;
    display: inline-block;
}

.section-title::after {
    content: '';
    position: absolute;
    bottom: -10px;
    left: 50%;
    transform: translateX(-50%);
    width: 60px;
    height: 3px;
    background: linear-gradient(90deg, var(--neon-green), var(--gold));
}

.about-text .section-title::after,
.why-text .section-title::after {
    left: 0;
    transform: none;
}

/* Buttons */
.btn {
    display: inline-block;
    padding: 15px 35px;
    font-family: var(--font-heading);
    font-size: 1.1rem;
    font-weight: 700;
    text-decoration: none;
    text-transform: uppercase;
    color: var(--bg-base);
    background: var(--neon-green);
    border: none;
    border-radius: 4px;
    cursor: pointer;
    transition: var(--transition);
    position: relative;
    overflow: hidden;
    z-index: 1;
}

.btn-glow {
    box-shadow: 0 0 15px var(--neon-green-glow);
}

.btn-glow:hover {
    box-shadow: 0 0 30px var(--neon-green-glow), 0 0 60px var(--neon-green);
    transform: translateY(-2px);
    background: #fff;
    color: var(--bg-base);
}

.btn.w-100 {
    width: 100%;
}

/* Navbar */
#navbar {
    position: fixed;
    top: 0;
    width: 100%;
    padding: 20px 0;
    z-index: 1000;
    transition: var(--transition);
    background: transparent;
}

#navbar.scrolled {
    background: rgba(10, 10, 10, 0.9);
    backdrop-filter: blur(10px);
    padding: 15px 0;
    border-bottom: 1px solid rgba(57, 255, 20, 0.1);
}

.nav-content {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    color: #fff;
    font-size: 1.5rem;
    font-weight: 900;
    text-decoration: none;
    letter-spacing: 2px;
}

.logo span {
    color: var(--neon-green);
    text-shadow: 0 0 5px var(--neon-green-glow);
}

.nav-links {
    list-style: none;
    display: flex;
    gap: 30px;
}

.nav-links li a {
    color: var(--text-main);
    text-decoration: none;
    font-size: 0.9rem;
    font-weight: 500;
    text-transform: uppercase;
    transition: var(--transition);
    position: relative;
}

.nav-links li a::after {
    content: '';
    position: absolute;
    width: 0;
    height: 2px;
    bottom: -5px;
    left: 0;
    background-color: var(--neon-green);
    transition: var(--transition);
}

.nav-links li a:hover {
    color: var(--neon-green);
}

.nav-links li a:hover::after {
    width: 100%;
    box-shadow: 0 0 10px var(--neon-green);
}

.menu-toggle {
    display: none;
    font-size: 1.5rem;
    color: #fff;
    cursor: pointer;
}

/* Hero Section */
#hero {
    height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
    overflow: hidden;
}

.hero-bg {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
    z-index: 0;
    animation: zoomInOut 20s infinite alternate;
}

.hero-overlay {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: linear-gradient(to bottom, rgba(10, 10, 10, 0.7) 0%, rgba(10, 10, 10, 1) 100%);
    z-index: 1;
}

.hero-content {
    position: relative;
    z-index: 2;
}

.hero-content h1 {
    font-size: 5rem;
    margin-bottom: 20px;
    color: #fff;
    text-shadow: 0 0 20px rgba(255, 255, 255, 0.3);
}

.hero-content .subtitle {
    font-size: 1.2rem;
    color: var(--text-muted);
    margin-bottom: 40px;
}

/* Glitch Effect */
.glitch {
    position: relative;
}

.glitch::before,
.glitch::after {
    content: attr(data-text);
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    opacity: 0.8;
}

.glitch::before {
    left: 2px;
    text-shadow: -2px 0 var(--neon-green);
    clip: rect(44px, 450px, 56px, 0);
    animation: glitch-anim 5s infinite linear alternate-reverse;
}

.glitch::after {
    left: -2px;
    text-shadow: -2px 0 var(--gold);
    clip: rect(44px, 450px, 56px, 0);
    animation: glitch-anim2 5s infinite linear alternate-reverse;
}

/* About Section */
.about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 50px;
    align-items: center;
}

.about-text p {
    color: var(--text-muted);
    font-size: 1.1rem;
    margin-bottom: 30px;
}

.stats {
    display: flex;
    gap: 40px;
}

.stat-item {
    text-align: center;
}

.stat-icon {
    font-size: 2.5rem;
    margin-bottom: 10px;
}

.stat-item h3 {
    font-size: 2.5rem;
    margin-bottom: 5px;
}

.stat-item p {
    font-size: 0.9rem;
    color: var(--text-muted);
    text-transform: uppercase;
}

.image-frame {
    position: relative;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 0 30px rgba(57, 255, 20, 0.1);
}

.image-frame::before {
    content: '';
    position: absolute;
    top: -50%;
    left: -50%;
    width: 200%;
    height: 200%;
    background: conic-gradient(transparent, transparent, transparent, var(--neon-green));
    animation: rotateFrame 4s linear infinite;
}

.image-frame::after {
    content: '';
    position: absolute;
    inset: 4px;
    background: var(--bg-card);
    border-radius: 8px;
    z-index: 1;
}

.image-frame img {
    width: 100%;
    height: auto;
    position: relative;
    z-index: 2;
    background: var(--bg-card);
    transition: var(--transition);
}

.image-frame:hover img {
    transform: scale(1.05);
}

/* Cycles Grid */
.cards-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 30px;
    margin-top: 50px;
}

.cycle-card {
    background: var(--bg-card);
    border-radius: 8px;
    overflow: hidden;
    box-shadow: 0 5px 15px rgba(0, 0, 0, 0.5);
    transition: var(--transition);
    border: 1px solid rgba(255, 255, 255, 0.05);
}

.cycle-card:hover {
    transform: translateY(-10px);
    box-shadow: 0 10px 30px var(--neon-green-glow);
    border-color: rgba(57, 255, 20, 0.3);
}

.card-image {
    position: relative;
    height: 250px;
    overflow: hidden;
}

.card-image img {
    width: 100%;
    height: 100%;
    object-fit: contain;
    padding: 20px;
    transition: transform 0.5s ease;
}

.cycle-card:hover .card-image img {
    transform: scale(1.1);
}

.card-overlay {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(10, 10, 10, 0.8);
    display: flex;
    justify-content: center;
    align-items: center;
    opacity: 0;
    transition: var(--transition);
}

.cycle-card:hover .card-overlay {
    opacity: 1;
}

.btn-buy {
    background: transparent;
    border: 2px solid var(--neon-green);
    color: var(--neon-green);
    transform: translateY(20px);
}

.cycle-card:hover .btn-buy {
    transform: translateY(0);
}

.btn-buy:hover {
    background: var(--neon-green);
    color: var(--bg-base);
    box-shadow: 0 0 20px var(--neon-green);
}

.card-content {
    padding: 25px;
    text-align: left;
}

.card-content h3 {
    font-size: 1.5rem;
    margin-bottom: 10px;
}

.card-content p {
    color: var(--text-muted);
    font-size: 0.9rem;
    margin-bottom: 15px;
}

.price {
    font-size: 1.5rem;
    color: var(--gold);
    display: block;
    margin-top: 15px;
}

/* Services */
.services-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 30px;
    margin-top: 50px;
}

.service-box {
    background: var(--bg-darker);
    padding: 40px 30px;
    border-radius: 8px;
    border-bottom: 3px solid transparent;
    transition: var(--transition);
}

.service-box:hover {
    background: var(--bg-card);
    border-bottom-color: var(--neon-green);
    transform: translateY(-5px);
}

.icon-wrapper {
    width: 80px;
    height: 80px;
    margin: 0 auto 20px;
    border-radius: 50%;
    background: rgba(57, 255, 20, 0.1);
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 2rem;
    color: var(--neon-green);
    transition: var(--transition);
}

.service-box:hover .icon-wrapper {
    background: var(--neon-green);
    color: var(--bg-base);
    box-shadow: 0 0 20px var(--neon-green-glow);
}

.icon-wrapper.highlight-gold {
    background: rgba(255, 215, 0, 0.1);
    color: var(--gold);
}

.service-box:hover .icon-wrapper.highlight-gold {
    background: var(--gold);
    color: var(--bg-base);
    box-shadow: 0 0 20px var(--gold-glow);
    border-bottom-color: var(--gold);
}

.service-box h3 {
    margin-bottom: 15px;
}

.service-box p {
    color: var(--text-muted);
    font-size: 0.95rem;
}

/* Why Us */
.why-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 50px;
    align-items: center;
}

.why-image img {
    width: 100%;
    filter: drop-shadow(0 0 20px rgba(57, 255, 20, 0.2));
    animation: float 4s ease-in-out infinite;
}

.feature-list {
    list-style: none;
    margin-top: 40px;
}

.feature-list li {
    display: flex;
    align-items: flex-start;
    gap: 20px;
    margin-bottom: 30px;
}

.feature-list i {
    font-size: 2rem;
    margin-top: 5px;
}

.feature-list h4 {
    font-size: 1.2rem;
    margin-bottom: 5px;
    color: #fff;
}

.feature-list p {
    color: var(--text-muted);
}

/* Contact */
.contact-wrapper {
    display: grid;
    grid-template-columns: 1fr 1.5fr;
    gap: 50px;
    background: var(--bg-card);
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
}

.contact-info {
    padding: 50px;
    background: linear-gradient(135deg, rgba(10, 10, 10, 1), rgba(20, 20, 20, 1));
    border-right: 1px solid rgba(255, 255, 255, 0.05);
}

.contact-info p {
    color: var(--text-muted);
    margin: 20px 0 40px;
}

.info-item {
    display: flex;
    align-items: center;
    gap: 15px;
    margin-bottom: 25px;
    font-size: 1.05rem;
}

.info-item i {
    font-size: 1.5rem;
    width: 30px;
    text-align: center;
}

.contact-form {
    padding: 50px;
}

.form-group {
    margin-bottom: 25px;
}

.form-group input,
.form-group textarea {
    width: 100%;
    padding: 15px 20px;
    background: var(--bg-darker);
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 4px;
    color: #fff;
    font-family: var(--font-body);
    font-size: 1rem;
    transition: var(--transition);
}

.form-group input:focus,
.form-group textarea:focus {
    outline: none;
    border-color: var(--neon-green);
    box-shadow: 0 0 10px rgba(57, 255, 20, 0.2);
}

.form-status {
    margin-top: 20px;
    font-weight: 500;
    text-align: center;
    display: none;
}

.form-status.success {
    color: var(--neon-green);
    display: block;
}

/* Footer */
footer {
    background: #000;
    padding: 60px 0 20px;
    border-top: 1px solid rgba(255, 255, 255, 0.05);
}

.footer-content {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 40px;
}

.footer-brand p {
    color: var(--text-muted);
    margin-top: 5px;
}

.social-links {
    display: flex;
    gap: 20px;
}

.social-links a {
    color: var(--text-muted);
    font-size: 1.5rem;
    transition: var(--transition);
}

.social-links a:hover {
    color: var(--neon-green);
    transform: translateY(-3px);
    text-shadow: 0 0 10px var(--neon-green-glow);
}

.footer-bottom {
    text-align: center;
    color: #555;
    font-size: 0.9rem;
    border-top: 1px solid rgba(255, 255, 255, 0.05);
    padding-top: 20px;
}

/* Animations */
@keyframes zoomInOut {
    0% {
        transform: scale(1);
    }

    100% {
        transform: scale(1.1);
    }
}

@keyframes float {

    0%,
    100% {
        transform: translateY(0);
    }

    50% {
        transform: translateY(-15px);
    }
}

@keyframes rotateFrame {
    100% {
        transform: rotate(1turn);
    }
}

@keyframes glitch-anim {
    0% {
        clip: rect(21px, 9999px, 69px, 0);
    }

    5% {
        clip: rect(61px, 9999px, 93px, 0);
    }

    10% {
        clip: rect(6px, 9999px, 5px, 0);
    }

    15% {
        clip: rect(31px, 9999px, 96px, 0);
    }

    20% {
        clip: rect(10px, 9999px, 20px, 0);
    }

    25% {
        clip: rect(37px, 9999px, 86px, 0);
    }

    30% {
        clip: rect(78px, 9999px, 4px, 0);
    }

    35% {
        clip: rect(59px, 9999px, 7px, 0);
    }

    40% {
        clip: rect(2px, 9999px, 49px, 0);
    }

    45% {
        clip: rect(38px, 9999px, 83px, 0);
    }

    50% {
        clip: rect(48px, 9999px, 26px, 0);
    }

    55% {
        clip: rect(27px, 9999px, 90px, 0);
    }

    60% {
        clip: rect(11px, 9999px, 27px, 0);
    }

    65% {
        clip: rect(69px, 9999px, 19px, 0);
    }

    70% {
        clip: rect(67px, 9999px, 1px, 0);
    }

    75% {
        clip: rect(80px, 9999px, 5px, 0);
    }

    80% {
        clip: rect(50px, 9999px, 62px, 0);
    }

    85% {
        clip: rect(93px, 9999px, 44px, 0);
    }

    90% {
        clip: rect(11px, 9999px, 41px, 0);
    }

    95% {
        clip: rect(31px, 9999px, 3px, 0);
    }

    100% {
        clip: rect(11px, 9999px, 24px, 0);
    }
}

@keyframes glitch-anim2 {
    0% {
        clip: rect(23px, 9999px, 28px, 0);
    }

    5% {
        clip: rect(23px, 9999px, 12px, 0);
    }

    10% {
        clip: rect(91px, 9999px, 53px, 0);
    }

    15% {
        clip: rect(77px, 9999px, 53px, 0);
    }

    20% {
        clip: rect(51px, 9999px, 78px, 0);
    }

    25% {
        clip: rect(23px, 9999px, 61px, 0);
    }

    30% {
        clip: rect(4px, 9999px, 7px, 0);
    }

    35% {
        clip: rect(50px, 9999px, 95px, 0);
    }

    40% {
        clip: rect(54px, 9999px, 96px, 0);
    }

    45% {
        clip: rect(84px, 9999px, 54px, 0);
    }

    50% {
        clip: rect(81px, 9999px, 90px, 0);
    }

    55% {
        clip: rect(100px, 9999px, 21px, 0);
    }

    60% {
        clip: rect(48px, 9999px, 11px, 0);
    }

    65% {
        clip: rect(18px, 9999px, 4px, 0);
    }

    70% {
        clip: rect(41px, 9999px, 7px, 0);
    }

    75% {
        clip: rect(20px, 9999px, 83px, 0);
    }

    80% {
        clip: rect(62px, 9999px, 29px, 0);
    }

    85% {
        clip: rect(74px, 9999px, 20px, 0);
    }

    90% {
        clip: rect(89px, 9999px, 60px, 0);
    }

    95% {
        clip: rect(20px, 9999px, 45px, 0);
    }

    100% {
        clip: rect(25px, 9999px, 23px, 0);
    }
}

/* Scroll Revel animations */
.reveal {
    opacity: 0;
    transform: translateY(50px);
    transition: all 0.8s ease-out;
}

.reveal.active {
    opacity: 1;
    transform: translateY(0);
}

.fade-in-up {
    animation: fadeInUp 1s ease-out backwards;
}

@keyframes fadeInUp {
    from {
        opacity: 0;
        transform: translateY(30px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.delay-1 {
    animation-delay: 0.3s;
    transition-delay: 0.3s;
}

.delay-2 {
    animation-delay: 0.6s;
    transition-delay: 0.6s;
}

.delay-3 {
    animation-delay: 0.9s;
    transition-delay: 0.9s;
}

/* Responsive Media Queries */
@media (max-width: 900px) {

    .about-grid,
    .why-grid,
    .contact-wrapper {
        grid-template-columns: 1fr;
    }

    .hero-content h1 {
        font-size: 3.5rem;
    }

    .contact-wrapper {
        gap: 0;
    }

    .contact-info {
        border-right: none;
        border-bottom: 1px solid rgba(255, 255, 255, 0.05);
    }
}

@media (max-width: 768px) {
    .nav-links {
        position: fixed;
        right: -100%;
        top: 70px;
        flex-direction: column;
        background: rgba(10, 10, 10, 0.95);
        backdrop-filter: blur(10px);
        width: 100%;
        text-align: center;
        padding: 30px 0;
        transition: 0.3s;
        border-bottom: 1px solid var(--neon-green);
    }

    .nav-links.active {
        right: 0;
    }

    .menu-toggle {
        display: block;
    }

    .hero-content h1 {
        font-size: 2.5rem;
    }

    .section {
        padding: 60px 0;
    }

    .footer-content {
        flex-direction: column;
        gap: 20px;
        text-align: center;
    }
}
