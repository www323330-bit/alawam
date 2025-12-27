<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>منصة أكاديمي — خدمات طلابية شاملة</title>
  <meta name="description" content="منصة أكاديمي: حلول واجبات، بحوث، مشاريع، تقارير، عروض بوربوينت، وشروحات. للطلب أو الاستفسار تواصل عبر واتساب +966 56 439 0981" />
  <!-- Google Fonts (Arabic-friendly) -->
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;700&display=swap" rel="stylesheet">
  <style>
    :root{
      --primary:#0b72d9;
      --accent:#25D366; /* whatsapp */
      --bg:#f3f6fb;
      --card:#ffffff;
      --text:#0f1724;
      --muted:#65748b;
      --glass: rgba(255,255,255,0.7);
      font-family: "Cairo", system-ui, -apple-system, "Segoe UI", Roboto, "Noto Kufi Arabic", sans-serif;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      background:linear-gradient(180deg,#f6f9ff 0%, #f3f6fb 100%);
      color:var(--text);
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
    }
    a{color:inherit}
    .container{max-width:1150px;margin:28px auto;padding:0 18px;}
    /* Header */
    header{
      border-radius:14px;
      overflow:hidden;
      box-shadow:0 12px 40px rgba(11,114,217,0.08);
    }
    .hero {
      position:relative;
      background-image: linear-gradient(120deg, rgba(11,114,217,0.18), rgba(5,83,163,0.08)), url('https://images.unsplash.com/photo-1523240795612-9a054b0db644?q=80&w=1400&auto=format&fit=crop&ixlib=rb-4.0.3&s=9b6d4b8c7716b84f6af2f5a7a2a6d3e8');
      background-size:cover;
      background-position:center;
      padding:36px 22px;
      display:flex;
      gap:20px;
      align-items:center;
      color:#fff;
    }
    .brand{
      display:flex;
      gap:16px;
      align-items:center;
    }
    .logo{
      width:88px;height:88px;border-radius:12px;background:#fff;color:var(--primary);
      display:flex;align-items:center;justify-content:center;font-weight:800;font-size:26px;
      box-shadow:0 8px 20px rgba(15,63,120,0.12);
    }
    .hero-left{flex:1;min-width:260px}
    h1{margin:0;font-size:34px;line-height:1.05}
    p.lead{margin:8px 0 0;font-size:15px;opacity:0.95}
    .hero-cta{margin-top:18px;display:flex;gap:12px;flex-wrap:wrap}
    .btn{
      display:inline-flex;align-items:center;gap:10px;padding:12px 18px;border-radius:10px;font-weight:700;text-decoration:none;
      box-shadow:0 10px 30px rgba(2,6,23,0.08);
    }
    .btn-cta{background:var(--accent);color:#fff}
    .btn-outline{background:transparent;color:#fff;border:1.5px solid rgba(255,255,255,0.18)}
    .hero-right{width:420px;min-width:260px}
    .glass-card{background:var(--glass);backdrop-filter:blur(6px);padding:18px;border-radius:12px;color:#06203a}
    /* Services */
    .services-wrap{margin-top:22px;display:grid;grid-template-columns:2fr 1fr;gap:18px;}
    .services-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:14px}
    .service{
      background:var(--card);padding:14px;border-radius:12px;box-shadow:0 8px 24px rgba(12,39,75,0.06);
      display:flex;flex-direction:column;gap:8px;align-items:flex-end;text-align:right;
    }
    .service .icon{width:44px;height:44px;border-radius:10px;background:linear-gradient(180deg,#eef6ff,#ffffff);display:flex;align-items:center;justify-content:center;font-weight:700;color:var(--primary);box-shadow:0 6px 18px rgba(11,114,217,0.06)}
    .price-badge{background:linear-gradient(90deg,#fff,#f6fbff);padding:8px 10px;border-radius:10px;border:1px solid #eef3ff;font-weight:800;color:var(--primary)}
    /* Pricing section */
    .pricing{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:14px;margin-top:14px}
    .card{background:var(--card);padding:18px;border-radius:12px;box-shadow:0 12px 30px rgba(2,6,23,0.04)}
    .price-value{font-size:20px;font-weight:800;color:var(--primary)}
    .muted{color:var(--muted);font-size:14px}
    /* Gallery */
    .gallery{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-top:14px}
    .gallery img{width:100%;height:120px;object-fit:cover;border-radius:10px;display:block}
    /* Sticky WhatsApp button */
    .whatsapp-sticky{
      position:fixed;left:20px;bottom:20px;background:var(--accent);color:#fff;padding:12px 14px;border-radius:50px;display:flex;align-items:center;gap:10px;text-decoration:none;box-shadow:0 12px 30px rgba(37,211,102,0.18);z-index:999;
      direction:ltr;
    }
    .footnote{margin-top:8px;font-size:13px;color:var(--muted)}
    footer{margin-top:28px;padding:18px 0;text-align:center;color:var(--muted)}
    /* Responsive */
    @media (max-width:920px){
      .services-wrap{grid-template-columns:1fr;align-items:start}
      .hero{flex-direction:column;align-items:flex-start;padding:28px}
      .hero-right{width:100%}
      .gallery{grid-template-columns:repeat(2,1fr)}
    }
    @media (max-width:560px){
      .gallery img{height:100px}
      h1{font-size:26px}
    }
  </style>
</head>
<body>
  <header class="container">
    <div class="hero" role="banner" aria-label="منصة أكاديمي">
      <div class="hero-left">
        <div class="brand">
          <div class="logo">أك</div>
          <div>
            <h1>منصة أكاديمي — خدمات طلابية متكاملة</h1>
            <p class="lead">حلول واجبات وبحوث ومشاريع وتقارير وعروض وشروحات — احترافية، سرعة، وخصوصية.</p>
          </div>
        </div>

        <div class="hero-cta">
          <a class="btn btn-cta" href="https://wa.me/966564390981?text=%D8%A7%D8%B1%D8%BA%D9%88%D8%A8%20%D8%A7%D9%84%D8%AE%D8%AF%D9%85%D8%A9%20-%20%D9%85%D9%86%D8%B5%D8%A9%20%D8%A3%D9%83%D8%A7%D8%AF%D9%8A%D9%85%D9%8A" target="_blank" rel="noopener">
            تواصل الآن عبر واتساب
          </a>
          <a class="btn btn-outline" href="#pricing">الأسعار والتفاصيل</a>
        </div>

        <p class="footnote" style="margin-top:12px">
          ملاحظة مهمة: تبدأ الأسعار من <strong>٦٠ ريال سعودي</strong>، والزيادة تعتمد على نوع الخدمة، مستوى الدراسة، تعقيد المطلوب، والموعد النهائي.
        </p>
      </div>

      <div class="hero-right">
        <div class="glass-card">
          <div style="display:flex;justify-content:space-between;align-items:center;gap:12px">
            <div>
              <div style="font-size:13px;color:#0b2b4a">للطلب أو الاستفسار</div>
              <div style="font-size:18px;font-weight:800;margin-top:6px">+966 56 439 0981</div>
              <div style="margin-top:6px" class="muted">متاح عبر واتساب — رد سريع</div>
            </div>
            <div style="display:flex;flex-direction:column;gap:8px">
              <a class="btn btn-cta" href="https://wa.me/966564390981" target="_blank" rel="noopener" style="padding:10px 12px;font-size:14px">ابدأ المحادثة</a>
              <a class="btn btn-outline" href="#services" style="padding:8px 10px;font-size:13px">عرض الخدمات</a>
            </div>
          </div>

          <div style="margin-top:12px" class="muted">
            اذكر نوع الخدمة، مستوى الدراسة (ثانوي / جامعي / ماجستير)، الموعد النهائي، وأي مراجع أو تعليمات خاصة لتحصل على عرض سعر دقيق.
          </div>
        </div>
      </div>
    </div>
  </header>

  <main class="container" role="main">
    <!-- Services + Pricing summary -->
    <section class="services-wrap" id="services" aria-label="خدماتنا">
      <div>
        <div class="card">
          <h2 style="margin-top:0">خدماتنا الرئيسية</h2>
          <p class="muted">نقدّم مجموعة واسعة من الخدمات الطلابية، تبدأ الأسعار من ٦٠ ريال وتختلف حسب الخدمة.</p>

          <div class="services-grid" style="margin-top:12px">
            <div class="service">
              <div style="display:flex;align-items:center;gap:12px;width:100%;justify-content:flex-start">
                <div class="icon">وا</div>
                <div style="text-align:right">
                  <h3 style="margin:0">حلول واجبات</h3>
                  <div class="muted">شاملة مع شرح الحل وطريقة الوصول</div>
                </div>
              </div>
              <div class="price-badge" aria-hidden>ابتداءً من <strong>٦٠</strong> ريال</div>
            </div>

            <div class="service">
              <div style="display:flex;align-items:center;gap:12px;width:100%;justify-content:flex-start">
                <div class="icon">بح</div>
                <div style="text-align:right">
                  <h3 style="margin:0">البحوث</h3>
                  <div class="muted">بحوث متكاملة، توثيق ومراجع</div>
                </div>
              </div>
              <div class="price-badge">ابتداءً من <strong>١٥٠</strong> ريال</div>
            </div>

            <div class="service">
              <div style="display:flex;align-items:center;gap:12px;width:100%;justify-content:flex-start">
                <div class="icon">مش</div>
                <div style="text-align:right">
                  <h3 style="margin:0">مشاريع</h3>
                  <div class="muted">مشاريع تخرج وبرمجة وتصميم</div>
                </div>
              </div>
              <div class="price-badge">ابتداءً من <strong>٣٠٠</strong> ريال</div>
            </div>

            <div class="service">
              <div style="display:flex;align-items:center;gap:12px;width:100%;justify-content:flex-start">
                <div class="icon">تق</div>
                <div style="text-align:right">
                  <h3 style="margin:0">تقارير</h3>
                  <div class="muted">تقارير مختصرة أو مفصّلة</div>
                </div>
              </div>
              <div class="price-badge">ابتداءً من <strong>٨٠</strong> ريال</div>
            </div>

            <div class="service">
              <div style="display:flex;align-items:center;gap:12px;width:100%;justify-content:flex-start">
                <div class="icon">P</div>
                <div style="text-align:right">
                  <h3 style="margin:0">عروض بوربوينت</h3>
                  <div class="muted">تصاميم جذابة ومتكاملة</div>
                </div>
              </div>
              <div class="price-badge">ابتداءً من <strong>٧٠</strong> ريال</div>
            </div>

            <div class="service">
              <div style="display:flex;align-items:center;gap:12px;width:100%;justify-content:flex-start">
                <div class="icon">ش</div>
                <div style="text-align:right">
                  <h3 style="margin:0">شروحات</h3>
                  <div class="muted">ملخصات ومراجعات وشرح نقاط مهمة</div>
                </div>
              </div>
              <div class="price-badge">ابتداءً من <strong>٦٠</strong> ريال</div>
            </div>
          </div>
        </div>

        <!-- Gallery -->
        <div style="margin-top:14px" class="card">
          <h3 style="margin-top:0">معاينة سريعة</h3>
          <div class="gallery" aria-hidden>
            <img src="https://images.unsplash.com/photo-1523240795612-9a054b0db644?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=9b6d4b8c7716b84f6af2f5a7a2a6d3e8" alt="طلاب يدرسون">
            <img src="https://images.unsplash.com/photo-1519452575417-564b3a06f25b?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=fa4f2c7f8f2e5e4f7a3b9b2d1d8e3b9f" alt="مذكرة وبحث">
            <img src="https://images.unsplash.com/photo-1584697964154-5b6f4ad9183c?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=2b5a1ef0b8f6c1b8f5d2a0b7c8d9e4a1" alt="عرض تقديمي">
          </div>
        </div>
      </div>

      <!-- Pricing Card -->
      <aside>
        <div class="card">
          <h3 style="margin-top:0">الأسعار — ملخص سريع</h3>
          <p class="muted">الأسعار المعروضة تقريبية — السعر النهائي يعتمد على التفاصيل التالية:</p>
          <ul class="muted" style="padding-left:18px;margin-top:10px;line-height:1.7">
            <li>نوع الخدمة (بحث، مشروع، عرض...)</li>
            <li>مستوى الدراسة (ثانوي، جامعي، ماجستير)</li>
            <li>عدد الصفحات أو مدى التعقيد</li>
            <li>المدة الزمنية والموعد النهائي</li>
          </ul>

          <div class="pricing" style="margin-top:12px">
            <div style="display:flex;flex-direction:column;gap:8px">
              <div style="display:flex;justify-content:space-between;align-items:center">
                <div class="muted">أدنى سعر</div>
                <div class="price-value">٦٠ ريال</div>
              </div>
              <div style="display:flex;justify-content:space-between;align-items:center">
                <div class="muted">متوسط بحث جامعي</div>
                <div class="price-value">١٨٠–٤٥٠ ريال</div>
              </div>
              <div style="display:flex;justify-content:space-between;align-items:center">
                <div class="muted">مشروع برمجي / تخرج</div>
                <div class="price-value">٣٠٠ ريال وما فوق</div>
              </div>
            </div>
          </div>

          <div style="margin-top:12px;display:flex;gap:10px">
            <a class="btn btn-cta" href="https://wa.me/966564390981?text=%D8%A7%D8%B1%D8%AA%D8%A8%20%D8%AE%D8%AF%D9%85%D8%A9%20-%20%D8%B7%D9%84%D8%A8%20%D9%88%D8%B5%D9%81%D8%A9%20%D9%82%D8%B5%D9%8A%D8%B1" target="_blank" rel="noopener">اطلب عرض سعر</a>
            <a class="btn btn-outline" href="#contact" style="padding:10px 12px">تعليمات الطلب</a>
          </div>
        </div>

        <div style="margin-top:14px" class="card">
          <h4 style="margin-top:0">لماذا تختارنا؟</h4>
          <ul class="muted" style="padding-left:18px;line-height:1.7">
            <li>الخصوصية والسرية في التعامل</li>
            <li>مراجعات مجانية حتى الرضا</li>
            <li>تسليم في المواعيد المتفق عليها</li>
            <li>طرق دفع متنوعة (قابلة للإضافة لاحقًا)</li>
          </ul>
        </div>
      </aside>
    </section>

    <!-- How it works -->
    <section style="margin-top:18px" id="how">
      <div class="card">
        <h3 style="margin-top:0">كيف تعمل المنصة؟</h3>
        <div style="display:flex;gap:10px;flex-wrap:wrap;margin-top:12px">
          <div style="flex:1;min-width:200px">
            <strong>1. تواصل</strong>
            <div class="muted">أرسل متطلباتك عبر واتساب +966 56 439 0981</div>
          </div>
          <div style="flex:1;min-width:200px">
            <strong>2. عرض سعر</strong>
            <div class="muted">نقدّم عرض سعر ووقت تسليم واضح</div>
          </div>
          <div style="flex:1;min-width:200px">
            <strong>3. تنفيذ</strong>
            <div class="muted">تنفيذ احترافي مع تسليم ميزات إضافية عند الحاجة</div>
          </div>
          <div style="flex:1;min-width:200px">
            <strong>4. مراجعة وتسليم</strong>
            <div class="muted">مراجعات حتى رضا العميل وتسليم نهائي</div>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact / Order instructions -->
    <section style="margin-top:18px" id="contact">
      <div class="card">
        <h3 style="margin-top:0">طلب أو استفسار — خطوات سريعة</h3>
        <ol class="muted" style="padding-left:18px;line-height:1.9">
          <li>أرسل رسالة على واتساب إلى <strong>+966 56 439 0981</strong>.</li>
          <li>اكتب نوع الخدمة، مستوى الدراسة، عدد الصفحات/المتطلبات، والموعد النهائي.</li>
          <li>سنرد بعرض سعر ومدة تنفيذ وطرق دفع متاحة.</li>
          <li>بعد الدفع يبدأ التنفيذ ويُرسل لك المسودة للمراجعة.</li>
        </ol>

        <div style="margin-top:12px;display:flex;gap:10px">
          <a class="btn btn-cta" href="https://wa.me/966564390981?text=%D8%A7%D8%B1%D8%AF%20%D8%AE%D8%AF%D9%85%D8%A9%20-%20%D8%A7%D8%AD%D8%AA%D9%8A%D8%A7%D8%AC%D9%8A" target="_blank" rel="noopener">اطلب الآن عبر واتساب</a>
          <a class="btn btn-outline" href="mailto:info@example.com" style="padding:10px 12px">أرسل بريدًا (نموذجي)</a>
        </div>

        <small class="muted" style="display:block;margin-top:10px">ملاحظة: الأسعار والمهل قابلة للتعديل حسب التفاصيل. لإرسال ملف أو مراجع يمكنك استخدام رابط التخزين أو إرساله مباشرة عبر واتساب.</small>
      </div>
    </section>

    <footer>
      <div>© منصة أكاديمي — للطلب والاستفسار واتساب: <strong>+966 56 439 0981</strong></div>
      <div style="margin-top:6px" class="muted">تم تصميم هذه الصفحة كنموذج جذاب وسريع. يمكن تحويلها إلى موقع كامل مع نظام طلبات، بوابات دفع، وصفحات داخلية بحسب طلبك.</div>
    </footer>
  </main>

  <!-- Sticky WhatsApp button -->
  <a class="whatsapp-sticky" href="https://wa.me/966564390981" target="_blank" rel="noopener" aria-label="تواصل عبر واتساب">
    <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" fill="#fff" viewBox="0 0 24 24" aria-hidden>
      <path d="M20.52 3.48A11.9 11.9 0 0012 0C5.37 0 .05 5.32.05 11.95c0 2.11.55 4.17 1.6 6.01L0 24l6.27-1.6A11.92 11.92 0 0012 24c6.63 0 11.95-5.32 11.95-11.95a11.9 11.9 0 00-3.43-8.57zM12 21.8c-1.3 0-2.57-.32-3.69-.93l-.27-.15-3.72.95.99-3.62-.15-.29A8.14 8.14 0 013.95 11.95 8.05 8.05 0 1112 21.8z"/>
      <path d="M17.4 14.1c-.2-.1-1.2-.6-1.4-.7-.2-.1-.4-.1-.6.1-.2.2-.9.7-1.1.8-.2.1-.4.1-.7-.1s-1.2-.4-2.1-1.3c-.8-.7-1.3-1.6-1.5-1.8-.2-.2 0-.4.1-.6.1-.1.2-.3.3-.5.1-.1.1-.2.2-.4.1-.2 0-.4 0-.6 0-.1-.6-1.5-.8-2.1-.2-.6-.4-.5-.6-.5-.2 0-.4 0-.6 0-.2 0-.5.1-.8.4-.3.3-1.1 1.1-1.1 2.7 0 1.6 1.1 3.1 1.3 3.3.2.2 2.2 3.5 5.4 4.8 3.2 1.3 3.2.9 3.8.8.6-.1 1.9-.8 2.2-1.6.3-.8.3-1.5.2-1.6-.1-.1-1.1-.3-1.3-.4z"/>
    </svg>
    تواصل عبر واتساب
  </a>
</body>
</html>
