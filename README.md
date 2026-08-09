# rashedooo
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>حلويات العبيسي - عراقة الطعم الشرقي</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #fdfbf7;
            color: #4a3b32;
        }

        /* الهيدر وشريط التنقل */
        header {
            background-color: #5c1d24;
            color: #d4af37;
            padding: 1rem 2rem;
            position: sticky;
            top: 0;
            z-index: 100;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 4px 10px rgba(0,0,0,0.15);
        }

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            color: #d4af37;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 1.5rem;
        }

        nav a {
            color: #fff;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav a:hover {
            color: #d4af37;
        }

        /* البانر الرئيسي */
        .hero {
            background: linear-gradient(rgba(92, 29, 36, 0.75), rgba(92, 29, 36, 0.75)), url('https://images.unsplash.com/photo-1579372786545-d24232daf58c?auto=format&fit=crop&w=1200&q=80') no-repeat center/cover;
            color: #fff;
            text-align: center;
            padding: 5rem 1rem;
        }

        .hero h1 {
            font-size: 3rem;
            color: #d4af37;
            margin-bottom: 0.5rem;
        }

        .hero p {
            font-size: 1.2rem;
        }

        /* حاوية الأقسام */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 3rem 1rem;
        }

        .section-title {
            text-align: center;
            font-size: 2rem;
            color: #5c1d24;
            margin-bottom: 2rem;
            position: relative;
        }

        .section-title::after {
            content: '';
            width: 80px;
            height: 3px;
            background-color: #d4af37;
            display: block;
            margin: 0.5rem auto 0;
        }

        /* شبكة المنتجات والأصناف */
        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
            margin-bottom: 4rem;
        }

        .product-card {
            background: #fff;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 4px 15px rgba(0,0,0,0.08);
            border: 1px solid #f1e5d1;
            text-align: center;
            transition: transform 0.3s;
        }

        .product-card:hover {
            transform: translateY(-5px);
        }

        .product-card img {
            width: 100%;
            height: 220px;
            object-fit: cover;
        }

        .product-card h3 {
            color: #5c1d24;
            margin: 1rem 0 0.5rem;
            font-size: 1.4rem;
        }

        .price {
            color: #b8860b;
            font-weight: bold;
            font-size: 1.2rem;
            margin-bottom: 1rem;
        }

        /* معرض صور المحل */
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
            margin-bottom: 4rem;
        }

        .gallery-item {
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
            height: 220px;
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        /* قسم التواصل والمعلومات */
        .info-section {
            background-color: #fff;
            padding: 2rem;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
            border-right: 5px solid #d4af37;
            display: flex;
            flex-wrap: wrap;
            gap: 2rem;
            justify-content: space-around;
        }

        .info-box {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .info-box i {
            font-size: 2rem;
            color: #5c1d24;
        }

        .info-box h4 {
            color: #5c1d24;
            margin-bottom: 0.2rem;
        }

        .info-box a {
            color: #4a3b32;
            text-decoration: none;
            font-weight: bold;
            transition: color 0.3s;
        }

        .info-box a:hover {
            color: #5c1d24;
        }

        /* الفوتر */
        footer {
            background-color: #5c1d24;
            color: #fff;
            text-align: center;
            padding: 1.5rem;
            margin-top: 3rem;
        }
    </style>
</head>
<body>

    <!-- الهيدر -->
    <header>
        <div class="logo">حلويات العبيسي</div>
        <nav>
            <ul>
                <li><a href="#menu">الأصناف</a></li>
                <li><a href="#store">عن المحل</a></li>
                <li><a href="#contact">التواصل والفرع</a></li>
            </ul>
        </nav>
    </header>

    <!-- البانر -->
    <section class="hero">
        <h1>حلويات العبيسي</h1>
        <p>أفخر أنواع الحلويات الشرقية والطازجة يومياً</p>
    </section>

    <div class="container">
        
        <!-- قسم الأصناف والمنتجات -->
        <section id="menu">
            <h2 class="section-title">قائمة الأصناف</h2>
            <div class="products-grid">
                
                <!-- كنافة -->
                <div class="product-card">
                    <img src="https://images.unsplash.com/photo-1598153346810-860daa814c4b?auto=format&fit=crop&w=600&q=80" alt="كنافة">
                    <h3>كنافة</h3>
                    <div class="price">السعر: 10 $</div>
                </div>

                <!-- بيتفور -->
                <div class="product-card">
                    <img src="https://images.unsplash.com/photo-1558961363-fa8fdf82db35?auto=format&fit=crop&w=600&q=80" alt="بيتفور">
                    <h3>بيتفور</h3>
                    <div class="price">السعر: 10 $</div>
                </div>

                <!-- شوكلا -->
                <div class="product-card">
                    <img src="https://images.unsplash.com/photo-1549007994-cb92caebd54b?auto=format&fit=crop&w=600&q=80" alt="شوكلا">
                    <h3>شوكلا</h3>
                    <div class="price">السعر: 10 $</div>
                </div>

                <!-- زنود الست -->
                <div class="product-card">
                    <img src="https://images.unsplash.com/photo-1519676867240-f03562e64548?auto=format&fit=crop&w=600&q=80" alt="زنود الست">
                    <h3>زنود الست</h3>
                    <div class="price">السعر: 10 $</div>
                </div>

                <!-- نمورة -->
                <div class="product-card">
                    <img src="https://images.unsplash.com/photo-1541781774459-bb2af2f05b55?auto=format&fit=crop&w=600&q=80" alt="نمورة">
                    <h3>نمورة</h3>
                    <div class="price">السعر: 10 $</div>
                </div>

                <!-- شعيبيات -->
                <div class="product-card">
                    <img src="https://images.unsplash.com/photo-1621236378699-8597faf6a176?auto=format&fit=crop&w=600&q=80" alt="شعيبيات">
                    <h3>شعيبيات</h3>
                    <div class="price">السعر: 10 $</div>
                </div>

            </div>
        </section>

        <!-- قسم صور المحل -->
        <section id="store">
            <h2 class="section-title">صور المحل</h2>
            <div class="gallery-grid">
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1555396273-367ea4eb4db5?auto=format&fit=crop&w=600&q=80" alt="واجهة المحل الداخلي">
                </div>
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1509440159596-0249088772ff?auto=format&fit=crop&w=600&q=80" alt="قسم التحضير والحلويات">
                </div>
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&fit=crop&w=600&q=80" alt="صالة الضيافة والعرض">
                </div>
            </div>
        </section>

        <!-- قسم العنوان والتواصل -->
        <section id="contact">
            <h2 class="section-title">موقعنا والتواصل</h2>
            <div class="info-section">
                
                <div class="info-box">
                    <i class="fas fa-map-marker-alt"></i>
                    <div>
                        <h4>العنوان</h4>
                        <p>بلدة جورين - مفرق صلنفة</p>
                    </div>
                </div>

                <div class="info-box">
                    <i class="fas fa-phone-alt"></i>
                    <div>
                        <h4>رقم الهاتف / واتساب</h4>
                        <p><a href="https://wa.me/9647769056009" target="_blank">07769056009</a></p>
                    </div>
                </div>

            </div>
        </section>

    </div>

    <!-- الفوتر -->
    <footer>
        <p>&copy; 2026 حلويات العبيسي. جميع الحقوق محفوظة.</p>
    </footer>

</body>
</html>
