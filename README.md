# gigfii-platform
site plan
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GigFii - Instant Royalties for African Artists</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: #333;
            line-height: 1.6;
            min-height: 100vh;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header */
        .header {
            background: rgba(255, 255, 255, 0.95);
            padding: 15px 0;
            box-shadow: 0 2px 20px rgba(0,0,0,0.1);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            backdrop-filter: blur(10px);
        }

        .nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.8em;
            font-weight: bold;
            color: #667eea;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .nav-links {
            display: flex;
            gap: 30px;
        }

        .nav-links a {
            text-decoration: none;
            color: #333;
            font-weight: 500;
            transition: color 0.3s ease;
        }

        .nav-links a:hover {
            color: #667eea;
        }

        /* Hero Section */
        .hero {
            padding: 180px 0 100px;
            color: white;
            text-align: center;
        }

        .hero h1 {
            font-size: 3.5em;
            margin-bottom: 20px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
            line-height: 1.2;
        }

        .hero p {
            font-size: 1.3em;
            margin-bottom: 40px;
            opacity: 0.9;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
        }

        .cta-button {
            background: #ff6b6b;
            color: white;
            padding: 16px 45px;
            border: none;
            border-radius: 50px;
            font-size: 1.2em;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 10px 30px rgba(255, 107, 107, 0.3);
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(255, 107, 107, 0.4);
        }

        /* Features Section */
        .features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin: 80px 0;
        }

        .feature-card {
            background: white;
            padding: 50px 30px;
            border-radius: 20px;
            text-align: center;
            box-shadow: 0 15px 40px rgba(0,0,0,0.1);
            transition: transform 0.3s ease;
        }

        .feature-card:hover {
            transform: translateY(-10px);
        }

        .feature-icon {
            font-size: 3.5em;
            margin-bottom: 25px;
        }

        .feature-card h3 {
            font-size: 1.5em;
            margin-bottom: 15px;
            color: #333;
        }

        .feature-card p {
            color: #666;
            line-height: 1.6;
        }

        /* Calculator Section */
        .calculator-section {
            background: white;
            padding: 100px 0;
            margin: 80px 0;
            border-radius: 30px;
            box-shadow: 0 25px 60px rgba(0,0,0,0.1);
        }

        .section-title {
            text-align: center;
            font-size: 2.8em;
            margin-bottom: 60px;
            color: #333;
            font-weight: 700;
        }

        .calculator-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: start;
        }

        .calculator-inputs {
            padding: 0 20px;
        }

        .calculator-results {
            padding: 40px;
            background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.05);
        }

        .form-group {
            margin-bottom: 25px;
        }

        label {
            display: block;
            margin-bottom: 10px;
            font-weight: 600;
            color: #495057;
            font-size: 1.1em;
        }

        input {
            width: 100%;
            padding: 15px 20px;
            border: 2px solid #e9ecef;
            border-radius: 12px;
            font-size: 16px;
            transition: all 0.3s ease;
            background: #f8f9fa;
        }

        input:focus {
            outline: none;
            border-color: #667eea;
            background: white;
            box-shadow: 0 0 0 4px rgba(102, 126, 234, 0.1);
        }

        .calculate-btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            padding: 18px 40px;
            border-radius: 12px;
            font-size: 1.1em;
            font-weight: 600;
            cursor: pointer;
            width: 100%;
            transition: all 0.3s ease;
            margin-top: 10px;
        }

        .calculate-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 35px rgba(102, 126, 234, 0.3);
        }

        .result-card {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 35px 30px;
            border-radius: 18px;
            margin-bottom: 30px;
            text-align: center;
            box-shadow: 0 15px 35px rgba(102, 126, 234, 0.3);
        }

        .result-value {
            font-size: 3em;
            font-weight: bold;
            margin: 15px 0;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }

        .projection-item {
            background: white;
            padding: 20px 25px;
            border-radius: 12px;
            margin-bottom: 15px;
            border-left: 5px solid #667eea;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
        }

        .projection-value {
            font-size: 1.4em;
            font-weight: bold;
            color: #495057;
        }

        .breakdown-title {
            font-size: 1.3em;
            font-weight: 600;
            margin: 30px 0 15px 0;
            color: #333;
        }

        .platform-item {
            display: flex;
            justify-content: space-between;
            padding: 12px 0;
            border-bottom: 1px solid #dee2e6;
        }

        .platform-item:last-child {
            border-bottom: none;
        }

        /* Waitlist Section */
        .waitlist {
            background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
            color: white;
            padding: 80px 40px;
            border-radius: 25px;
            text-align: center;
            margin: 80px 0;
            box-shadow: 0 20px 50px rgba(79, 172, 254, 0.3);
        }

        .waitlist h2 {
            font-size: 2.5em;
            margin-bottom: 20px;
        }

        .waitlist p {
            font-size: 1.2em;
            opacity: 0.9;
            margin-bottom: 40px;
        }

        .waitlist-form {
            max-width: 600px;
            margin: 0 auto;
            display: flex;
            gap: 15px;
        }

        .waitlist-input {
            flex: 1;
            padding: 18px 25px;
            border: none;
            border-radius: 50px;
            font-size: 16px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        .waitlist-btn {
            background: #ff6b6b;
            color: white;
            border: none;
            padding: 18px 40px;
            border-radius: 50px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 10px 30px rgba(255, 107, 107, 0.3);
        }

        .waitlist-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(255, 107, 107, 0.4);
        }

        .waitlist-stats {
            margin-top: 30px;
            font-size: 1.1em;
            opacity: 0.8;
        }

        /* Footer */
        .footer {
            background: #2c3e50;
            color: white;
            padding: 50px 0 30px;
            text-align: center;
            margin-top: 80px;
        }

        .footer p {
            opacity: 0.8;
            margin-bottom: 10px;
        }

        /* Responsive Design */
        @media (max-width: 968px) {
            .calculator-grid {
                grid-template-columns: 1fr;
                gap: 40px;
            }

            .hero h1 {
                font-size: 2.8em;
            }

            .waitlist-form {
                flex-direction: column;
            }

            .nav-links {
                display: none;
            }
        }

        @media (max-width: 768px) {
            .hero {
                padding: 150px 0 80px;
            }

            .hero h1 {
                font-size: 2.2em;
            }

            .section-title {
                font-size: 2.2em;
            }

            .features {
                grid-template-columns: 1fr;
            }

            .calculator-section {
                padding: 60px 0;
                margin: 60px 0;
            }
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

        .fade-in {
            animation: fadeInUp 0.8s ease-out;
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header class="header">
        <div class="container">
            <nav class="nav">
                <div class="logo">
                    <span>🎵</span> GigFii
                </div>
                <div class="nav-links">
                    <a href="#features">Features</a>
                    <a href="#calculator">Calculator</a>
                    <a href="#waitlist">Join Waitlist</a>
                </div>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero fade-in">
        <div class="container">
            <h1>Instant Royalties for African Artists</h1>
            <p>Get paid in seconds, not months. GigFii revolutionizes royalty payments using blockchain technology, putting power back in artists' hands.</p>
            <button class="cta-button" onclick="scrollToCalculator()">Calculate Your Royalties →</button>
        </div>
    </section>

    <!-- Features Section -->
    <section class="container" id="features">
        <div class="features">
            <div class="feature-card fade-in">
                <div class="feature-icon">⚡</div>
                <h3>Instant Payments</h3>
                <p>Receive royalty payments in seconds instead of waiting 6-9 months. No more chasing payments or dealing with delays.</p>
            </div>
            <div class="feature-card fade-in">
                <div class="feature-icon">🔍</div>
                <h3>Transparent Tracking</h3>
                <p>See every stream, download, and payment in real-time. Full transparency in how your royalties are calculated and distributed.</p>
            </div>
            <div class="feature-card fade-in">
                <div class="feature-icon">🌍</div>
                <h3>Pan-African Reach</h3>
                <p>Works across all African markets and streaming platforms. Built for the unique needs of African artists and creators.</p>
            </div>
        </div>
    </section>

    <!-- Calculator Section -->
    <section class="calculator-section" id="calculator">
        <div class="container">
            <h2 class="section-title">Royalty Projection Calculator</h2>
            <div class="calculator-grid">
                <!-- Input Section -->
                <div class="calculator-inputs fade-in">
                    <h3 style="font-size: 1.8em; margin-bottom: 30px; color: #333;">Enter Your Music Data</h3>

                    <div class="form-group">
                        <label for="spotifyStreams">Monthly Spotify Streams:</label>
                        <input type="number" id="spotifyStreams" value="50000" min="0">
                    </div>

                    <div class="form-group">
                        <label for="appleStreams">Monthly Apple Music Streams:</label>
                        <input type="number" id="appleStreams" value="30000" min="0">
                    </div>

                    <div class="form-group">
                        <label for="youtubeViews">Monthly YouTube Views:</label>
                        <input type="number" id="youtubeViews" value="120000" min="0">
                    </div>

                    <div class="form-group">
                        <label for="liveGigs">Live Gigs per Month:</label>
                        <input type="number" id="liveGigs" value="4" min="0">
                    </div>

                    <div class="form-group">
                        <label for="gigFee">Average Gig Fee (ZAR):</label>
                        <input type="number" id="gigFee" value="8000" min="0">
                    </div>

                    <div class="form-group">
                        <label for="growthRate">Monthly Growth Rate (%):</label>
                        <input type="number" id="growthRate" value="8" step="0.1" min="0" max="100">
                    </div>

                    <button class="calculate-btn" onclick="calculateRoyalties()">
                        Calculate My Royalties 💰
                    </button>
                </div>

                <!-- Results Section -->
                <div class="calculator-results fade-in">
                    <h3 style="font-size: 1.8em; margin-bottom: 25px; color: #333;">Your GigFii Projections</h3>

                    <div class="result-card">
                        <div style="font-size: 1.1em; opacity: 0.9;">Current Monthly Earnings</div>
                        <div class="result-value" id="currentMonthly">R 0</div>
                        <div style="font-size: 1.1em; opacity: 0.9;">in GigFii Tokens</div>
                    </div>

                    <h4 class="breakdown-title">Future Projections</h4>
                    <div class="projection-item">
                        <div style="font-size: 1.1em;">3 Months</div>
                        <div class="projection-value" id="projection3Months">R 0</div>
                    </div>
                    <div class="projection-item">
                        <div style="font-size: 1.1em;">6 Months</div>
                        <div class="projection-value" id="projection6Months">R 0</div>
                    </div>
                    <div class="projection-item">
                        <div style="font-size: 1.1em;">1 Year</div>
                        <div class="projection-value" id="projection1Year">R 0</div>
                    </div>

                    <h4 class="breakdown-title">Revenue Breakdown</h4>
                    <div id="platformBreakdown">
                        <!-- Will be filled by JavaScript -->
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Waitlist Section -->
    <section class="waitlist" id="waitlist">
        <div class="container">
            <h2>Join the GigFii Revolution</h2>
            <p>Be among the first African artists to experience instant royalty payments and transparent earnings.</p>

            <form class="waitlist-form" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
                <input type="email" name="email" placeholder="Enter your email address" class="waitlist-input" required>
                <button type="submit" class="waitlist-btn">Join Waitlist</button>
            </form>

            <div class="waitlist-stats">
                Join 500+ artists already on our waitlist
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
        <div class="container">
            <p>&copy; 2024 GigFii. All rights reserved.</p>
            <p>Instant royalty payments for African artists | Built on XRP Ledger</p>
        </div>
    </footer>

    <script>
        // Royalty calculation rates (ZAR)
        const rates = {
            spotify: 0.004,    // R0.004 per stream
            apple: 0.005,      // R0.005 per stream 
            youtube: 0.002,    // R0.002 per view
            gig: 1.0           // 100% of gig fee
        };

        // Smooth scroll to calculator
        function scrollToCalculator() {
            document.getElementById('calculator').scrollIntoView({
                behavior: 'smooth'
            });
        }

        // Main royalty calculation function
        function calculateRoyalties() {
            // Get input values with defaults
            const spotify = parseInt(document.getElementById('spotifyStreams').value) || 0;
            const apple = parseInt(document.getElementById('appleStreams').value) || 0;
            const youtube = parseInt(document.getElementById('youtubeViews').value) || 0;
            const gigs = parseInt(document.getElementById('liveGigs').value) || 0;
            const gigFee = parseInt(document.getElementById('gigFee').value) || 0;
            const growth = parseFloat(document.getElementById('growthRate').value) / 100 || 0;

            // Calculate current monthly revenue from each platform
            const spotifyRevenue = spotify * rates.spotify;
            const appleRevenue = apple * rates.apple;
            const youtubeRevenue = youtube * rates.youtube;
            const gigRevenue = gigs * gigFee * rates.gig;

            // Total current monthly revenue
            const currentMonthly = spotifyRevenue + appleRevenue + youtubeRevenue + gigRevenue;

            // Calculate projections with compound growth
            const projection3Months = currentMonthly * Math.pow(1 + growth, 3);
            const projection6Months = currentMonthly * Math.pow(1 + growth, 6);
            const projection1Year = currentMonthly * Math.pow(1 + growth, 12);

            // Update display with formatted numbers
            document.getElementById('currentMonthly').textContent = 'R ' + formatMoney(currentMonthly);
            document.getElementById('projection3Months').textContent = 'R ' + formatMoney(projection3Months);
            document.getElementById('projection6Months').textContent = 'R ' + formatMoney(projection6Months);
            document.getElementById('projection1Year').textContent = 'R ' + formatMoney(projection1Year);

            // Update platform breakdown
            updatePlatformBreakdown(spotifyRevenue, appleRevenue, youtubeRevenue, gigRevenue);
        }

        // Format money with commas
        function formatMoney(amount) {
            return amount.toFixed(2).replace(/\d(?=(\d{3})+\.)/g, '$&,');
        }

        // Update the platform breakdown display
        function updatePlatformBreakdown(spotify, apple, youtube, gigs) {
            const breakdownHTML = `
                <div class="platform-item">
                    <span>Spotify:</span>
                    <span style="font-weight: bold; color: #667eea;">R ${formatMoney(spotify)}</span>
                </div>
                <div class="platform-item">
                    <span>Apple Music:</span>
                    <span style="font-weight: bold; color: #667eea;">R ${formatMoney(apple)}</span>
                </div>
                <div class="platform-item">
                    <span>YouTube:</span>
                    <span style="font-weight: bold; color: #667eea;">R ${formatMoney(youtube)}</span>
                </div>
                <div class="platform-item">
                    <span>Live Gigs:</span>
                    <span style="font-weight: bold; color: #667eea;">R ${formatMoney(gigs)}</span>
                </div>
                <div class="platform-item" style="border-top: 2px solid #667eea; margin-top: 10px; padding-top: 15px;">
                    <span style="font-weight: bold;">Total:</span>
                    <span style="font-weight: bold; color: #667eea;">R ${formatMoney(spotify + apple + youtube + gigs)}</span>
                </div>
            `;

            document.getElementById('platformBreakdown').innerHTML = breakdownHTML;
        }

        // Calculate on page load
        document.addEventListener('DOMContentLoaded', function() {
            calculateRoyalties();

            // Recalculate when any input changes
            document.querySelectorAll('input').forEach(input => {
                input.addEventListener('input', calculateRoyalties);
            });
        });

        // Add animation on scroll
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver(function(entries) {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('fade-in');
                }
            });
        }, observerOptions);

        // Observe all feature cards and calculator sections
        document.querySelectorAll('.feature-card, .calculator-inputs, .calculator-results').forEach(el => {
            observer.observe(el);
        });
    </script>
</body>
</html>
