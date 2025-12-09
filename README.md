# first-website
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BHASHKER - Fine Dining Restaurant</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            color: #333;
            line-height: 1.6;
            background-color: #f9f9f9;
        }

        /* Navigation Bar */
        nav {
            background-color: #1a1a1a;
            padding: 1.2rem 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
        }

        nav .container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 2rem;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: 700;
            color: #d4af37;
            letter-spacing: 2px;
        }

        .nav-links {
            display: flex;
            gap: 2.5rem;
            list-style: none;
        }

        .nav-links a {
            color: #fff;
            text-decoration: none;
            font-size: 0.95rem;
            transition: color 0.3s ease;
            font-weight: 500;
        }

        .nav-links a:hover {
            color: #d4af37;
        }

        .reserve-btn {
            background-color: #d4af37;
            color: #1a1a1a;
            padding: 0.7rem 1.8rem;
            border: none;
            border-radius: 4px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .reserve-btn:hover {
            background-color: #c9a227;
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(212, 175, 55, 0.3);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, rgba(26, 26, 26, 0.4) 0%, rgba(26, 26, 26, 0.6) 100%), 
                        url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 600"><rect fill="%23d4af37" width="1200" height="600"/><circle cx="100" cy="100" r="80" fill="%231a1a1a" opacity="0.05"/><circle cx="1100" cy="500" r="120" fill="%23fff" opacity="0.05"/></svg>');
            background-size: cover;
            background-position: center;
            height: 80vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: #fff;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background-image: 
                radial-gradient(circle at 20% 50%, rgba(212, 175, 55, 0.1) 0%, transparent 50%),
                radial-gradient(circle at 80% 80%, rgba(212, 175, 55, 0.1) 0%, transparent 50%);
            pointer-events: none;
        }

        .hero-content {
            max-width: 700px;
            z-index: 2;
            animation: fadeInUp 1s ease;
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

        .hero-subtitle {
            font-size: 1.2rem;
            letter-spacing: 3px;
            margin-bottom: 1rem;
            color: #d4af37;
            text-transform: uppercase;
        }

        .hero-title {
            font-size: 4.5rem;
            font-weight: 700;
            margin-bottom: 1.5rem;
            line-height: 1.2;
            text-shadow: 2px 2px 8px rgba(0, 0, 0, 0.5);
        }

        .hero-description {
            font-size: 1.3rem;
            margin-bottom: 2.5rem;
            font-weight: 300;
            opacity: 0.95;
        }

        .cta-buttons {
            display: flex;
            gap: 1.5rem;
            justify-content: center;
            flex-wrap: wrap;
        }

        .btn-primary {
            background-color: #d4af37;
            color: #1a1a1a;
            padding: 1rem 2.5rem;
            font-size: 1.1rem;
            border: 2px solid #d4af37;
            border-radius: 4px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s ease;
            text-decoration: none;
            display: inline-block;
        }

        .btn-primary:hover {
            background-color: transparent;
            color: #d4af37;
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(212, 175, 55, 0.4);
        }

        .btn-secondary {
            background-color: transparent;
            color: #fff;
            padding: 1rem 2.5rem;
            font-size: 1.1rem;
            border: 2px solid #fff;
            border-radius: 4px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s ease;
            text-decoration: none;
            display: inline-block;
        }

        .btn-secondary:hover {
            background-color: #fff;
            color: #1a1a1a;
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(255, 255, 255, 0.3);
        }

        /* Container */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }

        /* Signature Dishes Section */
        .dishes {
            padding: 5rem 2rem;
            background-color: #fff;
        }

        .section-title {
            text-align: center;
            font-size: 2.8rem;
            margin-bottom: 1rem;
            color: #1a1a1a;
            font-weight: 700;
        }

        .section-subtitle {
            text-align: center;
            color: #d4af37;
            font-size: 1rem;
            margin-bottom: 3rem;
            letter-spacing: 2px;
            text-transform: uppercase;
        }

        .dishes-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2.5rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .dish-card {
            background-color: #f5f5f5;
            border-radius: 8px;
            overflow: hidden;
            transition: all 0.4s ease;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
        }

        .dish-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 40px rgba(0, 0, 0, 0.15);
        }

        .dish-image {
            width: 100%;
            height: 280px;
            background: linear-gradient(135deg, #d4af37 0%, #c9a227 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            color: #fff;
            font-size: 4rem;
            overflow: hidden;
            position: relative;
        }

        .dish-image::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 70%);
        }

        .dish-content {
            padding: 2rem;
        }

        .dish-name {
            font-size: 1.5rem;
            font-weight: 600;
            margin-bottom: 0.5rem;
            color: #1a1a1a;
        }

        .dish-category {
            color: #d4af37;
            font-size: 0.85rem;
            margin-bottom: 1rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .dish-description {
            color: #666;
            font-size: 0.95rem;
            line-height: 1.6;
            margin-bottom: 1.5rem;
        }

        .dish-price {
            font-size: 1.3rem;
            font-weight: 700;
            color: #d4af37;
        }

        /* Testimonials Section */
        .testimonials {
            padding: 5rem 2rem;
            background: linear-gradient(135deg, #f9f9f9 0%, #fff 100%);
        }

        .testimonials-container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .testimonials-scroll {
            display: flex;
            gap: 2rem;
            overflow-x: auto;
            scroll-behavior: smooth;
            padding: 1rem 0;
            scroll-snap-type: x mandatory;
        }

        .testimonials-scroll::-webkit-scrollbar {
            height: 8px;
        }

        .testimonials-scroll::-webkit-scrollbar-track {
            background: #e0e0e0;
            border-radius: 10px;
        }

        .testimonials-scroll::-webkit-scrollbar-thumb {
            background: #d4af37;
            border-radius: 10px;
        }

        .testimonial-card {
            flex: 0 0 calc(33.333% - 1.35rem);
            min-width: 300px;
            background-color: #fff;
            padding: 2.5rem;
            border-radius: 8px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
            scroll-snap-align: start;
        }

        .testimonial-stars {
            color: #d4af37;
            font-size: 1.2rem;
            margin-bottom: 1rem;
        }

        .testimonial-text {
            color: #555;
            font-size: 1rem;
            margin-bottom: 1.5rem;
            line-height: 1.8;
            font-style: italic;
        }

        .testimonial-author {
            font-weight: 600;
            color: #1a1a1a;
            margin-bottom: 0.3rem;
        }

        .testimonial-title {
            color: #d4af37;
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        /* Footer */
        footer {
            background-color: #1a1a1a;
            color: #fff;
            padding: 3rem 2rem;
        }

        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 3rem;
            margin-bottom: 2rem;
        }

        .footer-section h3 {
            color: #d4af37;
            margin-bottom: 1.5rem;
            font-size: 1.2rem;
            font-weight: 600;
        }

        .footer-section p {
            color: #ccc;
            line-height: 1.8;
        }

        .hours-list {
            list-style: none;
        }

        .hours-list li {
            color: #ccc;
            margin-bottom: 0.8rem;
            display: flex;
            justify-content: space-between;
        }

        .hours-list strong {
            color: #d4af37;
            margin-right: 1rem;
        }

        .contact-info {
            list-style: none;
        }

        .contact-info li {
            color: #ccc;
            margin-bottom: 1rem;
        }

        .contact-info strong {
            color: #d4af37;
        }

        .social-links {
            display: flex;
            gap: 1.5rem;
            margin-top: 1.5rem;
        }

        .social-links a {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 45px;
            height: 45px;
            background-color: #d4af37;
            color: #1a1a1a;
            border-radius: 50%;
            text-decoration: none;
            font-size: 1.2rem;
            transition: all 0.3s ease;
            font-weight: bold;
        }

        .social-links a:hover {
            background-color: #c9a227;
            transform: translateY(-3px);
        }

        .footer-bottom {
            border-top: 1px solid #444;
            padding-top: 2rem;
            text-align: center;
            color: #999;
        }

        /* Modal for Booking */
        .modal {
            display: none;
            position: fixed;
            z-index: 2000;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.5);
            animation: fadeIn 0.3s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .modal-content {
            background-color: #fff;
            margin: 5% auto;
            padding: 2.5rem;
            border-radius: 8px;
            width: 90%;
            max-width: 500px;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3);
            animation: slideDown 0.3s ease;
        }

        @keyframes slideDown {
            from {
                opacity: 0;
                transform: translateY(-30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.5rem;
        }

        .modal-header h2 {
            color: #1a1a1a;
            font-size: 1.8rem;
        }

        .close-btn {
            font-size: 1.8rem;
            color: #999;
            cursor: pointer;
            border: none;
            background: none;
            transition: color 0.3s ease;
        }

        .close-btn:hover {
            color: #1a1a1a;
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            color: #333;
            font-weight: 600;
        }

        .form-group input,
        .form-group select {
            width: 100%;
            padding: 0.8rem;
            border: 2px solid #e0e0e0;
            border-radius: 4px;
            font-size: 1rem;
            transition: border-color 0.3s ease;
        }

        .form-group input:focus,
        .form-group select:focus {
            outline: none;
            border-color: #d4af37;
        }

        .form-submit {
            width: 100%;
            padding: 1rem;
            background-color: #d4af37;
            color: #1a1a1a;
            border: none;
            border-radius: 4px;
            font-size: 1.1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .form-submit:hover {
            background-color: #c9a227;
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(212, 175, 55, 0.3);
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .nav-links {
                gap: 1.5rem;
                font-size: 0.85rem;
            }

            .hero-title {
                font-size: 2.5rem;
            }

            .hero-subtitle {
                font-size: 0.95rem;
            }

            .hero-description {
                font-size: 1rem;
            }

            .section-title {
                font-size: 2rem;
            }

            .dishes-grid {
                grid-template-columns: 1fr;
            }

            .testimonial-card {
                flex: 0 0 calc(100% - 2rem);
            }

            .cta-buttons {
                flex-direction: column;
                align-items: center;
            }

            .btn-primary, .btn-secondary {
                width: 100%;
                text-align: center;
            }
        }
    </style>
</head>
<body>
    <!-- Navigation Bar -->
    <nav>
        <div class="container">
            <div class="logo">BHASHKER</div>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#menu">Menu</a></li>
                <li><a href="#reviews">Reviews</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
            <button class="reserve-btn" onclick="openBookingModal()">Book a Table</button>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-content">
            <div class="hero-subtitle">Welcome to Fine Dining</div>
            <h1 class="hero-title">BHASHKER</h1>
            <p class="hero-description">Experience exquisite Mediterranean cuisine in an elegant atmosphere</p>
            <div class="cta-buttons">
                <button class="btn-primary" onclick="openBookingModal()">Book a Table</button>
                <a href="#menu" class="btn-secondary">Explore Menu</a>
            </div>
        </div>
    </section>


    <!-- Signature Dishes Section -->
    <section class="dishes" id="menu">
        <div class="container">
            <div class="section-subtitle">Our Specialties</div>
            <h2 class="section-title">Signature Dishes</h2>
            
            <div class="dishes-grid">
                <!-- Dish Card 1 -->
                <div class="dish-card">
                    <div class="dish-image"><img src="breakfast.jpg" alt=""></div>
                    <div class="dish-content">
                        <div class="dish-category">Pasta</div>
                        <div class="dish-name">BREAKFAST TIME</div>
                        <p class="dish-description">Fresh egg, Bread jam, Maggi,Pasta, Coffee ,Tea, Oats</p>
                        <div class="dish-price">₹50-500</div>
                    </div>
                </div>

                <!-- Dish Card 2 -->
                <div class="dish-card">
                    <div class="dish-image"><img src="lunch.jpg" alt=""></div>
                    <div class="dish-content">
                        <div class="dish-category">veg & nonveg</div>
                        <div class="dish-name">LUNCH TIME</div>
                        <p class="dish-description">all type of lunch are available here</p>
                        <div class="dish-price">₹90-9000</div>
                    </div>
                </div>

                <!-- Dish Card 3 -->
                <div class="dish-card">
                    <div class="dish-image"><img src="dinner.jpg" alt=""></div>
                    <div class="dish-content">
                        <div class="dish-category">Main Course</div>
                        <div class="dish-name">DINNER TIME</div>
                        <p class="dish-description">all type of veg and nonveg dinner are avaiable here</p>
                        <div class="dish-price">₹ 120-12000</div>
                    </div>
                </div>
                <!-- Dish Card 4 -->
                <div class="dish-card"> 
                    <div class="dish-image"><img src="beverages.jpg" alt=""></div>
                    <div class="dish-content">
                        <div class="dish-category">Starters</div>
                        <div class="dish-name">LETS DRINK</div>
                        <p class="dish-description">all drinking items are available</p>
                        <div class="dish-price">₹ 20-2000</div>
            </div>
        </div>
    </section>

    <!-- Testimonials Section -->
    <section class="testimonials" id="reviews">
        <div class="testimonials-container">
            <div class="section-subtitle">Guest Experiences</div>
            <h2 class="section-title">What Our Guests Say</h2>
            
            <div class="testimonials-scroll">
                <!-- Testimonial 1 -->
                <div class="testimonial-card">
                    <div class="testimonial-stars">★★★★★</div>
                    <p class="testimonial-text">"An absolutely magnificent dining experience. The attention to detail in every course was remarkable, and the service was impeccable. We'll definitely be returning!"</p>
                    <div class="testimonial-author">NISHANT SINGH</div>
                    <div class="testimonial-title">Verified Guest</div>
                </div>

                <!-- Testimonial 2 -->
                <div class="testimonial-card">
                    <div class="testimonial-stars">★★★★★</div>
                    <p class="testimonial-text">"The flavors are simply exquisite. Every dish tells a story. We celebrated our anniversary here and it was truly unforgettable. Highly recommended!"</p>
                    <div class="testimonial-author">SHOBHIT GOND</div>
                    <div class="testimonial-title">Verified Guest</div>
                </div>

                <!-- Testimonial 3 -->
                <div class="testimonial-card">
                    <div class="testimonial-stars">★★★★★</div>
                    <p class="testimonial-text">"Outstanding presentation and incredible taste. The sommelier's wine pairings were spot-on. This is the best restaurant in the city, hands down."</p>
                    <div class="testimonial-author">SHASHWAT VIKRAM</div>
                    <div class="testimonial-title">Food Critic</div>
                </div>

                <!-- Testimonial 4 -->
                <div class="testimonial-card">
                    <div class="testimonial-stars">★★★★★</div>
                    <p class="testimonial-text">"A hidden gem! The ambiance is perfect, the food is divine, and the staff treated us like family. We've been three times already and plan to keep coming."</p>
                    <div class="testimonial-author">NIKHIL KUMAR VERMA</div>
                    <div class="testimonial-title">Verified Guest</div>
                </div>
                <div class="testimonial-card">
                    <div class="testimonial-stars">★★★★★</div>
                    <p class="testimonial-text">"From start to finish, our experience was flawless. The chef even came out to greet us! Every bite was a delight. Can't wait to return."</p>
                    <div class="testimonial-author">SIDDHARTH GAUTAM</div>
                    <div class="testimonial-title">Verified guest</div>

                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contact">
        <div class="footer-content">
            <!-- Hours -->
            <div class="footer-section">
                <h3>Hours of Operation</h3>
                <ul class="hours-list">
                    <li>
                        <strong>Monday - Thursday:</strong>
                        <span>5:00 PM - 10:00 PM</span>
                    </li>
                    <li>
                        <strong>Friday - Saturday:</strong>
                        <span>5:00 PM - 11:00 PM</span>
                    </li>
                    <li>
                        <strong>Sunday:</strong>
                        <span>5:00 PM - 9:00 PM</span>
                    </li>
                </ul>
            </div>

            <!-- Location & Contact -->
            <div class="footer-section">
                <h3>Contact Us</h3>
                <ul class="contact-info">
                    <li>
                        <strong>Address:</strong><br>
                        26 chatham line, prayagraj ,up, India<br>
                        
                    </li>
                    <li>
                        <strong>Phone:</strong><br>
                        (91)7398668762
                    </li>
                    <li>
                        <strong>Email:</strong><br>
                        shivendrabhasker7391@gmail.com
                    </li>
                </ul>
            </div>

            <!-- Social Media -->
            <div class="footer-section">
                <h3>Follow Us</h3>
                <p>Connect with us on social media for the latest updates, special offers, and behind-the-scenes content.</p>
                <div class="social-links">
                    <a href="#" title="Facebook">f</a>
                    <a href="#" title="Instagram">📷</a>
                    <a href="#" title="Twitter">𝕏</a>
                </div>
            </div>
        </div>

        <div class="footer-bottom">
            <p>&copy; 2024 Culinary Haven. All rights reserved. | Crafted with passion for fine dining</p>
        </div>
    </footer>

    <!-- Booking Modal -->
    <div id="bookingModal" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Book a Table</h2>
                <button class="close-btn" onclick="closeBookingModal()">&times;</button>
            </div>
            <form onsubmit="handleBooking(event)">
                <div class="form-group">
                    <label for="name">Full Name</label>
                    <input type="text" id="name" name="name" required>
                </div>
                <div class="form-group">
                    <label for="email">Email</label>
                    <input type="email" id="email" name="email" required>
                </div>
                <div class="form-group">
                    <label for="phone">Phone Number</label>
                    <input type="tel" id="phone" name="phone" required>
                </div>
                <div class="form-group">
                    <label for="date">Preferred Date</label>
                    <input type="date" id="date" name="date" required>
                </div>
                <div class="form-group">
                    <label for="time">Preferred Time</label>
                    <input type="time" id="time" name="time" required>
                </div>
                <div class="form-group">
                    <label for="guests">Number of Guests</label>
                    <select id="guests" name="guests" required>
                        <option value="">Select number of guests</option>
                        <option value="1">1 Guest</option>
                        <option value="2">2 Guests</option>
                        <option value="3">3 Guests</option>
                        <option value="4">4 Guests</option>
                        <option value="5">5 Guests</option>
                        <option value="6">6 Guests</option>
                        <option value="7+">7+ Guests (Contact us)</option>
                    </select>
                </div>
                <button type="submit" class="form-submit">Confirm Reservation</button>
            </form>
        </div>
    </div>

    <script>
        function openBookingModal() {
            document.getElementById('bookingModal').style.display = 'block';
        }

        function closeBookingModal() {
            document.getElementById('bookingModal').style.display = 'none';
        }

        function handleBooking(event) {
            event.preventDefault();
            const name = document.getElementById('name').value;
            const date = document.getElementById('date').value;
            const time = document.getElementById('time').value;
            const guests = document.getElementById('guests').value;
            
            alert(`Thank you, ${name}! Your reservation for ${guests} guest(s) on ${date} at ${time} has been submitted. We'll confirm shortly.`);
            closeBookingModal();
            document.querySelector('form').reset();
        }

        window.onclick = function(event) {
            const modal = document.getElementById('bookingModal');
            if (event.target == modal) {
                modal.style.display = 'none';
            }
        }

        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth' });
                }
            });
        });
    </script>
</body>
</html>
