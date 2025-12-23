<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ARNAD MODHU HOUSE - স্বাদের রাজ্য</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Hind Siliguri', sans-serif;
        }
        
        :root {
            --primary: #D35400;
            --secondary: #F39C12;
            --light: #FDEBD0;
            --dark: #7E5109;
            --success: #27AE60;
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
            padding: 0 15px;
        }
        
        /* Header Styles */
        header {
            background: linear-gradient(to right, var(--primary), var(--secondary));
            color: white;
            padding: 15px 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
        }
        
        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .logo-icon {
            font-size: 32px;
            color: var(--light);
        }
        
        .logo h1 {
            font-size: 24px;
            font-weight: 700;
        }
        
        .logo span {
            font-size: 14px;
            display: block;
            color: var(--light);
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 20px;
        }
        
        nav ul li a {
            color: white;
            text-decoration: none;
            font-weight: 600;
            font-size: 16px;
            padding: 8px 12px;
            border-radius: 4px;
            transition: all 0.3s ease;
        }
        
        nav ul li a:hover, nav ul li a.active {
            background-color: rgba(255,255,255,0.2);
        }
        
        .mobile-menu-btn {
            display: none;
            font-size: 24px;
            background: none;
            border: none;
            color: white;
            cursor: pointer;
        }
        
        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)), url('https://images.unsplash.com/photo-1568901346375-23c9450c58cd?ixlib=rb-4.0.3&auto=format&fit=crop&w=1200&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            padding: 80px 0;
            text-align: center;
        }
        
        .hero h2 {
            font-size: 36px;
            margin-bottom: 20px;
        }
        
        .hero p {
            font-size: 18px;
            max-width: 700px;
            margin: 0 auto 30px;
        }
        
        .btn {
            display: inline-block;
            background-color: var(--primary);
            color: white;
            padding: 12px 28px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            font-size: 16px;
            transition: all 0.3s ease;
            border: none;
            cursor: pointer;
        }
        
        .btn:hover {
            background-color: var(--secondary);
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }
        
        /* Products Section */
        .section-title {
            text-align: center;
            margin: 60px 0 40px;
            color: var(--dark);
            font-size: 32px;
            position: relative;
        }
        
        .section-title:after {
            content: '';
            position: absolute;
            width: 100px;
            height: 4px;
            background-color: var(--primary);
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            border-radius: 2px;
        }
        
        .products {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 30px;
            margin-bottom: 60px;
        }
        
        .product-card {
            background-color: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            transition: all 0.3s ease;
        }
        
        .product-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0,0,0,0.1);
        }
        
        .product-img {
            height: 200px;
            width: 100%;
            object-fit: cover;
        }
        
        .product-info {
            padding: 20px;
        }
        
        .product-info h3 {
            color: var(--dark);
            margin-bottom: 10px;
            font-size: 20px;
        }
        
        .product-info p {
            color: #666;
            margin-bottom: 15px;
            font-size: 14px;
        }
        
        .product-price {
            color: var(--primary);
            font-size: 22px;
            font-weight: 700;
            margin-bottom: 15px;
        }
        
        .order-btn {
            width: 100%;
            padding: 10px;
            background-color: var(--secondary);
            color: white;
            border: none;
            border-radius: 5px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
        }
        
        .order-btn:hover {
            background-color: var(--primary);
        }
        
        /* Payment Section */
        .payment-section {
            background-color: white;
            padding: 50px 0;
            margin: 40px 0;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
        }
        
        .payment-methods {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 20px;
            margin-top: 40px;
        }
        
        .payment-method {
            background-color: var(--light);
            border-radius: 10px;
            padding: 20px;
            width: 150px;
            text-align: center;
            transition: all 0.3s ease;
        }
        
        .payment-method:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 15px rgba(0,0,0,0.1);
        }
        
        .payment-icon {
            font-size: 40px;
            margin-bottom: 15px;
            color: var(--primary);
        }
        
        .payment-method h4 {
            color: var(--dark);
            font-size: 16px;
        }
        
        /* Order Form */
        .order-form-container {
            background-color: white;
            padding: 40px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            margin-bottom: 60px;
        }
        
        .form-title {
            color: var(--dark);
            margin-bottom: 30px;
            text-align: center;
            font-size: 28px;
        }
        
        .form-row {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            margin-bottom: 20px;
        }
        
        .form-group {
            flex: 1;
            min-width: 250px;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 8px;
            color: var(--dark);
            font-weight: 600;
        }
        
        .form-group input, .form-group select, .form-group textarea {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 16px;
        }
        
        .form-group input:focus, .form-group select:focus, .form-group textarea:focus {
            outline: none;
            border-color: var(--primary);
        }
        
        /* Footer */
        footer {
            background-color: var(--dark);
            color: white;
            padding: 50px 0 20px;
            margin-top: 40px;
        }
        
        .footer-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            margin-bottom: 40px;
        }
        
        .footer-column h3 {
            font-size: 20px;
            margin-bottom: 20px;
            color: var(--light);
            position: relative;
            padding-bottom: 10px;
        }
        
        .footer-column h3:after {
            content: '';
            position: absolute;
            width: 50px;
            height: 3px;
            background-color: var(--primary);
            bottom: 0;
            left: 0;
        }
        
        .footer-column ul {
            list-style: none;
        }
        
        .footer-column ul li {
            margin-bottom: 10px;
        }
        
        .footer-column ul li a {
            color: #ddd;
            text-decoration: none;
            transition: all 0.3s ease;
        }
        
        .footer-column ul li a:hover {
            color: var(--secondary);
            padding-left: 5px;
        }
        
        .contact-info li {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-bottom: 15px;
        }
        
        .social-icons {
            display: flex;
            gap: 15px;
            margin-top: 20px;
        }
        
        .social-icons a {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background-color: rgba(255,255,255,0.1);
            border-radius: 50%;
            color: white;
            font-size: 18px;
            transition: all 0.3s ease;
        }
        
        .social-icons a:hover {
            background-color: var(--primary);
            transform: translateY(-5px);
        }
        
        .copyright {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid rgba(255,255,255,0.1);
            font-size: 14px;
            color: #aaa;
        }
        
        /* Responsive Styles */
        @media (max-width: 992px) {
            .hero h2 {
                font-size: 32px;
            }
            
            .hero p {
                font-size: 16px;
            }
        }
        
        @media (max-width: 768px) {
            nav ul {
                display: none;
                position: absolute;
                top: 100%;
                left: 0;
                width: 100%;
                background-color: var(--primary);
                flex-direction: column;
                padding: 20px 0;
                box-shadow: 0 10px 15px rgba(0,0,0,0.1);
            }
            
            nav ul.show {
                display: flex;
            }
            
            nav ul li {
                margin: 0;
                text-align: center;
            }
            
            nav ul li a {
                display: block;
                padding: 15px;
            }
            
            .mobile-menu-btn {
                display: block;
            }
            
            .header-container {
                flex-wrap: wrap;
            }
            
            .hero {
                padding: 60px 0;
            }
            
            .hero h2 {
                font-size: 28px;
            }
            
            .section-title {
                font-size: 28px;
            }
            
            .order-form-container {
                padding: 25px;
            }
        }
        
        @media (max-width: 576px) {
            .products {
                grid-template-columns: 1fr;
            }
            
            .payment-method {
                width: 120px;
            }
            
            .form-group {
                min-width: 100%;
            }
            
            .footer-container {
                grid-template-columns: 1fr;
            }
        }
        
        /* Order Confirmation */
        .order-confirmation {
            display: none;
            background-color: var(--success);
            color: white;
            padding: 20px;
            border-radius: 10px;
            text-align: center;
            margin: 30px 0;
        }
        
        .order-confirmation.show {
            display: block;
        }
        
        .order-confirmation i {
            font-size: 50px;
            margin-bottom: 20px;
        }
        
        .order-confirmation h3 {
            font-size: 24px;
            margin-bottom: 10px;
        }
    </style>
</head>
<body>
    <!-- Header Section -->
    <header>
        <div class="container header-container">
            <div class="logo">
                <i class="fas fa-store logo-icon"></i>
                <div>
                    <h1>ARNAD MODHU HOUSE</h1>
                    <span>স্বাদের রাজ্য</span>
                </div>
            </div>
            
            <button class="mobile-menu-btn" id="mobileMenuBtn">
                <i class="fas fa-bars"></i>
            </button>
            
            <nav>
                <ul id="mainMenu">
                    <li><a href="#home" class="active">হোম</a></li>
                    <li><a href="#products">পণ্য</a></li>
                    <li><a href="#about">আমাদের সম্পর্কে</a></li>
                    <li><a href="#payment">পেমেন্ট</a></li>
                    <li><a href="#contact">যোগাযোগ</a></li>
                    <li><a href="#order" class="btn">অর্ডার করুন</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="container">
            <h2>স্বাদের রাজ্যে স্বাগতম</h2>
            <p>ARNAD MODHU HOUSE থেকে সেরা মানের আর্নাদ ও মধু পণ্য সংগ্রহ করুন। শতভাগ প্রাকৃতিক ও খাঁটি পণ্যের নিশ্চয়তা। সরাসরি কৃষকের কাছ থেকে আপনার টেবিলে।</p>
            <a href="#products" class="btn">পণ্য দেখুন</a>
        </div>
    </section>

    <!-- Products Section -->
    <section class="container" id="products">
        <h2 class="section-title">আমাদের পণ্য সমূহ</h2>
        
        <div class="products">
            <!-- Product 1 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1536599018109-73a2d3cbb89e?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="খাঁটি মধু" class="product-img">
                <div class="product-info">
                    <h3>খাঁটি মধু</h3>
                    <p>প্রাকৃতিক উপায়ে সংগ্রহ করা শতভাগ খাঁটি মধু। কোন রাসায়নিক বা সংরক্ষক নেই।</p>
                    <div class="product-price">৫০০ টাকা / কেজি</div>
                    <button class="order-btn" data-product="খাঁটি মধু" data-price="500">অর্ডার করুন</button>
                </div>
            </div>
            
            <!-- Product 2 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1587049352851-8d4e89133924?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="আর্নাদ পাউডার" class="product-img">
                <div class="product-info">
                    <h3>আর্নাদ পাউডার</h3>
                    <p>প্রাকৃতিক আর্নাদ থেকে তৈরি পাউডার। স্বাস্থ্য উপকারিতায় ভরপুর।</p>
                    <div class="product-price">৩০০ টাকা / ৫০০ গ্রাম</div>
                    <button class="order-btn" data-product="আর্নাদ পাউডার" data-price="300">অর্ডার করুন</button>
                </div>
            </div>
            
            <!-- Product 3 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1558642452-9d2a7deb7f62?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="মধুর সিরাপ" class="product-img">
                <div class="product-info">
                    <h3>মধুর সিরাপ</h3>
                    <p>বিশেষ প্রক্রিয়ায় তৈরি মধুর সিরাপ। সরাসরি ব্যবহারের জন্য উপযোগী।</p>
                    <div class="product-price">২৫০ টাকা / বোতল</div>
                    <button class="order-btn" data-product="মধুর সিরাপ" data-price="250">অর্ডার করুন</button>
                </div>
            </div>
            
            <!-- Product 4 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1574282414209-2c6f7d4cabd6?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="আর্নাদ তেল" class="product-img">
                <div class="product-info">
                    <h3>আর্নাদ তেল</h3>
                    <p>শতভাগ খাঁটি আর্নাদ তেল। চুল ও ত্বকের জন্য অত্যন্ত উপকারী।</p>
                    <div class="product-price">৪০০ টাকা / ২০০ মিলি</div>
                    <button class="order-btn" data-product="আর্নাদ তেল" data-price="400">অর্ডার করুন</button>
                </div>
            </div>
        </div>
    </section>

    <!-- Payment Methods Section -->
    <section class="payment-section" id="payment">
        <div class="container">
            <h2 class="section-title">পেমেন্ট পদ্ধতি</h2>
            <p style="text-align: center; max-width: 800px; margin: 0 auto 30px;">আমরা নিম্নলিখিত নিরাপদ পেমেন্ট পদ্ধতিগুলো গ্রহণ করি। আপনার সুবিধামত যে কোনো পদ্ধতিতে পেমেন্ট করতে পারেন।</p>
            
            <div class="payment-methods">
                <div class="payment-method">
                    <i class="fas fa-mobile-alt payment-icon"></i>
                    <h4>বিকাশ</h4>
                    <p>017XX-XXXXXX</p>
                </div>
                
                <div class="payment-method">
                    <i class="fas fa-credit-card payment-icon"></i>
                    <h4>নগদ</h4>
                    <p>017XX-XXXXXX</p>
                </div>
                
                <div class="payment-method">
                    <i class="fas fa-university payment-icon"></i>
                    <h4>ব্যাংক ট্রান্সফার</h4>
                    <p>বিসিবি ব্যাংক</p>
                </div>
                
                <div class="payment-method">
                    <i class="fab fa-cc-mastercard payment-icon"></i>
                    <h4>কার্ড</h4>
                    <p>ভিসা/মাস্টারকার্ড</p>
                </div>
                
                <div class="payment-method">
                    <i class="fas fa-hand-holding-usd payment-icon"></i>
                    <h4>ক্যাশ অন ডেলিভারি</h4>
                    <p>সরাসরি পেমেন্ট</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Order Form Section -->
    <section class="container" id="order">
        <div class="order-form-container">
            <h2 class="form-title">পণ্য অর্ডার ফর্ম</h2>
            
            <div class="order-confirmation" id="orderConfirmation">
                <i class="fas fa-check-circle"></i>
                <h3>অর্ডার সফলভাবে জমা হয়েছে!</h3>
                <p>আপনার অর্ডারটি আমরা পেয়েছি। শীঘ্রই আমাদের প্রতিনিধি আপনার সাথে যোগাযোগ করবেন। ধন্যবাদ!</p>
            </div>
            
            <form id="orderForm">
                <div class="form-row">
                    <div class="form-group">
                        <label for="name">আপনার নাম *</label>
                        <input type="text" id="name" name="name" required placeholder="আপনার পুরো নাম লিখুন">
                    </div>
                    
                    <div class="form-group">
                        <label for="phone">মোবাইল নম্বর *</label>
                        <input type="tel" id="phone" name="phone" required placeholder="01XXXXXXXXX">
                    </div>
                </div>
                
                <div class="form-row">
                    <div class="form-group">
                        <label for="email">ইমেইল</label>
                        <input type="email" id="email" name="email" placeholder="আপনার ইমেইল ঠিকানা">
                    </div>
                    
                    <div class="form-group">
                        <label for="address">ঠিকানা *</label>
                        <input type="text" id="address" name="address" required placeholder="বিস্তারিত ঠিকানা">
                    </div>
                </div>
                
                <div class="form-row">
                    <div class="form-group">
                        <label for="product">পণ্য নির্বাচন *</label>
                        <select id="product" name="product" required>
                            <option value="">একটি পণ্য নির্বাচন করুন</option>
                            <option value="খাঁটি মধু">খাঁটি মধু - ৫০০ টাকা / কেজি</option>
                            <option value="আর্নাদ পাউডার">আর্নাদ পাউডার - ৩০০ টাকা / ৫০০ গ্রাম</option>
                            <option value="মধুর সিরাপ">মধুর সিরাপ - ২৫০ টাকা / বোতল</option>
                            <option value="আর্নাদ তেল">আর্নাদ তেল - ৪০০ টাকা / ২০০ মিলি</option>
                        </select>
                    </div>
                    
                    <div class="form-group">
                        <label for="quantity">পরিমাণ *</label>
                        <select id="quantity" name="quantity" required>
                            <option value="">পরিমাণ নির্বাচন করুন</option>
                            <option value="1">১ কেজি/পিস</option>
                            <option value="2">২ কেজি/পিস</option>
                            <option value="3">৩ কেজি/পিস</option>
                            <option value="5">৫ কেজি/পিস</option>
                            <option value="10">১০ কেজি/পিস</option>
                        </select>
                    </div>
                </div>
                
                <div class="form-row">
                    <div class="form-group">
                        <label for="payment">পেমেন্ট পদ্ধতি *</label>
                        <select id="payment" name="payment" required>
                            <option value="">পেমেন্ট পদ্ধতি নির্বাচন করুন</option>
                            <option value="বিকাশ">বিকাশ</option>
                            <option value="নগদ">নগদ</option>
                            <option value="ব্যাংক ট্রান্সফার">ব্যাংক ট্রান্সফার</option>
                            <option value="কার্ড">কার্ড</option>
                            <option value="ক্যাশ অন ডেলিভারি">ক্যাশ অন ডেলিভারি</option>
                        </select>
                    </div>
                    
                    <div class="form-group">
                        <label for="transaction">ট্রান্সাকশন আইডি (যদি থাকে)</label>
                        <input type="text" id="transaction" name="transaction" placeholder="বিকাশ/নগদ/ব্যাংক ট্রান্সাকশন আইডি">
                    </div>
                </div>
                
                <div class="form-group">
                    <label for="message">অতিরিক্ত মেসেজ (ঐচ্ছিক)</label>
                    <textarea id="message" name="message" rows="4" placeholder="কোন বিশেষ নির্দেশনা থাকলে এখানে লিখুন"></textarea>
                </div>
                
                <div style="text-align: center; margin-top: 30px;">
                    <button type="submit" class="btn" style="padding: 15px 40px; font-size: 18px;">অর্ডার নিশ্চিত করুন</button>
                </div>
            </form>
        </div>
    </section>

    <!-- About Section -->
    <section class="container" id="about" style="margin-bottom: 60px;">
        <h2 class="section-title">আমাদের সম্পর্কে</h2>
        
        <div style="background-color: white; padding: 40px; border-radius: 10px; box-shadow: 0 5px 15px rgba(0,0,0,0.05);">
            <div style="display: flex; flex-wrap: wrap; align-items: center; gap: 40px;">
                <div style="flex: 1; min-width: 300px;">
                    <h3 style="color: var(--dark); margin-bottom: 20px; font-size: 28px;">ARNAD MODHU HOUSE - স্বাদের রাজ্য</h3>
                    <p style="margin-bottom: 15px; font-size: 16px;">আমরা ২০১০ সাল থেকে প্রাকৃতিক ও খাঁটি আর্নাদ ও মধু পণ্য সরবরাহ করে আসছি। আমাদের লক্ষ্য হল গ্রাহকদের কাছে শতভাগ প্রাকৃতিক ও উন্নত মানের পণ্য পৌঁছে দেওয়া।</p>
                    <p style="margin-bottom: 15px; font-size: 16px;">আমরা সরাসরি কৃষকদের কাছ থেকে আর্নাদ ও মধু সংগ্রহ করি এবং প্রাকৃতিক পদ্ধতিতে প্রক্রিয়াজাত করি। আমাদের পণ্যগুলোতে কোন রাসায়নিক, সংরক্ষক বা কৃত্রিম উপাদান নেই।</p>
                    <p style="font-size: 16px;">আমাদের গ্রাহকদের সন্তুষ্টিই আমাদের সাফল্য। আমরা প্রতিটি অর্ডার যত্ন সহকারে প্রস্তুত করি এবং দ্রুত ডেলিভারি নিশ্চিত করি।</p>
                </div>
                
                <div style="flex: 1; min-width: 300px;">
                    <img src="https://images.unsplash.com/photo-1567306226416-28f0efdc88ce?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="আমাদের দোকান" style="width: 100%; border-radius: 10px;">
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contact">
        <div class="container">
            <div class="footer-container">
                <div class="footer-column">
                    <h3>ARNAD MODHU HOUSE</h3>
                    <p>প্রাকৃতিক ও খাঁটি আর্নাদ ও মধু পণ্যের জন্য বিশ্বস্ত নাম। আমরা গ্রাহক সন্তুষ্টিকে সর্বোচ্চ গুরুত্ব দেই।</p>
                    <div class="social-icons">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-whatsapp"></i></a>
                        <a href="#"><i class="fab fa-youtube"></i></a>
                    </div>
                </div>
                
                <div class="footer-column">
                    <h3>দ্রুত লিংক</h3>
                    <ul>
                        <li><a href="#home">হোম</a></li>
                        <li><a href="#products">পণ্য</a></li>
                        <li><a href="#about">আমাদের সম্পর্কে</a></li>
                        <li><a href="#payment">পেমেন্ট পদ্ধতি</a></li>
                        <li><a href="#order">অর্ডার করুন</a></li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3>যোগাযোগ</h3>
                    <ul class="contact-info">
                        <li><i class="fas fa-map-marker-alt"></i> <span>১২৩/বি, ধানমন্ডি, ঢাকা-১২০৫</span></li>
                        <li><i class="fas fa-phone"></i> <span>০১৭১২-৩৪৫৬৭৮</span></li>
                        <li><i class="fas fa-envelope"></i> <span>info@arnadmodhuhouse.com</span></li>
                        <li><i class="fas fa-clock"></i> <span>শনি - বৃহস্পতি: সকাল ৯টা - রাত ১০টা</span></li>
                    </ul>
                </div>
            </div>
            
            <div class="copyright">
                <p>© ২০২৩ ARNAD MODHU HOUSE. সকল স্বত্ব সংরক্ষিত।</p>
                <p>Design & Developed for ARNAD MODHU HOUSE</p>
            </div>
        </div>
    </footer>

    <script>
        // Mobile Menu Toggle
        const mobileMenuBtn = document.getElementById('mobileMenuBtn');
        const mainMenu = document.getElementById('mainMenu');
        
        mobileMenuBtn.addEventListener('click', function() {
            mainMenu.classList.toggle('show');
            const icon = mobileMenuBtn.querySelector('i');
            if (mainMenu.classList.contains('show')) {
                icon.classList.remove('fa-bars');
                icon.classList.add('fa-times');
            } else {
                icon.classList.remove('fa-times');
                icon.classList.add('fa-bars');
            }
        });
        
        // Close mobile menu when clicking a link
        const menuLinks = document.querySelectorAll('#mainMenu a');
        menuLinks.forEach(link => {
            link.addEventListener('click', function() {
                mainMenu.classList.remove('show');
                const icon = mobileMenuBtn.querySelector('i');
                icon.classList.remove('fa-times');
                icon.classList.add('fa-bars');
            });
        });
        
        // Order button functionality
        const orderButtons = document.querySelectorAll('.order-btn');
        const productSelect = document.getElementById('product');
        
        orderButtons.forEach(button => {
            button.addEventListener('click', function() {
                const product = this.getAttribute('data-product');
                const price = this.getAttribute('data-price');
                
                // Set the product in the form
                productSelect.value = product;
                
                // Scroll to the order form
                document.getElementById('order').scrollIntoView({ behavior: 'smooth' });
            });
        });
        
        // Form submission
        const orderForm = document.getElementById('orderForm');
        const orderConfirmation = document.getElementById('orderConfirmation');
        
        orderForm.addEventListener('submit', function(e) {
            e.preventDefault();
            
            // Get form data
            const formData = new FormData(orderForm);
            const orderData = {};
            formData.forEach((value, key) => {
                orderData[key] = value;
            });
            
            // In a real application, you would send this data to a server
            console.log('Order submitted:', orderData);
            
            // Show confirmation message
            orderConfirmation.classList.add('show');
            
            // Scroll to confirmation
            orderConfirmation.scrollIntoView({ behavior: 'smooth' });
            
            // Reset form after 5 seconds
            setTimeout(() => {
                orderForm.reset();
                orderConfirmation.classList.remove('show');
            }, 8000);
        });
        
        // Smooth scrolling for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                if(this.getAttribute('href') === '#') return;
                
                e.preventDefault();
                const targetId = this.getAttribute('href');
                const targetElement = document.querySelector(targetId);
                
                if(targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                }
            });
        });
        
        // Highlight active menu item based on scroll position
        window.addEventListener('scroll', function() {
            const sections = document.querySelectorAll('section');
            const navLinks = document.querySelectorAll('#mainMenu a');
            
            let currentSection = '';
            
            sections.forEach(section => {
                const sectionTop = section.offsetTop - 100;
                const sectionHeight = section.clientHeight;
                
                if (scrollY >= sectionTop && scrollY < sectionTop + sectionHeight) {
                    currentSection = section.getAttribute('id');
                }
            });
            
            navLinks.forEach(link => {
                link.classList.remove('active');
                if (link.getAttribute('href') === `#${currentSection}`) {
                    link.classList.add('active');
                }
            });
        });
    </script>
</body>
</html>
