<!-- =============================================================================== 
🐦 Copyright (c) 2024 Ben Tran. All rights reserved.
✨ ::: PhoenixFlix Vercel App ::: ✨
=========================================================
Author: Ben Tran (https://github.com/PhoenixWeaver)
Email: ThePhoenixFlix@gmail.com
Website: https://phoenixflix.vercel.app
=============================================================================== -->

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ben Tran - Credentials & Certifications</title>

    <!-- SEO Meta Tags -->
    <meta name="description"
        content="Ben Tran - Professional Credentials & Certifications. Academic diplomas, professional certificates, and Microsoft Power Automate, Copilot Studio, and ServiceNow badges.">
    <meta name="keywords"
        content="Ben Tran, Credentials, Certifications, Power Automate, Copilot Studio, AI Agents, ServiceNow, Electrical Engineering, IT Certifications">
    <meta name="author" content="Ben Tran">

    <!-- Open Graph Meta Tags -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://bentran.vercel.app/credentials">
    <meta property="og:title" content="Ben Tran - Credentials & Certifications">
    <meta property="og:description"
        content="Professional credentials including academic diplomas, IT certificates, Power Automate, Copilot Studio, and ServiceNow badges.">
    <meta property="og:image" content="https://bentran.vercel.app/images/sky.jpg">

    <!-- Favicon -->
    <link rel="icon" type="image/jpeg" href="https://phoenixflix.vercel.app/images/PhoenixFlix.jpeg">

    <!-- Google Fonts -->
    <link
        href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=Orbitron:wght@400;500;700;900&display=swap"
        rel="stylesheet">

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary-gradient: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            --secondary-gradient: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            --accent-gradient: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
            --success-gradient: linear-gradient(135deg, #11998e 0%, #38ef7d 100%);
            --dark-bg: #0f0f23;
            --card-bg: rgba(255, 255, 255, 0.05);
            --card-border: rgba(255, 255, 255, 0.1);
            --text-primary: #ffffff;
            --text-secondary: #a0aec0;
            --text-accent: #4facfe;
            --shadow-glow: 0 8px 32px 0 rgba(102, 126, 234, 0.37);
            --badge-icon-size: 120px; /* Adjust the size of the badge icon */
            --badge-card-width: 250px; /* Adjust the size of the badge frame */
            --badge-card-padding: 18px;
           
        }

        html {
            overflow-x: hidden;
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: var(--dark-bg);
            color: var(--text-primary);
            line-height: 1.6;
            overflow-x: hidden;
            position: relative;
            width: 100%;
            max-width: 100vw;
        }

        /* Animated Background */
        body::before {
            content: '';
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background:
                radial-gradient(circle at 20% 50%, rgba(102, 126, 234, 0.15) 0%, transparent 50%),
                radial-gradient(circle at 80% 80%, rgba(118, 75, 162, 0.15) 0%, transparent 50%),
                radial-gradient(circle at 40% 20%, rgba(79, 172, 254, 0.15) 0%, transparent 50%);
            z-index: -1;
            animation: backgroundShift 15s ease infinite alternate;
        }

        @keyframes backgroundShift {
            0% {
                opacity: 1;
            }

            100% {
                opacity: 0.7;
            }
        }

        /* Floating particles */
        .particles {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            z-index: -1;
            pointer-events: none;
        }

        .particle {
            position: absolute;
            width: 4px;
            height: 4px;
            background: rgba(79, 172, 254, 0.6);
            border-radius: 50%;
            animation: float 20s infinite;
        }

        @keyframes float {

            0%,
            100% {
                transform: translateY(0) translateX(0) scale(1);
                opacity: 0;
            }

            10% {
                opacity: 1;
            }

            90% {
                opacity: 1;
            }

            100% {
                transform: translateY(-100vh) translateX(50px) scale(1.5);
                opacity: 0;
            }
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 40px 20px;
            width: 100%;
            box-sizing: border-box;
        }

        /* Header Section */
        .header {
            text-align: center;
            padding: 80px 20px 60px;
            position: relative;
            margin-bottom: 60px;
        }

        .header::before {
            content: '';
            position: absolute;
            top: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 250px;
            height: 5px;
            background: var(--primary-gradient);
            border-radius: 3px;
            box-shadow: 0 0 20px rgba(102, 126, 234, 0.6);
        }

        .page-title {
            font-family: 'Orbitron', sans-serif;
            font-size: 4rem;
            font-weight: 900;
            background: var(--primary-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: 20px;
            animation: fadeInDown 1s ease;
            letter-spacing: 2px;
        }

        .page-subtitle {
            font-size: 1.5rem;
            color: var(--text-accent);
            font-weight: 500;
            margin-bottom: 40px;
            animation: fadeInUp 1s ease 0.2s both;
        }

        /* Navigation Bar */
        .nav-bar {
            display: flex;
            justify-content: center;
            gap: 15px;
            flex-wrap: wrap;
            margin-bottom: 60px;
            animation: fadeInUp 1s ease 0.4s both;
        }

        .nav-btn {
            padding: 12px 28px;
            background: var(--card-bg);
            border: 2px solid var(--card-border);
            border-radius: 50px;
            color: var(--text-primary);
            text-decoration: none;
            font-weight: 600;
            font-size: 0.95rem;
            transition: all 0.3s ease;
            backdrop-filter: blur(10px);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .nav-btn:hover {
            transform: translateY(-3px);
            border-color: rgba(102, 126, 234, 0.6);
            box-shadow: var(--shadow-glow);
            background: rgba(102, 126, 234, 0.1);
        }

        .nav-btn.active {
            background: var(--primary-gradient);
            border-color: transparent;
            box-shadow: var(--shadow-glow);
        }

        /* Stats Grid */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 25px;
            margin-bottom: 60px;
            animation: fadeInUp 1s ease 0.6s both;
        }

        .stat-card {
            background: var(--card-bg);
            border: 2px solid var(--card-border);
            border-radius: 20px;
            padding: 30px;
            text-align: center;
            backdrop-filter: blur(10px);
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .stat-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(79, 172, 254, 0.1), transparent);
            transition: left 0.6s;
        }

        .stat-card:hover::before {
            left: 100%;
        }

        .stat-card:hover {
            transform: translateY(-8px);
            border-color: rgba(102, 126, 234, 0.5);
            box-shadow: var(--shadow-glow);
        }

        .stat-number {
            font-family: 'Orbitron', sans-serif;
            font-size: 3rem;
            font-weight: 700;
            background: var(--accent-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: 10px;
        }

        .stat-label {
            font-size: 1.1rem;
            color: var(--text-secondary);
            font-weight: 500;
        }

        /* Section Styles */
        .section {
            background: var(--card-bg);
            border: 2px solid var(--card-border);
            border-radius: 25px;
            padding: 50px;
            margin-bottom: 50px;
            backdrop-filter: blur(10px);
            animation: fadeInUp 1s ease;
            transition: all 0.3s ease;
        }

        .section:hover {
            border-color: rgba(102, 126, 234, 0.4);
            box-shadow: var(--shadow-glow);
        }

        .section-title {
            font-family: 'Orbitron', sans-serif;
            font-size: 2.5rem;
            font-weight: 700;
            background: var(--accent-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: 40px;
            position: relative;
            padding-bottom: 20px;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 80px;
            height: 4px;
            background: var(--accent-gradient);
            border-radius: 2px;
            box-shadow: 0 0 15px rgba(79, 172, 254, 0.6);
        }

        /* Diplomas Grid */
        .diplomas-grid {
            display: grid;
            grid-template-columns: repeat(3, minmax(0, 1fr));
            gap: 24px;
            margin-top: 30px;
        }

        .diploma-card {
            background: rgba(255, 255, 255, 0.03);
            border: 2px solid var(--card-border);
            border-radius: 14px;
            padding: 22px;
            transition: all 0.4s ease;
            position: relative;
            overflow: hidden;
            min-width: 0;
        }

        .diploma-card::before {
            content: '';
            position: absolute;
            top: -2px;
            left: -2px;
            right: -2px;
            bottom: -2px;
            background: var(--primary-gradient);
            border-radius: 20px;
            opacity: 0;
            transition: opacity 0.4s ease;
            z-index: -1;
        }

        .diploma-card:hover::before {
            opacity: 0.3;
        }

        .diploma-card:hover {
            transform: translateY(-10px) scale(1.02);
            border-color: transparent;
            box-shadow: 0 15px 40px rgba(102, 126, 234, 0.4);
        }

        .diploma-image {
            width: 100%;
            height: auto;
            border-radius: 15px;
            margin-bottom: 20px;
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.3);
            transition: all 0.3s ease;
        }

        .diploma-card:hover .diploma-image {
            box-shadow: 0 12px 35px rgba(102, 126, 234, 0.4);
        }

        .diploma-title {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--text-primary);
            margin-bottom: 10px;
        }

        .diploma-institution {
            font-size: 1.1rem;
            color: var(--text-accent);
            margin-bottom: 8px;
        }

        .diploma-year {
            font-size: 1rem;
            color: var(--text-secondary);
            font-family: 'Orbitron', monospace;
        }

        /* Certificates Grid */
        .certificates-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
            gap: 18px;
            margin-top: 30px;
        }

        .certificate-card {
            background: rgba(255, 255, 255, 0.03);
            border: 2px solid var(--card-border);
            border-radius: 14px;
            padding: 24px 18px;
            transition: all 0.3s ease;
            text-align: center;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 250px;
        }

        .certificate-card:hover {
            transform: translateY(-8px);
            border-color: rgba(118, 75, 162, 0.6);
            box-shadow: 0 12px 30px rgba(118, 75, 162, 0.3);
        }

        .certificate-icon {
            font-size: 3rem;
            line-height: 1;
            margin-bottom: 16px;
            filter: drop-shadow(0 4px 12px rgba(79, 172, 254, 0.4));
        }

        .certificate-title {
            font-size: 1.1rem;
            font-weight: 600;
            color: var(--text-primary);
            margin-bottom: 10px;
        }

        .certificate-card p {
            font-size: 0.9rem;
            margin-bottom: 16px !important;
        }

        .certificate-link {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            padding: 10px 18px;
            background: var(--secondary-gradient);
            color: var(--text-primary);
            text-decoration: none;
            border-radius: 50px;
            font-weight: 600;
            transition: all 0.3s ease;
            margin-top: 10px;
        }

        .certificate-card > .certificate-link:first-of-type {
            margin-top: auto;
        }

        .certificate-link:hover {
            transform: scale(1.05);
            box-shadow: 0 8px 20px rgba(240, 147, 251, 0.4);
        }

        /* ServiceNow Badges Grid */
        .badges-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(var(--badge-card-width), 1fr));
            gap: 20px;
            margin-top: 30px;
        }

        .badge-card {
            background: rgba(255, 255, 255, 0.03);
            border: 2px solid var(--card-border);
            border-radius: 20px;
            width: 100%;
            max-width: var(--badge-card-width);
            justify-self: center;
            padding: var(--badge-card-padding);
            transition: all 0.4s ease;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .badge-card::before {
            content: '';
            position: absolute;
            /* badge icon flex  */
            top: 50%;
            left: 50%;
            width: 0;
            height: 0;
            border-radius: 50%;
            background: radial-gradient(circle, rgba(79, 172, 254, 0.2), transparent);
            transform: translate(-50%, -50%);
            transition: width 0.4s, height 0.4s;
        }

        .badge-card:hover::before {
            width: 300px;
            height: 300px;
        }

        .badge-card:hover {
            transform: translateY(-10px) rotate(2deg);
            border-color: rgba(79, 172, 254, 0.6);
            box-shadow: 0 15px 35px rgba(79, 172, 254, 0.3);
        }

        .badge-image {
            width: var(--badge-icon-size);
            height: var(--badge-icon-size);
            margin: 0 auto 14px;
            border-radius: 50%;
            background: var(--success-gradient);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: calc(var(--badge-icon-size) * 0.4);
            box-shadow: 0 8px 25px rgba(17, 153, 142, 0.4);
            transition: all 0.3s ease;
        }

        .badge-logo {
            width: var(--badge-icon-size);
            height: var(--badge-icon-size);
            object-fit: contain;
            border-radius: 12px;
            border: 1px solid var(--card-border);
            transition: transform 0.3s ease;
        }

        .badge-logo:hover {
            transform: scale(1.08);
        }

        .badge-card:hover .badge-image {
            transform: scale(1.1) rotate(-5deg);
            box-shadow: 0 12px 35px rgba(17, 153, 142, 0.6);
        }

        .badge-title {
            font-size: 1.2rem;
            font-weight: 600;
            color: var(--text-primary);
            margin-bottom: 10px;
            line-height: 1.4;
        }

        .badge-date {
            font-size: 0.95rem;
            color: var(--text-secondary);
            font-family: 'Orbitron', monospace;
            margin-bottom: 15px;
        }

        .badge-link {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            color: var(--text-accent);
            text-decoration: none;
            font-size: 0.9rem;
            font-weight: 500;
            transition: all 0.3s ease;
        }

        .badge-link:hover {
            color: #00f2fe;
            transform: translateX(5px);
        }

        /* Fullstack Project Styles */
        .tech-tags {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
            margin-bottom: 25px;
        }

        .tech-tag {
            padding: 6px 14px;
            background: rgba(102, 126, 234, 0.1);
            border: 1px solid rgba(102, 126, 234, 0.3);
            border-radius: 20px;
            font-size: 0.85rem;
            color: var(--text-accent);
            font-family: 'Orbitron', sans-serif;
            transition: all 0.3s ease;
        }

        .tech-tag:hover {
            background: rgba(102, 126, 234, 0.2);
            border-color: var(--text-accent);
        }

        .project-actions {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
        }

        .project-logo {
            width: 120px;
            height: 120px;
            object-fit: cover;
            border-radius: 15px;
            margin-bottom: 25px;
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.3);
            transition: all 0.3s ease;
            border: 2px solid var(--card-border);
        }

        .diploma-card:hover .project-logo {
            transform: scale(1.05);
            border-color: var(--text-accent);
            box-shadow: 0 12px 35px rgba(102, 126, 234, 0.4);
        }

        /* Project cards (Fullstack + Technical Projects) */
        .diplomas-grid.project-grid {
            grid-template-columns: minmax(0, 1fr);
            max-width: none;
            margin: auto;
        }

        .project-card {
            display: flex;
            flex-wrap: wrap;
            align-items: flex-start;
            gap: 28px;
            min-width: 0;
        }

        .project-card--media {
            align-items: center;
        }

        .project-card__media {
            flex: 0 1 200px;
            min-width: 0;
            text-align: center;
        }

        .project-card__media .project-logo {
            width: 150px;
            height: 150px;
            margin-bottom: 0;
        }

        .project-card__body {
            flex: 1 1 320px;
            min-width: 0;
        }

        .project-card__body .diploma-title,
        .project-card__body .diploma-institution,
        .project-card__body p,
        .project-card__body li {
            overflow-wrap: anywhere;
        }

        .project-shots {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            margin-top: 18px;
        }

        .project-shot {
            height: 120px;
            width: auto;
            max-width: 100%;
            object-fit: cover;
            border-radius: 10px;
            border: 1px solid var(--card-border);
        }

        .project-shots--grid-2x2 {
            display: flex;
            flex-wrap: wrap;
            width: 100%;
            gap: 12px;
        }

        .project-shots--grid-2x2 .project-shot {
            flex: 0 1 calc(25% - 9px);
            min-width: 220px;
            height: auto;
            aspect-ratio: 16 / 10;
            object-fit: contain;
            background: rgba(10, 12, 28, 0.75);
            transition: transform 0.25s ease, border-color 0.25s ease, box-shadow 0.25s ease;
        }

        .project-shots--grid-2x2 .project-shot:hover {
            transform: translateY(-3px);
            border-color: var(--text-accent);
            box-shadow: 0 8px 24px rgba(79, 172, 254, 0.25);
        }

        /* Animations */
        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-40px);
            }

            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(40px);
            }

            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .container {
                padding: 30px 15px;
            }

            .page-title {
                font-size: 2.5rem;
            }

            .page-subtitle {
                font-size: 1.2rem;
            }

            .section {
                padding: 30px 20px;
            }

            .section-title {
                font-size: 2rem;
            }

            .diplomas-grid,
            .badges-grid {
                grid-template-columns: 1fr;
                gap: 25px;
            }

            .certificates-grid {
                grid-template-columns: repeat(2, minmax(0, 1fr));
                gap: 15px;
            }

            .stats-grid {
                grid-template-columns: repeat(2, 1fr);
                gap: 15px;
            }

            .stat-number {
                font-size: 2.5rem;
            }

            .nav-bar {
                gap: 10px;
            }

            .nav-btn {
                padding: 10px 20px;
                font-size: 0.85rem;
            }

            .project-card {
                flex-direction: column;
                align-items: stretch;
                gap: 16px;
            }

            .project-card__media,
            .project-card__body {
                flex: 1 1 auto;
                width: 100%;
                min-width: 0;
            }

            .project-card__media .project-logo {
                width: 110px;
                height: 110px;
                margin-bottom: 0;
            }

            .project-card__body .diploma-title {
                font-size: 1.2rem;
                line-height: 1.35;
            }

            .project-card__body .diploma-institution {
                font-size: 0.95rem;
                line-height: 1.45;
            }

            .project-card__body p,
            .project-card__body li {
                font-size: 0.92rem;
            }

            .project-card__body ul {
                padding-left: 18px;
            }

            .tech-tag {
                font-size: 0.8rem;
                padding: 5px 12px;
            }

            .project-shot {
                height: 96px;
            }

            .project-actions {
                gap: 10px;
            }

            .project-actions .certificate-link {
                padding: 8px 14px;
                font-size: 0.85rem;
            }
        }

        @media (max-width: 480px) {
            .container {
                padding: 20px 10px;
            }

            .page-title {
                font-size: 2rem;
            }

            .page-subtitle {
                font-size: 1rem;
            }

            .section {
                padding: 20px 15px;
            }

            .section-title {
                font-size: 1.6rem;
            }

            .stats-grid {
                grid-template-columns: 1fr;
            }

            .certificates-grid {
                grid-template-columns: 1fr;
                gap: 15px;
            }

            .stat-number {
                font-size: 2rem;
            }
        }
    </style>
</head>

<body>
    <!-- Floating Particles -->
    <div class="particles" id="particles"></div>

    <div class="container">
        <!-- Header -->
        <header class="header">
            <h1 class="page-title">CREDENTIALS & CERTIFICATIONS</h1>
            <p class="page-subtitle">Academic Excellence | Professional Development | Continuous Learning</p>
        </header>

        <!-- Navigation nav bar  -->
        <nav class="nav-bar">
            <a href="index.html" class="nav-btn">🏠 Home</a>
            <!-- <a href="EAN.html" class="nav-btn">✈️ Engineer Network CV</a> -->
            <!-- <a href="Resumes/BenBinhTran_CV_EAN.html" class="nav-btn">📄 Print-ready EN CV</a> -->
            <!-- <a href="PE.html" class="nav-btn">⚙️ P&E Agent CV</a>
            <a href="TSE.html" class="nav-btn">💼 Tech Support CV</a>
            <a href="ECEN.html" class="nav-btn">📡 RF Engineer CV</a>
            <a href="CSS.html" class="nav-btn">🎯 Customer Service CV</a> -->
            <a href="RSC.html" class="nav-btn">📶 Radar Signal CV</a>
            <a href="ASPE.html" class="nav-btn">🤖 AI Solutions CV</a>
            <a href="TEFL.html" class="nav-btn">🌍 TEFL Teacher CV</a>
            <a href="credentials.html" class="nav-btn active">🏆 Credentials</a>
        </nav>

        <!-- Statistics -->
        <div class="stats-grid">
            <div class="stat-card">
                <div class="stat-number">2</div>
                <div class="stat-label">Academic Degrees</div>
            </div>
            <div class="stat-card">
                <div class="stat-number">5</div>
                <div class="stat-label">Technical Projects</div>
            </div>
            <div class="stat-card">
                <div class="stat-number">18</div>
                <div class="stat-label">ServiceNow Badges</div>
            </div>
            <div class="stat-card">
                <div class="stat-number">50</div>
                <div class="stat-label">Automation &amp; AI Agent Badges</div>
            </div>
            <div class="stat-card">
                <div class="stat-number">9</div>
                <div class="stat-label">IT Certifications</div>
            </div>
            <!-- <div class="stat-card">
                <div class="stat-number">2026</div>
                <div class="stat-label">Latest Achievement</div>
            </div> -->
            <div class="stat-card">
                <div class="stat-number">5</div>
                <div class="stat-label">Awards & Honors</div>
            </div>
        </div>

        <!-- Academic Diplomas Section -->
        <section class="section">
            <h2 class="section-title">🎓 Academic Diplomas</h2>
            <div class="diplomas-grid">
                <div class="diploma-card">
                    <img src="Certificates/BenTran_MSEE_eDiploma.png" alt="Master's Degree in Electrical Engineering"
                        class="diploma-image">
                    <h3 class="diploma-title">Master of Science</h3>
                    <p class="diploma-institution">Electrical Engineering</p>
                    <p class="diploma-institution">University of Arkansas</p>
                    <p class="diploma-year">2008 - 2010</p>
                </div>
                <div class="diploma-card">
                    <img src="Certificates/BenTran_BSEE_eDiploma.png"
                        alt="Bachelor's Degree in Electrical Engineering and Mathematics" class="diploma-image">
                    <h3 class="diploma-title">Bachelor of Science</h3>
                    <p class="diploma-institution">Electrical Engineering & Mathematics</p>
                    <p class="diploma-institution">University of Arkansas</p>
                    <p class="diploma-year">2004 - 2008</p>
                </div>
            </div>
        </section>

        <!-- Professional Certificates Section -->
        <section class="section">
            <h2 class="section-title">📜 Professional Certificates</h2>
            <div class="certificates-grid">
                <div class="certificate-card">
                    <div class="certificate-icon">💻</div>
                    <h3 class="certificate-title">IT Helpdesk Certificates</h3>
                    <p style="color: var(--text-secondary); margin-bottom: 20px;">Comprehensive IT support and
                        troubleshooting training</p>
                    <a href="Certificates/BenTran_IThelpdeskCertificates.pdf" target="_blank" class="certificate-link">
                        <svg width="20" height="20" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                                d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z">
                            </path>
                        </svg>
                        View Certificate
                    </a>
                </div>
                <div class="certificate-card">
                    <div class="certificate-icon">📧</div>
                    <h3 class="certificate-title">Klaviyo Email Marketing</h3>
                    <p style="color: var(--text-secondary); margin-bottom: 20px;">Email marketing and automation
                        platform certification</p>
                    <a href="https://credential.klaviyo.com/56bbd7a5-a264-4aea-80f2-efa6919b0ecc#acc.I2jnQXG6"
                        target="_blank" class="certificate-link">
                        <svg width="20" height="20" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                                d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14">
                            </path>
                        </svg>
                        View Certificate
                    </a>
                </div>
                <div class="certificate-card">
                    <div class="certificate-icon">🌏</div>
                    <h3 class="certificate-title">TEFL Certificate</h3>
                    <p style="color: var(--text-secondary); margin-bottom: 20px;">Teaching English as a Foreign Language
                        &mdash; internationally recognized certification</p>
                    <a href="Certificates/TR1758107923-certificate.pdf" target="_blank" class="certificate-link"
                        style="margin-right: 10px;">
                        <svg width="20" height="20" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                                d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z">
                            </path>
                        </svg>
                        Certificate
                    </a>
                    <a href="Certificates/TR1758107923-transcript.pdf" target="_blank" class="certificate-link"
                        style="background: var(--accent-gradient);">
                        <svg width="20" height="20" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                                d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z">
                            </path>
                        </svg>
                        Transcript
                    </a>
                </div>
                <div class="certificate-card">
                    <div class="certificate-icon">⚡</div>
                    <h3 class="certificate-title">Microsoft Automate Agent in a Day</h3>
                    <p style="color: var(--text-secondary); margin-bottom: 20px;">Microsoft Power Automate and AI agent workflow automation — delivered by Premier Group Pte Ltd</p>
                    <a href="Certificates/Ben Binh Tran-Automate Agent in a Day.pdf" target="_blank" class="certificate-link">
                        <svg width="20" height="20" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                                d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z">
                            </path>
                        </svg>
                        View Certificate
                    </a>
                </div>

                <div class="certificate-card">
                    <div class="certificate-icon">⚙️</div>
                    <h3 class="certificate-title">Microsoft Automation in a Day</h3>
                    <p style="color: var(--text-secondary); margin-bottom: 20px;">Microsoft Power Automate workflow and process automation — delivered by Premier Group Pte Ltd</p>
                    <a href="Certificates/Ben Binh Tran-Automation in a Day.pdf" target="_blank" class="certificate-link">
                        <svg width="20" height="20" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                                d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z">
                            </path>
                        </svg>
                        View Certificate
                    </a>
                </div>

                <div class="certificate-card">
                    <div class="certificate-icon">🤖</div>
                    <h3 class="certificate-title">Microsoft Agent in a Day</h3>
                    <p style="color: var(--text-secondary); margin-bottom: 20px;">Microsoft Copilot Studio AI agent design &mdash; delivered by iLink Systems Inc<!-- (Nov 23, 2026) --></p>
                    <a href="Certificates/Ben Binh Tran-Agent in a Day.pdf" target="_blank" class="certificate-link">
                        <svg width="20" height="20" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                                d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z">
                            </path>
                        </svg>
                        View Certificate
                    </a>
                </div>

                <div class="certificate-card">
                    <div class="certificate-icon">💬</div>
                    <h3 class="certificate-title">Microsoft Chat with Your Data in a Day</h3>
                    <p style="color: var(--text-secondary); margin-bottom: 20px;">Enterprise data grounding &amp; conversational AI &mdash; delivered by Koenig Solutions Limited<!-- (Nov 20, 2026) --></p>
                    <a href="Certificates/Ben Binh Tran-Chat with Your Data in a Day.pdf" target="_blank" class="certificate-link">
                        <svg width="20" height="20" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                                d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z">
                            </path>
                        </svg>
                        View Certificate
                    </a>
                </div>

                <div class="certificate-card">
                    <div class="certificate-icon">📊</div>
                    <h3 class="certificate-title">Microsoft Dashboard in a Day</h3>
                    <p style="color: var(--text-secondary); margin-bottom: 20px;">Power BI data modeling &amp; interactive dashboarding &mdash; delivered by Koenig Solutions Limited<!-- (Nov 13, 2026) --></p>
                    <a href="Certificates/Ben Binh Tran-Dashboard in a Day.pdf" target="_blank" class="certificate-link">
                        <svg width="20" height="20" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                                d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z">
                            </path>
                        </svg>
                        View Certificate
                    </a>
                </div>

                <div class="certificate-card">
                    <div class="certificate-icon">📱</div>
                    <h3 class="certificate-title">Microsoft App in a Day</h3>
                    <p style="color: var(--text-secondary); margin-bottom: 20px;">Power Apps low-code app development &amp; Dataverse integration &mdash; delivered by Koenig Solutions Limited<!-- (Nov 30, 2026) --></p>
                    <a href="Certificates/Ben Binh Tran-App in a Day.pdf" target="_blank" class="certificate-link">
                        <svg width="20" height="20" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                                d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z">
                            </path>
                        </svg>
                        View Certificate
                    </a>
                </div>
            </div>
        </section>


        <!-- Awards & Honors Section -->
        <section class="section">
            <h2 class="section-title">🏆 Awards & Honors</h2>
            <div class="diplomas-grid">
                <div class="diploma-card">
                    <img src="Awards/Arkansas Traveller - Arkansas State Gov - Ambassador of Good Will.jpg"
                        alt="Arkansas Traveller - Ambassador of Good Will" class="diploma-image">
                    <h3 class="diploma-title">Ambassador of Good Will</h3>
                    <p class="diploma-institution">Arkansas Traveller</p>
                    <p class="diploma-institution">Arkansas State Governor</p>
                    <p class="diploma-year">Prestigious State Honor</p>
                </div>
                <div class="diploma-card">
                    <img src="Awards/URSI-IEEE Award.jpg" alt="URSI Travel Fellowship Grant Award"
                        class="diploma-image">
                    <h3 class="diploma-title">Travel Fellowship Grant Award</h3>
                    <p class="diploma-institution">International Union of Radio Science (URSI)</p>
                    <p class="diploma-year">IEEE Research Fellowship</p>
                </div>
                <div class="diploma-card">
                    <img src="Awards/MTTs-IEEE.jpg" alt="MTT-S IEEE Recognition" class="diploma-image">
                    <h3 class="diploma-title">MTT-S IEEE Recognition</h3>
                    <p class="diploma-institution">Microwave Theory and Techniques Society</p>
                    <p class="diploma-year">IEEE Professional Achievement</p>
                </div>
                <div class="diploma-card">
                    <img src="Awards/Fellowship-University of Arkansas Award.jpg"
                        alt="University of Arkansas Fellowship Award" class="diploma-image">
                    <h3 class="diploma-title">Graduate Fellowship Award</h3>
                    <p class="diploma-institution">University of Arkansas</p>
                    <p class="diploma-year">Academic Excellence Recognition</p>
                </div>
                <div class="diploma-card">
                    <img src="Awards/EE-University of Arkansas Award.jpg" alt="Electrical Engineering Department Award"
                        class="diploma-image">
                    <h3 class="diploma-title">Electrical Engineering Award</h3>
                    <p class="diploma-institution">Department of Electrical Engineering</p>
                    <p class="diploma-institution">University of Arkansas</p>
                    <p class="diploma-year">Outstanding Achievement</p>
                </div>
            </div>
        </section>

        <!-- Fullstack Development Section -->
        <section class="section">
            <h2 class="section-title">💻 Fullstack Development</h2>
            <div class="diplomas-grid project-grid">
                <div class="diploma-card project-card project-card--media">
                    <div class="project-card__media">
                        <img src="https://phoenixflix.vercel.app/images/PhoenixFlix.jpeg" alt="PhoenixFlix Fullstack Demo"
                            class="project-logo">
                    </div>
                    <div class="project-card__body">
                        <h3 class="diploma-title">PhoenixFlix V17</h3>
                        <p class="diploma-institution">Self-Study Project | Multi-Purpose Streaming & Financial Platform</p>
                        <p style="color: var(--text-secondary); margin-top: 15px; margin-bottom: 20px;">
                            A production-ready fullstack ecosystem demonstrating mastery of Go, PostgreSQL, and modern security patterns. 
                            Features dual-database architecture with automatic failover, WebAuthn/Passkey authentication, 
                            and real-time financial market data concurrency.
                        </p>
                        <div class="tech-tags">
                            <span class="tech-tag">Go / Gin</span>
                            <span class="tech-tag">PostgreSQL</span>
                            <span class="tech-tag">WebAuthn</span>
                            <span class="tech-tag">Vanilla JS</span>
                        </div>
                        <div class="project-actions">
                            <a href="https://phoenixflix.vercel.app/" target="_blank" class="certificate-link">
                                <svg width="20" height="20" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                                        d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14">
                                    </path>
                                </svg>
                                Live App
                            </a>
                            <a href="https://phoenixflix.vercel.app/\WordPressDemo" target="_blank" class="certificate-link"
                                style="background: var(--accent-gradient);">
                                <svg width="20" height="20" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                                        d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z">
                                    </path>
                                </svg>
                                \WordPressDemo
                            </a>
                            <a href="https://github.com/PhoenixWeaver/BTPW_thephoenixflix" target="_blank" class="certificate-link"
                                style="background: var(--primary-gradient);">
                                <svg width="20" height="20" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                                        d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"></path>
                                </svg>
                                GitHub Repo
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- AI Agent Project Section -->
        <section class="section">
            <h2 class="section-title">🤖 AI Agent Project</h2>
            <div class="diplomas-grid project-grid">
                <div class="diploma-card project-card">
                    <div class="project-card__body">
                        <h3 class="diploma-title">AI Customer Support Agent &mdash; Contoso Coffee</h3>
                        <p class="diploma-institution">Microsoft Copilot Studio &nbsp;|&nbsp; Dataverse &nbsp;|&nbsp; Power Automate &nbsp;|&nbsp; Outlook</p>
                        <p style="color: var(--text-secondary); margin-top: 12px; margin-bottom: 18px; line-height: 1.7;">
                            Copilot Studio support agent for a coffee-machine retailer. It identifies intent, collects
                            caller name, model, and order number, then routes to order or product-support subagents that
                            answer from approved support content. An autonomous Outlook trigger reads incoming order
                            enquiries, retrieves the matching Dataverse record, and emails a personalised order-status
                            reply &mdash; no chat session required.
                        </p>
                        <div class="tech-tags">
                            <span class="tech-tag">Copilot Studio</span>
                            <span class="tech-tag">Generative AI</span>
                            <span class="tech-tag">Dataverse</span>
                            <span class="tech-tag">Power Automate</span>
                            <span class="tech-tag">Office 365 Outlook</span>
                            <span class="tech-tag">Autonomous Triggers</span>
                        </div>
                        <div class="project-shots">
                            <img src="images/AI_Auto_CS_Agent_Overview.png"
                                alt="Copilot Studio agent configuration and instructions" class="project-shot"
                                loading="lazy">
                            <img src="images/AI_Auto_CS_Agent_OrderStatusResponse.png"
                                alt="Agent returning order status from Dataverse" class="project-shot" loading="lazy">
                            <img src="images/AI_Auto_CS_Agent_AutomatedEmailReply.png"
                                alt="Automated order-status email reply in Outlook" class="project-shot"
                                loading="lazy">
                        </div>
                        <div class="project-actions" style="margin-top: 15px;">
                            <a href="https://github.com/PhoenixWeaver/BT-utility-tools-demo/blob/main/README_AutoCS_Agent.md"
                                target="_blank" rel="noopener noreferrer" class="certificate-link"
                                style="background: var(--card-bg); border: 2px solid var(--card-border);">&#128196;
                                Project overview</a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Technical Projects Section -->
        <section class="section">
            <h2 class="section-title">⚙️ Technical Projects</h2>
            <p style="color: var(--text-secondary); margin-bottom: 30px;">Real-time data engineering, workflow automation, and operational tools &mdash; each built to solve real-world problems.</p>
            <div class="diplomas-grid project-grid">

                <div class="diploma-card project-card">
                    <div class="project-card__body">
                        <h3 class="diploma-title">PhoenixFlix Taxi &mdash; Microsoft Fabric Real-Time Intelligence</h3>
                        <p class="diploma-institution">Microsoft Fabric RTI &nbsp;|&nbsp; Eventstream &nbsp;|&nbsp; Eventhouse / KQL &nbsp;|&nbsp; Fabric Activator &nbsp;|&nbsp; Power BI &mdash; Nov 2026</p>
                        <p style="color: var(--text-secondary); margin-top: 12px; margin-bottom: 18px; line-height: 1.7;">
                            End-to-end Microsoft Fabric Real-Time Intelligence solution (<code>PhoenixFlix_RealTime_Intel</code>) engineered on a free Fabric Trial (<code>FTL4</code>) capacity with zero external cloud spend. Processes live NYC Yellow Taxi streaming telemetry across a Bronze&ndash;Silver&ndash;Gold Medallion architecture (~120,000 rolling hourly trips), powers a live geospatial Real-Time Dashboard, exposes zero-copy Lakehouse tables via OneLake shortcuts, and implements an automated detect-to-notify workflow via Fabric Activator and Microsoft Teams.
                        </p>
                        <div class="tech-tags">
                            <span class="tech-tag">Microsoft Fabric</span>
                            <span class="tech-tag">Real-Time Intelligence</span>
                            <span class="tech-tag">Eventstream</span>
                            <span class="tech-tag">Eventhouse / KQL</span>
                            <span class="tech-tag">Fabric Activator</span>
                            <span class="tech-tag">Microsoft Teams</span>
                            <span class="tech-tag">Power BI</span>
                            <span class="tech-tag">OneLake Shortcuts</span>
                            <span class="tech-tag">Cloud FinOps</span>
                        </div>
                        <ul style="color: var(--text-secondary); margin-top: 18px; padding-left: 20px; line-height: 1.8; font-size: 0.95rem;">
                            <li><strong>Observe (Real-Time Command Center):</strong> Live dashboard tracking ~120k rolling hourly trips, 5-minute throughput buckets, vendor split (~70% vs. 30%), conditional fare anomaly highlighting, and WGS84 (<code>EPSG:4326</code>) pickup mapping across 20 NYC taxi zones.</li>
                            <li><strong>Detect &amp; Act (Event-Driven Alerting):</strong> Fabric Activator evaluates streaming KQL events against selective business thresholds (<code>trip_distance &gt; 20</code> miles, <code>total_amount &gt; $100</code>) and delivers context-rich cards to Microsoft Teams &mdash; eliminating an initial ~90,143-activation alert storm.</li>
                            <li><strong>Zero-Copy Lakehouse &amp; Medallion:</strong> Transactional KQL Update Policies and asynchronous Gold Materialized Views in <code>eh_PhoenixFlix_RTI</code>, with 3 Medallion tables exposed to <code>lh_PhoenixFlix_TaxiAnalytics</code> via internal OneLake shortcuts.</li>
                            <li><strong>Operate (Cloud FinOps Recovery):</strong> Resolved a live 116.74% capacity overload using Fabric Capacity Metrics Timepoint Detail forensics, surgical workload triage, and 24-hour carryforward burndown monitoring with zero data loss.</li>
                        </ul>
                        <div class="project-shots project-shots--grid-2x2">
                            <img src="https://phoenixflix.vercel.app/images/RTI_Demo5_LiveActivityByZone.png"
                                alt="Real-Time Operational Command Center" class="project-shot" loading="lazy">
                            <img src="https://phoenixflix.vercel.app/images/RTI_Demo4_Alert_Activators.png"
                                alt="Event-Driven Rule Evaluation in Fabric Activator" class="project-shot" loading="lazy">
                            <img src="https://phoenixflix.vercel.app/images/RTI_Demo4_HiValue_Notifications.png"
                                alt="Automated End-User Notification in Microsoft Teams" class="project-shot" loading="lazy">
                            <img src="https://phoenixflix.vercel.app/images/RTI_CaseStudy_LimitedCapacityWorkbench.png"
                                alt="FinOps Capacity Recovery &amp; Burndown Telemetry" class="project-shot" loading="lazy">
                        </div>
                        <div class="project-actions" style="margin-top: 15px;">
                            <a href="https://phoenixflix.vercel.app/RealTimeIntel.html" target="_blank"
                                rel="noopener noreferrer" class="certificate-link"
                                style="background: var(--card-bg); border: 2px solid var(--card-border);">&#128196;
                                Online README</a>
                        </div>
                    </div>
                </div>

                <div class="diploma-card project-card">
                    <div class="project-card__body">
                        <h3 class="diploma-title">Order Automation System</h3>
                        <p class="diploma-institution">Logistics Supplies Management Prototype &mdash; Jun 2026</p>
                        <p style="color: var(--text-secondary); margin-top: 12px; margin-bottom: 18px; line-height: 1.7;">Standalone web prototype automating logistics supplies ordering: parses structured text, enforces category/item limits, prevents duplicate pending orders, and generates audit-ready histories and approvals. End-to-end build: parsing and allocation algorithms, REST API (Node/Express), frontend UI (HTML/CSS/JS).</p>
                        <div class="tech-tags">
                            <span class="tech-tag">Node / Express</span>
                            <span class="tech-tag">HTML / CSS / JS</span>
                            <span class="tech-tag">REST API</span>
                            <span class="tech-tag">Logistics Ops</span>
                        </div>
                        <div class="project-actions" style="margin-top: 15px;">
                            <a href="https://phoenixflix.vercel.app/orders.html" target="_blank" class="certificate-link">🔗 View Demo</a>
                            <a href="https://github.com/PhoenixWeaver/BT-utility-tools-demo/blob/main/README_orders.md" target="_blank" class="certificate-link" style="background: var(--card-bg); border: 2px solid var(--card-border);">📄 README</a>
                        </div>
                    </div>
                </div>

                <div class="diploma-card project-card">
                    <div class="project-card__body">
                        <h3 class="diploma-title">Unified Logistics Workflow &mdash; Bulk Booking Suite</h3>
                        <p class="diploma-institution">PhoenixExp Logistics Tools &mdash; Jun 2026</p>
                        <p style="color: var(--text-secondary); margin-top: 12px; margin-bottom: 18px; line-height: 1.7;">Integrated 4-tool suite running entirely in the browser: <strong>Book Space Checker</strong> (CED parsing, weight/dim thresholds), <strong>Booking Generator</strong> (dual CED+eOPS input, editable HTML email for Ramp team), <strong>Note to Driver</strong> (auto-filled pickup note with multi-AWB support), and <strong>Bulk Shipment Request</strong> (VN Credit team approval email for shipments &ge;300 kg not on whitelist). All outputs independently copyable into Outlook.</p>
                        <div class="tech-tags">
                            <span class="tech-tag">Vanilla JS</span>
                            <span class="tech-tag">HTML / CSS</span>
                            <span class="tech-tag">Regex Parsing</span>
                            <span class="tech-tag">Unit Conversion</span>
                            <span class="tech-tag">Freight Logic</span>
                        </div>
                        <div class="project-actions" style="margin-top: 15px;">
                            <a href="https://phoenixflix.vercel.app/bulkbooking.html" target="_blank" class="certificate-link">&#128279; Live Demo</a>
                            <a href="https://github.com/PhoenixWeaver/BT-utility-tools-demo/blob/main/README_bulkbooking.md" target="_blank" class="certificate-link" style="background: var(--card-bg); border: 2px solid var(--card-border);">&#128196; README</a>
                        </div>
                    </div>
                </div>

                <div class="diploma-card project-card">
                    <div class="project-card__body">
                        <h3 class="diploma-title">Case Library & Templates Organizer</h3>
                        <p class="diploma-institution">Customer Service & Logistics Ops Tool &mdash; Jul 2026</p>
                        <p style="color: var(--text-secondary); margin-top: 12px; margin-bottom: 18px; line-height: 1.7;">A self-contained web tool for managing customer service scenarios. It provides a centralized, instantly searchable repository for bilingual email templates and internal notes, with features for live editing, adding new templates, and saving customizations locally. Built to standardize communication and increase agent efficiency.</p>
                        <div class="tech-tags">
                            <span class="tech-tag">Vanilla JS</span>
                            <span class="tech-tag">HTML / CSS</span>
                            <span class="tech-tag">localStorage</span>
                            <span class="tech-tag">Customer Service</span>
                        </div>
                        <div class="project-actions" style="margin-top: 15px;">
                            <a href="https://phoenixflix.vercel.app/caselibrary.html" target="_blank" class="certificate-link">🔗 View Demo</a>
                            <a href="https://github.com/PhoenixWeaver/BT-utility-tools-demo/blob/main/README_CaseLibrary.md" target="_blank" class="certificate-link" style="background: var(--card-bg); border: 2px solid var(--card-border);">📄 README</a>
                        </div>
                    </div>
                </div>

                <div class="diploma-card project-card">
                    <div class="project-card__body">
                        <h3 class="diploma-title">Customer Experience Request Management Automation Platform</h3>
                        <p class="diploma-institution">Power Automate &nbsp;|&nbsp; Power Apps &nbsp;|&nbsp; Microsoft Lists &nbsp;|&nbsp; Outlook &nbsp;|&nbsp; Microsoft 365 &mdash; Jun 2026</p>
                        <p style="color: var(--text-secondary); margin-top: 12px; margin-bottom: 18px; line-height: 1.7;">Designed and implemented a comprehensive case management and workflow automation solution to streamline customer service operations across multiple request types, countries, languages, and processing teams. Automated request intake, case classification, workload assignment, status tracking, and stakeholder communications &mdash; significantly reducing manual effort and improving operational visibility.</p>
                        <div class="tech-tags">
                            <span class="tech-tag">Power Automate</span>
                            <span class="tech-tag">Power Apps</span>
                            <span class="tech-tag">Microsoft Lists</span>
                            <span class="tech-tag">SharePoint</span>
                            <span class="tech-tag">O365 Outlook</span>
                            <span class="tech-tag">JSON / Arrays</span>
                            <span class="tech-tag">Multilingual (EN/VN)</span>
                        </div>
                        <ul style="color: var(--text-secondary); margin-top: 18px; padding-left: 20px; line-height: 1.8; font-size: 0.95rem;">
                            <li>Multi-scenario workflow engine for AWB Label Requests, Unwanted/Unreached Shipments, Clearance Requests, and other operational exceptions.</li>
                            <li>Dynamic routing logic using Switch and Condition controls to assign cases by request type, language, and business rules.</li>
                            <li>Centralized tracking via Microsoft Lists: case ownership, status, SLA progress, follow-up, and completion outcomes.</li>
                            <li>Shared mailbox integration for automated standardized customer and internal notifications.</li>
                            <li>AWB Consolidation Flow: reads SharePoint rows, groups AWBs per recipient, sends one consolidated HTML email &mdash; eliminating manual consolidation.</li>
                        </ul>
                        <div class="project-shots project-shots--grid-2x2">
                            <img src="images/Automate_multiFlows.png" alt="Multi-flow automation" class="project-shot" loading="lazy">
                            <img src="images/Automate_multiCases.png" alt="Multi-case routing" class="project-shot" loading="lazy">
                            <img src="images/Automate_multiAgents.png" alt="Multi-agent flows" class="project-shot" loading="lazy">
                            <img src="images/Automate_AIBuilder_InvoiceEmail.png" alt="AI Builder invoice email" class="project-shot" loading="lazy">
                        </div>
                        <div class="project-actions" style="margin-top: 15px;">
                            <a href="https://github.com/PhoenixWeaver/BT-utility-tools-demo/blob/main/README_AutomateFlows.md" target="_blank" class="certificate-link" style="background: var(--card-bg); border: 2px solid var(--card-border);">&#128196; README</a>
                        </div>
                    </div>
                </div>

            </div>
        </section>

<!-- Power Automate and Copilot Studio Badges Section -->
        <section class="section">
            <h2 class="section-title">⚡ Automation &amp; Copilot Studio Badges</h2>
            <p style="text-align: center; margin-bottom: 30px; font-size: 1.1rem; color: var(--text-secondary);">
                🔗 <strong>View all badges:</strong>
                <a href="https://learn.microsoft.com/en-gb/users/bentran/achievements"
                    target="_blank" style="color: var(--text-accent); font-weight: 600; text-decoration: underline;">
                    Microsoft Learn Profile
                </a>
            </p>
            <div style="display: flex; justify-content: center; gap: 20px; flex-wrap: wrap; margin-bottom: 30px;">
                <img src="images/Automate_Badge1.png" alt="Power Automate Badge 1" class="badge-logo">
                <img src="images/Automate_Badge2.png" alt="Power Automate Badge 2" class="badge-logo">
            </div>
            <div class="badges-grid">
                <div class="badge-card"><div class="badge-image">🤖</div><h3 class="badge-title">Agent in a Day - Workshop (Delivered by iLink Systems Inc)</h3><p class="badge-date">Completed: 23/11/2026</p><a href="Certificates/Ben Binh Tran-Agent in a Day.pdf" target="_blank" class="badge-link">View Certificate →</a></div>
                <div class="badge-card"><div class="badge-image">💬</div><h3 class="badge-title">Chat with Your Data in a Day - Workshop (Delivered by Koenig Solutions Limited)</h3><p class="badge-date">Completed: 20/11/2026</p><a href="Certificates/Ben Binh Tran-Chat with Your Data in a Day.pdf" target="_blank" class="badge-link">View Certificate →</a></div>
                <div class="badge-card"><div class="badge-image">📊</div><h3 class="badge-title">Dashboard in a Day - Workshop (Delivered by Koenig Solutions Limited)</h3><p class="badge-date">Completed: 13/11/2026</p><a href="Certificates/Ben Binh Tran-Dashboard in a Day.pdf" target="_blank" class="badge-link">View Certificate →</a></div>
                <div class="badge-card"><div class="badge-image">📊</div><h3 class="badge-title">Access and prepare data for Power BI Desktop - Online workshop</h3><p class="badge-date">Completed: 11/11/2026</p><a href="https://learn.microsoft.com/en-us/training/modules/access-prepare-power-bi/" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">📈</div><h3 class="badge-title">Introduction and prerequisites for Power BI – Online workshop</h3><p class="badge-date">Completed: 11/11/2026</p><a href="https://learn.microsoft.com/en-us/training/modules/intro-power-bi/" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">⚖️</div><h3 class="badge-title">Design a responsible AI strategy for agents in Microsoft Copilot Studio</h3><p class="badge-date">Completed: 11/11/2026 · Module assessment passed</p><a href="https://learn.microsoft.com/api/achievements/share/en-us/BenTran/P6PRD9Q4?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">🛡️</div><h3 class="badge-title">Design a governance and security strategy for agents in Microsoft Copilot Studio</h3><p class="badge-date">Completed: 11/11/2026 · Module assessment passed</p><a href="https://learn.microsoft.com/api/achievements/share/en-us/BenTran/QLQF2MAE?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">🔗</div><h3 class="badge-title">Build connected agent solutions in Microsoft Copilot Studio (GitHub Copilot)</h3><p class="badge-date">Completed: 11/11/2026 · Module assessment passed</p><a href="https://learn.microsoft.com/api/achievements/share/en-us/BenTran/ABAUBPG7?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">🕸️</div><h3 class="badge-title">Design multi-agent solutions in Microsoft Copilot Studio</h3><p class="badge-date">Completed: 11/11/2026 · Module assessment passed</p><a href="https://learn.microsoft.com/api/achievements/share/en-us/BenTran/U7UBH9M3?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">🧠</div><h3 class="badge-title">Connect agents to Microsoft IQ in Microsoft Copilot Studio (GitHub Copilot)</h3><p class="badge-date">Completed: 10/11/2026 · Module assessment passed</p><a href="https://learn.microsoft.com/api/achievements/share/en-gb/BenTran/EGENG57P?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">🖥️</div><h3 class="badge-title">Connect agents to MCP servers in Microsoft Copilot Studio (GitHub Copilot)</h3><p class="badge-date">Completed: 10/11/2026 · Module assessment passed</p><a href="https://learn.microsoft.com/api/achievements/share/en-us/BenTran/3Z3KELCH?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">🛠️</div><h3 class="badge-title">Extend agents with tools in Microsoft Copilot Studio (GitHub Copilot)</h3><p class="badge-date">Completed: 10/11/2026 · Module assessment passed</p><a href="https://learn.microsoft.com/api/achievements/share/en-us/BenTran/QLQ84QHE?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">🏢</div><h3 class="badge-title">Ground agents in enterprise knowledge in Microsoft Copilot Studio (GitHub Copilot)</h3><p class="badge-date">Completed: 10/11/2026 · Module assessment passed</p><a href="https://learn.microsoft.com/en-us/training/modules/ground-agents-enterprise-knowledge-github-copilot/" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">🤝</div><h3 class="badge-title">Add human-in-the-loop steps to workflows in Microsoft Copilot Studio</h3><p class="badge-date">Completed: 10/11/2026 · Module assessment passed</p><a href="https://learn.microsoft.com/en-us/training/modules/add-human-loop-workflows-copilot-studio/" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">⚙️</div><h3 class="badge-title">Automate agent tasks with workflows in Microsoft Copilot Studio</h3><p class="badge-date">Completed: 10/11/2026 · Module assessment passed</p><a href="https://learn.microsoft.com/en-us/training/modules/automate-agent-tasks-workflows-copilot-studio/" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">🔌</div><h3 class="badge-title">Design integration strategies for agents in Microsoft Copilot Studio (GitHub Copilot)</h3><p class="badge-date">Completed: 09/11/2026 · Module assessment passed</p><a href="https://learn.microsoft.com/en-us/training/modules/design-integration-strategies-agents-github-copilot/" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">🔄</div><h3 class="badge-title">Add structured automation to agents in Microsoft Copilot Studio</h3><p class="badge-date">Completed: 08/11/2026 · Module assessment passed</p><a href="https://learn.microsoft.com/en-us/training/modules/copilot-studio-structured-automation/" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">💬</div><h3 class="badge-title">Design agent conversations using topics</h3><p class="badge-date">Completed: 08/11/2026</p><a href="https://learn.microsoft.com/en-us/training/modules/copilot-studio-topics/" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">🚀</div><h3 class="badge-title">Get started with Microsoft Copilot Studio</h3><p class="badge-date">Completed: 07/11/2026</p><a href="https://learn.microsoft.com/en-us/training/modules/power-virtual-agents-bots/" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">🧩</div><h3 class="badge-title">Design reusable behavior with skills in Microsoft Copilot Studio</h3><p class="badge-date">Completed: 06/11/2026 · Module assessment passed</p><a href="https://learn.microsoft.com/en-us/training/modules/design-reusable-behavior-skills-copilot-studio/" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">📝</div><h3 class="badge-title">Create instruction-driven agents in Microsoft Copilot Studio</h3><p class="badge-date">Completed: 06/11/2026 · Module assessment passed</p><a href="https://learn.microsoft.com/en-us/training/modules/create-instruction-driven-agents-copilot-studio/" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">📊</div><h3 class="badge-title">Manage usage and cost for agents in Microsoft Copilot Studio</h3><p class="badge-date">Completed: 06/11/2026 · Module assessment passed</p><a href="https://learn.microsoft.com/en-us/training/modules/manage-usage-cost-agents-copilot-studio/" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">🧭</div><h3 class="badge-title">Explore Microsoft Copilot Studio and agent harnesses</h3><p class="badge-date">Completed: 06/11/2026 · Module assessment passed</p><a href="https://learn.microsoft.com/en-us/training/modules/explore-copilot-studio-agent-harnesses/" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">🤖</div><h3 class="badge-title">Introduction to developing AI agents</h3><p class="badge-date">Completed: 28/10/2026 · Module assessment passed</p><a href="https://learn.microsoft.com/api/achievements/share/en-gb/BenTran/WMH9AAPN?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">🧠</div><h3 class="badge-title">Build intelligent agents in Microsoft Copilot Studio</h3><p class="badge-date">Completed: 28/10/2026</p><a href="https://learn.microsoft.com/api/achievements/share/en-gb/BenTran/2T7YP5HV?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">⚡</div><h3 class="badge-title">Make your agent autonomous in Copilot Studio - Online workshop</h3><p class="badge-date">Completed: 28/10/2026</p><a href="https://learn.microsoft.com/api/achievements/share/en-gb/BenTran/8V36866W?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">🛠️</div><h3 class="badge-title">Use tools in Copilot Studio - Online workshop</h3><p class="badge-date">Completed: 28/10/2026</p><a href="https://learn.microsoft.com/api/achievements/share/en-gb/BenTran/D3KQMBXJ?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">🗣️</div><h3 class="badge-title">Build a conversational agent in Copilot Studio - Online workshop</h3><p class="badge-date">Completed: 27/10/2026</p><a href="https://learn.microsoft.com/api/achievements/share/en-gb/BenTran/WMH6U8VN?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">💬</div><h3 class="badge-title">Build agents in Copilot Chat</h3><p class="badge-date">Completed: 27/10/2026</p><a href="https://learn.microsoft.com/api/achievements/share/en-us/BenTran/9A6JCEEU?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">🤖</div><h3 class="badge-title">Use AI Builder to process invoice forms in Power Automate</h3><p class="badge-date">Completed: 23/08/2026</p><a href="https://learn.microsoft.com/api/achievements/share/en-gb/BenTran/8VJTFZKW?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">📧</div><h3 class="badge-title">Integrate desktop flows with Outlook connector in Power Automate for desktop</h3><p class="badge-date">Completed: 23/08/2026</p><a href="https://learn.microsoft.com/api/achievements/share/en-gb/BenTran/H2DJW3D8?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">☁️</div><h3 class="badge-title">Connect a cloud flow to desktop flows in Power Automate for desktop</h3><p class="badge-date">Completed: 23/08/2026</p><a href="https://learn.microsoft.com/api/achievements/share/en-gb/BenTran/P6FFEDB4?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">🔀</div><h3 class="badge-title">Define input and output parameters in Power Automate</h3><p class="badge-date">Completed: 23/08/2026</p><a href="https://learn.microsoft.com/api/achievements/share/en-gb/BenTran/XPLLNGPY?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">🖥️</div><h3 class="badge-title">Build your first Power Automate for desktop flow</h3><p class="badge-date">Completed: 23/08/2026</p><a href="https://learn.microsoft.com/api/achievements/share/en-gb/BenTran/3ZBBCZMH?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">🌐</div><h3 class="badge-title">Create subflows and web automation with Power Automate for desktop - Online workshop</h3><p class="badge-date">Completed: 23/08/2026</p><a href="https://learn.microsoft.com/api/achievements/share/en-gb/BenTran/NQSSUESF?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">✅</div><h3 class="badge-title">Integrate with Microsoft Teams to get approvals - Online workshop</h3><p class="badge-date">Completed: 22/08/2026</p><a href="https://learn.microsoft.com/api/achievements/share/en-gb/BenTran/QLW85WLE?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">🧾</div><h3 class="badge-title">Add an AI model to process invoice forms - Online workshop</h3><p class="badge-date">Completed: 22/08/2026</p><a href="https://learn.microsoft.com/api/achievements/share/en-gb/BenTran/BURYG27D?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">📨</div><h3 class="badge-title">Use Outlook email to trigger desktop flows and pass inputs - Online workshop</h3><p class="badge-date">Completed: 16/08/2026</p><a href="https://learn.microsoft.com/api/achievements/share/en-gb/BenTran/4CFN2MXK?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">🔗</div><h3 class="badge-title">Integrate with cloud flows - Online workshop</h3><p class="badge-date">Completed: 16/08/2026</p><a href="https://learn.microsoft.com/api/achievements/share/en-gb/BenTran/QL8HCPNE?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">📥</div><h3 class="badge-title">Use input and output variables</h3><p class="badge-date">Completed: 15/08/2026</p><a href="https://learn.microsoft.com/api/achievements/share/en-gb/BenTran/Y4LTTGLR?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">🚀</div><h3 class="badge-title">Create your first desktop flow - Online workshop</h3><p class="badge-date">Completed: 15/08/2026</p><a href="https://learn.microsoft.com/api/achievements/share/en-gb/BenTran/U74QZNJ3?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
                <div class="badge-card"><div class="badge-image">⚙️</div><h3 class="badge-title">Install required software for Power Automate: Automation - Online workshop</h3><p class="badge-date">Completed: 08/07/2026</p><a href="https://learn.microsoft.com/api/achievements/share/en-gb/BenTran/QL6L9ALE?sharingId=F6E52A4D28FCC474" target="_blank" class="badge-link">View Details →</a></div>
            </div>
        </section>

        <!-- ServiceNow Badges Section -->
        <section class="section">
            <h2 class="section-title">🚀 ServiceNow Badges</h2>
            <p style="text-align: center; margin-bottom: 30px; font-size: 1.1rem; color: var(--text-secondary);">
                🔗 <strong>View all badges on my public profile:</strong>
                <a href="https://learning.servicenow.com/lxp/en/pages/nl-public-resume?id=nl_public&user=bentran"
                    target="_blank" style="color: var(--text-accent); font-weight: 600; text-decoration: underline;">
                    ServiceNow Public Resume
                </a>
            </p>
            <div class="badges-grid">
                <div class="badge-card">
                    <div class="badge-image">📞</div>
                    <h3 class="badge-title">Customer Service Case Management</h3>
                    <p class="badge-date">Achieved: Feb 14, 2026</p>
                    <a href="https://learning.servicenow.com/lxp/en/pages/nl-public-resume?id=nl_public&user=bentran"
                        target="_blank" class="badge-link">
                        View Details →
                    </a>
                </div>

                <div class="badge-card">
                    <div class="badge-image">🔧</div>
                    <h3 class="badge-title">Problem Management Next Experience</h3>
                    <p class="badge-date">Achieved: Feb 14, 2026</p>
                    <a href="https://learning.servicenow.com/lxp/en/pages/nl-public-resume?id=nl_public&user=bentran"
                        target="_blank" class="badge-link">
                        View Details →
                    </a>
                </div>

                <div class="badge-card">
                    <div class="badge-image">📖</div>
                    <h3 class="badge-title">Knowledge Management: Use Knowledge</h3>
                    <p class="badge-date">Achieved: Feb 13, 2026</p>
                    <a href="https://learning.servicenow.com/lxp/en/pages/nl-public-resume?id=nl_public&user=bentran"
                        target="_blank" class="badge-link">
                        View Details →
                    </a>
                </div>

                <div class="badge-card">
                    <div class="badge-image">💬</div>
                    <h3 class="badge-title">Knowledge Management: Social Q&A</h3>
                    <p class="badge-date">Achieved: Feb 13, 2026</p>
                    <a href="https://learning.servicenow.com/lxp/en/pages/nl-public-resume?id=nl_public&user=bentran"
                        target="_blank" class="badge-link">
                        View Details →
                    </a>
                </div>

                <div class="badge-card">
                    <div class="badge-image">🧠</div>
                    <h3 class="badge-title">Knowledge Management on the Now Platform</h3>
                    <p class="badge-date">Achieved: Feb 13, 2026</p>
                    <a href="https://learning.servicenow.com/lxp/en/pages/nl-public-resume?id=nl_public&user=bentran"
                        target="_blank" class="badge-link">
                        View Details →
                    </a>
                </div>

                <div class="badge-card">
                    <div class="badge-image">✍️</div>
                    <h3 class="badge-title">Knowledge Management: Create Knowledge</h3>
                    <p class="badge-date">Achieved: Feb 13, 2026</p>
                    <a href="https://learning.servicenow.com/lxp/en/pages/nl-public-resume?id=nl_public&user=bentran"
                        target="_blank" class="badge-link">
                        View Details →
                    </a>
                </div>

                <div class="badge-card">
                    <div class="badge-image">🎓</div>
                    <h3 class="badge-title">Knowledge Management: Overview</h3>
                    <p class="badge-date">Achieved: Feb 13, 2026</p>
                    <a href="https://learning.servicenow.com/lxp/en/pages/nl-public-resume?id=nl_public&user=bentran"
                        target="_blank" class="badge-link">
                        View Details →
                    </a>
                </div>

                <div class="badge-card">
                    <div class="badge-image">🎫</div>
                    <h3 class="badge-title">Incident Management Next Experience</h3>
                    <p class="badge-date">Achieved: Feb 12, 2026</p>
                    <a href="https://learning.servicenow.com/lxp/en/pages/nl-public-resume?id=nl_public&user=bentran"
                        target="_blank" class="badge-link">
                        View Details →
                    </a>
                </div>

                <div class="badge-card">
                    <div class="badge-image">🎯</div>
                    <h3 class="badge-title">ServiceNow Administration Fundamentals On Demand</h3>
                    <p class="badge-date">Achieved: Feb 4, 2026</p>
                    <a href="https://learning.servicenow.com/lxp/en/pages/nl-public-resume?id=nl_public&user=bentran"
                        target="_blank" class="badge-link">
                        View Details →
                    </a>
                </div>

                <div class="badge-card">
                    <div class="badge-image">⚡</div>
                    <h3 class="badge-title">JavaScript Fundamentals</h3>
                    <p class="badge-date">Achieved: Feb 1, 2026</p>
                    <a href="https://learning.servicenow.com/lxp/en/pages/nl-public-resume?id=nl_public&user=bentran"
                        target="_blank" class="badge-link">
                        View Details →
                    </a>
                </div>

                <div class="badge-card">
                    <div class="badge-image">🏗️</div>
                    <h3 class="badge-title">Anatomy of an Application</h3>
                    <p class="badge-date">Achieved: Jan 31, 2026</p>
                    <a href="https://learning.servicenow.com/lxp/en/pages/nl-public-resume?id=nl_public&user=bentran"
                        target="_blank" class="badge-link">
                        View Details →
                    </a>
                </div>

                <div class="badge-card">
                    <div class="badge-image">🔄</div>
                    <h3 class="badge-title">Introduction to Flows</h3>
                    <p class="badge-date">Achieved: Jan 29, 2026</p>
                    <a href="https://learning.servicenow.com/lxp/en/pages/nl-public-resume?id=nl_public&user=bentran"
                        target="_blank" class="badge-link">
                        View Details →
                    </a>
                </div>

                <div class="badge-card">
                    <div class="badge-image">📚</div>
                    <h3 class="badge-title">Knowledge Management (KM) Fundamentals (Vancouver)</h3>
                    <p class="badge-date">Achieved: Jan 27, 2026</p>
                    <a href="https://learning.servicenow.com/lxp/en/pages/nl-public-resume?id=nl_public&user=bentran"
                        target="_blank" class="badge-link">
                        View Details →
                    </a>
                </div>

                <div class="badge-card">
                    <div class="badge-image">📊</div>
                    <h3 class="badge-title">Get Started with Reports</h3>
                    <p class="badge-date">Achieved: Jan 27, 2026</p>
                    <a href="https://learning.servicenow.com/lxp/en/pages/nl-public-resume?id=nl_public&user=bentran"
                        target="_blank" class="badge-link">
                        View Details →
                    </a>
                </div>

                <div class="badge-card">
                    <div class="badge-image">🤝</div>
                    <h3 class="badge-title">Customer Service Management (CSM) Essentials</h3>
                    <p class="badge-date">Achieved: Jan 27, 2026</p>
                    <a href="https://learning.servicenow.com/lxp/en/pages/nl-public-resume?id=nl_public&user=bentran"
                        target="_blank" class="badge-link">
                        View Details →
                    </a>
                </div>

                <div class="badge-card">
                    <div class="badge-image">🔗</div>
                    <h3 class="badge-title">Dot-walking in the ServiceNow Platform</h3>
                    <p class="badge-date">Achieved: Jan 26, 2026</p>
                    <a href="https://learning.servicenow.com/lxp/en/pages/nl-public-resume?id=nl_public&user=bentran"
                        target="_blank" class="badge-link">
                        View Details →
                    </a>
                </div>

                <div class="badge-card">
                    <div class="badge-image">🛠️</div>
                    <h3 class="badge-title">ITSM Fundamentals on Demand (Zurich)</h3>
                    <p class="badge-date">Achieved: Jan 26, 2026</p>
                    <a href="https://learning.servicenow.com/lxp/en/pages/nl-public-resume?id=nl_public&user=bentran"
                        target="_blank" class="badge-link">
                        View Details →
                    </a>
                </div>

                <div class="badge-card">
                    <div class="badge-image">👋</div>
                    <h3 class="badge-title">Welcome to ServiceNow</h3>
                    <p class="badge-date">Achieved: Jan 26, 2026</p>
                    <a href="https://learning.servicenow.com/lxp/en/pages/nl-public-resume?id=nl_public&user=bentran"
                        target="_blank" class="badge-link">
                        View Details →
                    </a>
                </div>
            </div>
        </section>
    </div>

    <script>
        // Create floating particles
        const particlesContainer = document.getElementById('particles');
        const particleCount = 30;

        for (let i = 0; i < particleCount; i++) {
            const particle = document.createElement('div');
            particle.className = 'particle';
            particle.style.left = Math.random() * 100 + '%';
            particle.style.animationDelay = Math.random() * 20 + 's';
            particle.style.animationDuration = (15 + Math.random() * 10) + 's';
            particlesContainer.appendChild(particle);
        }

        // Smooth scroll for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Add fade-in animation on scroll
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, observerOptions);

        // Observe all cards
        document.querySelectorAll('.diploma-card, .certificate-card, .badge-card, .stat-card').forEach(card => {
            card.style.opacity = '0';
            card.style.transform = 'translateY(30px)';
            card.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
            observer.observe(card);
        });
    </script>
</body>

</html>