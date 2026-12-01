<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Student Profile | Roll 38</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
            scroll-behavior: smooth;
        }

        body {
            background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
            color: #f8fafc;
            line-height: 1.6;
        }

        /* Navigation Bar */
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 8%;
            background: rgba(15, 23, 42, 0.85);
            backdrop-filter: blur(10px);
            position: sticky;
            top: 0;
            z-index: 100;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .logo {
            font-size: 1.4rem;
            font-weight: 700;
            color: #38bdf8;
            letter-spacing: 1px;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 25px;
        }

        nav a {
            text-decoration: none;
            color: #cbd5e1;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav a:hover {
            color: #38bdf8;
        }

        /* Hero / Profile Section */
        .hero {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: center;
            gap: 50px;
            padding: 80px 8%;
            min-height: 85vh;
        }

        .profile-img-container {
            position: relative;
            width: 280px;
            height: 280px;
            border-radius: 50%;
            padding: 8px;
            background: linear-gradient(45deg, #38bdf8, #818cf8);
            box-shadow: 0 15px 35px rgba(56, 189, 248, 0.3);
        }

        .profile-img-container img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            border-radius: 50%;
            border: 4px solid #0f172a;
            background-color: #1e293b;
        }

        .hero-text {
            max-width: 600px;
        }

        .badge {
            display: inline-block;
            background: rgba(56, 189, 248, 0.15);
            color: #38bdf8;
            padding: 6px 16px;
            border-radius: 20px;
            font-size: 0.9rem;
            font-weight: 600;
            margin-bottom: 15px;
            border: 1px solid rgba(56, 189, 248, 0.3);
        }

        .hero-text h1 {
            font-size: 2.8rem;
            line-height: 1.2;
            margin-bottom: 15px;
        }

        .hero-text h1 span {
            color: #38bdf8;
        }

        .hero-text p {
            color: #94a3b8;
            font-size: 1.05rem;
            margin-bottom: 25px;
        }

        /* Info Cards Section */
        .section {
            padding: 60px 8%;
        }

        .section-title {
            text-align: center;
            font-size: 2rem;
            margin-bottom: 40px;
            color: #f8fafc;
        }

        .section-title span {
            color: #38bdf8;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 25px;
        }

        .card {
            background: rgba(30, 41, 59, 0.7);
            border: 1px solid rgba(255, 255, 255, 0.08);
            padding: 30px;
            border-radius: 16px;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .card:hover {
            transform: translateY(-6px);
            box-shadow: 0 12px 25px rgba(0, 0, 0, 0.3);
            border-color: rgba(56, 189, 248, 0.4);
        }

        .card h3 {
            color: #38bdf8;
            margin-bottom: 12px;
            font-size: 1.25rem;
        }

        .card p {
            color: #cbd5e1;
            font-size: 0.95rem;
        }

        /* Academic Journey Banner */
        .journey-box {
            background: linear-gradient(135deg, rgba(56, 189, 248, 0.15), rgba(129, 140, 248, 0.15));
            border: 1px solid rgba(56, 189, 248, 0.3);
            border-radius: 16px;
            padding: 35px;
            display: flex;
            flex-wrap: wrap;
            justify-content: space-around;
            gap: 20px;
            text-align: center;
        }

        .journey-item h4 {
            color: #94a3b8;
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .journey-item p {
            font-size: 1.3rem;
            font-weight: 700;
            color: #ffffff;
            margin-top: 5px;
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 30px;
            background: #0b1120;
            color: #64748b;
            font-size: 0.9rem;
            margin-top: 40px;
        }

        @media (max-width: 768px) {
            .hero-text h1 {
                font-size: 2.1rem;
            }
            .profile-img-container {
                width: 220px;
                height: 220px;
            }
        }
    </style>
</head>
<body>

    <!-- Navbar -->
    <nav>
        <div class="logo">ROLL • 38</div>
        <ul>
            <li><a href="#about">About</a></li>
            <li><a href="#journey">Academic Journey</a></li>
            <li><a href="#college-life">College Life</a></li>
        </ul>
    </nav>

    <!-- Hero / Profile Section -->
    <section class="hero" id="about">
        <div class="profile-img-container">
            <img src="file:///C:/Users/ASUS/Downloads/940894642_1830389284666070_746840275885042020_n.jpg" alt="My Profile Picture">
        </div>

        <div class="hero-text">
            <div class="badge">Class Roll: 38</div>
            <h1>Student at <span>Rajshahi Cantonment Public School & College</span></h1>
            <p>
                Welcome to my personal webpage! I am proud to carry forward the strong foundation I built at 
                <strong>Cumilla Zilla School</strong> into my exciting college journey here in Rajshahi.
            </p>
        </div>
    </section>

    <!-- Academic Journey Section -->
    <section class="section" id="journey">
        <h2 class="section-title">My Academic <span>Journey</span></h2>
        <div class="journey-box">
            <div class="journey-item">
                <h4>Previous School</h4>
                <p>Cumilla Zilla School</p>
            </div>
            <div class="journey-item">
                <h4>Current College</h4>
                <p>Rajshahi Cantonment Public College</p>
            </div>
            <div class="journey-item">
                <h4>Class Roll</h4>
                <p>38</p>
            </div>
        </div>
    </section>

    <!-- What I Like About My College -->
    <section class="section" id="college-life">
        <h2 class="section-title">What I Love About <span>My College</span></h2>
        <div class="grid">
            <div class="card">
                <h3>🏛️ Discipline & Environment</h3>
                <p>
                    The peaceful, clean, and well-organized cantonment campus creates the ideal atmosphere for 
                    focusing on studies and personal growth.
                </p>
            </div>

            <div class="card">
                <h3>👨‍🏫 Dedicated Teachers</h3>
                <p>
                    Our teachers are supportive, knowledgeable, and always encourage us to ask questions, 
                    think critically, and aim higher.
                </p>
            </div>

            <div class="card">
                <h3>🤝 Great Friends & Community</h3>
                <p>
                    Being surrounded by motivated classmates makes every day enjoyable, whether we are 
                    studying together or participating in campus events.
                </p>
            </div>

            <div class="card">
                <h3>🏆 Co-Curricular Activities</h3>
                <p>
                    From sports and debates to cultural programs, the college offers plenty of opportunities 
                    to discover talents beyond textbooks.
                </p>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>© 2026 | Roll 38 • Rajshahi Cantonment Public College • Alumni of Cumilla Zilla School</p>
    </footer>

</body>
</html>
