<!doctype html>
<html lang="en">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Futuristic Profile - Antony</title>
  <script src="/_sdk/element_sdk.js"></script>
  <style>
        body {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            min-height: 100%;
            background: radial-gradient(ellipse at center, #0f0f23 0%, #000000 70%);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            color: #ffffff;
            overflow-x: hidden;
            position: relative;
        }

        html {
            height: 100%;
        }

        /* Animated background stars */
        .stars {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }

        .star {
            position: absolute;
            width: 2px;
            height: 2px;
            background: #ffffff;
            border-radius: 50%;
            animation: twinkle 3s infinite;
        }

        .shooting-star {
            position: absolute;
            width: 4px;
            height: 2px;
            background: linear-gradient(90deg, #00d4ff, transparent);
            border-radius: 50%;
            animation: shoot 4s linear infinite;
        }

        .floating-particle {
            position: absolute;
            width: 3px;
            height: 3px;
            background: #7c3aed;
            border-radius: 50%;
            animation: float 6s ease-in-out infinite;
        }

        @keyframes twinkle {
            0%, 100% { opacity: 0.3; }
            50% { opacity: 1; }
        }

        @keyframes shoot {
            0% {
                transform: translateX(-100px) translateY(100px);
                opacity: 0;
            }
            10% {
                opacity: 1;
            }
            90% {
                opacity: 1;
            }
            100% {
                transform: translateX(100vw) translateY(-100px);
                opacity: 0;
            }
        }

        @keyframes float {
            0%, 100% {
                transform: translateY(0px) rotate(0deg);
                opacity: 0.4;
            }
            50% {
                transform: translateY(-20px) rotate(180deg);
                opacity: 0.8;
            }
        }

        .container {
            position: relative;
            z-index: 2;
            padding: 40px 20px;
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100%;
        }

        .header {
            text-align: center;
            margin-bottom: 60px;
        }

        .main-title {
            font-size: 48px;
            font-weight: 800;
            background: linear-gradient(45deg, #00d4ff, #7c3aed, #ff006e);
            background-clip: text;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 16px;
            text-shadow: 0 0 30px rgba(0, 212, 255, 0.3);
        }

        .subtitle {
            font-size: 20px;
            color: #a0a0a0;
            font-weight: 300;
            letter-spacing: 2px;
            text-transform: uppercase;
        }

        .profile-card {
            background: rgba(255, 255, 255, 0.03);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 24px;
            padding: 40px;
            text-align: center;
            position: relative;
            overflow: hidden;
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            box-shadow: 0 25px 50px rgba(0, 0, 0, 0.2);
            max-width: 800px;
            width: 100%;
            cursor: pointer;
        }

        .profile-card:hover {
            transform: translateY(-15px) scale(1.02);
            box-shadow: 0 40px 80px rgba(0, 212, 255, 0.2);
            border-color: rgba(0, 212, 255, 0.5);
            background: rgba(255, 255, 255, 0.08);
        }

        .profile-card:active {
            transform: translateY(-10px) scale(0.98);
        }

        .profile-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, #00d4ff, #7c3aed, #ff006e, #00d4ff);
            background-size: 200% 100%;
            animation: shimmer 4s linear infinite;
        }

        @keyframes shimmer {
            0% { background-position: 200% 0; }
            100% { background-position: -200% 0; }
        }

        .avatar {
            width: 120px;
            height: 120px;
            margin: 0 auto 24px;
            background: linear-gradient(135deg, #00d4ff, #7c3aed);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 48px;
            font-weight: bold;
            color: white;
            position: relative;
            box-shadow: 0 0 30px rgba(0, 212, 255, 0.4);
            transition: all 0.3s ease;
            cursor: pointer;
        }

        .avatar:hover {
            transform: scale(1.1) rotate(5deg);
            box-shadow: 0 0 50px rgba(0, 212, 255, 0.6);
        }

        .avatar::after {
            content: '';
            position: absolute;
            inset: -2px;
            background: linear-gradient(45deg, #00d4ff, #7c3aed, #ff006e, #00d4ff);
            border-radius: 50%;
            z-index: -1;
            animation: rotate 6s linear infinite;
        }

        .avatar::before {
            content: '';
            position: absolute;
            inset: -10px;
            background: radial-gradient(circle, rgba(0, 212, 255, 0.2), transparent 70%);
            border-radius: 50%;
            z-index: -2;
            animation: pulse 2s ease-in-out infinite;
        }

        @keyframes rotate {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        @keyframes pulse {
            0%, 100% {
                transform: scale(1);
                opacity: 0.5;
            }
            50% {
                transform: scale(1.2);
                opacity: 0.8;
            }
        }

        .profile-name {
            font-size: 32px;
            font-weight: 700;
            color: #ffffff;
            margin-bottom: 8px;
            text-shadow: 0 0 20px rgba(255, 255, 255, 0.2);
        }

        .profile-title {
            font-size: 18px;
            color: #00d4ff;
            margin-bottom: 16px;
            font-weight: 500;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .profile-bio {
            font-size: 16px;
            color: #a0a0a0;
            line-height: 1.6;
            margin-bottom: 24px;
            padding: 0 10px;
        }

        .professional-description {
            background: rgba(0, 212, 255, 0.05);
            border: 1px solid rgba(0, 212, 255, 0.1);
            border-radius: 16px;
            padding: 20px;
            margin-bottom: 30px;
            text-align: left;
        }

        .professional-description h3 {
            color: #00d4ff;
            font-size: 18px;
            margin-bottom: 12px;
            font-weight: 600;
        }

        .professional-description p {
            color: #a0a0a0;
            font-size: 14px;
            line-height: 1.6;
            margin-bottom: 16px;
        }

        .tech-stack {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-top: 16px;
        }

        .tech-item {
            background: rgba(124, 58, 237, 0.2);
            border: 1px solid rgba(124, 58, 237, 0.3);
            color: #a78bfa;
            padding: 6px 12px;
            border-radius: 8px;
            font-size: 12px;
            font-weight: 500;
            transition: all 0.3s ease;
        }

        .tech-item:hover {
            background: rgba(124, 58, 237, 0.3);
            transform: translateY(-2px);
        }

        .skills {
            display: flex;
            flex-direction: column;
            gap: 8px;
            margin-bottom: 30px;
        }

        .skill {
            background: rgba(0, 212, 255, 0.1);
            border: 1px solid rgba(0, 212, 255, 0.2);
            color: #00d4ff;
            padding: 10px 16px;
            border-radius: 12px;
            font-size: 14px;
            font-weight: 500;
            text-transform: capitalize;
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            position: relative;
            overflow: hidden;
            cursor: pointer;
        }

        .skill::before {
            content: '';
            position: absolute;
            left: -100%;
            top: 0;
            height: 100%;
            width: 100%;
            background: linear-gradient(90deg, transparent, rgba(0, 212, 255, 0.3), transparent);
            transition: left 0.6s ease;
        }

        .skill:hover::before {
            left: 100%;
        }

        .skill:hover {
            transform: translateX(8px) scale(1.05);
            border-color: #00d4ff;
            box-shadow: 0 5px 15px rgba(0, 212, 255, 0.3);
            background: rgba(0, 212, 255, 0.2);
        }

        .skill:active {
            transform: translateX(5px) scale(0.95);
        }

        .cybersecurity-section {
            background: rgba(255, 0, 110, 0.05);
            border: 1px solid rgba(255, 0, 110, 0.1);
            border-radius: 16px;
            padding: 20px;
            margin-bottom: 30px;
            text-align: left;
        }

        .cybersecurity-section h3 {
            color: #ff006e;
            font-size: 18px;
            margin-bottom: 16px;
            font-weight: 600;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .specialization-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 12px;
            margin-bottom: 20px;
        }

        .specialization-item {
            background: rgba(255, 0, 110, 0.1);
            border: 1px solid rgba(255, 0, 110, 0.2);
            border-radius: 12px;
            padding: 16px;
            transition: all 0.3s ease;
            cursor: pointer;
        }

        .specialization-item:hover {
            background: rgba(255, 0, 110, 0.15);
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(255, 0, 110, 0.2);
        }

        .specialization-item h4 {
            color: #ff006e;
            font-size: 14px;
            font-weight: 600;
            margin-bottom: 8px;
        }

        .specialization-item p {
            color: #a0a0a0;
            font-size: 12px;
            line-height: 1.4;
            margin: 0;
        }

        .projects-section {
            background: rgba(124, 58, 237, 0.05);
            border: 1px solid rgba(124, 58, 237, 0.1);
            border-radius: 16px;
            padding: 20px;
            margin-bottom: 30px;
            text-align: left;
        }

        .projects-section h3 {
            color: #7c3aed;
            font-size: 18px;
            margin-bottom: 16px;
            font-weight: 600;
        }

        .project-item {
            background: rgba(124, 58, 237, 0.1);
            border: 1px solid rgba(124, 58, 237, 0.2);
            border-radius: 12px;
            padding: 16px;
            margin-bottom: 16px;
            transition: all 0.3s ease;
            cursor: pointer;
        }

        .project-item:last-child {
            margin-bottom: 0;
        }

        .project-item:hover {
            background: rgba(124, 58, 237, 0.15);
            transform: translateX(5px);
            box-shadow: 0 5px 15px rgba(124, 58, 237, 0.2);
        }

        .project-item h4 {
            color: #a78bfa;
            font-size: 16px;
            font-weight: 600;
            margin-bottom: 8px;
        }

        .project-item p {
            color: #a0a0a0;
            font-size: 13px;
            line-height: 1.5;
            margin-bottom: 12px;
        }

        .project-links {
            display: flex;
            gap: 12px;
        }

        .project-link {
            color: #7c3aed;
            font-size: 12px;
            font-weight: 500;
            text-decoration: none;
            padding: 4px 8px;
            border: 1px solid rgba(124, 58, 237, 0.3);
            border-radius: 6px;
            transition: all 0.3s ease;
        }

        .project-link:hover {
            background: rgba(124, 58, 237, 0.2);
            transform: translateY(-1px);
        }

        .contact-info {
            background: rgba(0, 212, 255, 0.05);
            border: 1px solid rgba(0, 212, 255, 0.1);
            border-radius: 16px;
            padding: 20px;
            margin-bottom: 24px;
        }

        .contact-item {
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 12px;
            font-size: 14px;
            color: #a0a0a0;
            transition: all 0.3s ease;
        }

        .contact-item:last-child {
            margin-bottom: 0;
        }

        .contact-item:hover {
            color: #00d4ff;
            transform: translateX(3px);
        }

        .contact-icon {
            margin-right: 8px;
            font-size: 16px;
        }

        .connect-btn {
            background: linear-gradient(135deg, #00d4ff, #7c3aed);
            color: white;
            border: none;
            padding: 14px 32px;
            border-radius: 20px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 1px;
            position: relative;
            overflow: hidden;
            box-shadow: 0 8px 20px rgba(0, 212, 255, 0.3);
        }

        .connect-btn::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
            transition: left 0.5s;
        }

        .connect-btn:hover::before {
            left: 100%;
        }

        .connect-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 12px 30px rgba(0, 212, 255, 0.4);
        }

        @media (max-width: 768px) {
            .container {
                padding: 20px 15px;
            }
            
            .main-title {
                font-size: 36px;
            }
            
            .subtitle {
                font-size: 16px;
            }
            
            .profile-card {
                padding: 30px 25px;
            }

            .avatar {
                width: 100px;
                height: 100px;
                font-size: 40px;
            }
        }

        @media (max-width: 480px) {
            .main-title {
                font-size: 28px;
            }
            
            .profile-name {
                font-size: 28px;
            }
        }
    </style>
  <style>@view-transition { navigation: auto; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
  <script src="https://cdn.tailwindcss.com" type="text/javascript"></script>
 </head>
 <body>
  <div class="stars" id="stars"></div>
  <div class="container">
   <header class="header">
    <h1 class="main-title" id="mainTitle">Digital Identity. Pure Innovation.</h1>
    <p class="subtitle" id="subtitle">Where code meets creativity</p>
   </header>
   <div class="profile-card">
    <div class="avatar" id="avatar">
     A
    </div>
    <h2 class="profile-name" id="profileName">Antony</h2>
    <p class="profile-title" id="profileTitle">Ethical Hacker</p>
    <p class="profile-bio" id="profileBio">I build clean, modern web apps and delightful UI experiences. I focus on fast load times, accessibility, and clear product thinking. Based in Chennai, India.</p>
    <div class="professional-description">
     <h3>🚀 What I Do</h3>
     <p>I specialize in creating secure, high-performance web applications with a focus on cybersecurity best practices. My approach combines ethical hacking expertise with modern development to build resilient digital solutions.</p>
     <div class="tech-stack">
      <div class="tech-item">
       HTML
      </div>
      <div class="tech-item">
       CSS
      </div>
      <div class="tech-item">
       JavaScript
      </div>
      <div class="tech-item">
       React
      </div>
      <div class="tech-item">
       UX
      </div>
      <div class="tech-item">
       Figma
      </div>
     </div>
    </div>
    <div class="cybersecurity-section">
     <h3>🔒 Cybersecurity Specializations</h3>
     <div class="specialization-grid">
      <div class="specialization-item">
       <h4>Penetration Testing</h4>
       <p>Comprehensive security assessments to identify vulnerabilities before attackers do.</p>
      </div>
      <div class="specialization-item">
       <h4>Web Application Security</h4>
       <p>Securing modern web apps against OWASP Top 10 and emerging threats.</p>
      </div>
      <div class="specialization-item">
       <h4>Network Security</h4>
       <p>Infrastructure hardening and network monitoring for enterprise environments.</p>
      </div>
      <div class="specialization-item">
       <h4>Security Auditing</h4>
       <p>Compliance assessments and security policy development for organizations.</p>
      </div>
     </div>
    </div>
    <div class="projects-section">
     <h3>💼 Selected Projects</h3>
     <div class="project-item">
      <h4>SecureAuth Dashboard</h4>
      <p>A comprehensive authentication system with multi-factor security, built with React and Node.js. Features real-time threat detection and user behavior analytics.</p>
      <div class="project-links"><a href="#" class="project-link">Live Demo</a> <a href="#" class="project-link">Source Code</a>
      </div>
     </div>
     <div class="project-item">
      <h4>Vulnerability Scanner Tool</h4>
      <p>Custom penetration testing tool that automates security assessments. Reduced manual testing time by 60% while improving accuracy. Winner of CyberSec Innovation Award 2024.</p>
      <div class="project-links"><a href="#" class="project-link">Case Study</a> <a href="#" class="project-link">Award Details</a>
      </div>
     </div>
    </div>
    <div class="skills">
     <div class="skill" id="profileSkillOne">
      Ethical Hacking
     </div>
     <div class="skill" id="profileSkillTwo">
      Cybersecurity
     </div>
     <div class="skill" id="profileSkillThree">
      Penetration Testing
     </div>
    </div>
    <div class="contact-info">
     <div class="contact-item"><span class="contact-icon">📧</span> <span id="emailId">antonysharan2005@gmail.com</span>
     </div>
     <div class="contact-item"><span class="contact-icon">📱</span> <span id="instaId">@inic._.antony</span>
     </div>
    </div>
    <div style="display: flex; gap: 12px; justify-content: center; flex-wrap: wrap;"><button class="connect-btn" onclick="connectAction(this)">See Projects</button> <button class="connect-btn" onclick="emailAction(this)" style="background: linear-gradient(135deg, #ff006e, #7c3aed);">Email Me</button>
    </div>
   </div>
  </div>
  <script>
        // Default configuration
        const defaultConfig = {
            main_title: "Digital Ident
