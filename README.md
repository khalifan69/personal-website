<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Laban Mubweka Wanupi - Personal Portfolio</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        :root {
            --primary-color: #2c3e50;
            --secondary-color: #3498db;
            --accent-color: #e74c3c;
            --light-color: #ecf0f1;
            --dark-color: #2c3e50;
            --text-color: #333;
            --transition: all 0.3s ease;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: var(--text-color);
            background-color: #f9f9f9;
            overflow-x: hidden;
        }
        
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }
        
        /* Dark Mode Styles */
        body.dark-mode {
            --primary-color: #34495e;
            --secondary-color: #3498db;
            --accent-color: #e74c3c;
            --light-color: #2c3e50;
            --dark-color: #ecf0f1;
            --text-color: #f9f9f9;
            background-color: #1a1a1a;
        }
        
        body.dark-mode .hero {
            background: linear-gradient(rgba(0, 0, 0, 0.8), rgba(0, 0, 0, 0.8)), url('https://picsum.photos/seed/bungoma/1600/900.jpg') no-repeat center center/cover;
        }
        
        body.dark-mode header,
        body.dark-mode .skill-card,
        body.dark-mode .service-card,
        body.dark-mode .portfolio-item,
        body.dark-mode .testimonial-item,
        body.dark-mode .blog-card,
        body.dark-mode .contact-form,
        body.dark-mode .timeline-content {
            background-color: #2c3e50;
            color: #f9f9f9;
        }
        
        body.dark-mode .about-text,
        body.dark-mode .contact-info {
            color: #f9f9f9;
        }
        
        body.dark-mode .form-group input,
        body.dark-mode .form-group textarea {
            background-color: #34495e;
            color: #f9f9f9;
            border-color: #34495e;
        }
        
        body.dark-mode .portfolio-filter {
            background-color: #2c3e50;
            color: #f9f9f9;
            border-color: #34495e;
        }
        
        /* Header Styles */
        header {
            background-color: white;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            transition: var(--transition);
        }
        
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 0;
        }
        
        .logo {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--primary-color);
            text-decoration: none;
        }
        
        .logo span {
            color: var(--secondary-color);
        }
        
        .nav-links {
            display: flex;
            list-style: none;
        }
        
        .nav-links li {
            margin-left: 2rem;
            position: relative;
        }
        
        .nav-links a {
            text-decoration: none;
            color: var(--primary-color);
            font-weight: 500;
            transition: var(--transition);
            position: relative;
        }
        
        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background-color: var(--secondary-color);
            transition: var(--transition);
        }
        
        .nav-links a:hover::after {
            width: 100%;
        }
        
        .dropdown {
            position: absolute;
            top: 100%;
            left: 0;
            background-color: white;
            min-width: 200px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            border-radius: 5px;
            opacity: 0;
            visibility: hidden;
            transform: translateY(10px);
            transition: var(--transition);
            z-index: 100;
        }
        
        .nav-links li:hover .dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }
        
        .dropdown li {
            margin: 0;
            width: 100%;
        }
        
        .dropdown a {
            display: block;
            padding: 10px 15px;
            color: var(--text-color);
        }
        
        .dropdown a:hover {
            background-color: var(--light-color);
            color: var(--secondary-color);
        }
        
        .menu-toggle {
            display: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: var(--primary-color);
        }
        
        .theme-toggle {
            background: none;
            border: none;
            color: var(--primary-color);
            font-size: 1.2rem;
            cursor: pointer;
            margin-left: 1rem;
            transition: var(--transition);
        }
        
        .theme-toggle:hover {
            color: var(--secondary-color);
        }
        
        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0, 0, 0, 0.7), rgba(0, 0, 0, 0.7)), url('https://picsum.photos/seed/bungoma/1600/900.jpg') no-repeat center center/cover;
            height: 100vh;
            display: flex;
            align-items: center;
            text-align: center;
            color: white;
            padding-top: 80px;
            position: relative;
        }
        
        .hero-content {
            max-width: 800px;
            margin: 0 auto;
            position: relative;
            z-index: 2;
        }
        
        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            animation: fadeInUp 1s ease;
        }
        
        .hero p {
            font-size: 1.5rem;
            margin-bottom: 2rem;
            animation: fadeInUp 1s ease 0.2s;
            animation-fill-mode: both;
        }
        
        .hero-subtitle {
            font-size: 1.2rem;
            margin-bottom: 2rem;
            animation: fadeInUp 1s ease 0.4s;
            animation-fill-mode: both;
        }
        
        .typing-text {
            overflow: hidden;
            border-right: 2px solid white;
            white-space: nowrap;
            margin: 0 auto;
            animation: typing 3.5s steps(40, end), blink-caret 0.75s step-end infinite;
        }
        
        @keyframes typing {
            from { width: 0 }
            to { width: 100% }
        }
        
        @keyframes blink-caret {
            from, to { border-color: transparent }
            50% { border-color: white; }
        }
        
        .btn {
            display: inline-block;
            padding: 12px 30px;
            background-color: var(--secondary-color);
            color: white;
            text-decoration: none;
            border-radius: 50px;
            font-weight: 600;
            transition: var(--transition);
            margin: 0.5rem;
            animation: fadeInUp 1s ease 0.6s;
            animation-fill-mode: both;
        }
        
        .btn:hover {
            background-color: var(--primary-color);
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
        }
        
        .btn-outline {
            background-color: transparent;
            border: 2px solid white;
        }
        
        .btn-outline:hover {
            background-color: white;
            color: var(--primary-color);
        }
        
        .social-icons {
            position: absolute;
            bottom: 30px;
            left: 50%;
            transform: translateX(-50%);
            display: flex;
            animation: fadeInUp 1s ease 0.8s;
            animation-fill-mode: both;
        }
        
        .social-icons a {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background-color: rgba(255, 255, 255, 0.1);
            color: white;
            border-radius: 50%;
            margin: 0 10px;
            transition: var(--transition);
        }
        
        .social-icons a:hover {
            background-color: var(--secondary-color);
            transform: translateY(-5px);
        }
        
        /* About Section */
        .section {
            padding: 80px 0;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 3rem;
            position: relative;
        }
        
        .section-title h2 {
            font-size: 2.5rem;
            color: var(--primary-color);
            margin-bottom: 0.5rem;
        }
        
        .section-title h2::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 3px;
            background-color: var(--secondary-color);
        }
        
        .about-content {
            display: flex;
            align-items: center;
            gap: 3rem;
        }
        
        .about-image {
            flex: 1;
            position: relative;
        }
        
        .about-image img {
            width: 100%;
            border-radius: 10px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
        }
        
        .about-image::before {
            content: '';
            position: absolute;
            top: -20px;
            left: -20px;
            right: 20px;
            bottom: 20px;
            background-color: var(--secondary-color);
            z-index: -1;
            border-radius: 10px;
            opacity: 0.7;
        }
        
        .about-text {
            flex: 1;
        }
        
        .about-text h3 {
            font-size: 1.8rem;
            color: var(--primary-color);
            margin-bottom: 1rem;
        }
        
        .about-text p {
            margin-bottom: 1.5rem;
            color: #555;
        }
        
        .info-list {
            list-style: none;
            margin-bottom: 1.5rem;
        }
        
        .info-list li {
            margin-bottom: 0.8rem;
            display: flex;
            align-items: center;
        }
        
        .info-list i {
            color: var(--secondary-color);
            margin-right: 10px;
            width: 20px;
        }
        
        /* Statistics Section */
        .stats {
            background-color: var(--primary-color);
            color: white;
            padding: 60px 0;
        }
        
        .stats-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 2rem;
            text-align: center;
        }
        
        .stat-item {
            padding: 20px;
        }
        
        .stat-number {
            font-size: 3rem;
            font-weight: 700;
            margin-bottom: 10px;
            color: var(--secondary-color);
        }
        
        .stat-label {
            font-size: 1.2rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        
        /* Timeline Section */
        .timeline {
            position: relative;
            padding: 20px 0;
        }
        
        .timeline::before {
            content: '';
            position: absolute;
            top: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 2px;
            height: 100%;
            background-color: var(--secondary-color);
        }
        
        .timeline-item {
            position: relative;
            width: 50%;
            padding: 20px 40px;
            box-sizing: border-box;
        }
        
        .timeline-item:nth-child(odd) {
            left: 0;
            text-align: right;
        }
        
        .timeline-item:nth-child(even) {
            left: 50%;
        }
        
        .timeline-content {
            background-color: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            position: relative;
            transition: var(--transition);
        }
        
        .timeline-content:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.15);
        }
        
        .timeline-content h3 {
            margin-bottom: 10px;
            color: var(--primary-color);
        }
        
        .timeline-content .date {
            color: var(--secondary-color);
            font-weight: 600;
            margin-bottom: 10px;
        }
        
        .timeline-content p {
            color: #666;
        }
        
        .timeline-item::after {
            content: '';
            position: absolute;
            width: 20px;
            height: 20px;
            background-color: white;
            border: 4px solid var(--secondary-color);
            border-radius: 50%;
            top: 30px;
            z-index: 1;
        }
        
        .timeline-item:nth-child(odd)::after {
            right: -10px;
        }
        
        .timeline-item:nth-child(even)::after {
            left: -10px;
        }
        
        /* Skills Section */
        .skills {
            background-color: white;
        }
        
        .skills-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        }
        
        .skill-card {
            background-color: #f9f9f9;
            padding: 2rem;
            border-radius: 10px;
            text-align: center;
            transition: var(--transition);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            position: relative;
            overflow: hidden;
        }
        
        .skill-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 5px;
            background-color: var(--secondary-color);
            transform: scaleX(0);
            transform-origin: left;
            transition: var(--transition);
        }
        
        .skill-card:hover::before {
            transform: scaleX(1);
        }
        
        .skill-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1);
        }
        
        .skill-card i {
            font-size: 3rem;
            color: var(--secondary-color);
            margin-bottom: 1rem;
        }
        
        .skill-card h3 {
            font-size: 1.3rem;
            margin-bottom: 0.5rem;
            color: var(--primary-color);
        }
        
        .skill-card p {
            color: #666;
        }
        
        .skill-bar {
            height: 8px;
            background-color: #e0e0e0;
            border-radius: 4px;
            margin-top: 1rem;
            overflow: hidden;
        }
        
        .skill-progress {
            height: 100%;
            background-color: var(--secondary-color);
            border-radius: 4px;
            width: 0;
            transition: width 1s ease;
        }
        
        /* Services Section */
        .services {
            background-color: #f9f9f9;
        }
        
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }
        
        .service-card {
            background-color: white;
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            transition: var(--transition);
            text-align: center;
        }
        
        .service-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1);
        }
        
        .service-icon {
            width: 80px;
            height: 80px;
            background-color: var(--secondary-color);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 1.5rem;
            font-size: 2rem;
            transition: var(--transition);
        }
        
        .service-card:hover .service-icon {
            background-color: var(--primary-color);
        }
        
        .service-card h3 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
            color: var(--primary-color);
        }
        
        .service-card p {
            color: #666;
            margin-bottom: 1.5rem;
        }
        
        /* Portfolio Section */
        .portfolio-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 2rem;
        }
        
        .portfolio-filters {
            display: flex;
            justify-content: center;
            margin-bottom: 2rem;
            flex-wrap: wrap;
        }
        
        .portfolio-filter {
            padding: 8px 20px;
            margin: 0 10px 10px;
            background-color: white;
            border: 1px solid #ddd;
            border-radius: 50px;
            cursor: pointer;
            transition: var(--transition);
        }
        
        .portfolio-filter:hover,
        .portfolio-filter.active {
            background-color: var(--secondary-color);
            color: white;
            border-color: var(--secondary-color);
        }
        
        .portfolio-item {
            position: relative;
            overflow: hidden;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            transition: var(--transition);
        }
        
        .portfolio-item:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1);
        }
        
        .portfolio-item img {
            width: 100%;
            height: 250px;
            object-fit: cover;
            transition: var(--transition);
        }
        
        .portfolio-item:hover img {
            transform: scale(1.1);
        }
        
        .portfolio-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.7);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            opacity: 0;
            transition: var(--transition);
        }
        
        .portfolio-item:hover .portfolio-overlay {
            opacity: 1;
        }
        
        .portfolio-overlay h3 {
            color: white;
            font-size: 1.5rem;
            margin-bottom: 0.5rem;
        }
        
        .portfolio-overlay p {
            color: #ddd;
            margin-bottom: 1rem;
        }
        
        .portfolio-overlay a {
            color: white;
            font-size: 1.2rem;
            margin: 0 0.5rem;
            transition: var(--transition);
        }
        
        .portfolio-overlay a:hover {
            color: var(--secondary-color);
            transform: scale(1.2);
        }
        
        /* Testimonials Section */
        .testimonials {
            background-color: white;
        }
        
        .testimonials-container {
            position: relative;
            max-width: 800px;
            margin: 0 auto;
        }
        
        .testimonial-item {
            text-align: center;
            padding: 2rem;
            background-color: #f9f9f9;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            display: none;
        }
        
        .testimonial-item.active {
            display: block;
            animation: fadeIn 0.5s ease;
        }
        
        .testimonial-text {
            font-size: 1.1rem;
            color: #666;
            margin-bottom: 2rem;
            font-style: italic;
        }
        
        .testimonial-author {
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .author-image {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            margin-right: 1rem;
            object-fit: cover;
        }
        
        .author-info h4 {
            color: var(--primary-color);
            margin-bottom: 0.2rem;
        }
        
        .author-info p {
            color: #666;
            font-size: 0.9rem;
        }
        
        .testimonial-controls {
            display: flex;
            justify-content: center;
            margin-top: 2rem;
        }
        
        .testimonial-dot {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background-color: #ddd;
            margin: 0 5px;
            cursor: pointer;
            transition: var(--transition);
        }
        
        .testimonial-dot.active {
            background-color: var(--secondary-color);
        }
        
        /* Blog Section */
        .blog {
            background-color: #f9f9f9;
        }
        
        .blog-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 2rem;
        }
        
        .blog-card {
            background-color: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            transition: var(--transition);
        }
        
        .blog-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1);
        }
        
        .blog-image {
            height: 200px;
            overflow: hidden;
        }
        
        .blog-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: var(--transition);
        }
        
        .blog-card:hover .blog-image img {
            transform: scale(1.1);
        }
        
        .blog-content {
            padding: 1.5rem;
        }
        
        .blog-meta {
            display: flex;
            justify-content: space-between;
            margin-bottom: 1rem;
            color: #666;
            font-size: 0.9rem;
        }
        
        .blog-content h3 {
            color: var(--primary-color);
            margin-bottom: 1rem;
        }
        
        .blog-content p {
            color: #666;
            margin-bottom: 1.5rem;
        }
        
        .blog-link {
            color: var(--secondary-color);
            font-weight: 600;
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            transition: var(--transition);
        }
        
        .blog-link:hover {
            color: var(--primary-color);
        }
        
        .blog-link i {
            margin-left: 5px;
            transition: var(--transition);
        }
        
        .blog-link:hover i {
            transform: translateX(5px);
        }
        
        /* Newsletter Section */
        .newsletter {
            background-color: var(--primary-color);
            color: white;
            padding: 60px 0;
            text-align: center;
        }
        
        .newsletter h2 {
            font-size: 2rem;
            margin-bottom: 1rem;
        }
        
        .newsletter p {
            margin-bottom: 2rem;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
        }
        
        .newsletter-form {
            display: flex;
            max-width: 500px;
            margin: 0 auto;
        }
        
        .newsletter-form input {
            flex: 1;
            padding: 12px 20px;
            border: none;
            border-radius: 50px 0 0 50px;
            font-size: 1rem;
        }
        
        .newsletter-form button {
            padding: 12px 25px;
            background-color: var(--secondary-color);
            color: white;
            border: none;
            border-radius: 0 50px 50px 0;
            cursor: pointer;
            font-weight: 600;
            transition: var(--transition);
        }
        
        .newsletter-form button:hover {
            background-color: var(--accent-color);
        }
        
        /* Contact Section */
        .contact {
            background-color: white;
        }
        
        .contact-content {
            display: flex;
            gap: 3rem;
        }
        
        .contact-form {
            flex: 2;
        }
        
        .form-group {
            margin-bottom: 1.5rem;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 600;
            color: var(--primary-color);
        }
        
        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-family: inherit;
            font-size: 1rem;
            transition: var(--transition);
        }
        
        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--secondary-color);
        }
        
        .form-group textarea {
            resize: vertical;
            min-height: 150px;
        }
        
        .contact-info {
            flex: 1;
        }
        
        .contact-info h3 {
            font-size: 1.5rem;
            color: var(--primary-color);
            margin-bottom: 1.5rem;
        }
        
        .contact-item {
            display: flex;
            align-items: flex-start;
            margin-bottom: 1.5rem;
        }
        
        .contact-item i {
            color: var(--secondary-color);
            font-size: 1.2rem;
            margin-right: 1rem;
            margin-top: 0.2rem;
        }
        
        .contact-item h4 {
            font-size: 1.1rem;
            margin-bottom: 0.3rem;
            color: var(--primary-color);
        }
        
        .contact-item p {
            color: #666;
        }
        
        .social-links {
            display: flex;
            margin-top: 2rem;
        }
        
        .social-links a {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background-color: var(--primary-color);
            color: white;
            border-radius: 50%;
            margin-right: 1rem;
            transition: var(--transition);
        }
        
        .social-links a:hover {
            background-color: var(--secondary-color);
            transform: translateY(-3px);
        }
        
        /* Footer */
        footer {
            background-color: var(--primary-color);
            color: white;
            text-align: center;
            padding: 2rem 0;
        }
        
        footer p {
            margin-bottom: 0.5rem;
        }
        
        /* Back to Top Button */
        .back-to-top {
            position: fixed;
            bottom: 30px;
            right: 30px;
            width: 50px;
            height: 50px;
            background-color: var(--secondary-color);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
            opacity: 0;
            visibility: hidden;
            transition: var(--transition);
            z-index: 999;
        }
        
        .back-to-top.active {
            opacity: 1;
            visibility: visible;
        }
        
        .back-to-top:hover {
            background-color: var(--primary-color);
            transform: translateY(-5px);
        }
        
        /* Animations */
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
        
        @keyframes fadeIn {
            from {
                opacity: 0;
            }
            to {
                opacity: 1;
            }
        }
        
        /* Responsive Styles */
        @media (max-width: 992px) {
            .about-content {
                flex-direction: column;
            }
            
            .contact-content {
                flex-direction: column;
            }
            
            .timeline::before {
                left: 30px;
            }
            
            .timeline-item {
                width: 100%;
                padding-left: 70px;
                padding-right: 25px;
                text-align: left;
            }
            
            .timeline-item:nth-child(even) {
                left: 0;
            }
            
            .timeline-item::after {
                left: 20px;
            }
            
            .timeline-item:nth-child(odd)::after {
                left: 20px;
            }
        }
        
        @media (max-width: 768px) {
            .menu-toggle {
                display: block;
            }
            
            .nav-links {
                position: fixed;
                top: 70px;
                left: 0;
                width: 100%;
                background-color: white;
                flex-direction: column;
                align-items: center;
                padding: 2rem 0;
                box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
                transform: translateY(-150%);
                transition: var(--transition);
            }
            
            .nav-links.active {
                transform: translateY(0);
            }
            
            .nav-links li {
                margin: 0.5rem 0;
            }
            
            .hero h1 {
                font-size: 2.5rem;
            }
            
            .hero p {
                font-size: 1.2rem;
            }
            
            .hero-subtitle {
                font-size: 1rem;
            }
            
            .newsletter-form {
                flex-direction: column;
            }
            
            .newsletter-form input,
            .newsletter-form button {
                width: 100%;
                border-radius: 50px;
                margin-bottom: 10px;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container">
            <nav>
                <a href="#" class="logo">Laban <span>Mubweka</span></a>
                <ul class="nav-links">
                    <li><a href="#home">Home</a></li>
                    <li><a href="#about">About</a></li>
                    <li>
                        <a href="#education">Education</a>
                        <ul class="dropdown">
                            <li><a href="#primary">Primary School</a></li>
                            <li><a href="#secondary">Secondary School</a></li>
                            <li><a href="#university">University</a></li>
                        </ul>
                    </li>
                    <li><a href="#skills">Skills</a></li>
                    <li><a href="#services">Services</a></li>
                    <li><a href="#portfolio">Portfolio</a></li>
                    <li><a href="#testimonials">Testimonials</a></li>
                    <li><a href="#blog">Blog</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
                <button class="theme-toggle" id="themeToggle">
                    <i class="fas fa-moon"></i>
                </button>
                <div class="menu-toggle">
                    <i class="fas fa-bars"></i>
                </div>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="container">
            <div class="hero-content">
                <h1>Laban Mubweka Wanupi</h1>
                <p>Mathematics and Economics with IT Student</p>
                <p class="hero-subtitle typing-text">Fourth Year Student at Maseno University</p>
                <a href="#portfolio" class="btn">View My Work</a>
                <a href="#contact" class="btn btn-outline">Contact Me</a>
            </div>
            <div class="social-icons">
                <a href="#"><i class="fab fa-facebook-f"></i></a>
                <a href="#"><i class="fab fa-twitter"></i></a>
                <a href="#"><i class="fab fa-instagram"></i></a>
                <a href="#"><i class="fab fa-linkedin-in"></i></a>
                <a href="#"><i class="fab fa-github"></i></a>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="section">
        <div class="container">
            <div class="section-title">
                <h2>About Me</h2>
            </div>
            <div class="about-content">
                <div class="about-image">
                    <img src="https://picsum.photos/seed/laban/500/600.jpg" alt="Laban Mubweka Wanupi">
                </div>
                <div class="about-text">
                    <h3>I'm a Mathematics and Economics with IT Student</h3>
                    <p>I'm a passionate fourth-year student at Maseno University, pursuing a degree in Mathematics and Economics with IT. I was born and raised in the streets of Namusasi in Bungoma County, where I also attended my primary and secondary education.</p>
                    <p>I believe in the power of education to transform lives and communities. My academic journey has equipped me with strong analytical skills, mathematical reasoning, and a solid foundation in information technology. I'm passionate about applying these skills to solve real-world problems.</p>
                    <ul class="info-list">
                        <li><i class="fas fa-chevron-right"></i> <strong>Name:</strong> Laban Mubweka Wanupi</li>
                        <li><i class="fas fa-chevron-right"></i> <strong>City:</strong> Bungoma, Kenya</li>
                        <li><i class="fas fa-chevron-right"></i> <strong>University:</strong> Maseno University</li>
                        <li><i class="fas fa-chevron-right"></i> <strong>Degree:</strong> Mathematics and Economics with IT</li>
                        <li><i class="fas fa-chevron-right"></i> <strong>Email:</strong> mubwekalaban1@gmail.com</li>
                        <li><i class="fas fa-chevron-right"></i> <strong>Phone:</strong> +254799824145</li>
                        <li><i class="fas fa-chevron-right"></i> <strong>PO Box:</strong> 743-500200 Bungoma</li>
                    </ul>
                    <a href="#" class="btn">Download CV</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Statistics Section -->
    <section class="stats">
        <div class="container">
            <div class="stats-container">
                <div class="stat-item">
                    <div class="stat-number" data-target="15">0</div>
                    <div class="stat-label">Projects Completed</div>
                </div>
                <div class="stat-item">
                    <div class="stat-number" data-target="8">0</div>
                    <div class="stat-label">Awards Won</div>
                </div>
                <div class="stat-item">
                    <div class="stat-number" data-target="50">0</div>
                    <div class="stat-label">Happy Clients</div>
                </div>
                <div class="stat-item">
                    <div class="stat-number" data-target="100">0</div>
                    <div class="stat-label">Hours of Coding</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Education Timeline -->
    <section id="education" class="section">
        <div class="container">
            <div class="section-title">
                <h2>My Education Journey</h2>
            </div>
            <div class="timeline">
                <div class="timeline-item">
                    <div class="timeline-content">
                        <h3 id="primary">Namusasi Primary School</h3>
                        <div class="date">2010 - 2017</div>
                        <p>Completed my primary education at Namusasi Primary School in Bungoma County, where I developed my foundational knowledge and passion for mathematics.</p>
                    </div>
                </div>
                <div class="timeline-item">
                    <div class="timeline-content">
                        <h3 id="secondary">Namusasi Secondary School</h3>
                        <div class="date">2018 - 2021</div>
                        <p>Attended Namusasi Secondary School where I excelled in mathematics and sciences, laying the groundwork for my university studies.</p>
                    </div>
                </div>
                <div class="timeline-item">
                    <div class="timeline-content">
                        <h3 id="university">Maseno University</h3>
                        <div class="date">2022 - 2026</div>
                        <p>Currently pursuing a Bachelor's degree in Mathematics and Economics with IT at Maseno University, expected to graduate in 2026.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Skills Section -->
    <section id="skills" class="section skills">
        <div class="container">
            <div class="section-title">
                <h2>My Skills</h2>
            </div>
            <div class="skills-grid">
                <div class="skill-card">
                    <i class="fas fa-calculator"></i>
                    <h3>Mathematical Analysis</h3>
                    <p>Statistical analysis, calculus, linear algebra, and mathematical modeling</p>
                    <div class="skill-bar">
                        <div class="skill-progress" data-skill="90"></div>
                    </div>
                </div>
                <div class="skill-card">
                    <i class="fas fa-chart-line"></i>
                    <h3>Economic Analysis</h3>
                    <p>Microeconomics, macroeconomics, econometrics, and economic forecasting</p>
                    <div class="skill-bar">
                        <div class="skill-progress" data-skill="85"></div>
                    </div>
                </div>
                <div class="skill-card">
                    <i class="fas fa-laptop-code"></i>
                    <h3>Programming</h3>
                    <p>Python, R, Java, SQL, and web development technologies</p>
                    <div class="skill-bar">
                        <div class="skill-progress" data-skill="80"></div>
                    </div>
                </div>
                <div class="skill-card">
                    <i class="fas fa-database"></i>
                    <h3>Data Analysis</h3>
                    <p>Data visualization, database management, and statistical software</p>
                    <div class="skill-bar">
                        <div class="skill-progress" data-skill="75"></div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services" class="section services">
        <div class="container">
            <div class="section-title">
                <h2>Services</h2>
            </div>
            <div class="services-grid">
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-chart-pie"></i>
                    </div>
                    <h3>Data Analysis</h3>
                    <p>Statistical analysis of data using mathematical models and software to extract meaningful insights for decision-making.</p>
                    <a href="#" class="blog-link">Learn More <i class="fas fa-arrow-right"></i></a>
                </div>
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-coins"></i>
                    </div>
                    <h3>Economic Consulting</h3>
                    <p>Providing economic analysis and forecasting to help businesses and organizations make informed financial decisions.</p>
                    <a href="#" class="blog-link">Learn More <i class="fas fa-arrow-right"></i></a>
                </div>
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-code"></i>
                    </div>
                    <h3>Web Development</h3>
                    <p>Creating responsive and functional websites using modern web technologies and programming languages.</p>
                    <a href="#" class="blog-link">Learn More <i class="fas fa-arrow-right"></i></a>
                </div>
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-graduation-cap"></i>
                    </div>
                    <h3>Academic Tutoring</h3>
                    <p>Providing tutoring services in mathematics, economics, and IT for students at various academic levels.</p>
                    <a href="#" class="blog-link">Learn More <i class="fas fa-arrow-right"></i></a>
                </div>
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-file-alt"></i>
                    </div>
                    <h3>Research Assistance</h3>
                    <p>Assisting with academic research, data collection, and analysis for projects in mathematics and economics.</p>
                    <a href="#" class="blog-link">Learn More <i class="fas fa-arrow-right"></i></a>
                </div>
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-chart-bar"></i>
                    </div>
                    <h3>Financial Modeling</h3>
                    <p>Creating financial models and projections for businesses and organizations to support strategic planning.</p>
                    <a href="#" class="blog-link">Learn More <i class="fas fa-arrow-right"></i></a>
                </div>
            </div>
        </div>
    </section>

    <!-- Portfolio Section -->
    <section id="portfolio" class="section">
        <div class="container">
            <div class="section-title">
                <h2>My Portfolio</h2>
            </div>
            <div class="portfolio-filters">
                <div class="portfolio-filter active" data-filter="all">All</div>
                <div class="portfolio-filter" data-filter="mathematics">Mathematics</div>
                <div class="portfolio-filter" data-filter="economics">Economics</div>
                <div class="portfolio-filter" data-filter="it">IT</div>
            </div>
            <div class="portfolio-grid">
                <div class="portfolio-item" data-category="mathematics">
                    <img src="https://picsum.photos/seed/math1/400/300.jpg" alt="Mathematical Model">
                    <div class="portfolio-overlay">
                        <h3>Mathematical Modeling</h3>
                        <p>Statistical analysis of economic data</p>
                        <a href="#"><i class="fas fa-link"></i></a>
                        <a href="#"><i class="fab fa-github"></i></a>
                    </div>
                </div>
                <div class="portfolio-item" data-category="economics">
                    <img src="https://picsum.photos/seed/econ1/400/300.jpg" alt="Economic Analysis">
                    <div class="portfolio-overlay">
                        <h3>Economic Forecasting</h3>
                        <p>Predicting market trends using econometric models</p>
                        <a href="#"><i class="fas fa-link"></i></a>
                        <a href="#"><i class="fab fa-github"></i></a>
                    </div>
                </div>
                <div class="portfolio-item" data-category="it">
                    <img src="https://picsum.photos/seed/it1/400/300.jpg" alt="Web Application">
                    <div class="portfolio-overlay">
                        <h3>Data Visualization App</h3>
                        <p>Interactive dashboard for economic data</p>
                        <a href="#"><i class="fas fa-link"></i></a>
                        <a href="#"><i class="fab fa-github"></i></a>
                    </div>
                </div>
                <div class="portfolio-item" data-category="mathematics">
                    <img src="https://picsum.photos/seed/math2/400/300.jpg" alt="Statistical Analysis">
                    <div class="portfolio-overlay">
                        <h3>Statistical Analysis</h3>
                        <p>Regression analysis and hypothesis testing</p>
                        <a href="#"><i class="fas fa-link"></i></a>
                        <a href="#"><i class="fab fa-github"></i></a>
                    </div>
                </div>
                <div class="portfolio-item" data-category="economics">
                    <img src="https://picsum.photos/seed/econ2/400/300.jpg" alt="Market Research">
                    <div class="portfolio-overlay">
                        <h3>Market Research</h3>
                        <p>Consumer behavior analysis and market segmentation</p>
                        <a href="#"><i class="fas fa-link"></i></a>
                        <a href="#"><i class="fab fa-github"></i></a>
                    </div>
                </div>
                <div class="portfolio-item" data-category="it">
                    <img src="https://picsum.photos/seed/it2/400/300.jpg" alt="Database System">
                    <div class="portfolio-overlay">
                        <h3>Database Management</h3>
                        <p>Efficient data storage and retrieval systems</p>
                        <a href="#"><i class="fas fa-link"></i></a>
                        <a href="#"><i class="fab fa-github"></i></a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Testimonials Section -->
    <section id="testimonials" class="section testimonials">
        <div class="container">
            <div class="section-title">
                <h2>Testimonials</h2>
            </div>
            <div class="testimonials-container">
                <div class="testimonial-item active">
                    <p class="testimonial-text">"Laban is an exceptional student with a strong aptitude for mathematical analysis and economic modeling. His work on our research project was instrumental in achieving our objectives."</p>
                    <div class="testimonial-author">
                        <img src="https://picsum.photos/seed/prof1/60/60.jpg" alt="Professor" class="author-image">
                        <div class="author-info">
                            <h4>Dr. John Kinyua</h4>
                            <p>Professor of Economics, Maseno University</p>
                        </div>
                    </div>
                </div>
                <div class="testimonial-item">
                    <p class="testimonial-text">"I've had the pleasure of working with Laban on several IT projects. His analytical skills combined with his programming knowledge make him a valuable team member."</p>
                    <div class="testimonial-author">
                        <img src="https://picsum.photos/seed/prof2/60/60.jpg" alt="Professor" class="author-image">
                        <div class="author-info">
                            <h4>Dr. Grace Mwangi</h4>
                            <p>Head of IT Department, Maseno University</p>
                        </div>
                    </div>
                </div>
                <div class="testimonial-item">
                    <p class="testimonial-text">"Laban's ability to apply mathematical concepts to real-world economic problems is impressive. He has a bright future ahead in data analysis and economic research."</p>
                    <div class="testimonial-author">
                        <img src="https://picsum.photos/seed/prof3/60/60.jpg" alt="Professor" class="author-image">
                        <div class="author-info">
                            <h4>Prof. Samuel Ochieng</h4>
                            <p>Dean, School of Mathematics, Maseno University</p>
                        </div>
                    </div>
                </div>
            </div>
            <div class="testimonial-controls">
                <span class="testimonial-dot active" data-index="0"></span>
                <span class="testimonial-dot" data-index="1"></span>
                <span class="testimonial-dot" data-index="2"></span>
            </div>
        </div>
    </section>

    <!-- Blog Section -->
    <section id="blog" class="section blog">
        <div class="container">
            <div class="section-title">
                <h2>Latest Blog Posts</h2>
            </div>
            <div class="blog-grid">
                <article class="blog-card">
                    <div class="blog-image">
                        <img src="https://picsum.photos/seed/blog1/400/200.jpg" alt="Blog Post">
                    </div>
                    <div class="blog-content">
                        <div class="blog-meta">
                            <span><i class="far fa-calendar"></i> July 15, 2023</span>
                            <span><i class="far fa-user"></i> Laban Mubweka</span>
                        </div>
                        <h3>The Role of Mathematics in Economic Forecasting</h3>
                        <p>Exploring how mathematical models and statistical analysis are revolutionizing economic predictions and policy-making.</p>
                        <a href="#" class="blog-link">Read More <i class="fas fa-arrow-right"></i></a>
                    </div>
                </article>
                <article class="blog-card">
                    <div class="blog-image">
                        <img src="https://picsum.photos/seed/blog2/400/200.jpg" alt="Blog Post">
                    </div>
                    <div class="blog-content">
                        <div class="blog-meta">
                            <span><i class="far fa-calendar"></i> June 28, 2023</span>
                            <span><i class="far fa-user"></i> Laban Mubweka</span>
                        </div>
                        <h3>Data Visualization Techniques for Economic Analysis</h3>
                        <p>How modern IT tools are transforming complex economic data into understandable visual representations.</p>
                        <a href="#" class="blog-link">Read More <i class="fas fa-arrow-right"></i></a>
                    </div>
                </article>
                <article class="blog-card">
                    <div class="blog-image">
                        <img src="https://picsum.photos/seed/blog3/400/200.jpg" alt="Blog Post">
                    </div>
                    <div class="blog-content">
                        <div class="blog-meta">
                            <span><i class="far fa-calendar"></i> June 10, 2023</span>
                            <span><i class="far fa-user"></i> Laban Mubweka</span>
                        </div>
                        <h3>From Namusasi to Maseno: My Educational Journey</h3>
                        <p>Reflecting on my path from the streets of Namusasi in Bungoma County to pursuing higher education at Maseno University.</p>
                        <a href="#" class="blog-link">Read More <i class="fas fa-arrow-right"></i></a>
                    </div>
                </article>
            </div>
        </div>
    </section>

    <!-- Newsletter Section -->
    <section class="newsletter">
        <div class="container">
            <h2>Subscribe to My Newsletter</h2>
            <p>Stay updated with my latest projects, blog posts, and insights on mathematics, economics, and IT.</p>
            <form class="newsletter-form" id="newsletterForm">
                <input type="email" placeholder="Your email address" required>
                <button type="submit">Subscribe</button>
            </form>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="section contact">
        <div class="container">
            <div class="section-title">
                <h2>Contact Me</h2>
            </div>
            <div class="contact-content">
                <div class="contact-form">
                    <form id="contactForm">
                        <div class="form-group">
                            <label for="name">Your Name</label>
                            <input type="text" id="name" name="name" required>
                        </div>
                        <div class="form-group">
                            <label for="email">Your Email</label>
                            <input type="email" id="email" name="email" required>
                        </div>
                        <div class="form-group">
                            <label for="subject">Subject</label>
                            <input type="text" id="subject" name="subject" required>
                        </div>
                        <div class="form-group">
                            <label for="message">Message</label>
                            <textarea id="message" name="message" required></textarea>
                        </div>
                        <button type="submit" class="btn">Send Message</button>
                    </form>
                </div>
                <div class="contact-info">
                    <h3>Get In Touch</h3>
                    <div class="contact-item">
                        <i class="fas fa-map-marker-alt"></i>
                        <div>
                            <h4>Location</h4>
                            <p>Bungoma, Kenya</p>
                        </div>
                    </div>
                    <div class="contact-item">
                        <i class="fas fa-envelope"></i>
                        <div>
                            <h4>Email</h4>
                            <p>mubwekalaban1@gmail.com</p>
                        </div>
                    </div>
                    <div class="contact-item">
                        <i class="fas fa-phone-alt"></i>
                        <div>
                            <h4>Phone</h4>
                            <p>+254799824145</p>
                        </div>
                    </div>
                    <div class="contact-item">
                        <i class="fas fa-mail-bulk"></i>
                        <div>
                            <h4>PO Box</h4>
                            <p>743-500200 Bungoma</p>
                        </div>
                    </div>
                    <div class="social-links">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-linkedin-in"></i></a>
                        <a href="#"><i class="fab fa-github"></i></a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <p>&copy; 2023 Laban Mubweka Wanupi. All Rights Reserved.</p>
            <p>Designed with <i class="fas fa-heart" style="color: #e74c3c;"></i> by Laban Mubweka Wanupi</p>
        </div>
    </footer>

    <!-- Back to Top Button -->
    <a href="#" class="back-to-top"><i class="fas fa-arrow-up"></i></a>

    <script>
        // Mobile menu toggle
        document.querySelector('.menu-toggle').addEventListener('click', function() {
            document.querySelector('.nav-links').classList.toggle('active');
        });

        // Dark mode toggle
        const themeToggle = document.getElementById('themeToggle');
        const body = document.body;
        const themeIcon = themeToggle.querySelector('i');

        // Check for saved theme preference or default to light mode
        const currentTheme = localStorage.getItem('theme') || 'light';
        if (currentTheme === 'dark') {
            body.classList.add('dark-mode');
            themeIcon.classList.replace('fa-moon', 'fa-sun');
        }

        themeToggle.addEventListener('click', function() {
            body.classList.toggle('dark-mode');
            
            if (body.classList.contains('dark-mode')) {
                themeIcon.classList.replace('fa-moon', 'fa-sun');
                localStorage.setItem('theme', 'dark');
            } else {
                themeIcon.classList.replace('fa-sun', 'fa-moon');
                localStorage.setItem('theme', 'light');
            }
        });

        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
                
                // Close mobile menu if open
                document.querySelector('.nav-links').classList.remove('active');
            });
        });

        // Form submission
        document.getElementById('contactForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            // Get form values
            const name = document.getElementById('name').value;
            const email = document.getElementById('email').value;
            const subject = document.getElementById('subject').value;
            const message = document.getElementById('message').value;
            
            // Here you would normally send the data to a server
            // For this example, we'll just show an alert
            alert(`Thank you for your message, ${name}! I'll get back to you soon.`);
            
            // Reset form
            this.reset();
        });

        // Newsletter form submission
        document.getElementById('newsletterForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const email = this.querySelector('input[type="email"]').value;
            
            // Here you would normally send the data to a server
            // For this example, we'll just show an alert
            alert(`Thank you for subscribing with email: ${email}!`);
            
            // Reset form
            this.reset();
        });

        // Header scroll effect
        window.addEventListener('scroll', function() {
            const header = document.querySelector('header');
            
            if (window.scrollY > 100) {
                header.style.boxShadow = '0 5px 15px rgba(0, 0, 0, 0.1)';
            } else {
                header.style.boxShadow = '0 2px 10px rgba(0, 0, 0, 0.1)';
            }
            
            // Back to top button
            const backToTop = document.querySelector('.back-to-top');
            if (window.scrollY > 500) {
                backToTop.classList.add('active');
            } else {
                backToTop.classList.remove('active');
            }
        });

        // Animate elements on scroll
        function animateOnScroll() {
            const elements = document.querySelectorAll('.skill-card, .portfolio-item, .about-text, .about-image, .service-card, .blog-card');
            
            elements.forEach(element => {
                const elementPosition = element.getBoundingClientRect().top;
                const windowHeight = window.innerHeight;
                
                if (elementPosition < windowHeight - 100) {
                    element.style.opacity = '1';
                    element.style.transform = 'translateY(0)';
                }
            });
            
            // Animate skill bars
            const skillBars = document.querySelectorAll('.skill-progress');
            skillBars.forEach(bar => {
                const barPosition = bar.getBoundingClientRect().top;
                const windowHeight = window.innerHeight;
                
                if (barPosition < windowHeight - 100) {
                    const skill = bar.getAttribute('data-skill');
                    bar.style.width = skill + '%';
                }
            });
        }

        // Set initial state for animated elements
        document.addEventListener('DOMContentLoaded', function() {
            const elements = document.querySelectorAll('.skill-card, .portfolio-item, .about-text, .about-image, .service-card, .blog-card');
            
            elements.forEach(element => {
                element.style.opacity = '0';
                element.style.transform = 'translateY(20px)';
                element.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
            });
            
            // Trigger animation on scroll
            window.addEventListener('scroll', animateOnScroll);
            
            // Initial check in case elements are already in view
            animateOnScroll();
            
            // Animate statistics
            const statNumbers = document.querySelectorAll('.stat-number');
            const speed = 200;
            
            statNumbers.forEach(stat => {
                const animate = () => {
                    const value = +stat.getAttribute('data-target');
                    const data = +stat.innerText;
                    const time = value / speed;
                    
                    if (data < value) {
                        stat.innerText = Math.ceil(data + time);
                        setTimeout(animate, 1);
                    } else {
                        stat.innerText = value;
                    }
                }
                
                // Start animation when statistics section is in view
                const observer = new IntersectionObserver((entries) => {
                    entries.forEach(entry => {
                        if (entry.isIntersecting) {
                            animate();
                            observer.unobserve(entry.target);
                        }
                    });
                });
                
                observer.observe(stat);
            });
        });

        // Portfolio filtering
        const portfolioFilters = document.querySelectorAll('.portfolio-filter');
        const portfolioItems = document.querySelectorAll('.portfolio-item');

        portfolioFilters.forEach(filter => {
            filter.addEventListener('click', function() {
                // Remove active class from all filters
                portfolioFilters.forEach(f => f.classList.remove('active'));
                // Add active class to clicked filter
                this.classList.add('active');
                
                const filterValue = this.getAttribute('data-filter');
                
                portfolioItems.forEach(item => {
                    if (filterValue === 'all' || item.getAttribute('data-category') === filterValue) {
                        item.style.display = 'block';
                        // Trigger animation
                        setTimeout(() => {
                            item.style.opacity = '1';
                            item.style.transform = 'scale(1)';
                        }, 10);
                    } else {
                        item.style.opacity = '0';
                        item.style.transform = 'scale(0.8)';
                        setTimeout(() => {
                            item.style.display = 'none';
                        }, 300);
                    }
                });
            });
        });

        // Testimonials slider
        const testimonialDots = document.querySelectorAll('.testimonial-dot');
        const testimonialItems = document.querySelectorAll('.testimonial-item');
        let currentTestimonial = 0;

        function showTestimonial(index) {
            testimonialItems.forEach(item => item.classList.remove('active'));
            testimonialDots.forEach(dot => dot.classList.remove('active'));
            
            testimonialItems[index].classList.add('active');
            testimonialDots[index].classList.add('active');
            currentTestimonial = index;
        }

        testimonialDots.forEach((dot, index) => {
            dot.addEventListener('click', () => showTestimonial(index));
        });

        // Auto-rotate testimonials
        setInterval(() => {
            const nextTestimonial = (currentTestimonial + 1) % testimonialItems.length;
            showTestimonial(nextTestimonial);
        }, 5000);

        // Back to top functionality
        document.querySelector('.back-to-top').addEventListener('click', function(e) {
            e.preventDefault();
            window.scrollTo({
                top: 0,
                behavior: 'smooth'
            });
        });
    </script>
</body>
</html>
