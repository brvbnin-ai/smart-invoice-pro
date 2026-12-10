
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Smart Invoice Pro - Simple billing software for small businesses and shopkeepers.">
  <title>Smart Invoice Pro | Simple Business Billing</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      scroll-behavior: smooth;
    }

    body {
      font-family: Arial, sans-serif;
      background: #f8f7ff;
      color: #24213b;
      line-height: 1.6;
    }

    header {
      background: white;
      padding: 18px 7%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      box-shadow: 0 2px 15px rgba(0,0,0,0.05);
    }

    .logo {
      font-size: 23px;
      font-weight: bold;
      color: #6554c0;
    }

    nav a {
      text-decoration: none;
      color: #444;
      margin-left: 20px;
      font-size: 14px;
    }

    .hero {
      padding: 90px 7%;
      text-align: center;
      background: linear-gradient(135deg, #eeeaff, #ffffff);
    }

    .hero h1 {
      font-size: 42px;
      line-height: 1.2;
      margin-bottom: 18px;
      color: #29234d;
    }

    .hero p {
      max-width: 650px;
      margin: auto;
      color: #666;
      font-size: 17px;
    }

    .btn {
      display: inline-block;
      margin-top: 28px;
      padding: 13px 27px;
      background: #6554c0;
      color: white;
      text-decoration: none;
      border-radius: 8px;
      font-weight: bold;
    }

    section {
      padding: 65px 7%;
    }

    .section-title {
      text-align: center;
      margin-bottom: 35px;
    }

    .section-title h2 {
      font-size: 30px;
      color: #29234d;
    }

    .section-title p {
      color: #777;
      margin-top: 8px;
    }

    .features {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 22px;
    }

    .feature-card {
      background: white;
      padding: 30px 24px;
      border-radius: 14px;
      box-shadow: 0 5px 20px rgba(50,40,100,0.06);
      border: 1px solid #eeeaff;
    }

    .feature-card .emoji {
      font-size: 35px;
      margin-bottom: 12px;
    }

    .feature-card h3 {
      margin-bottom: 10px;
      color: #51439e;
    }

    .feature-card p {
      color: #666;
      font-size: 15px;
    }

    .about {
      background: white;
      text-align: center;
    }

    .about p {
      max-width: 750px;
      margin: 15px auto;
      color: #666;
    }

    .notice {
      font-size: 13px;
      background: #f1efff;
      padding: 15px;
      border-radius: 8px;
      margin-top: 20px !important;
    }

    .contact {
      text-align: center;
    }

    .contact p {
      color: #666;
      margin-top: 10px;
    }

    footer {
      background: #29234d;
      color: white;
      text-align: center;
      padding: 22px;
      font-size: 14px;
    }

    @media(max-width: 600px) {
      header {
        justify-content: center;
        gap: 12px;
      }

      nav a {
        margin: 0 8px;
      }

      .hero {
        padding: 65px 6%;
      }

      .hero h1 {
        font-size: 32px;
      }

      section {
        padding: 50px 6%;
      }
    }
  </style>
</head>

<body>

  <header>
    <div class="logo">Smart Invoice Pro</div>
    <nav>
      <a href="#features">Features</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <div class="hero">
    <h1>Simple Billing for Small Businesses</h1>
    <p>
      Make shop billing simpler. Smart Invoice Pro is a billing
      software project designed to help shopkeepers create invoices,
      organize product details and keep sales records in one place.
    </p>
    <a href="#features" class="btn">Explore Features</a>
  </div>

  <section id="features">
    <div class="section-title">
      <h2>What You Can Do</h2>
      <p>Useful tools for everyday shop billing.</p>
    </div>

    <div class="features">

      <div class="feature-card">
        <div class="emoji">🧾</div>
        <h3>Create Invoices</h3>
        <p>
          Prepare customer bills with product names,
          quantities and prices.
        </p>
      </div>

      <div class="feature-card">
        <div class="emoji">📦</div>
        <h3>Manage Products</h3>
        <p>
          Keep shop product details organized
          for quicker billing.
        </p>
      </div>

      <div class="feature-card">
        <div class="emoji">📄</div>
        <h3>Save PDF Bills</h3>
        <p>
          Generate invoice documents that can
          be downloaded and shared.
        </p>
      </div>

    </div>
  </section>

  <section class="about" id="about">
    <div class="section-title">
      <h2>About Smart Invoice Pro</h2>
    </div>

    <p>
      Smart Invoice Pro is an independent software project
      being developed for small shops and local businesses.
      Features may change as the product is tested and improved.
    </p>

    <p class="notice">
      Note: This is an informational website. It does not collect
      payments, identity documents or sensitive personal information.
    </p>
  </section>

  <section class="contact" id="contact">
    <div class="section-title">
      <h2>Contact</h2>
    </div>

    <p>
      For product information or support, contact the
      Smart Invoice Pro project owner.
    </p>

    <p>
      Email: Add a working business contact email before publishing.
    </p>
  </section>

  <footer>
    © 2026 Smart Invoice Pro. All rights reserved.
  </footer>

</body>
</html>
