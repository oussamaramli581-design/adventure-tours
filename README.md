<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Granada Peak Seekers - Adventure Tourism in Granada</title>
    <style>
        body {
            font-family: 'Times New Roman', serif;
            font-size: 12px;
            line-height: 1.5;
            text-align: justify;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
            color: #333;
        }
        header {
            background-color: #2c3e50;
            color: white;
            padding: 20px;
            text-align: center;
        }
        nav {
            background-color: #34495e;
            padding: 10px;
            text-align: center;
        }
        nav a {
            color: white;
            margin: 0 15px;
            text-decoration: none;
            font-weight: bold;
        }
        nav a:hover {
            text-decoration: underline;
        }
        .container {
            max-width: 1200px;
            margin: 20px auto;
            padding: 20px;
            background-color: white;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        h1, h2, h3 {
            color: #2c3e50;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
        }
        table, th, td {
            border: 1px solid #ddd;
        }
        th, td {
            padding: 10px;
            text-align: left;
        }
        th {
            background-color: #f2f2f2;
        }
        img {
            max-width: 100%;
            height: auto;
            margin: 10px 0;
            border-radius: 8px;
            box-shadow: 0 0 8px rgba(0,0,0,0.2);
            cursor: pointer;
            transition: transform 0.3s ease;
        }
        img:hover {
            transform: scale(1.05);
        }
        .tour-card {
            border: 1px solid #ddd;
            padding: 15px;
            margin: 10px 0;
            background-color: #fafafa;
        }
        .tour-price {
            font-weight: bold;
            color: #e74c3c;
        }
        footer {
            background-color: #2c3e50;
            color: white;
            text-align: center;
            padding: 10px;
            margin-top: 20px;
        }
        .contact {
            text-align: center;
            margin: 20px 0;
        }
        /* Destinations grid */
        #destinations .dest-grid {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            justify-content: space-around;
        }
        #destinations .dest-item {
            flex: 1 1 300px;
            text-align: center;
            text-decoration: none;
            color: inherit;
        }
        #destinations h3 {
            margin-top: 8px;
        }
        a.whatsapp-link {
            color: #25D366;
            font-weight: bold;
            text-decoration: none;
        }
        a.whatsapp-link:hover {
            text-decoration: underline;
        }
    </style>
</head>
<body>

<header>
    <h1>Granada Peak Seekers 🏔️</h1>
    <p>Specialized Adventure Tourism Company in Granada, Spain</p>
    <p>Student: Oussama Ramli | Instructed by Profesora Natalia</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#destinations">Destinations</a>
    <a href="#tours">Tours</a>
    <a href="#company">Company Profile</a>
    <a href="#segments">Target Segments</a>
    <a href="#justification">Justification</a>
    <a href="#products">Products & Services</a>
    <a href="#strategy">Commercial Strategy</a>
    <a href="#contact">Contact</a>
</nav>

<div class="container" id="home">
    <h2>Welcome to Granada Peak Seekers</h2>
    <p>Discover the thrill of adventure in Granada, Spain. Our company specializes in adventure tourism, offering tailored experiences in the stunning Sierra Nevada mountains and beyond. Whether you're a weekend adrenaline seeker or a budget backpacker, we provide the perfect gateway to Granada's mature destinations.</p>
    <img src="https://example.com/sierra-nevada-hiking.jpg" alt="Hiking in Sierra Nevada, Granada" style="width: 100%; max-width: 800px;" />
    <p>Image: Breathtaking views of Sierra Nevada, a top adventure destination in Granada.</p>
    <img src="https://example.com/albaicin-granada.jpg" alt="Albaicín neighborhood in Granada" style="width: 100%; max-width: 800px;" />
    <p>Image: The historic Albaicín, a cultural gem near our physical hub in Granada.</p>
    <img src="https://example.com/canyoning-granada.jpg" alt="Canyoning in Granada" style="width: 100%; max-width: 800px;" />
    <p>Image: Exciting canyoning adventures in Granada's natural landscapes.</p>
</div>

<!-- Refined Destinations Section -->
<div class="container" id="destinations">
    <h2>Explore Prime Adventure Destinations in Spain</h2>
    <p>Click on the images below to learn more about these breathtaking locations perfect for adventure tourism.</p>
    <div class="dest-grid">

        <!-- Your provided scenic picture -->
        <a href="#" target="_blank" class="dest-item" aria-label="Scenic Spanish Landscape">
            <img src="https://i.imgur.com/kB1FJ6A.jpg" alt="Beautiful scenic Spanish landscape with hills and trees in autumn" />
            <h3>Spanish Scenic Landscape</h3>
        </a>

        <!-- Sierra Nevada scenic -->
        <a href="https://sierranevada.es/en" target="_blank" class="dest-item" aria-label="Sierra Nevada">
            <img src="https://i.imgur.com/ajBsncg.jpg" alt="Sierra Nevada at night with snow" />
            <h3>Sierra Nevada</h3>
        </a>

        <!-- Picos de Europa scenic -->
        <a href="https://www.picoseuropa.net/en/" target="_blank" class="dest-item" aria-label="Picos de Europa">
            <img src="https://i.imgur.com/9qPZcgN.jpg" alt="Picos de Europa Mountains" />
            <h3>Picos de Europa</h3>
        </a>

    </div>
</div>

<div class="container" id="tours">
    <h2>Our Adventure Tours</h2>
    <p>Explore our curated tours designed for different adventure seekers. Prices include guides, equipment, and safety features. Book via our app or contact us directly!</p>
    
    <h3>Premium Tours for Weekend Adrenaline Chasers (28–35)</h3>
    <div class="tour-card">
        <h4>Sierra Nevada Canyoning Adventure</h4>
        <img src="https://example.com/canyoning-tour.jpg" alt="Canyoning in Sierra Nevada" style="width: 100%; max-width: 400px;" />
        <p>Experience heart-pounding canyoning in the Sierra Nevada. Includes professional guides, high-quality gear, and a safety app subscription. Duration: 1 day. Difficulty: High.</p>
        <p class="tour-price">Price: €150 per person (Group of 4–8)</p>
        <p>Book now via <a href="https://wa.me/34602477584" target="_blank" class="whatsapp-link">WhatsApp</a></p>
    </div>
    <div class="tour-card">
        <h4>Via Ferrata Climbing Expedition</h4>
        <img src="https://example.com/via-ferrata.jpg" alt="Via Ferrata in Granada" style="width: 100%; max-width: 400px;" />
        <p>Conquer the peaks with guided Via Ferrata climbing. Premium experience with real-time GPS tracking and emergency support. Duration: 2 days. Difficulty: Extreme.</p>
        <p class="tour-price">Price: €250 per person (Includes accommodation)</p>
        <p>Book now via <a href="https://wa.me/34602477584" target="_blank" class="whatsapp-link">WhatsApp</a></p>
    </div>
    
    <h3>Budget Tours for Backpacking Explorers (20–25)</h3>
    <div class="tour-card">
        <h4>Self-Guided Sierra Nevada Hiking Trail</h4>
        <img src="https://example.com/budget-hiking.jpg" alt="Budget hiking in Sierra Nevada" style="width: 100%; max-width: 400px;" />
        <p>Low-cost, self-guided hiking with detailed maps and trail advice. Includes gear rental discounts and free digital guides. Duration: Flexible (1–3 days).</p>
        <p class="tour-price">Price: €30 per person (Gear rental extra: €10/day)</p>
        <p>Book now via <a href="https://wa.me/34602477584" target="_blank" class="whatsapp-link">WhatsApp</a></p>
    </div>
    <div class="tour-card">
        <h4>Budget Mountain Biking Loop</h4>
        <img src="https://example.com/mountain-biking.jpg" alt="Mountain biking in Granada" style="width: 100%; max-width: 400px;" />
        <p>Explore Granada's trails on a budget bike rental. Peer-to-peer gear options and logistical support included. Duration: 1 day.</p>
        <p class="tour-price">Price: €20 per person (Bike rental: €15/day)</p>
        <p>Book now via <a href="https://wa.me/34602477584" target="_blank" class="whatsapp-link">WhatsApp</a></p>
    </div>
</div>

<div class="container" id="company">
    <h2>1. Creation of the Tourism Company and Target Market Selection (a)</h2>
    <h3>1.1. Company Profile (a.1)</h3>
    <p>The company is created to cover the expectations of the selected target audience (20–35 year olds interested in adventure) by providing specialized information and assistance services in the Granada area.</p>
    <table>
        <tr>
            <th>Element</th>
            <th>Description</th>
        </tr>
        <tr>
            <td>Name</td>
            <td>Granada Peak Seekers 🏔️</td>
        </tr>
        <tr>
            <td>Focus/Services</td>
            <td>Specialized concierge and logistical support for adventure tourism (hiking, canyoning, climbing, mountain biking) in the Sierra Nevada and surrounding regions of Granada. Services are primarily digital (app-based) but include a physical hub for gear and consultation.</td>
        </tr>
        <tr>
            <td>Location</td>
            <td>Granada City (Physical hub near Albaicín/Plaza Nueva, operations focused on Sierra Nevada access points).</td>
        </tr>
        <tr>
            <td>Characteristics</td>
            <td>Adventure-focused, safety-oriented, highly localized expertise, strong digital presence, multilingual staff.</td>
        </tr>
    </table>
    <h3>1.2. Selection of Target Segments (a.2)</h3>
    <p>After studying the market for adventure travelers aged 20–35, we have selected two profitable and distinct segments to focus our strategy on:</p>
    <table>
        <tr>
            <th>Segment</th>
            <th>Profile</th>
            <th>Core Need</th>
        </tr>
        <tr>
            <td>Segment 1</td>
            <td>Weekend Adrenaline Chasers (28–35)</td>
            <td>They seek high-intensity, short-duration (1–3 days), premium, and guided experiences. They have high disposable income but minimal time for planning.</td>
        </tr>
        <tr>
            <td>Segment 2</td>
            <td>Budget Backpacking Explorers (20–25)</td>
            <td>They are students or young travelers on long trips. They seek reliable, low-cost logistical support, safety information, gear rental deals, and self-guided tour options.</td>
        </tr>
    </table>
</div>

<div class="container" id="justification">
    <h2>2. Justification of Segmentation Bases (b)</h2>
    <p>To define the two segments, we utilized several segmentation bases (types of segmentation) from the course material:</p>
    <ul>
        <li><strong>Demographics:</strong> Used to set the core age group (20–35) and to differentiate the two segments by age/life stage (20–25 vs. 28–35, which corresponds to different income and time availability).</li>
        <li><strong>Geographics:</strong> Used for Segment 1 (Weekend Adrenaline Chasers) by targeting short-haul markets (e.g., European professionals) who can easily travel for a weekend trip.</li>
        <li><strong>Purpose of Trip:</strong> Adventure/Sport is the dominant factor, immediately separating these segments from cultural or beach tourists.</li>
        <li><strong>Psychographic:</strong> Used to distinguish their lifestyle/values:
            <ul>
                <li>Segment 1 is defined by the desire for thrill, luxury, and convenience.</li>
                <li>Segment 2 is defined by the need for authenticity, community, and budget independence.</li>
            </ul>
        </li>
        <li><strong>Behavioral:</strong> Used to separate their consumption habits: Segment 1 requires high-value, guided services; Segment 2 requires low-cost, informational services (rentals, maps).</li>
    </ul>
    <h2>3. Identification and Justification of Segmentation Criteria (c)</h2>
    <p>Our chosen segments meet the following necessary segmentation criteria:</p>
    <table>
        <tr>
            <th>Criterion</th>
            <th>Justification</th>
        </tr>
        <tr>
            <td>Measurable (Mesurable)</td>
            <td>Yes. The size of the 20–35 age group participating in adventure tourism in Andalusia is quantifiable through regional tourism reports, hostel data, and online booking volumes for local activities. We can measure their participation rate and average spend.</td>
        </tr>
        <tr>
            <td>Substantial</td>
            <td>Yes. Both segments are large enough to be profitable. Segment 1 provides high revenue per sale (expensive tours), while Segment 2 provides consistent, high-volume transactions (low-cost rentals and informational services).</td>
        </tr>
        <tr>
            <td>Accessible (Accesible)</td>
            <td>Yes. Both segments are highly digitally accessible. They use social media (Instagram, TikTok) for inspiration and specialized forums/blogs for research, allowing us to use targeted online communication media (see section 5).</td>
        </tr>
        <tr>
            <td>Homogeneous</td>
            <td>Yes. Each segment's members share the core characteristics and needs outlined: all Adrenaline Chasers require convenience and all Backpacking Explorers require budget options.</td>
        </tr>
        <tr>
            <td>Compatible</td>
            <td>Yes. The needs of both segments can be served efficiently by our company (one digital app/hub) without major conflicts in resources (guided tours use professional guides; self-guided only requires digital info).</td>
        </tr>
    </table>
</div>

<div class="container" id="products">
    <h2>4. Products and Services for Each Segment (d)</h2>
    <p>Our services are tailored using the 7P's Marketing Mix to specifically attract each segment:</p>
    <h3>Segment 1: Weekend Adrenaline Chasers (28–35)</h3>
    <table>
        <tr>
            <th>Service (Product/Price/Process)</th>
            <th>Value to Segment</th>
        </tr>
        <tr>
            <td>Guided Extreme Tours</td>
            <td>Product: Professionally guided, high-adrenaline Canyoning or Via Ferrata tours.</td>
        </tr>
        <tr>
            <td>Premium Safety App</td>
            <td>Augmented Product: Subscription to the 'PeakSeekers Safety App' providing real-time weather alerts and GPS tracking with a direct emergency link. (Focus on safety and convenience).</td>
        </tr>
        <tr>
            <td>Dedicated Gear Check</td>
            <td>Process/Physical Evidence: All rental gear (high-quality climbing equipment) is personally inspected and fitted by staff before each premium tour.</td>
        </tr>
    </table>
    <h3>Segment 2: Budget Backpacking Explorers (20–25)</h3>
    <table>
        <tr>
            <th>Service (Product/Price/Process)</th>
            <th>Value to Segment</th>
        </tr>
        <tr>
            <td>Logistical Support Packages</td>
            <td>Price/Product: Low-cost bundle of detailed topographical maps, essential trail advice, and discounts for local, budget-friendly refugios. (Focus on affordability).</td>
        </tr>
        <tr>
            <td>Peer-to-Peer Gear Rental</td>
            <td>Process: Assistance connecting travelers who need gear with local owners willing to rent, managed through the "Granada Peak Seekers" hub/app for low prices. (Focus on community and budget).</td>
        </tr>
        <tr>
            <td>Free Digital Resources</td>
            <td>Promotion/Information: Free-to-access, basic digital guides on 'Budget Hiking in Sierra Nevada' available on our website.</td>
        </tr>
    </table>
</div>

<div class="container" id="strategy">
    <h2>5. Commercial Strategy and Communication Media (e)</h2>
    <p>We will use different communication media (Promotion) for each segment, as justified by their accessibility and media consumption habits:</p>
    <h3>Segment 1: Weekend Adrenaline Chasers</h3>
    <table>
        <tr>
            <th>Communication Media</th>
            <th>Justification (Compatibility)</th>
        </tr>
        <tr>
            <td>Social Media (RR.SS) (High-energy, short-form video content)</td>
            <td>This demographic consumes media for instant inspiration. Visual, high-impact videos of the activities appeal directly to their desire for thrill and immediacy. This is the most efficient way to capture their attention and motivate quick bookings.</td>
        </tr>
        <tr>
            <td>Targeted Ads (on specialized travel sites and business/finance networks)</td>
            <td>These professionals frequent specific digital spaces. Targeting ensures our premium, high-value tours are seen by users with the necessary disposable income.</td>
        </tr>
    </table>
    <h3>Segment 2: Budget Backpacking Explorers</h3>
    <table>
        <tr>
            <th>Communication Media</th>
            <th>Justification (Compatibility)</th>
        </tr>
        <tr>
            <td>SEO/Blog Content (In-depth guides on logistics)</td>
            <td>This segment actively researches complex trip logistics online. Excellent Search Engine Optimization (SEO) on blog content ensures they find our company when searching for 'cheap hiking' or 'Sierra Nevada trails.'</td>
        </tr>
        <tr>
            <td>Hostel and University Partnerships</td>
            <td>Physical publicity (brochures, partnership flyers) placed in hostels and near university campuses provides credibility and direct physical presence at their main accommodation touchpoints.</td>
        </tr>
    </table>
</div>

<div class="container" id="contact">
    <h2>Contact Us</h2>
    <div class="contact">
        <p>Get in touch for your next adventure!</p>
        <p><strong>WhatsApp & Instagram:</strong> <a href="https://wa.me/34602477584" target="_blank" class="whatsapp-link">Start chat on WhatsApp</a></p>
        <p><strong>Student:</strong> Oussama Ramli</p>
        <p><strong>Instructed by:</strong> Profesora Natalia</p>
    </div>
</div>

<footer>
    <p>&copy; 2023 Granada Peak Seekers. All rights reserved. | BIG TASK 2: MARKET SEGMENTATION'S TASK</p>
</footer>

</body>
</html>
