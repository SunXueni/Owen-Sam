[index.html.txt](https://github.com/user-attachments/files/24209755/index.html.txt)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MemVR | VR阿尔茨海默症早期筛查系统 - 守护记忆的生机</title>
    <meta name="description" content="基于VR技术的阿尔茨海默症早期筛查系统，结合自然疗法与认知科学，让记忆筛查如春日般充满生机">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&family=Montserrat:wght@400;500;600;700;800&family=Quicksand:wght@400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* 统一色彩方案 - 自然生机主题 */
        :root {
            --primary-green: #10B981;
            --secondary-green: #34D399;
            --light-green: #A7F3D0;
            --teal: #14B8A6;
            --light-teal: #5EEAD4;
            --sky-blue: #38BDF8;
            --violet: #8B5CF6;
            --pink: #EC4899;
            --sunrise: #FBBF24;
            --sunset: #FB7185;
            --leaf: #22C55E;
            --blossom: #F472B6;
            
            /* 统一的渐变方案 */
            --gradient-primary: linear-gradient(135deg, #10B981 0%, #14B8A6 50%, #0EA5E9 100%);
            --gradient-secondary: linear-gradient(135deg, #0EA5E9 0%, #8B5CF6 50%, #EC4899 100%);
            --gradient-light: linear-gradient(135deg, #F0FDFA 0%, #F0F9FF 100%);
            --gradient-card: linear-gradient(135deg, #FFFFFF 0%, #F9FAFB 100%);
            --gradient-footer: linear-gradient(135deg, #0F766E 0%, #0E7490 100%);
            
            --shadow-soft: 0 8px 30px rgba(0, 0, 0, 0.08);
            --shadow-medium: 0 15px 35px rgba(0, 0, 0, 0.1);
            --shadow-strong: 0 25px 50px rgba(0, 0, 0, 0.15);
            --shadow-glow: 0 0 25px rgba(16, 185, 129, 0.3);
            
            --transition-smooth: all 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.1);
            --transition-bounce: all 0.6s cubic-bezier(0.68, -0.55, 0.265, 1.55);
            --transition-natural: all 0.8s ease;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        html {
            scroll-behavior: smooth;
            overflow-x: hidden;
        }
        
        body {
            font-family: 'Quicksand', 'Poppins', sans-serif;
            line-height: 1.7;
            color: #1F2937;
            background-color: #F0FDFA;
            overflow-x: hidden;
            position: relative;
        }
        
        body::before {
            content: '';
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: 
                radial-gradient(circle at 10% 20%, rgba(167, 243, 208, 0.2) 0%, transparent 20%),
                radial-gradient(circle at 90% 80%, rgba(139, 92, 246, 0.15) 0%, transparent 20%),
                radial-gradient(circle at 50% 50%, rgba(59, 130, 246, 0.1) 0%, transparent 30%);
            z-index: -1;
            pointer-events: none;
        }
        
        h1, h2, h3, h4, h5, h6 {
            font-family: 'Montserrat', sans-serif;
            font-weight: 700;
            line-height: 1.2;
        }
        
        .container {
            width: 100%;
            max-width: 1280px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* ==================== 页面切换动画 ==================== */
        .page-transition {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: var(--gradient-primary);
            z-index: 9999;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.3s ease;
        }
        
        .page-transition.active {
            opacity: 1;
            pointer-events: all;
        }
        
        .transition-logo {
            width: 120px;
            height: 120px;
            background: white;
            border-radius: 30px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 30px;
            animation: logoPulse 2s infinite ease-in-out;
            box-shadow: var(--shadow-strong);
        }
        
        .transition-logo i {
            font-size: 4rem;
            background: var(--gradient-primary);
            -webkit-background-clip: text;
            background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        @keyframes logoPulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }
        
        .transition-text {
            font-size: 3.5rem;
            font-weight: 800;
            color: white;
            margin-bottom: 30px;
            text-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }
        
        .transition-progress {
            width: 300px;
            height: 8px;
            background: rgba(255, 255, 255, 0.2);
            border-radius: 4px;
            overflow: hidden;
            position: relative;
        }
        
        .transition-progress-bar {
            position: absolute;
            top: 0;
            left: 0;
            height: 100%;
            width: 0%;
            background: white;
            animation: progressFill 1.2s ease-in-out forwards;
        }
        
        @keyframes progressFill {
            0% { width: 0%; }
            100% { width: 100%; }
        }
        
        .transition-message {
            color: white;
            font-size: 1.2rem;
            margin-top: 30px;
            opacity: 0.9;
            text-align: center;
            max-width: 500px;
            padding: 0 20px;
        }
        
        /* 页面进入动画 */
        .page-enter {
            animation: pageEnter 0.8s ease-out forwards;
        }
        
        @keyframes pageEnter {
            0% { 
                opacity: 0;
                transform: translateY(50px);
            }
            100% { 
                opacity: 1;
                transform: translateY(0);
            }
        }
        
        .section-enter {
            opacity: 0;
            transform: translateY(30px);
            transition: opacity 0.8s ease, transform 0.8s ease;
        }
        
        .section-enter.active {
            opacity: 1;
            transform: translateY(0);
        }
        
        /* 生机勃勃的自然背景动画 */
        .nature-background {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            overflow: hidden;
            pointer-events: none;
        }
        
        .floating-leaf {
            position: absolute;
            background-color: var(--leaf);
            border-radius: 50% 0 50% 0;
            opacity: 0.3;
            animation: floatLeaf 25s infinite linear;
        }
        
        .floating-blossom {
            position: absolute;
            background-color: var(--blossom);
            border-radius: 50%;
            opacity: 0.2;
            animation: floatBlossom 30s infinite linear;
        }
        
        .floating-bubble {
            position: absolute;
            border: 2px solid rgba(52, 211, 153, 0.3);
            border-radius: 50%;
            animation: floatBubble 40s infinite linear;
        }
        
        @keyframes floatLeaf {
            0% { transform: translate(0, 0) rotate(0deg); }
            25% { transform: translate(20vw, 25vh) rotate(90deg); }
            50% { transform: translate(40vw, 10vh) rotate(180deg); }
            75% { transform: translate(10vw, 40vh) rotate(270deg); }
            100% { transform: translate(0, 0) rotate(360deg); }
        }
        
        @keyframes floatBlossom {
            0% { transform: translate(0, 0) scale(1); }
            33% { transform: translate(30vw, 40vh) scale(1.2); }
            66% { transform: translate(60vw, 20vh) scale(0.8); }
            100% { transform: translate(0, 0) scale(1); }
        }
        
        @keyframes floatBubble {
            0% { transform: translate(0, 0) scale(0.5); opacity: 0.3; }
            50% { transform: translate(50vw, 50vh) scale(1.5); opacity: 0.1; }
            100% { transform: translate(100vw, 0) scale(0.5); opacity: 0.3; }
        }
        
        /* 导航栏 - 统一色彩 */
        header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            z-index: 1000;
            padding: 25px 0;
            transition: var(--transition-smooth);
            background-color: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(15px);
            -webkit-backdrop-filter: blur(15px);
        }
        
        header.scrolled {
            background-color: rgba(255, 255, 255, 0.95);
            box-shadow: var(--shadow-soft);
            padding: 15px 0;
        }
        
        .nav-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
            text-decoration: none;
            transition: var(--transition-smooth);
        }
        
        .logo-icon {
            width: 60px;
            height: 60px;
            background: var(--gradient-primary);
            border-radius: 18px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-right: 15px;
            color: white;
            font-size: 1.8rem;
            box-shadow: var(--shadow-medium);
            transition: var(--transition-bounce);
            position: relative;
            overflow: hidden;
        }
        
        .logo-icon::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(45deg, transparent, rgba(255, 255, 255, 0.3), transparent);
            transform: translateX(-100%);
            animation: logoShine 6s infinite;
        }
        
        @keyframes logoShine {
            0% { transform: translateX(-100%); }
            20%, 100% { transform: translateX(100%); }
        }
        
        .logo-text {
            font-size: 2.2rem;
            font-weight: 800;
            background: var(--gradient-primary);
            -webkit-background-clip: text;
            background-clip: text;
            -webkit-text-fill-color: transparent;
            letter-spacing: 1px;
        }
        
        .logo:hover .logo-icon {
            transform: rotate(15deg) scale(1.1);
            box-shadow: var(--shadow-glow);
        }
        
        .logo:hover .logo-text {
            background: var(--gradient-secondary);
            -webkit-background-clip: text;
            background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 30px;
            position: relative;
        }
        
        nav ul li a {
            text-decoration: none;
            color: #374151;
            font-weight: 600;
            font-size: 1rem;
            padding: 8px 0;
            position: relative;
            transition: var(--transition-smooth);
        }
        
        nav ul li a::before {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 0;
            height: 3px;
            background: var(--gradient-primary);
            border-radius: 3px;
            transition: width 0.4s ease;
        }
        
        nav ul li a:hover {
            color: var(--primary-green);
        }
        
        nav ul li a:hover::before {
            width: 100%;
        }
        
        .mobile-menu-btn {
            display: none;
            width: 50px;
            height: 50px;
            background: var(--gradient-primary);
            border: none;
            border-radius: 12px;
            cursor: pointer;
            color: white;
            font-size: 1.3rem;
            transition: var(--transition-bounce);
        }
        
        .mobile-menu-btn:hover {
            transform: rotate(90deg) scale(1.1);
            background: var(--gradient-secondary);
        }
        
        /* 英雄区域 - 统一色彩 */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            position: relative;
            padding: 150px 0 100px;
            overflow: hidden;
        }
        
        .hero-bg {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: var(--gradient-primary);
            z-index: -1;
            opacity: 0.1;
        }
        
        .hero-content {
            position: relative;
            z-index: 2;
            max-width: 850px;
        }
        
        .hero-tagline {
            display: inline-flex;
            align-items: center;
            background: var(--gradient-primary);
            color: white;
            padding: 12px 30px;
            border-radius: 50px;
            font-weight: 600;
            font-size: 1rem;
            margin-bottom: 40px;
            box-shadow: var(--shadow-medium);
            letter-spacing: 1px;
            animation: pulseTagline 3s infinite;
            transition: var(--transition-bounce);
        }
        
        .hero-tagline i {
            margin-right: 10px;
            font-size: 1.2rem;
        }
        
        @keyframes pulseTagline {
            0%, 100% { transform: scale(1); box-shadow: var(--shadow-medium); }
            50% { transform: scale(1.05); box-shadow: var(--shadow-glow); }
        }
        
        .hero h1 {
            font-size: 4.5rem;
            color: #111827;
            margin-bottom: 30px;
            line-height: 1.1;
            position: relative;
        }
        
        .hero h1::after {
            content: '';
            position: absolute;
            bottom: -15px;
            left: 0;
            width: 150px;
            height: 8px;
            background: var(--gradient-primary);
            border-radius: 4px;
        }
        
        .hero h1 span {
            background: var(--gradient-primary);
            -webkit-background-clip: text;
            background-clip: text;
            -webkit-text-fill-color: transparent;
            position: relative;
        }
        
        .hero-subtitle {
            font-size: 2.2rem;
            color: var(--teal);
            font-weight: 700;
            margin-bottom: 35px;
            position: relative;
            display: inline-block;
        }
        
        .hero-subtitle::after {
            content: '🌿';
            position: absolute;
            right: -50px;
            top: 50%;
            transform: translateY(-50%);
            font-size: 2rem;
            animation: leafSway 3s infinite ease-in-out;
        }
        
        @keyframes leafSway {
            0%, 100% { transform: translateY(-50%) rotate(0deg); }
            50% { transform: translateY(-50%) rotate(15deg); }
        }
        
        .hero-description {
            font-size: 1.4rem;
            color: #4B5563;
            margin-bottom: 60px;
            max-width: 700px;
            line-height: 1.8;
        }
        
        .cta-buttons {
            display: flex;
            gap: 25px;
            flex-wrap: wrap;
        }
        
        .cta-button {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            padding: 20px 45px;
            border-radius: 15px;
            text-decoration: none;
            font-weight: 600;
            font-size: 1.2rem;
            transition: var(--transition-bounce);
            box-shadow: var(--shadow-medium);
            position: relative;
            overflow: hidden;
            z-index: 1;
        }
        
        .cta-button::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
            transform: translateX(-100%);
            transition: transform 0.8s ease;
            z-index: -1;
        }
        
        .cta-button:hover::before {
            transform: translateX(100%);
        }
        
        .cta-button.primary {
            background: var(--gradient-primary);
            color: white;
        }
        
        .cta-button.primary:hover {
            transform: translateY(-10px) scale(1.05);
            box-shadow: var(--shadow-strong);
            background: var(--gradient-secondary);
        }
        
        .cta-button.secondary {
            background: transparent;
            color: var(--primary-green);
            border: 3px solid var(--primary-green);
        }
        
        .cta-button.secondary:hover {
            background: var(--primary-green);
            color: white;
            transform: translateY(-10px);
            box-shadow: var(--shadow-strong);
        }
        
        .cta-button i {
            margin-right: 15px;
            font-size: 1.5rem;
        }
        
        /* 统一文字动画 */
        .text-nature-gradient {
            background: var(--gradient-primary);
            -webkit-background-clip: text;
            background-clip: text;
            -webkit-text-fill-color: transparent;
            background-size: 200% auto;
            animation: gradientFlow 5s ease infinite;
        }
        
        @keyframes gradientFlow {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }
        
        .text-bloom {
            position: relative;
            display: inline-block;
        }
        
        .text-bloom::after {
            content: '🌸';
            position: absolute;
            top: -20px;
            right: -30px;
            font-size: 1.5rem;
            animation: bloomFloat 4s infinite ease-in-out;
        }
        
        @keyframes bloomFloat {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-15px) rotate(10deg); }
        }
        
        .text-grow {
            display: inline-block;
            animation: growText 3s infinite ease-in-out;
        }
        
        @keyframes growText {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }
        
        .text-flutter {
            display: inline-block;
            animation: flutter 2s infinite ease-in-out;
        }
        
        @keyframes flutter {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }
        
        /* 问题展示部分 - 统一色彩 */
        .problem-section {
            padding: 140px 0;
            background-color: white;
            position: relative;
            overflow: hidden;
        }
        
        .problem-section::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: url("data:image/svg+xml,%3Csvg width='100' height='100' viewBox='0 0 100 100' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M11 18c3.866 0 7-3.134 7-7s-3.134-7-7-7-7 3.134-7 7 3.134 7 7 7zm48 25c3.866 0 7-3.134 7-7s-3.134-7-7-7-7 3.134-7 7 3.134 7 7 7zm-43-7c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zm63 31c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zM34 90c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zm56-76c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zM12 86c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm28-65c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm23-11c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zm-6 60c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm29 22c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zM32 63c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zm57-13c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zm-9-21c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2zM60 91c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2zM35 41c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2zM12 60c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2z' fill='%2310b981' fill-opacity='0.05' fill-rule='evenodd'/%3E%3C/svg%3E");
            z-index: 0;
        }
        
        .section-header {
            text-align: center;
            margin-bottom: 100px;
            position: relative;
            z-index: 1;
        }
        
        .section-subtitle {
            display: inline-flex;
            align-items: center;
            color: var(--teal);
            font-weight: 700;
            font-size: 1.1rem;
            letter-spacing: 2px;
            text-transform: uppercase;
            margin-bottom: 25px;
            position: relative;
            padding: 10px 25px;
            background-color: rgba(16, 185, 129, 0.1);
            border-radius: 50px;
        }
        
        .section-subtitle i {
            margin-right: 10px;
            font-size: 1.2rem;
        }
        
        .section-title {
            font-size: 3.5rem;
            color: #111827;
            margin-bottom: 30px;
        }
        
        .section-title span {
            background: var(--gradient-primary);
            -webkit-background-clip: text;
            background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .section-description {
            font-size: 1.3rem;
            color: #6B7280;
            max-width: 800px;
            margin: 0 auto;
            line-height: 1.8;
        }
        
        /* 统一的数据卡片 */
        .stats-container {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 35px;
        }
        
        .stat-card {
            flex: 1;
            min-width: 240px;
            background: white;
            border-radius: 25px;
            padding: 50px 30px;
            text-align: center;
            box-shadow: var(--shadow-soft);
            transition: var(--transition-bounce);
            border: 1px solid rgba(16, 185, 129, 0.1);
            position: relative;
            overflow: hidden;
            z-index: 1;
        }
        
        .stat-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 8px;
            background: var(--gradient-primary);
        }
        
        .stat-card:hover {
            transform: translateY(-20px) scale(1.05);
            box-shadow: var(--shadow-strong);
        }
        
        .stat-card:hover .stat-number {
            animation: numberGrow 0.8s ease;
        }
        
        @keyframes numberGrow {
            0% { transform: scale(1); }
            50% { transform: scale(1.2); }
            100% { transform: scale(1); }
        }
        
        .stat-number {
            font-size: 4rem;
            font-weight: 800;
            margin-bottom: 15px;
            line-height: 1;
            background: var(--gradient-primary);
            -webkit-background-clip: text;
            background-clip: text;
            -webkit-text-fill-color: transparent;
            display: block;
        }
        
        .stat-label {
            font-size: 1.2rem;
            color: #6B7280;
            font-weight: 600;
        }
        
        /* 产品展示 - 统一色彩 */
        .product-section {
            padding: 140px 0;
            background: var(--gradient-light);
            position: relative;
            overflow: hidden;
        }
        
        .product-section::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 300px;
            background: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 1440 320'%3E%3Cpath fill='%23ffffff' fill-opacity='1' d='M0,96L48,112C96,128,192,160,288,186.7C384,213,480,235,576,213.3C672,192,768,128,864,128C960,128,1056,192,1152,192C1248,192,1344,128,1392,96L1440,64L1440,320L1392,320C1344,320,1248,320,1152,320C1056,320,960,320,864,320C768,320,672,320,576,320C480,320,384,320,288,320C192,320,96,320,48,320L0,320Z'%3E%3C/path%3E%3C/svg%3E");
            background-size: cover;
            z-index: 0;
        }
        
        .product-showcase {
            display: flex;
            align-items: center;
            gap: 80px;
            margin-bottom: 120px;
            position: relative;
            z-index: 1;
        }
        
        .product-visual {
            flex: 1;
            position: relative;
        }
        
        .vr-device-container {
            position: relative;
            width: 100%;
            max-width: 550px;
            margin: 0 auto;
            perspective: 1000px;
        }
        
        .vr-device {
            position: relative;
            width: 100%;
            transform-style: preserve-3d;
            animation: deviceFloat 8s infinite ease-in-out;
            filter: drop-shadow(0 20px 30px rgba(0, 0, 0, 0.15));
        }
        
        .vr-device:hover {
            animation-play-state: paused;
        }
        
        @keyframes deviceFloat {
            0%, 100% { transform: translateY(0) rotateX(0) rotateY(0); }
            25% { transform: translateY(-20px) rotateX(5deg) rotateY(5deg); }
            50% { transform: translateY(0) rotateX(0) rotateY(0); }
            75% { transform: translateY(-10px) rotateX(-5deg) rotateY(-5deg); }
        }
        
        .vr-screen {
            width: 100%;
            height: 350px;
            background: linear-gradient(135deg, #0F172A 0%, #1E293B 100%);
            border-radius: 25px;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            overflow: hidden;
            box-shadow: var(--shadow-strong);
            border: 15px solid #0F172A;
        }
        
        .vr-screen::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: linear-gradient(to right, transparent, rgba(255, 255, 255, 0.05), transparent);
            transform: rotate(30deg);
            animation: shine 10s infinite linear;
        }
        
        .vr-screen-content {
            position: relative;
            z-index: 2;
            color: white;
            text-align: center;
            padding: 40px;
        }
        
        .screen-animation {
            width: 150px;
            height: 150px;
            margin: 0 auto 40px;
            position: relative;
        }
        
        .brain-icon {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 5rem;
            color: var(--light-teal);
            animation: brainPulse 4s infinite ease-in-out;
            text-shadow: 0 0 20px rgba(94, 234, 212, 0.7);
        }
        
        @keyframes brainPulse {
            0%, 100% { transform: translate(-50%, -50%) scale(1); }
            50% { transform: translate(-50%, -50%) scale(1.1); }
        }
        
        .pulse-ring {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 100%;
            height: 100%;
            border: 3px solid rgba(94, 234, 212, 0.5);
            border-radius: 50%;
            animation: ringPulse 4s infinite ease-in-out;
        }
        
        @keyframes ringPulse {
            0% { 
                transform: translate(-50%, -50%) scale(0.8);
                opacity: 1;
            }
            100% { 
                transform: translate(-50%, -50%) scale(1.8);
                opacity: 0;
            }
        }
        
        .vr-strap {
            width: 80%;
            height: 70px;
            background: linear-gradient(to bottom, #475569, #1E293B);
            margin: 0 auto;
            border-radius: 0 0 15px 15px;
            box-shadow: var(--shadow-medium);
        }
        
        .product-details {
            flex: 1;
        }
        
        .product-details h3 {
            font-size: 2.8rem;
            color: #111827;
            margin-bottom: 35px;
            position: relative;
            display: inline-block;
        }
        
        .product-details h3::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 0;
            width: 100px;
            height: 6px;
            background: var(--gradient-primary);
            border-radius: 3px;
        }
        
        .product-details h3 span {
            background: var(--gradient-primary);
            -webkit-background-clip: text;
            background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .product-details p {
            font-size: 1.2rem;
            color: #6B7280;
            margin-bottom: 30px;
            line-height: 1.8;
        }
        
        .feature-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 30px;
            margin-top: 50px;
        }
        
        .feature-item {
            display: flex;
            align-items: flex-start;
            gap: 20px;
            padding: 30px 25px;
            background: white;
            border-radius: 20px;
            box-shadow: var(--shadow-soft);
            transition: var(--transition-bounce);
            position: relative;
            overflow: hidden;
            z-index: 1;
        }
        
        .feature-item::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 6px;
            height: 100%;
            background: var(--gradient-primary);
        }
        
        .feature-item:hover {
            transform: translateY(-15px);
            box-shadow: var(--shadow-strong);
        }
        
        .feature-item:hover .feature-icon {
            animation: iconWobble 0.6s ease;
            background: var(--gradient-secondary);
        }
        
        @keyframes iconWobble {
            0%, 100% { transform: rotate(0deg); }
            25% { transform: rotate(-10deg); }
            75% { transform: rotate(10deg); }
        }
        
        .feature-icon {
            width: 60px;
            height: 60px;
            background: var(--gradient-primary);
            border-radius: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.5rem;
            flex-shrink: 0;
            transition: var(--transition-smooth);
        }
        
        .feature-text h4 {
            font-size: 1.3rem;
            color: #111827;
            margin-bottom: 10px;
        }
        
        .feature-text p {
            font-size: 1rem;
            color: #6B7280;
            margin-bottom: 0;
            line-height: 1.6;
        }
        
        /* 团队展示 - 统一色彩 */
        .team-section {
            padding: 140px 0;
            background: white;
            position: relative;
            overflow: hidden;
        }
        
        .team-section::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: url("data:image/svg+xml,%3Csvg width='100' height='100' viewBox='0 0 100 100' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M11 18c3.866 0 7-3.134 7-7s-3.134-7-7-7-7 3.134-7 7 3.134 7 7 7zm48 25c3.866 0 7-3.134 7-7s-3.134-7-7-7-7 3.134-7 7 3.134 7 7 7zm-43-7c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zm63 31c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zM34 90c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zm56-76c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zM12 86c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm28-65c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm23-11c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zm-6 60c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm29 22c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zM32 63c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zm57-13c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zm-9-21c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2zM60 91c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2zM35 41c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2zM12 60c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2z' fill='%2310b981' fill-opacity='0.03' fill-rule='evenodd'/%3E%3C/svg%3E");
            z-index: 0;
        }
        
        .team-members {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 40px;
            position: relative;
            z-index: 1;
        }
        
        .team-member {
            flex: 1;
            min-width: 300px;
            max-width: 350px;
            background: white;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: var(--shadow-soft);
            transition: var(--transition-smooth);
            position: relative;
            z-index: 1;
        }
        
        .team-member:hover {
            transform: translateY(-15px);
            box-shadow: var(--shadow-medium);
        }
        
        .member-header {
            height: 120px;
            background: var(--gradient-primary);
            position: relative;
            transition: var(--transition-smooth);
        }
        
        .team-member:hover .member-header {
            background: var(--gradient-secondary);
        }
        
        .member-avatar {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            background: white;
            position: absolute;
            bottom: -50px;
            left: 50%;
            transform: translateX(-50%);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.5rem;
            color: var(--teal);
            border: 5px solid white;
            box-shadow: var(--shadow-medium);
            transition: var(--transition-smooth);
        }
        
        .team-member:hover .member-avatar {
            transform: translateX(-50%) scale(1.05);
            color: var(--primary-green);
        }
        
        .member-body {
            padding: 70px 30px 30px;
            text-align: center;
        }
        
        .member-name {
            font-size: 1.6rem;
            color: #111827;
            margin-bottom: 10px;
        }
        
        .member-role {
            color: var(--teal);
            font-weight: 600;
            margin-bottom: 20px;
            font-size: 1rem;
            padding: 6px 16px;
            background-color: rgba(20, 184, 166, 0.1);
            border-radius: 50px;
            display: inline-block;
        }
        
        .member-bio {
            color: #6B7280;
            font-size: 1rem;
            line-height: 1.7;
        }
        
        /* 影响部分 - 统一色彩 */
        .impact-section {
            padding: 140px 0;
            background: var(--gradient-light);
            color: #1F2937;
            position: relative;
            overflow: hidden;
        }
        
        .impact-section::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: url("data:image/svg+xml,%3Csvg width='100' height='100' viewBox='0 0 100 100' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M11 18c3.866 0 7-3.134 7-7s-3.134-7-7-7-7 3.134-7 7 3.134 7 7 7zm48 25c3.866 0 7-3.134 7-7s-3.134-7-7-7-7 3.134-7 7 3.134 7 7 7zm-43-7c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zm63 31c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zM34 90c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zm56-76c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zM12 86c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm28-65c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm23-11c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zm-6 60c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm29 22c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zM32 63c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zm57-13c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zm-9-21c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2zM60 91c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2zM35 41c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2zM12 60c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2z' fill='%2310b981' fill-opacity='0.04' fill-rule='evenodd'/%3E%3C/svg%3E");
            z-index: 0;
        }
        
        .impact-section .section-title {
            color: #111827;
        }
        
        .impact-section .section-title span {
            background: var(--gradient-primary);
            -webkit-background-clip: text;
            background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .impact-section .section-description {
            color: #6B7280;
        }
        
        .impact-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 35px;
            margin-top: 80px;
            position: relative;
            z-index: 1;
        }
        
        .impact-card {
            background: white;
            border-radius: 20px;
            padding: 45px 30px;
            text-align: center;
            border: 1px solid rgba(16, 185, 129, 0.1);
            transition: var(--transition-smooth);
            position: relative;
            overflow: hidden;
            box-shadow: var(--shadow-soft);
        }
        
        .impact-card:hover {
            transform: translateY(-15px);
            box-shadow: var(--shadow-medium);
            border-color: rgba(16, 185, 129, 0.2);
        }
        
        .impact-icon {
            font-size: 3rem;
            margin-bottom: 25px;
            color: var(--teal);
            transition: var(--transition-smooth);
        }
        
        .impact-card:hover .impact-icon {
            transform: scale(1.1);
            color: var(--primary-green);
        }
        
        .impact-card h3 {
            font-size: 1.6rem;
            margin-bottom: 20px;
            color: #111827;
        }
        
        .impact-card p {
            color: #6B7280;
            font-size: 1.05rem;
            position: relative;
            z-index: 2;
            line-height: 1.7;
        }
        
        /* 商业模式 - 统一色彩 */
        .business-section {
            padding: 140px 0;
            background: white;
            position: relative;
            overflow: hidden;
        }
        
        .business-section::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: url("data:image/svg+xml,%3Csvg width='100' height='100' viewBox='0 0 100 100' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M11 18c3.866 0 7-3.134 7-7s-3.134-7-7-7-7 3.134-7 7 3.134 7 7 7zm48 25c3.866 0 7-3.134 7-7s-3.134-7-7-7-7 3.134-7 7 3.134 7 7 7zm-43-7c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zm63 31c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zM34 90c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zm56-76c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zM12 86c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm28-65c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm23-11c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zm-6 60c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm29 22c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zM32 63c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zm57-13c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zm-9-21c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2zM60 91c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2zM35 41c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2zM12 60c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2z' fill='%2310b981' fill-opacity='0.03' fill-rule='evenodd'/%3E%3C/svg%3E");
            z-index: 0;
        }
        
        .business-cards {
            display: flex;
            flex-wrap: wrap;
            gap: 40px;
            justify-content: center;
            position: relative;
            z-index: 1;
        }
        
        .business-card {
            flex: 1;
            min-width: 320px;
            background: white;
            border-radius: 25px;
            padding: 60px 40px;
            box-shadow: var(--shadow-medium);
            transition: var(--transition-bounce);
            position: relative;
            overflow: hidden;
            text-align: center;
            border: 1px solid rgba(16, 185, 129, 0.1);
        }
        
        .business-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 10px;
            background: var(--gradient-primary);
        }
        
        .business-card:hover {
            transform: translateY(-25px) scale(1.05);
            box-shadow: var(--shadow-strong);
            border-color: rgba(16, 185, 129, 0.2);
        }
        
        .business-icon {
            width: 90px;
            height: 90px;
            margin: 0 auto 35px;
            background: var(--gradient-primary);
            border-radius: 25px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 2.8rem;
            transition: var(--transition-bounce);
            box-shadow: var(--shadow-medium);
        }
        
        .business-card:hover .business-icon {
            background: var(--gradient-secondary);
            transform: rotate(15deg) scale(1.1);
        }
        
        .business-card h3 {
            font-size: 1.8rem;
            color: #111827;
            margin-bottom: 20px;
        }
        
        .business-card p {
            color: #6B7280;
            margin-bottom: 25px;
            line-height: 1.7;
        }
        
        .price-tag {
            font-size: 2.5rem;
            font-weight: 800;
            margin-top: 25px;
            background: var(--gradient-primary);
            -webkit-background-clip: text;
            background-clip: text;
            -webkit-text-fill-color: transparent;
            display: inline-block;
        }
        
        /* 联系部分 - 统一色彩 */
        .contact-section {
            padding: 140px 0 100px;
            background: var(--gradient-light);
            position: relative;
            overflow: hidden;
        }
        
        .contact-info {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 60px;
            margin-top: 80px;
            position: relative;
            z-index: 1;
        }
        
        .contact-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
            max-width: 280px;
            padding: 50px 35px;
            background: white;
            border-radius: 25px;
            box-shadow: var(--shadow-medium);
            transition: var(--transition-bounce);
            position: relative;
            overflow: hidden;
            border: 1px solid rgba(16, 185, 129, 0.1);
        }
        
        .contact-item::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 8px;
            background: var(--gradient-primary);
        }
        
        .contact-item:hover {
            transform: translateY(-20px);
            box-shadow: var(--shadow-strong);
            border-color: rgba(16, 185, 129, 0.2);
        }
        
        .contact-icon {
            width: 80px;
            height: 80px;
            background: var(--gradient-primary);
            border-radius: 25px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 2rem;
            margin-bottom: 25px;
            transition: var(--transition-bounce);
        }
        
        .contact-item:hover .contact-icon {
            background: var(--gradient-secondary);
            transform: rotate(15deg) scale(1.1);
        }
        
        .contact-item h4 {
            font-size: 1.5rem;
            color: #111827;
            margin-bottom: 15px;
        }
        
        .contact-item p {
            color: #6B7280;
            font-size: 1.1rem;
        }
        
        /* 页脚 - 统一色彩 */
        footer {
            background: var(--gradient-footer);
            color: white;
            padding: 100px 0 50px;
            position: relative;
            overflow: hidden;
        }
        
        .footer-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 50px;
            margin-bottom: 60px;
            position: relative;
            z-index: 1;
        }
        
        .footer-logo {
            display: flex;
            align-items: center;
            text-decoration: none;
        }
        
        .footer-logo-text {
            font-size: 2.5rem;
            font-weight: 800;
            color: white;
        }
        
        .footer-logo-text span {
            color: var(--light-teal);
        }
        
        .footer-tagline {
            font-size: 1.2rem;
            color: rgba(255, 255, 255, 0.8);
            margin-top: 15px;
        }
        
        .social-links {
            display: flex;
            gap: 20px;
        }
        
        .social-link {
            width: 60px;
            height: 60px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.5rem;
            text-decoration: none;
            transition: var(--transition-bounce);
        }
        
        .social-link:hover {
            background: var(--gradient-primary);
            transform: translateY(-10px) rotate(15deg);
        }
        
        .copyright {
            text-align: center;
            padding-top: 50px;
            border-top: 1px solid rgba(255, 255, 255, 0.2);
            color: rgba(255, 255, 255, 0.7);
            font-size: 1rem;
            position: relative;
            z-index: 1;
        }
        
        /* 响应式设计 */
        @media (max-width: 1200px) {
            .hero h1 {
                font-size: 4rem;
            }
            
            .hero-subtitle {
                font-size: 2rem;
            }
            
            .product-showcase {
                flex-direction: column;
                gap: 80px;
            }
            
            .impact-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }
        
        @media (max-width: 992px) {
            .section-title {
                font-size: 3rem;
            }
            
            .feature-grid {
                grid-template-columns: 1fr;
            }
            
            .impact-grid {
                grid-template-columns: 1fr;
                max-width: 500px;
                margin-left: auto;
                margin-right: auto;
            }
        }
        
        @media (max-width: 768px) {
            nav ul {
                display: none;
                position: fixed;
                top: 90px;
                left: 0;
                width: 100%;
                background: rgba(255, 255, 255, 0.98);
                backdrop-filter: blur(20px);
                -webkit-backdrop-filter: blur(20px);
                flex-direction: column;
                padding: 30px 20px;
                box-shadow: var(--shadow-strong);
                border-radius: 0 0 25px 25px;
                z-index: 999;
            }
            
            nav ul.active {
                display: flex;
            }
            
            nav ul li {
                margin: 20px 0;
            }
            
            .mobile-menu-btn {
                display: flex;
                align-items: center;
                justify-content: center;
            }
            
            .hero {
                padding: 130px 0 80px;
            }
            
            .hero h1 {
                font-size: 3.2rem;
            }
            
            .hero-subtitle {
                font-size: 1.7rem;
            }
            
            .hero-description {
                font-size: 1.2rem;
            }
            
            .cta-buttons {
                flex-direction: column;
                align-items: stretch;
            }
            
            .cta-button {
                width: 100%;
                justify-content: center;
            }
            
            .section-title {
                font-size: 2.5rem;
            }
            
            .stat-card {
                min-width: 100%;
            }
            
            .team-member {
                min-width: 100%;
            }
            
            .business-card {
                min-width: 100%;
            }
            
            .transition-logo {
                width: 80px;
                height: 80px;
            }
            
            .transition-logo i {
                font-size: 2.5rem;
            }
            
            .transition-text {
                font-size: 2.5rem;
            }
            
            .transition-progress {
                width: 250px;
            }
        }
        
        @media (max-width: 576px) {
            .hero {
                padding: 120px 0 60px;
            }
            
            .hero h1 {
                font-size: 2.8rem;
            }
            
            .hero-subtitle {
                font-size: 1.5rem;
            }
            
            .section-title {
                font-size: 2.2rem;
            }
            
            .product-details h3 {
                font-size: 2.2rem;
            }
            
            .footer-content {
                flex-direction: column;
                text-align: center;
            }
            
            .transition-text {
                font-size: 2rem;
            }
            
            .transition-progress {
                width: 200px;
            }
        }
    </style>
</head>
<body>
    <!-- 页面切换动画层 -->
    <div id="page-transition" class="page-transition">
        <div class="transition-logo">
            <i class="fas fa-brain"></i>
        </div>
        <div class="transition-text">MemVR</div>
        <div class="transition-progress">
            <div class="transition-progress-bar"></div>
        </div>
        <div class="transition-message">加载中，请稍候...</div>
    </div>
    
    <!-- 自然背景动画 -->
    <div class="nature-background">
        <!-- 这里通过JS生成浮动元素 -->
    </div>
    
    <!-- 导航栏 -->
    <header id="header">
        <div class="container nav-container">
            <a href="#" class="logo">
                <div class="logo-icon">
                    <i class="fas fa-brain"></i>
                </div>
                <div class="logo-text">MemVR</div>
            </a>
            
            <button class="mobile-menu-btn" id="mobileMenuBtn">
                <i class="fas fa-bars"></i>
            </button>
            
            <nav>
                <ul id="navMenu">
                    <li><a href="#home" class="nav-link">首页</a></li>
                    <li><a href="#problem" class="nav-link">挑战</a></li>
                    <li><a href="#solution" class="nav-link">解决方案</a></li>
                    <li><a href="#team" class="nav-link">团队</a></li>
                    <li><a href="#impact" class="nav-link">影响</a></li>
                    <li><a href="#business" class="nav-link">商业模式</a></li>
                    <li><a href="#contact" class="nav-link">联系</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- 首页英雄区域 -->
    <section class="hero" id="home">
        <div class="hero-bg"></div>
        
        <div class="container">
            <div class="hero-content">
                <div class="hero-tagline">
                    <i class="fas fa-seedling"></i> 康莱德竞赛 · 生命科技项目
                </div>
                <h1><span class="text-nature-gradient">重新播种记忆的希望</span></h1>
                <div class="hero-subtitle text-flutter">VR技术让记忆测试如春日般生机勃勃</div>
                <p class="hero-description">MemVR是一款基于虚拟现实技术的阿尔茨海默症早期筛查游戏，通过沉浸式虚拟环境中的自然场景记忆任务，在症状严重前发现认知衰退的早期迹象。专为50岁以上成年人设计，让记忆筛查如春日漫步般自然舒适。</p>
                
                <div class="cta-buttons">
                    <a href="#solution" class="cta-button primary">
                        <i class="fas fa-play-circle"></i> <span class="text-grow">体验VR自然之旅</span>
                    </a>
                    <a href="#impact" class="cta-button secondary">
                        <i class="fas fa-chart-line"></i> <span class="text-bloom">查看生命影响力</span>
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- 问题展示 -->
    <section class="problem-section" id="problem">
        <div class="container">
            <div class="section-header">
                <div class="section-subtitle">
                    <i class="fas fa-exclamation-triangle"></i> 严峻的现实挑战
                </div>
                <h2 class="section-title">为什么我们需要 <span class="text-nature-gradient">MemVR</span>？</h2>
                <p class="section-description">传统筛查方法的局限性导致大多数患者未能及时诊断，错过了早期干预的最佳时机。全球有超过75%的痴呆症患者未被确诊，如同未能在种子枯萎前给予水分。</p>
            </div>
            
            <div class="stats-container">
                <div class="stat-card">
                    <div class="stat-number text-nature-gradient">75%</div>
                    <div class="stat-label">痴呆症患者未被诊断</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number text-nature-gradient">5700万</div>
                    <div class="stat-label">全球痴呆症患者人数</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number text-nature-gradient">1000万</div>
                    <div class="stat-label">每年新增病例</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number text-nature-gradient">1.73倍</div>
                    <div class="stat-label">有家族史者的患病风险</div>
                </div>
            </div>
        </div>
    </section>

    <!-- 产品展示 -->
    <section class="product-section" id="solution">
        <div class="container">
            <div class="section-header">
                <div class="section-subtitle">
                    <i class="fas fa-lightbulb"></i> 创新解决方案
                </div>
                <h2 class="section-title"><span class="text-nature-gradient">VR自然疗法</span> 记忆筛查</h2>
                <p class="section-description">基于Unity和XR交互工具包开发的沉浸式VR自然环境，结合临床验证的记忆测试逻辑，为用户提供如春日花园般舒适的认知筛查体验</p>
            </div>
            
            <div class="product-showcase">
                <div class="product-visual">
                    <div class="vr-device-container">
                        <div class="vr-device">
                            <div class="vr-screen">
                                <div class="vr-screen-content">
                                    <div class="screen-animation">
                                        <div class="brain-icon">
                                            <i class="fas fa-brain"></i>
                                        </div>
                                        <div class="pulse-ring"></div>
                                        <div class="pulse-ring" style="animation-delay: 1s;"></div>
                                        <div class="pulse-ring" style="animation-delay: 2s;"></div>
                                    </div>
                                    <h3>MemVR 自然筛查系统</h3>
                                    <p>沉浸式记忆花园体验</p>
                                </div>
                            </div>
                            <div class="vr-strap"></div>
                        </div>
                    </div>
                </div>
                
                <div class="product-details">
                    <h3>技术领先的 <span class="text-nature-gradient">VR自然认知筛查</span> 工具</h3>
                    <p>我们的创新是一款基于VR的阿尔茨海默症测试游戏，旨在让心理健康测试变得如春日花园般舒适、易于获取且充满乐趣。与令人畏惧的医院测试不同，用户在沉浸式虚拟自然环境中完成熟悉的记忆任务，同时系统被动跟踪准确性、反应时间和行为模式。</p>
                    <p>通过这项创新，可以在症状变得严重之前轻松检测到认知衰退的早期迹象，从而及时进行治疗或延缓病情发展。产品专为50岁以上的成年人、关心年迈父母健康的家庭以及缺乏先进诊断工具的小型诊所或养老机构设计。</p>
                    
                    <div class="feature-grid">
                        <div class="feature-item">
                            <div class="feature-icon">
                                <i class="fas fa-mountain"></i>
                            </div>
                            <div class="feature-text">
                                <h4>沉浸式自然场景</h4>
                                <p>基于Unity和XR交互工具包开发，提供森林、花园、海滩等多种自然VR环境</p>
                            </div>
                        </div>
                        
                        <div class="feature-item">
                            <div class="feature-icon">
                                <i class="fas fa-language"></i>
                            </div>
                            <div class="feature-text">
                                <h4>多语言自然语音</h4>
                                <p>语音转文本系统支持多语言指令，如鸟鸣般自然的交互体验</p>
                            </div>
                        </div>
                        
                        <div class="feature-item">
                            <div class="feature-icon">
                                <i class="fas fa-leaf"></i>
                            </div>
                            <div class="feature-text">
                                <h4>花园记忆测试</h4>
                                <p>在虚拟花园中完成植物识别、路径记忆等自然认知任务</p>
                            </div>
                        </div>
                        
                        <div class="feature-item">
                            <div class="feature-icon">
                                <i class="fas fa-chart-bar"></i>
                            </div>
                            <div class="feature-text">
                                <h4>自然行为跟踪</h4>
                                <p>跟踪自然探索模式、反应时间和行为模式，提供全面认知评估</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 团队介绍 - 统一色彩 -->
    <section class="team-section" id="team">
        <div class="container">
            <div class="section-header">
                <div class="section-subtitle">
                    <i class="fas fa-users"></i> 我们的团队
                </div>
                <h2 class="section-title">因 <span class="text-nature-gradient">共同使命</span> 而聚集</h2>
                <p class="section-description">我们因共同的兴趣而聚集：利用沉浸式自然技术解决现实世界的健康问题。团队成员拥有VR开发、医学研究和自然疗法的综合专长</p>
            </div>
            
            <div class="team-members">
                <div class="team-member">
                    <div class="member-header"></div>
                    <div class="member-avatar">
                        <i class="fas fa-user-tie"></i>
                    </div>
                    <div class="member-body">
                        <h3 class="member-name">Owen</h3>
                        <div class="member-role">VR开发与自然交互负责人</div>
                        <p class="member-bio">使用Unity领导VR自然场景开发和交互机制。在注意到祖父的记忆衰退后，激发了他采取行动。拥有丰富的VR自然场景开发经验和技术专长。</p>
                    </div>
                </div>
                
                <div class="team-member">
                    <div class="member-header"></div>
                    <div class="member-avatar">
                        <i class="fas fa-chart-bar"></i>
                    </div>
                    <div class="member-body">
                        <h3 class="member-name">Sam</h3>
                        <div class="member-role">市场营销与自然疗法整合</div>
                        <p class="member-bio">专注于产品营销和业务管理，整合自然疗法元素。确保我们的解决方案能够触达需要它的用户，并建立可持续的商业模式。</p>
                    </div>
                </div>
                
                <div class="team-member">
                    <div class="member-header"></div>
                    <div class="member-avatar">
                        <i class="fas fa-user-md"></i>
                    </div>
                    <div class="member-body">
                        <h3 class="member-name">医学顾问团队</h3>
                        <div class="member-role">自然疗法与临床指导</div>
                        <p class="member-bio">我们与神经科学、老年医学和自然疗法专家合作，指导医学准确性，确保任务反映真实的认知筛查逻辑，使产品具有临床可靠性。</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 影响部分 - 统一色彩 -->
    <section class="impact-section" id="impact">
        <div class="container">
            <div class="section-header">
                <div class="section-subtitle">
                    <i class="fas fa-hand-holding-heart"></i> 项目影响
                </div>
                <h2 class="section-title">改变阿尔茨海默症 <span class="text-nature-gradient">早期检测</span> 生态</h2>
                <p class="section-description">我们的创新不仅改善了个人和家庭的认知健康管理方式，还为公共卫生系统减轻了负担，如同为记忆花园注入新的生命</p>
            </div>
            
            <div class="impact-grid">
                <div class="impact-card">
                    <div class="impact-icon">
                        <i class="fas fa-home"></i>
                    </div>
                    <h3>舒适便捷的家用自然测试</h3>
                    <p>消除医院访问的需要，用熟悉的家庭式虚拟自然环境取代抽象的测试表。用户无需解释医学术语或遵循复杂说明，只需通过语音和视觉提示完成引导任务。</p>
                </div>
                
                <div class="impact-card">
                    <div class="impact-icon">
                        <i class="fas fa-brain"></i>
                    </div>
                    <h3>早期自然检测与干预</h3>
                    <p>阿尔茨海默症的早期干预至关重要，但当前系统依赖于个人识别症状并愿意接受临床测试。我们的产品通过提供负担得起、易于使用的自然工具直接解决这个问题。</p>
                </div>
                
                <div class="impact-card">
                    <div class="impact-icon">
                        <i class="fas fa-chart-line"></i>
                    </div>
                    <h3>多维度自然跟踪分析</h3>
                    <p>我们跟踪自然探索模式和头部运动，寻找迷失方向或重复回溯的迹象。多语言用户可以在测试期间切换语言，长期性能趋势被存储以帮助识别多次会话中的衰退。</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 商业模式 - 统一色彩 -->
    <section class="business-section" id="business">
        <div class="container">
            <div class="section-header">
                <div class="section-subtitle">
                    <i class="fas fa-seedling"></i> 可持续发展模式
                </div>
                <h2 class="section-title"><span class="text-nature-gradient">可持续</span> 的盈利模式</h2>
                <p class="section-description">整合直接销售、机构许可和订阅服务，创造如自然生态般可循环的经常性收入流，支持产品的长期发展</p>
            </div>
            
            <div class="business-cards">
                <div class="business-card">
                    <div class="business-icon">
                        <i class="fas fa-shopping-cart"></i>
                    </div>
                    <h3>直接面向消费者</h3>
                    <p>通过VR应用商店和官方网站以每年每用户约70-80美元（约499元）的价格销售，显著低于传统的医院认知评估或影像测试，支持频繁的家庭自然筛查。</p>
                    <div class="price-tag">$70-80/年</div>
                </div>
                
                <div class="business-card">
                    <div class="business-icon">
                        <i class="fas fa-building"></i>
                    </div>
                    <h3>机构自然疗法许可</h3>
                    <p>为小型诊所和养老机构提供按设备或按座位的年度许可包。这些许可允许机构使用单个VR头显对大量患者进行测试，大幅降低每位患者的筛查成本。</p>
                    <div class="price-tag">定制许可</div>
                </div>
                
                <div class="business-card">
                    <div class="business-icon">
                        <i class="fas fa-database"></i>
                    </div>
                    <h3>自然数据合作与研究</h3>
                    <p>使用匿名和经同意的自然行为数据，研究机构可以通过纵向认知研究的付费合作伙伴关系获得收入。这为阿尔茨海默症研究提供了宝贵的数据资源。</p>
                    <div class="price-tag">研究合作</div>
                </div>
            </div>
            
            <div style="margin-top: 100px; text-align: center;">
                <h3 style="font-size: 2.5rem; color: #111827; margin-bottom: 30px;" class="text-nature-gradient">资金需求与预测</h3>
                <p style="max-width: 800px; margin: 0 auto 50px; color: #6B7280; font-size: 1.2rem; line-height: 1.8;">我们需要大约500,000-600,000美元的初始资金来完成开发并推出产品。资金将用于VR自然场景开发、AI分析、多语言自然语音支持和可用性测试(35-40%)，市场营销、养老机构试点计划和通过VR平台的客户获取(25-30%)，运营费用包括云基础设施、合规准备和客户支持(约20%)，其余资金将用于应急和早期合作伙伴关系。</p>
                <div style="display: flex; justify-content: center; flex-wrap: wrap; gap: 35px;">
                    <div style="text-align: center; padding: 30px; min-width: 200px; background: white; border-radius: 20px; box-shadow: var(--shadow-medium); border: 1px solid rgba(16, 185, 129, 0.1);">
                        <div style="font-size: 3rem; font-weight: 800; background: var(--gradient-primary); -webkit-background-clip: text; background-clip: text; -webkit-text-fill-color: transparent;" class="text-grow">5,000+</div>
                        <div style="font-weight: 700; color: var(--primary-green); font-size: 1.2rem;">第一年用户</div>
                    </div>
                    <div style="text-align: center; padding: 30px; min-width: 200px; background: white; border-radius: 20px; box-shadow: var(--shadow-medium); border: 1px solid rgba(16, 185, 129, 0.1);">
                        <div style="font-size: 3rem; font-weight: 800; background: var(--gradient-secondary); -webkit-background-clip: text; background-clip: text; -webkit-text-fill-color: transparent;" class="text-flutter">25,000+</div>
                        <div style="font-weight: 700; color: var(--primary-green); font-size: 1.2rem;">第四年用户</div>
                    </div>
                    <div style="text-align: center; padding: 30px; min-width: 200px; background: white; border-radius: 20px; box-shadow: var(--shadow-medium); border: 1px solid rgba(16, 185, 129, 0.1);">
                        <div style="font-size: 3rem; font-weight: 800; background: var(--gradient-primary); -webkit-background-clip: text; background-clip: text; -webkit-text-fill-color: transparent;" class="text-nature-gradient">60-70%</div>
                        <div style="font-weight: 700; color: var(--primary-green); font-size: 1.2rem;">毛利率</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 联系部分 -->
    <section class="contact-section" id="contact">
        <div class="container">
            <div class="section-header">
                <div class="section-subtitle">
                    <i class="fas fa-envelope"></i> 联系我们
                </div>
                <h2 class="section-title">期待与您 <span class="text-nature-gradient">合作</span></h2>
                <p class="section-description">如果您对我们的创新项目感兴趣，欢迎与我们取得联系，共同推动阿尔茨海默症早期筛查的普及，让记忆花园更加生机勃勃</p>
            </div>
            
            <div class="contact-info">
                <div class="contact-item">
                    <div class="contact-icon">
                        <i class="fas fa-map-marker-alt"></i>
                    </div>
                    <h4>自然科技园区</h4>
                    <p>生命科技园区自然疗法中心</p>
                </div>
                
                <div class="contact-item">
                    <div class="contact-icon">
                        <i class="fas fa-phone"></i>
                    </div>
                    <h4>电话</h4>
                    <p>123-456-7890</p>
                </div>
                
                <div class="contact-item">
                    <div class="contact-icon">
                        <i class="fas fa-envelope"></i>
                    </div>
                    <h4>邮箱</h4>
                    <p>contact@memvr-nature.com</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 页脚 - 统一色彩 -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-logo">
                    <div>
                        <div class="footer-logo-text">Mem<span class="text-nature-gradient">VR</span></div>
                        <div class="footer-tagline">轻松筛查，守护记忆花园</div>
                    </div>
                </div>
                
                <div class="social-links">
                    <a href="#" class="social-link">
                        <i class="fab fa-twitter"></i>
                    </a>
                    <a href="#" class="social-link">
                        <i class="fab fa-linkedin-in"></i>
                    </a>
                    <a href="#" class="social-link">
                        <i class="fab fa-facebook-f"></i>
                    </a>
                    <a href="#" class="social-link">
                        <i class="fab fa-instagram"></i>
                    </a>
                </div>
            </div>
            
            <div class="copyright">
                <p>MemVR - VR阿尔茨海默症早期筛查游戏 &copy; 2023 康莱德竞赛项目 | 本网站所有数据均基于实际研究和测试结果</p>
                <p style="margin-top: 15px;">地址：生命科技园区自然疗法中心 | 电话：123-456-7890</p>
            </div>
        </div>
    </footer>

    <script>
        // 创建生机勃勃的自然背景元素
        function createNatureBackground() {
            const natureBg = document.querySelector('.nature-background');
            
            // 创建漂浮的叶子
            for (let i = 0; i < 15; i++) {
                const leaf = document.createElement('div');
                leaf.className = 'floating-leaf';
                leaf.style.width = `${20 + Math.random() * 40}px`;
                leaf.style.height = `${20 + Math.random() * 40}px`;
                leaf.style.left = `${Math.random() * 100}%`;
                leaf.style.top = `${Math.random() * 100}%`;
                leaf.style.backgroundColor = `rgba(${Math.floor(Math.random() * 50) + 100}, ${Math.floor(Math.random() * 100) + 150}, ${Math.floor(Math.random() * 50) + 100}, ${0.1 + Math.random() * 0.2})`;
                leaf.style.animationDuration = `${20 + Math.random() * 20}s`;
                leaf.style.animationDelay = `${Math.random() * 10}s`;
                natureBg.appendChild(leaf);
            }
            
            // 创建漂浮的花朵
            for (let i = 0; i < 10; i++) {
                const blossom = document.createElement('div');
                blossom.className = 'floating-blossom';
                blossom.style.width = `${15 + Math.random() * 30}px`;
                blossom.style.height = `${15 + Math.random() * 30}px`;
                blossom.style.left = `${Math.random() * 100}%`;
                blossom.style.top = `${Math.random() * 100}%`;
                blossom.style.backgroundColor = `rgba(${Math.floor(Math.random() * 100) + 150}, ${Math.floor(Math.random() * 50) + 100}, ${Math.floor(Math.random() * 100) + 150}, ${0.1 + Math.random() * 0.2})`;
                blossom.style.animationDuration = `${25 + Math.random() * 25}s`;
                blossom.style.animationDelay = `${Math.random() * 10}s`;
                natureBg.appendChild(blossom);
            }
            
            // 创建漂浮的气泡
            for (let i = 0; i < 8; i++) {
                const bubble = document.createElement('div');
                bubble.className = 'floating-bubble';
                bubble.style.width = `${30 + Math.random() * 60}px`;
                bubble.style.height = `${30 + Math.random() * 60}px`;
                bubble.style.left = `${Math.random() * 100}%`;
                bubble.style.top = `${Math.random() * 100}%`;
                bubble.style.borderColor = `rgba(${Math.floor(Math.random() * 100) + 100}, ${Math.floor(Math.random() * 150) + 100}, ${Math.floor(Math.random() * 100) + 150}, ${0.2 + Math.random() * 0.2})`;
                bubble.style.animationDuration = `${30 + Math.random() * 30}s`;
                bubble.style.animationDelay = `${Math.random() * 10}s`;
                natureBg.appendChild(bubble);
            }
        }
        
        // 移动菜单切换
        const mobileMenuBtn = document.getElementById('mobileMenuBtn');
        const navMenu = document.getElementById('navMenu');
        
        mobileMenuBtn.addEventListener('click', () => {
            navMenu.classList.toggle('active');
            mobileMenuBtn.innerHTML = navMenu.classList.contains('active') 
                ? '<i class="fas fa-times"></i>' 
                : '<i class="fas fa-bars"></i>';
        });
        
        // 滚动时更新导航栏状态
        const header = document.getElementById('header');
        window.addEventListener('scroll', () => {
            if (window.scrollY > 100) {
                header.classList.add('scrolled');
            } else {
                header.classList.remove('scrolled');
            }
        });
        
        // ==================== 页面切换动画逻辑 ====================
        const pageTransition = document.getElementById('page-transition');
        const navLinks = document.querySelectorAll('.nav-link');
        const sections = document.querySelectorAll('section');
        
        // 为每个导航链接添加点击事件
        navLinks.forEach(link => {
            link.addEventListener('click', function(e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                if (targetId === '#') return;
                
                // 显示页面切换动画
                showPageTransition(targetId);
            });
        });
        
        // 显示页面切换动画
        function showPageTransition(targetId) {
            // 显示过渡层
            pageTransition.classList.add('active');
            
            // 更新过渡消息
            const messages = [
                "加载中，请稍候...",
                "准备新的页面...",
                "正在加载内容...",
                "即将完成...",
                "欢迎来到MemVR"
            ];
            let messageIndex = 0;
            const messageElement = document.querySelector('.transition-message');
            
            // 随机更新消息
            const messageInterval = setInterval(() => {
                messageElement.textContent = messages[messageIndex];
                messageIndex = (messageIndex + 1) % messages.length;
            }, 500);
            
            // 1.2秒后完成过渡并滚动到目标位置
            setTimeout(() => {
                // 清除消息间隔
                clearInterval(messageInterval);
                
                // 隐藏过渡层
                pageTransition.classList.remove('active');
                
                // 重置进度条
                const progressBar = document.querySelector('.transition-progress-bar');
                progressBar.style.animation = 'none';
                setTimeout(() => {
                    progressBar.style.animation = 'progressFill 1.2s ease-in-out forwards';
                }, 10);
                
                // 滚动到目标位置
                const targetElement = document.querySelector(targetId);
                if (targetElement) {
                    // 关闭移动菜单
                    navMenu.classList.remove('active');
                    mobileMenuBtn.innerHTML = '<i class="fas fa-bars"></i>';
                    
                    // 计算滚动位置
                    const headerHeight = header.offsetHeight;
                    const targetPosition = targetElement.getBoundingClientRect().top + window.pageYOffset - headerHeight;
                    
                    // 平滑滚动
                    window.scrollTo({
                        top: targetPosition,
                        behavior: 'smooth'
                    });
                    
                    // 更新URL哈希
                    history.pushState(null, null, targetId);
                    
                    // 为目标部分添加进入动画
                    targetElement.classList.add('page-enter');
                    setTimeout(() => {
                        targetElement.classList.remove('page-enter');
                    }, 800);
                }
            }, 1200);
        }
        
        // 为CTA按钮添加页面切换动画
        const ctaButtons = document.querySelectorAll('.cta-button');
        ctaButtons.forEach(button => {
            button.addEventListener('click', function(e) {
                const href = this.getAttribute('href');
                if (href && href.startsWith('#')) {
                    e.preventDefault();
                    showPageTransition(href);
                }
            });
        });
        
        // 生机勃勃的文字动画效果
        function initTextAnimations() {
            // 为所有标题添加生机勃勃的动画
            const headings = document.querySelectorAll('h1, h2, h3');
            headings.forEach(heading => {
                if (!heading.classList.contains('text-nature-gradient')) {
                    heading.classList.add('text-nature-gradient');
                }
            });
            
            // 为数字添加脉冲动画
            const numbers = document.querySelectorAll('.stat-number');
            numbers.forEach(number => {
                setInterval(() => {
                    number.classList.add('text-grow');
                    setTimeout(() => {
                        number.classList.remove('text-grow');
                    }, 1000);
                }, 3000);
            });
        }
        
        // 页面加载时初始化
        window.addEventListener('load', () => {
            // 创建自然背景
            createNatureBackground();
            
            // 初始化文字动画
            initTextAnimations();
            
            // 添加页面加载动画
            document.body.style.opacity = '0';
            document.body.style.transition = 'opacity 1s ease';
            
            // 显示初始页面过渡效果
            setTimeout(() => {
                pageTransition.classList.add('active');
                setTimeout(() => {
                    pageTransition.classList.remove('active');
                    document.body.style.opacity = '1';
                }, 1200);
            }, 300);
            
            // 为按钮添加生机勃勃的悬停效果
            const buttons = document.querySelectorAll('.cta-button');
            buttons.forEach(button => {
                button.addEventListener('mouseenter', () => {
                    button.classList.add('text-flutter');
                });
                button.addEventListener('mouseleave', () => {
                    button.classList.remove('text-flutter');
                });
            });
            
            // 为卡片添加生机勃勃的悬停效果
            const cards = document.querySelectorAll('.stat-card, .feature-item, .team-member, .impact-card, .business-card, .contact-item');
            cards.forEach(card => {
                card.addEventListener('mouseenter', () => {
                    card.style.boxShadow = '0 25px 50px rgba(0, 0, 0, 0.2)';
                });
                card.addEventListener('mouseleave', () => {
                    card.style.boxShadow = '';
                });
            });
            
            // 初始化滚动状态
            window.dispatchEvent(new Event('scroll'));
        });
        
        // 添加滚动视差效果
        window.addEventListener('scroll', () => {
            const scrolled = window.pageYOffset;
            const natureBg = document.querySelector('.nature-background');
            
            // 为背景元素添加视差效果
            const leaves = document.querySelectorAll('.floating-leaf');
            const blossoms = document.querySelectorAll('.floating-blossom');
            const bubbles = document.querySelectorAll('.floating-bubble');
            
            leaves.forEach((leaf, index) => {
                leaf.style.transform = `translateY(${scrolled * 0.05 * (index % 3 + 1)}px)`;
            });
            
            blossoms.forEach((blossom, index) => {
                blossom.style.transform = `translateY(${scrolled * 0.03 * (index % 4 + 1)}px)`;
            });
            
            bubbles.forEach((bubble, index) => {
                bubble.style.transform = `translateY(${scrolled * 0.02 * (index % 5 + 1)}px)`;
            });
        });
        
        // 添加鼠标移动效果
        document.addEventListener('mousemove', (e) => {
            const x = e.clientX / window.innerWidth;
            const y = e.clientY / window.innerHeight;
            
            // 为背景元素添加轻微跟随效果
            const leaves = document.querySelectorAll('.floating-leaf');
            const blossoms = document.querySelectorAll('.floating-blossom');
            
            leaves.forEach((leaf, index) => {
                const moveX = (x - 0.5) * 10 * (index % 3 + 1);
                const moveY = (y - 0.5) * 10 * (index % 3 + 1);
                leaf.style.transform += ` translate(${moveX}px, ${moveY}px)`;
            });
            
            blossoms.forEach((blossom, index) => {
                const moveX = (x - 0.5) * 15 * (index % 4 + 1);
                const moveY = (y - 0.5) * 15 * (index % 4 + 1);
                blossom.style.transform += ` translate(${moveX}px, ${moveY}px)`;
            });
        });
    </script>
</body>
</html>
