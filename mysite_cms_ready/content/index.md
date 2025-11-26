---
title: "Home"
layout: layouts/base.njk
hero_image: ""
---

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TRACKS ADVENTURE SAFARIS & LODGE - Authentic Botswana Safaris</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* Reset and Base Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        :root {
            --primary-brown: #8B4513;
            --dark-brown: #5D4037;
            --light-brown: #D7CCC8;
            --olive-green: #6B8E23;
            --dark-green: #556B2F;
            --light-beige: #F5F5DC;
            --gold: #D4AF37;
            --white: #FFFFFF;
            --black: #333333;
            --gray: #757575;
        }
        
        body {
            background-color: var(--light-beige);
            color: var(--black);
            line-height: 1.6;
            scroll-behavior: smooth;
        }
        
        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* Header Styles */
        header {
            background-color: var(--dark-brown);
            color: var(--white);
            padding: 15px 0;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        
        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo-container {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .logo-image {
            height: 60px;
            width: auto;
        }
        
        .logo-text {
            display: flex;
            flex-direction: column;
            color: var(--gold);
        }
        
        .logo-main {
            font-size: 32px;
            font-weight: bold;
            letter-spacing: 2px;
        }
        
        .logo-subtitle {
            font-size: 14px;
            font-style: italic;
            margin-top: -5px;
            color: var(--light-beige);
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 25px;
        }
        
        nav ul li a {
            color: var(--white);
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
            cursor: pointer;
        }
        
        nav ul li a:hover {
            color: var(--gold);
        }
        
        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), url('https://images.unsplash.com/photo-1516426122078-c23e76319801?ixlib=rb-4.0.3&auto=format&fit=crop&w=1200&q=80');
            background-size: cover;
            background-position: center;
            height: 70vh;
            display: flex;
            align-items: center;
            text-align: center;
            color: var(--white);
            padding: 0 20px;
        }
        
        .hero-content {
            max-width: 800px;
            margin: 0 auto;
        }
        
        .hero h1 {
            font-size: 48px;
            margin-bottom: 20px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }
        
        .hero p {
            font-size: 20px;
            margin-bottom: 30px;
        }
        
        .watch-video-btn {
            background-color: var(--gold);
            color: var(--dark-brown);
            padding: 15px 30px;
            border-radius: 4px;
            text-decoration: none;
            font-weight: bold;
            font-size: 18px;
            display: inline-flex;
            align-items: center;
            gap: 10px;
            transition: all 0.3s;
            border: none;
            cursor: pointer;
        }
        
        .watch-video-btn:hover {
            background-color: var(--white);
            transform: translateY(-3px);
        }
        
        /* Video Modal */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.8);
            z-index: 1000;
            overflow: auto;
        }
        
        .modal-content {
            background-color: var(--white);
            margin: 5% auto;
            width: 80%;
            max-width: 800px;
            border-radius: 8px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
            position: relative;
        }
        
        .modal-header {
            background-color: var(--dark-brown);
            color: var(--white);
            padding: 20px;
            border-radius: 8px 8px 0 0;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .modal-header h2 {
            margin: 0;
        }
        
        .close-modal {
            background: none;
            border: none;
            color: var(--white);
            font-size: 24px;
            cursor: pointer;
        }
        
        .modal-body {
            padding: 20px;
        }
        
        .video-container {
            position: relative;
            padding-bottom: 56.25%; /* 16:9 aspect ratio */
            height: 0;
            overflow: hidden;
        }
        
        .video-container iframe {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            border: 0;
        }
        
        /* Why Us Section */
        .why-us {
            padding: 80px 0;
            background-color: var(--white);
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 50px;
            color: var(--dark-brown);
            font-size: 36px;
            position: relative;
        }
        
        .section-title:after {
            content: '';
            display: block;
            width: 80px;
            height: 3px;
            background-color: var(--gold);
            margin: 15px auto;
        }
        
        .why-us-content {
            display: flex;
            align-items: center;
            gap: 50px;
        }
        
        .why-us-text {
            flex: 1;
        }
        
        .why-us-text h3 {
            font-size: 24px;
            color: var(--dark-brown);
            margin-bottom: 20px;
        }
        
        .why-us-text p {
            margin-bottom: 20px;
            color: var(--gray);
        }
        
        .why-us-images {
            flex: 1;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
        }
        
        .why-us-image {
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }
        
        .why-us-image img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            display: block;
            transition: transform 0.5s;
        }
        
        .why-us-image:hover img {
            transform: scale(1.05);
        }
        
        .learn-more-btn {
            background-color: var(--olive-green);
            color: var(--white);
            padding: 12px 25px;
            border-radius: 4px;
            text-decoration: none;
            font-weight: bold;
            display: inline-block;
            transition: background-color 0.3s;
        }
        
        .learn-more-btn:hover {
            background-color: var(--dark-green);
        }
        
        /* Packages Section */
        .packages {
            padding: 80px 0;
            background-color: var(--light-beige);
        }
        
        .packages-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 30px;
        }
        
        .package-card {
            background-color: var(--white);
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        }
        
        .package-card:hover {
            transform: translateY(-10px);
        }
        
        .package-image {
            height: 200px;
            overflow: hidden;
        }
        
        .package-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }
        
        .package-card:hover .package-image img {
            transform: scale(1.1);
        }
        
        .package-content {
            padding: 25px;
        }
        
        .package-title {
            font-size: 22px;
            color: var(--dark-brown);
            margin-bottom: 15px;
        }
        
        .package-description {
            color: var(--gray);
            margin-bottom: 20px;
            font-size: 15px;
        }
        
        .package-details {
            display: flex;
            justify-content: space-between;
            margin-bottom: 20px;
            font-size: 14px;
            color: var(--gray);
        }
        
        .package-price {
            font-size: 28px;
            font-weight: bold;
            color: var(--dark-brown);
            margin-bottom: 20px;
            text-align: center;
        }
        
        .view-details-btn {
            background-color: var(--dark-brown);
            color: var(--white);
            border: none;
            padding: 12px 20px;
            border-radius: 4px;
            cursor: pointer;
            font-weight: bold;
            width: 100%;
            transition: background-color 0.3s;
            text-decoration: none;
            display: block;
            text-align: center;
        }
        
        .view-details-btn:hover {
            background-color: var(--primary-brown);
        }
        
        /* Footer */
        footer {
            background-color: var(--dark-brown);
            color: var(--white);
            padding: 50px 0 20px;
        }
        
        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            margin-bottom: 40px;
        }
        
        .footer-column h3 {
            color: var(--gold);
            margin-bottom: 20px;
            font-size: 20px;
        }
        
        .footer-column p, .footer-column a {
            color: var(--light-brown);
            margin-bottom: 10px;
            display: block;
            text-decoration: none;
        }
        
        .footer-column a:hover {
            color: var(--gold);
        }
        
        .social-icons {
            display: flex;
            gap: 15px;
            margin-top: 15px;
        }
        
        .social-icons a {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background-color: rgba(255,255,255,0.1);
            border-radius: 50%;
            transition: background-color 0.3s;
        }
        
        .social-icons a:hover {
            background-color: var(--gold);
        }
        
        .copyright {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid rgba(255,255,255,0.1);
            font-size: 14px;
            color: var(--light-brown);
        }
        
        .terms-link {
            color: var(--gold);
            text-decoration: underline;
            cursor: pointer;
        }
        
        /* Responsive Design */
        @media (max-width: 768px) {
            .header-container {
                flex-direction: column;
            }
            
            .logo-container {
                margin-bottom: 15px;
            }
            
            nav ul {
                margin-top: 15px;
                flex-wrap: wrap;
                justify-content: center;
            }
            
            nav ul li {
                margin: 5px 10px;
            }
            
            .hero h1 {
                font-size: 36px;
            }
            
            .hero p {
                font-size: 18px;
            }
            
            .why-us-content {
                flex-direction: column;
            }
            
            .packages-grid {
                grid-template-columns: 1fr;
            }
            
            .why-us-images {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<!-- Netlify CMS Script -->
<script src="https://identity.netlify.com/v1/netlify-identity-widget.js"></script>
<script>
if (window.netlifyIdentity) {
  window.netlifyIdentity.on("init", user => {
    if (!user) {
      window.netlifyIdentity.on("login", () => {
        document.location.href = "/admin/";
      });
    }
  });
}
</script>
<body>
    <!-- Header -->
    <header>
        <div class="container header-container">
            <div class="logo-container">
                <!-- ADD YOUR LOGO HERE -->
                <!-- Replace "logo.png" with your actual logo file name -->
                <img src="logo.png" alt="TRACKS Adventure Safaris Logo" class="logo-image">
                <div class="logo-text">
                    <div class="logo-main">TRACKS</div>
                    <div class="logo-subtitle">ADVENTURE SAFARIS & LODGE</div>
                </div>
            </div>
            <nav>
                <ul>
                    <li><a href="#">Home</a></li>
                    <li><a href="#packages">Safaris</a></li>
                    <li><a href="#">Destinations</a></li>
                    <li><a href="#">About</a></li>
                    <li><a href="#">Contact</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="hero-content">
            <h1>Discover Botswana</h1>
            <p>Authentic safari experiences in the heart of Africa's greatest wilderness</p>
            <button class="watch-video-btn" id="openVideo">
                <i class="fas fa-play-circle"></i> Watch Video
            </button>
        </div>
    </section>

    <!-- Video Modal -->
    <div class="modal" id="videoModal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Meet Our Team</h2>
                <button class="close-modal">&times;</button>
            </div>
            <div class="modal-body">
                <div class="video-container">
                    <!-- Replace with your actual company video -->
                    <iframe src="https://www.youtube.com/embed/dQw4w9WgXcQ" 
                            title="Company Introduction" 
                            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
                            allowfullscreen>
                    </iframe>
                </div>
                <p style="margin-top: 15px; text-align: center; color: var(--gray);">
                    Hear from our founder about what makes TRACKS Adventure Safaris special
                </p>
            </div>
        </div>
    </div>

    <!-- Why Us Section -->
    <section class="why-us">
        <div class="container">
            <h2 class="section-title">Why Tracks Adventure Safaris</h2>
            <div class="why-us-content">
                <div class="why-us-text">
                    <h3>COMPANY BACKGROUND</h3>
                    <p>Tracks Adventure Safaris & Lodges is a business that was incorporated under the companies act in Maun situated in the North West District. It was formed to satisfy the needs of fellow countrymen and international travelers by providing facility management services and assisting the government in its mandate of public private partnership.</p>
                    <p>Tracks Adventure Safaris & Lodges is 100% Botswana owned company with intentions of breaching the gap in the facility management service providers by making a difference. Tracks Adventure Safaris & Lodges is located in the new mall at plot 361 along the airport road opposite the museum. It is a business led by a dedicated, hardworking and passionate team and it is fully owned by Ms. Onalenna Phillimon.</p>
                    <p>Tracks Adventure Safaris & Lodges is a new mobile safari business company and it is in its formative stage which was created to take advantage of a specific gap in the local market. The gap for mobile safari business exists in high quality, reasonably price mobile safari in Maun which is entirely own by a Motswana woman as stated above.</p>
                    <a href="#" class="learn-more-btn">LEARN MORE</a>
                </div>
                <div class="why-us-images">
                    <div class="why-us-image">
                        <img src="https://images.unsplash.com/photo-1551632811-561732d1e306?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80" alt="Safari Guide with Guests">
                    </div>
                    <div class="why-us-image">
                        <img src="https://images.unsplash.com/photo-1544551763-46a013bb70d5?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80" alt="Safari Vehicle in Botswana">
                    </div>
                    <div class="why-us-image">
                        <img src="https://images.unsplash.com/photo-1578662996442-48f60103fc96?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80" alt="Wildlife on Safari">
                    </div>
                    <div class="why-us-image">
                        <img src="https://images.unsplash.com/photo-1506905925346-21bda4d32df4?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80" alt="Sunset Safari Experience">
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Packages Section -->
    <section class="packages" id="packages">
        <div class="container">
            <h2 class="section-title">Our Safari Packages</h2>
            <div class="packages-grid">
                <!-- Package 1 - Okavango Delta -->
                <div class="package-card">
                    <div class="package-image">
                        <img src="https://images.unsplash.com/photo-1597220662162-17d318fc8d8a?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80" alt="Okavango Delta - Mokoro Experience">
                    </div>
                    <div class="package-content">
                        <h3 class="package-title">Okavango Delta Explorer</h3>
                        <p class="package-description">Journey through the world's largest inland delta, home to incredible biodiversity and stunning landscapes. Experience mokoro rides and walking safaris.</p>
                        <div class="package-details">
                            <span><i class="far fa-clock"></i> 5 Days / 4 Nights</span>
                            <span><i class="fas fa-users"></i> Small Groups (Max 8)</span>
                        </div>
                        <div class="package-price">$1,850</div>
                        <a href="okavango-delta.html" class="view-details-btn">View Details</a>
                    </div>
                </div>
                
                <!-- Package 2 - Chobe National Park -->
                <div class="package-card">
                    <div class="package-image">
                        <img src="https://images.unsplash.com/photo-1557050543-4d5f4e07ef46?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80" alt="Chobe National Park - Elephant Herd">
                    </div>
                    <div class="package-content">
                        <h3 class="package-title">Chobe National Park Adventure</h3>
                        <p class="package-description">Experience one of Africa's greatest elephant sanctuaries with incredible game viewing opportunities. Enjoy river cruises and guided game drives.</p>
                        <div class="package-details">
                            <span><i class="far fa-clock"></i> 4 Days / 3 Nights</span>
                            <span><i class="fas fa-users"></i> Small Groups (Max 6)</span>
                        </div>
                        <div class="package-price">$1,450</div>
                        <a href="chobe-national-park.html" class="view-details-btn">View Details</a>
                    </div>
                </div>
                
                <!-- Package 3 - Kalahari Desert -->
                <div class="package-card">
                    <div class="package-image">
                        <img src="https://images.unsplash.com/photo-1542728446-050bc0c6b6ba?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80" alt="Kalahari Desert - Gemsbok">
                    </div>
                    <div class="package-content">
                        <h3 class="package-title">Kalahari Desert Expedition</h3>
                        <p class="package-description">Discover the unique ecosystem of the Kalahari and its specially adapted wildlife. Experience the culture of the San people and breathtaking sunsets.</p>
                        <div class="package-details">
                            <span><i class="far fa-clock"></i> 6 Days / 5 Nights</span>
                            <span><i class="fas fa-users"></i> Small Groups (Max 8)</span>
                        </div>
                        <div class="package-price">$1,850</div>
                        <a href="kalahari-desert.html" class="view-details-btn">View Details</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>TRACKS ADVENTURE SAFARIS & LODGE</h3>
                    <p>"Life is a safari, lets conquer it together"</p>
                    <p>Providing authentic safari experiences in Botswana's most spectacular wilderness areas.</p>
                    <div class="social-icons">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-youtube"></i></a>
                    </div>
                </div>
                <div class="footer-column">
                    <h3>Contact Us</h3>
                    <p><i class="fas fa-envelope"></i> tracksadventuresafaris2016@gmail.com</p>
                    <p><i class="fas fa-map-marker-alt"></i> New mall opposite Museum, Maun, Botswana</p>
                    <p><i class="fas fa-phone"></i> +267 72114790</p>
                    <p><i class="fas fa-phone"></i> +267 73654794</p>
                    <p><i class="fas fa-phone"></i> +267 74207072</p>
                </div>
                <div class="footer-column">
                    <h3>Need Help?</h3>
                    <p>Our safari specialists are here to answer any questions about our Botswana adventures.</p>
                    <a href="#" class="learn-more-btn" style="display: inline-block; margin-top: 10px;">Contact Us</a>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2025 TRACKS ADVENTURE SAFARIS & LODGE. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <script>
        // Video Modal Functionality
        document.addEventListener('DOMContentLoaded', function() {
            const videoModal = document.getElementById('videoModal');
            const openVideoBtn = document.getElementById('openVideo');
            const closeModalBtn = document.querySelector('.close-modal');
            
            openVideoBtn.addEventListener('click', function() {
                videoModal.style.display = 'block';
            });
            
            closeModalBtn.addEventListener('click', function() {
                videoModal.style.display = 'none';
            });
            
            window.addEventListener('click', function(e) {
                if (e.target === videoModal) {
                    videoModal.style.display = 'none';
                }
            });
        });
    </script>
</body>
</html>
