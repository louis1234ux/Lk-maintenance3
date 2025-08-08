# Lk-maintenance3
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>LK Maintenance - You Think It, We Build It</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0; padding: 0;
      background: #f4f4f4;
      color: #333;
      line-height: 1.6;
    }
    header {
      background: #222;
      color: #fff;
      padding: 15px 20px;
      display: flex;
      align-items: center;
      gap: 15px;
      position: sticky;
      top: 0;
      z-index: 1000;
    }
    header img {
      height: 40px;
      width: auto;
    }
    header h1 {
      margin: 0;
      font-weight: 700;
      font-size: 1.8em;
      letter-spacing: 2px;
    }
    nav {
      margin-left: auto;
    }
    nav a {
      color: #ddd;
      margin: 0 15px;
      text-decoration: none;
      font-weight: bold;
      transition: color 0.3s ease;
    }
    nav a:hover {
      color: #f39c12;
    }
    section {
      padding: 40px 20px;
      max-width: 1000px;
      margin: auto;
      background: #fff;
      margin-bottom: 20px;
      box-shadow: 0 0 15px rgba(0,0,0,0.1);
      border-radius: 8px;
    }
    h2 {
      color: #222;
      margin-bottom: 20px;
      border-bottom: 3px solid #f39c12;
      display: inline-block;
      padding-bottom: 5px;
    }
    .services-list {
      display: flex;
      flex-wrap: wrap;
      gap: 20px;
    }
    .service-item {
      flex: 1 1 45%;
      background: #fafafa;
      border: 1px solid #ddd;
      border-radius: 6px;
      padding: 15px;
      box-sizing: border-box;
    }
    .service-item img {
      max-width: 100%;
      height: 150px;
      object-fit: cover;
      border-radius: 6px;
      margin-bottom: 10px;
    }
    .portfolio-gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 15px;
    }
    .portfolio-item img {
      width: 100%;
      border-radius: 8px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    }
    form {
      max-width: 500px;
      margin: auto;
    }
    form label {
      display: block;
      margin-bottom: 5px;
      font-weight: 600;
    }
    form input, form textarea {
      width: 100%;
      padding: 10px;
      margin-bottom: 15px;
      border: 1px solid #ccc;
      border-radius: 6px;
      font-size: 1em;
      box-sizing: border-box;
    }
    form button {
      background: #f39c12;
      color: white;
      border: none;
      padding: 12px 20px;
      border-radius: 6px;
      font-size: 1.1em;
      cursor: pointer;
      transition: background 0.3s ease;
    }
    form button:hover {
      background: #d87e00;
    }
    footer {
      text-align: center;
      padding: 15px;
      background: #222;
      color: #bbb;
      font-size: 0.9em;
    }
  </style>
</head>
<body>
  <header>
    <img src="data:image/png;base64,{{LOGO_BASE64}}" alt="LK Maintenance Logo">
    <h1>LK Maintenance</h1>
    <nav>
      <a href="#home">Home</a>
      <a href="#about">About</a>
      <a href="#services">Services</a>
      <a href="#portfolio">Portfolio</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section id="home">
    <h2>Welcome to LK Maintenance</h2>
    <p><strong>You Think It, We Build It.</strong> Based in Surrey, we deliver high quality building services with a focus on craftsmanship and reasonable prices. With over 5 years of experience, we bring your ideas to life with professionalism and care.</p>
  </section>

  <section id="about">
    <h2>About Us</h2>
    <p>With 5 years of experience serving Surrey and nearby areas, LK Maintenance prides itself on delivering exceptional results tailored to your needs. Our promise: high quality work at a reasonable price.</p>
  </section>

  <section id="services">
    <h2>Our Services</h2>
    <div class="services-list">
      <div class="service-item">
        <img src="https://images.unsplash.com/photo-1501594907352-04cda38ebc29?auto=format&fit=crop&w=400&q=80" alt="House construction">
        <h3>Houses</h3>
        <p>We build and renovate residential homes with attention to detail and quality.</p>
      </div>
      <div class="service-item">
        <img src="https://images.unsplash.com/photo-1504384308090-c894fdcc538d?auto=format&fit=crop&w=400&q=80" alt="Garden room">
        <h3>Garden Rooms</h3>
        <p>Create beautiful, functional garden rooms perfect for work or relaxation.</p>
      </div>
      <div class="service-item">
        <img src="https://images.unsplash.com/photo-1580582931836-b0f14f0e6f3a?auto=format&fit=crop&w=400&q=80" alt="Modern kitchen">
        <h3>Kitchens</h3>
        <p>Custom kitchen renovations tailored to your style and needs.</p>
      </div>
      <div class="service-item">
        <img src="https://images.unsplash.com/photo-1590080877777-08e6a39f9f0f?auto=format&fit=crop&w=400&q=80" alt="Bathroom renovation">
        <h3>Bathrooms</h3>
        <p>Upgrade your bathroom with modern designs and quality finishes.</p>
      </div>
    </div>
  </section>

  <section id="portfolio">
    <h2>Portfolio</h2>
    <div class="portfolio-gallery">
      <div class="portfolio-item">
        <img src="https://images.unsplash.com/photo-1469854523086-cc02fe5d8800?auto=format&fit=crop&w=600&q=80" alt="House project">
      </div>
      <div class="portfolio-item">
        <img src="https://images.unsplash.com/photo-1504384308090-c894fdcc538d?auto=format&fit=crop&w=600&q=80" alt="Garden room project">
      </div>
      <div class="portfolio-item">
        <img src="https://images.unsplash.com/photo-1580582931836-b0f14f0e6f3a?auto=format&fit=crop&w=600&q=80" alt="Kitchen project">
      </div>
      <div class="portfolio-item">
        <img src="https://images.unsplash.com/photo-1590080877777-08e6a39f9f0f?auto=format&fit=crop&w=600&q=80" alt="Bathroom project">
      </div>
    </div>
  </section>

  <section id="contact">
    <h2>Contact Us</h2>
    <p>For a free quote, please email us at <a href="mailto:contact@lkmaintenance.co.uk">contact@lkmaintenance.co.uk</a> or use the form below:</p>
    <form action="mailto:contact@lkmaintenance.co.uk" method="post" enctype="text/plain" onsubmit="alert('Thank you for your message! We will get back to you soon.');">
      <label for="name">Name:</label>
      <input type="text" id="name" name="Name" required />
      <label for="email">Email:</label>
      <input type="email" id="email" name="Email" required />
      <label for="message">Message:</label>
      <textarea id="message" name="Message" rows="5" required></textarea>
      <button type="submit">Send</button>
    </form>
  </section>

  <footer>
    <p>&copy; 2025 LK Maintenance. All rights reserved.</p>
  </footer>
</body>
</html>