
<!DOCTYPE html>
<html lang="ar" dir="rtl" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>بُراق جلال محمد | مطوّر برمجيات والذكاء الاصطناعي</title>
    <!-- استدعاء مكتبة Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- استدعاء خطوط عربية عصرية -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&family=IBM+Plex+Sans+Arabic:wght@300;400;500;600;700&display=swap" rel="stylesheet">

    <!-- تعريف اللونين الأساسيين فقط: Obsidian (#09090B) و Pure Snow (#FAFAFA) -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        obsidian: '#09090B',
                        snow: '#FAFAFA',
                    },
                    fontFamily: {
                        sans: ['"IBM Plex Sans Arabic"', 'sans-serif'],
                        heading: ['"Cairo"', 'sans-serif'],
                    }
                }
            }
        }
    </script>

    <style>
        :root {
            --bg-main: #09090B;
            --fg-main: #FAFAFA;
        }
        html.light-theme {
            --bg-main: #FAFAFA;
            --fg-main: #09090B;
        }
        body {
            background-color: var(--bg-main);
            color: var(--fg-main);
            font-family: 'IBM Plex Sans Arabic', sans-serif;
            overflow-x: hidden;
            transition: background-color 0.4s ease, color 0.4s ease;
        }

        /* عكس اللونين فقط عند تفعيل الوضع النهاري */
        html.light-theme .theme-surface {
            background-color: #FAFAFA !important;
            color: #09090B !important;
            border-color: rgba(9, 9, 11, 0.14) !important;
        }
        html.light-theme .theme-card {
            background-color: rgba(9, 9, 11, 0.04) !important;
            border-color: rgba(9, 9, 11, 0.14) !important;
            color: #09090B !important;
        }
        html.light-theme .theme-btn-primary {
            background-color: #09090B !important;
            color: #FAFAFA !important;
        }
        html.light-theme .theme-btn-secondary {
            background-color: rgba(9, 9, 11, 0.06) !important;
            color: #09090B !important;
            border-color: rgba(9, 9, 11, 0.2) !important;
        }
        html.light-theme .theme-muted {
            color: rgba(9, 9, 11, 0.68) !important;
        }
        html.light-theme .theme-invert-section {
            background-color: #09090B !important;
            color: #FAFAFA !important;
        }

        /* حركات رقص خفيفة وأنيقة للأزرار (Gentle Dance / Sway Animations) */
        @keyframes btnDanceOne {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            25% { transform: translateY(-4px) rotate(-1.3deg); }
            50% { transform: translateY(0px) rotate(0deg); }
            75% { transform: translateY(-3px) rotate(1.3deg); }
        }
        @keyframes btnDanceTwo {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            30% { transform: translateY(-3.5px) rotate(1.4deg); }
            60% { transform: translateY(1px) rotate(-1deg); }
        }
        @keyframes floatSlow {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-8px); }
        }

        .dance-btn-1 {
            animation: btnDanceOne 3.2s ease-in-out infinite;
        }
        .dance-btn-2 {
            animation: btnDanceTwo 3.6s ease-in-out infinite;
            animation-delay: 0.4s;
        }
        .dance-btn-3 {
            animation: btnDanceOne 3.8s ease-in-out infinite;
            animation-delay: 0.8s;
        }
        .dance-btn-4 {
            animation: btnDanceTwo 3.4s ease-in-out infinite;
            animation-delay: 1.2s;
        }
        .dance-btn-1:hover,
        .dance-btn-2:hover,
        .dance-btn-3:hover,
        .dance-btn-4:hover {
            animation-play-state: paused;
            transform: scale(1.04) translateY(-2px);
        }

        .float-skull {
            animation: floatSlow 4.5s ease-in-out infinite;
        }

        /* فلتر أحادي اللون للصور لضمان الالتزام التام بلونين فقط */
        .duotone-img {
            filter: grayscale(100%) contrast(115%);
            transition: transform 0.5s ease, filter 0.5s ease;
        }
        .group:hover .duotone-img {
            transform: scale(1.05);
            filter: grayscale(100%) contrast(125%);
        }

        /* خلفية خطوط هندسية خفيفة */
        .cyber-grid {
            background-size: 36px 36px;
            background-image: 
                linear-gradient(to right, rgba(250, 250, 250, 0.05) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(250, 250, 250, 0.05) 1px, transparent 1px);
        }
        html.light-theme .cyber-grid {
            background-image: 
                linear-gradient(to right, rgba(9, 9, 11, 0.06) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(9, 9, 11, 0.06) 1px, transparent 1px);
        }
    </style>
</head>
<body class="bg-obsidian text-snow antialiased selection:bg-snow selection:text-obsidian">

    <!-- إشعار منبثق (Toast) للنسخ والتنبيهات -->
    <div id="toast" class="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 hidden items-center gap-3 px-6 py-3.5 rounded-full bg-snow text-obsidian font-bold shadow-2xl border border-obsidian/20 transition-all">
        <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"></path>
        </svg>
        <span id="toast-message">تم النسخ بنجاح</span>
    </div>

    <!-- شريط التنقل العائم الحديث (Floating Header) -->
    <header class="sticky top-3 z-40 px-4 sm:px-6 lg:px-8">
        <div class="max-w-6xl mx-auto rounded-2xl bg-obsidian/85 theme-surface backdrop-blur-xl border border-snow/15 px-4 sm:px-6 h-16 sm:h-20 flex items-center justify-between shadow-2xl">
            <!-- الهوية وأيقونة جمجمة AI -->
            <a href="#top" class="flex items-center gap-3 group">
                <div class="w-11 h-11 rounded-xl bg-snow text-obsidian theme-btn-primary flex items-center justify-center shadow-md transition-transform group-hover:rotate-6">
                    <svg class="w-7 h-7" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
                        <path d="M12 2a7 7 0 0 0-7 7c0 2.38 1.19 4.47 3 5.74V17a2 2 0 0 0 2 2h4a2 2 0 0 0 2-2v-2.26c1.81-1.27 3-3.36 3-5.74a7 7 0 0 0-7-7z"/>
                        <circle cx="9.2" cy="10.2" r="1.4" fill="currentColor"/>
                        <circle cx="14.8" cy="10.2" r="1.4" fill="currentColor"/>
                        <path d="M10 19v2m2-2v2m2-2v2"/>
                        <path d="M12 2v2.5M7 5l1.5 1.5M17 5l-1.5 1.5"/>
                    </svg>
                </div>
                <div>
                    <div class="flex items-center gap-2">
                        <span class="font-heading font-extrabold text-base sm:text-lg tracking-tight">بُراق جلال</span>
                        <span class="text-[10px] font-mono px-2 py-0.5 rounded-md border border-current opacity-80">AI</span>
                    </div>
                    <span class="text-[11px] opacity-65 block">مطور برمجيات وصانع محتوى</span>
                </div>
            </a>

            <!-- قائمة سطح المكتب -->
            <nav class="hidden md:flex items-center gap-6 text-sm font-semibold">
                <a href="#bento-about" class="opacity-80 hover:opacity-100 transition-opacity">من أنا؟</a>
                <a href="#what-i-do" class="opacity-80 hover:opacity-100 transition-opacity">ماذا أعمل؟</a>
                <a href="#gallery-showcase" class="opacity-80 hover:opacity-100 transition-opacity">عوالمي التقنية</a>
                <a href="#contact-hub" class="opacity-80 hover:opacity-100 transition-opacity">تواصل معي</a>
            </nav>

            <!-- أزرار التحكم (الوضع الليلي/النهاري + زر القائمة) -->
            <div class="flex items-center gap-2.5">
                <button id="theme-toggle" class="dance-btn-4 px-3.5 py-2.5 rounded-xl border border-snow/20 theme-btn-secondary text-xs font-bold flex items-center gap-2 transition-all">
                    <svg id="sun-icon" class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <circle cx="12" cy="12" r="4"></circle>
                        <path stroke-linecap="round" d="M12 2v2m0 16v2M4.93 4.93l1.41 1.41m11.32 11.32l1.41 1.41M2 12h2m16 0h2M6.34 17.66l-1.41 1.41M19.07 4.93l-1.41 1.41"></path>
                    </svg>
                    <svg id="moon-icon" class="w-4 h-4 hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"></path>
                    </svg>
                    <span id="theme-label">وضع نهاري</span>
                </button>

                <button id="mobile-menu-btn" aria-label="القائمة" class="md:hidden p-2.5 rounded-xl border border-snow/20 theme-btn-secondary">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"></path>
                    </svg>
                </button>
            </div>
        </div>

        <!-- قائمة الموبايل -->
        <div id="mobile-menu" class="hidden md:hidden max-w-6xl mx-auto mt-2 rounded-2xl bg-obsidian theme-surface border border-snow/15 p-4 space-y-2 shadow-2xl">
            <a href="#bento-about" class="block px-4 py-3 rounded-xl hover:bg-snow/10 font-semibold text-sm">من أنا؟</a>
            <a href="#what-i-do" class="block px-4 py-3 rounded-xl hover:bg-snow/10 font-semibold text-sm">ماذا أعمل؟</a>
            <a href="#gallery-showcase" class="block px-4 py-3 rounded-xl hover:bg-snow/10 font-semibold text-sm">عوالمي التقنية</a>
            <a href="#contact-hub" class="block px-4 py-3 rounded-xl bg-snow text-obsidian theme-btn-primary font-bold text-sm text-center">تواصل معي</a>
        </div>
    </header>

    <!-- القسم الأول: الواجهة الرئيسية بتصميم عصري مع أزرار راقصة وصورة تقنية -->
    <section id="top" class="cyber-grid relative pt-12 pb-20 md:pt-20 md:pb-28">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-center">
                
                <!-- العمود الأيمن: التقديم والأزرار الراقصة -->
                <div class="lg:col-span-7 space-y-6 text-right">
                    <div class="inline-flex items-center gap-2.5 px-4 py-2 rounded-full border border-snow/20 bg-snow/5 theme-card text-xs font-bold">
                        <span class="w-2 h-2 rounded-full bg-current animate-ping"></span>
                        <span>متاح للمشاريع التقنية والإبداعية • العراق</span>
                    </div>

                    <h1 class="font-heading font-black text-4xl sm:text-6xl lg:text-7xl leading-tight tracking-tight">
                        بُراق جلال محمد
                    </h1>

                    <p class="font-heading font-bold text-xl sm:text-2xl opacity-90">
                        مطور برمجيات، الذكاء الاصطناعي، وصانع محتوى رقمي
                    </p>

                    <p class="text-base sm:text-lg theme-muted opacity-75 leading-relaxed max-w-2xl">
                        خريج علوم الحاسبات وتكنولوجيا المعلومات (27 سنة)، أجمع بين شغف البرمجة منذ عام 2019 وتقنيات الذكاء الاصطناعي وبين الخبرة العملية الميدانية في الفنادق والشركات عبر بغداد وكركوك والسليمانية لبناء مشاريع رقمية متكاملة.
                    </p>

                    <!-- مجموعة الأزرار الراقصة التفاعلية (Dancing Interactive Buttons) -->
                    <div class="pt-4">
                        <p class="text-xs font-bold opacity-60 mb-3">اضغط على أي زر للانتقال السريع:</p>
                        <div class="flex flex-wrap items-center gap-3.5">
                            <!-- زر 1: ماذا يعمل؟ -->
                            <a href="#what-i-do" class="dance-btn-1 px-6 py-4 rounded-2xl bg-snow text-obsidian theme-btn-primary font-extrabold text-sm sm:text-base shadow-xl flex items-center gap-2.5 transition-all">
                                <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                                    <path d="M12 2a7 7 0 0 0-7 7c0 2.38 1.19 4.47 3 5.74V17a2 2 0 0 0 2 2h4a2 2 0 0 0 2-2v-2.26c1.81-1.27 3-3.36 3-5.74a7 7 0 0 0-7-7z"/>
                                    <circle cx="9.2" cy="10.2" r="1.2" fill="currentColor"/>
                                    <circle cx="14.8" cy="10.2" r="1.2" fill="currentColor"/>
                                </svg>
                                <span>ماذا يعمل؟</span>
                            </a>

                            <!-- زر 2: من هو بُراق؟ -->
                            <a href="#bento-about" class="dance-btn-2 px-6 py-4 rounded-2xl border border-snow/25 bg-snow/5 theme-btn-secondary font-bold text-sm sm:text-base flex items-center gap-2 transition-all">
                                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"></path>
                                </svg>
                                <span>من هو بُراق؟</span>
                            </a>

                            <!-- زر 3: عوالمي وصوري -->
                            <a href="#gallery-showcase" class="dance-btn-3 px-6 py-4 rounded-2xl border border-snow/25 bg-snow/5 theme-btn-secondary font-bold text-sm sm:text-base flex items-center gap-2 transition-all">
                                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"></path>
                                </svg>
                                <span>عوالمي التقنية</span>
                            </a>

                            <!-- زر 4: تواصل معه -->
                            <a href="#contact-hub" class="dance-btn-4 px-6 py-4 rounded-2xl border border-snow/25 bg-snow/5 theme-btn-secondary font-bold text-sm sm:text-base flex items-center gap-2 transition-all">
                                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"></path>
                                </svg>
                                <span>تواصل معه</span>
                            </a>
                        </div>
                    </div>
                </div>

                <!-- العمود الأيسر: بطاقة بصرية مركبة مع صورة مبرمج وأيقونة جمجمة AI عائمة -->
                <div class="lg:col-span-5 relative">
                    <div class="relative rounded-3xl overflow-hidden border-2 border-snow/20 theme-card shadow-2xl group">
                        <!-- صورة تقنية عالية الجودة بفلتر أحادي اللون -->
                        <img 
                            src="https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=900&q=80" 
                            onerror="this.src='https://placehold.co/800x900/09090B/FAFAFA?text=BURAK+JALAL+AI'"
                            alt="بيئة البرمجة والذكاء الاصطناعي - بُراق جلال" 
                            class="w-full h-[380px] sm:h-[440px] object-cover duotone-img"
                        />
                        <!-- تدرج لوني سفلي لقراءة النص بوضوح -->
                        <div class="absolute inset-0 bg-gradient-to-t from-obsidian via-obsidian/40 to-transparent"></div>

                        <!-- أيقونة جمجمة AI عائمة في الزاوية -->
                        <div class="float-skull absolute top-5 left-5 w-16 h-16 rounded-2xl bg-obsidian/90 border border-snow/30 text-snow flex items-center justify-center shadow-2xl backdrop-blur-md">
                            <svg class="w-9 h-9" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round">
                                <path d="M12 2.5a6.8 6.8 0 0 0-6.8 6.8c0 2.3 1.15 4.35 2.9 5.6V17a2 2 0 0 0 2 2h3.8a2 2 0 0 0 2-2v-2.1c1.75-1.25 2.9-3.3 2.9-5.6A6.8 6.8 0 0 0 12 2.5z"/>
                                <rect x="8.2" y="9.2" width="2.4" height="2.4" rx="0.6" fill="currentColor"/>
                                <rect x="13.4" y="9.2" width="2.4" height="2.4" rx="0.6" fill="currentColor"/>
                                <path d="M12 13l-1 1.5h2L12 13z" fill="currentColor"/>
                                <path d="M9.8 19v2.5M12 19v2.5M14.2 19v2.5"/>
                                <path d="M12 2.5v3M9.5 4.5l1.2 1.2M14.5 4.5l-1.2 1.2"/>
                            </svg>
                        </div>

                        <!-- معلومات أسفل الصورة -->
                        <div class="absolute bottom-0 inset-x-0 p-6 text-snow">
                            <div class="flex items-center justify-between gap-2 mb-2">
                                <span class="text-xs font-mono px-3 py-1 rounded-full bg-snow text-obsidian font-bold">SINCE 2019</span>
                                <span class="text-xs font-semibold opacity-85">شمال العراق • السليمانية</span>
                            </div>
                            <h2 class="font-heading font-bold text-xl">البرمجة، الذكاء الاصطناعي، والإبداع البصري</h2>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- القسم الثاني: شبكة بينتو (Bento Grid) للمعلومات الشخصية والسيرة الذاتية -->
    <section id="bento-about" class="py-20 bg-snow text-obsidian theme-invert-section">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-4">
                <div>
                    <span class="text-xs font-bold uppercase tracking-widest opacity-60 block mb-2">PROFILE & IDENTITY</span>
                    <h2 class="font-heading font-black text-3xl sm:text-4xl">من هو بُراق جلال؟</h2>
                </div>
                <p class="text-sm sm:text-base opacity-75 max-w-md">
                    نظرة شاملة على معلوماتي الشخصية، خلفيتي الأكاديمية، وتجربتي المهنية في مختلف المدن العراقية.
                </p>
            </div>

            <!-- شبكة Bento غير متماثلة وعصرية -->
            <div class="grid grid-cols-1 md:grid-cols-12 gap-5">
                
                <!-- بطاقة النبذة التعريفية الموسعة (7 أعمدة) -->
                <div class="md:col-span-7 p-7 sm:p-8 rounded-3xl border-2 border-current/15 flex flex-col justify-between space-y-6">
                    <div class="space-y-4">
                        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-lg bg-current/10 text-xs font-bold">
                            <span>نبذة تعريفية</span>
                        </div>
                        <h3 class="font-heading font-bold text-2xl sm:text-3xl leading-snug">
                            شاب عراقي يدمج التكنولوجيا بالعمل المؤسسي وصناعة المحتوى
                        </h3>
                        <p class="opacity-80 text-sm sm:text-base leading-relaxed">
                            بُراق جلال محمد، خريج بكالوريوس علوم الحاسبات وتكنولوجيا المعلومات من جامعة كركوك (2025)، أبلغ من العمر 27 عاماً (مواليد 24 أبريل 1999). أمتلك اهتماماً واسعاً بالتكنولوجيا والتحول الرقمي والتصميم وصناعة المحتوى.
                        </p>
                        <p class="opacity-80 text-sm sm:text-base leading-relaxed">
                            اكتسبت خبرات عملية ميدانية من خلال العمل في عدد من الفنادق والشركات في <strong>بغداد وكركوك والسليمانية</strong>، مما أتاح لي فرصة التعرف العميق على طبيعة العمل المؤسسي والتعامل باحترافية مع بيئات مهنية متنوعة.
                        </p>
                    </div>
                    <div class="pt-4 border-t border-current/15 flex flex-wrap gap-3 text-xs font-bold">
                        <span class="px-3.5 py-2 rounded-xl border border-current/20">العمر: 27 سنة</span>
                        <span class="px-3.5 py-2 rounded-xl border border-current/20">الجنسية: عراقي</span>
                        <span class="px-3.5 py-2 rounded-xl border border-current/20">الإقامة: شمال العراق</span>
                        <span class="px-3.5 py-2 rounded-xl border border-current/20">الأصل: بغداد - الجادرية</span>
                    </div>
                </div>

                <!-- بطاقة المؤهل العلمي واللغات (5 أعمدة) -->
                <div class="md:col-span-5 flex flex-col gap-5">
                    <div class="p-7 rounded-3xl bg-obsidian text-snow border border-snow/15 flex-1 flex flex-col justify-between">
                        <div>
                            <span class="text-xs font-mono opacity-60 block mb-2">EDUCATION • 2025</span>
                            <h3 class="font-heading font-bold text-xl sm:text-2xl mb-2">المؤهل العلمي</h3>
                            <p class="text-sm sm:text-base opacity-90 font-semibold">
                                بكالوريوس علوم الحاسبات وتكنولوجيا المعلومات
                            </p>
                            <p class="text-xs sm:text-sm opacity-70 mt-1">
                                خريج جامعة كركوك — دفعة 2025
                            </p>
                        </div>
                        <div class="mt-6 pt-4 border-t border-snow/15 flex items-center justify-between text-xs">
                            <span>التخصص: علوم الحاسبات وتكنولوجيا المعلومات</span>
                            <span class="font-bold">B.Sc. CSIT</span>
                        </div>
                    </div>

                    <div class="p-7 rounded-3xl border-2 border-current/15 flex items-center justify-between gap-4">
                        <div>
                            <span class="text-xs opacity-65 font-bold block">الكفاءة اللغوية</span>
                            <h4 class="font-heading font-bold text-lg mt-1">العربية (اللغة الأم)</h4>
                            <p class="text-sm opacity-80">الإنجليزية: مستوى متوسط متقدم (B1)</p>
                        </div>
                        <div class="w-14 h-14 rounded-2xl border-2 border-current flex items-center justify-center font-heading font-black text-xl shrink-0">
                            B1
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- القسم الثالث: ماذا يعمل بُراق؟ (تفاعلي مع تبديل التبويبات وصور مرافقة) -->
    <section id="what-i-do" class="py-20 md:py-24 cyber-grid">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-12">
                <span class="text-xs font-bold uppercase tracking-widest opacity-60 block mb-2">EXPERTISE & SERVICES</span>
                <h2 class="font-heading font-black text-3xl sm:text-4xl">ماذا يعمل بُراق؟</h2>
                <p class="text-sm sm:text-base theme-muted opacity-75 mt-3">
                    استكشف مجالات عملي الأساسية من خلال الأزرار التفاعلية أدناه:
                </p>
            </div>

            <!-- أزرار تصفية تفاعلية راقصة للتخصصات -->
            <div class="flex flex-wrap justify-center gap-3 mb-12">
                <button onclick="filterRole('all', this)" class="role-tab dance-btn-1 px-5 py-3 rounded-2xl bg-snow text-obsidian theme-btn-primary font-bold text-xs sm:text-sm transition-all">
                    جميع المجالات
                </button>
                <button onclick="filterRole('dev', this)" class="role-tab dance-btn-2 px-5 py-3 rounded-2xl border border-snow/20 bg-snow/5 theme-btn-secondary font-bold text-xs sm:text-sm transition-all">
                    البرمجة والذكاء الاصطناعي
                </button>
                <button onclick="filterRole('creative', this)" class="role-tab dance-btn-3 px-5 py-3 rounded-2xl border border-snow/20 bg-snow/5 theme-btn-secondary font-bold text-xs sm:text-sm transition-all">
                    التصميم وصناعة المحتوى
                </button>
                <button onclick="filterRole('business', this)" class="role-tab dance-btn-4 px-5 py-3 rounded-2xl border border-snow/20 bg-snow/5 theme-btn-secondary font-bold text-xs sm:text-sm transition-all">
                    العمل المؤسسي والفندقي
                </button>
            </div>

            <!-- بطاقات المجالات -->
            <div id="roles-grid" class="grid grid-cols-1 md:grid-cols-2 gap-6">
                
                <!-- بطاقة 1: الذكاء الاصطناعي والبرمجة -->
                <div data-category="dev" class="role-card p-7 rounded-3xl border border-snow/15 bg-snow/5 theme-card flex flex-col justify-between gap-6 transition-all">
                    <div class="space-y-3">
                        <div class="flex items-center justify-between">
                            <span class="text-xs font-mono px-3 py-1 rounded-full border border-current/25">AI & SOFTWARE</span>
                            <span class="text-xs opacity-60">منذ 2019</span>
                        </div>
                        <h3 class="font-heading font-bold text-2xl">تطوير المواقع والتطبيقات والذكاء الاصطناعي</h3>
                        <p class="text-sm sm:text-base theme-muted opacity-80 leading-relaxed">
                            برمجة وتطوير المواقع الإلكترونية وتطبيقات الويب التقدمية (PWA)، وبناء تطبيقات الهواتف الذكية لنظامي Android و iOS، مع دمج تقنيات الذكاء الاصطناعي لأتمتة الأعمال وتحسين الأداء.
                        </p>
                    </div>
                    <div class="flex flex-wrap gap-2 text-xs font-semibold">
                        <span class="px-3 py-1.5 rounded-xl border border-current/20">Web Development</span>
                        <span class="px-3 py-1.5 rounded-xl border border-current/20">Android & iOS</span>
                        <span class="px-3 py-1.5 rounded-xl border border-current/20">AI Integration</span>
                    </div>
                </div>

                <!-- بطاقة 2: التصميم الجرافيكي وإنتاج الفيديو -->
                <div data-category="creative" class="role-card p-7 rounded-3xl border border-snow/15 bg-snow/5 theme-card flex flex-col justify-between gap-6 transition-all">
                    <div class="space-y-3">
                        <div class="flex items-center justify-between">
                            <span class="text-xs font-mono px-3 py-1 rounded-full border border-current/25">CREATIVE STUDIO</span>
                            <span class="text-xs opacity-60">إبداع رقمي</span>
                        </div>
                        <h3 class="font-heading font-bold text-2xl">التصميم الجرافيكي وإنتاج الفيديوهات الرقمية</h3>
                        <p class="text-sm sm:text-base theme-muted opacity-80 leading-relaxed">
                            تصميم الهويات البصرية والمواد الإعلانية الاحترافية، وإنتاج وتحرير الفيديوهات الرقمية بأسلوب عصري جذاب يدعم الحضور الرقمي وصناعة المحتوى الهادف.
                        </p>
                    </div>
                    <div class="flex flex-wrap gap-2 text-xs font-semibold">
                        <span class="px-3 py-1.5 rounded-xl border border-current/20">Graphic Design</span>
                        <span class="px-3 py-1.5 rounded-xl border border-current/20">Video Production</span>
                        <span class="px-3 py-1.5 rounded-xl border border-current/20">Content Creation</span>
                    </div>
                </div>

                <!-- بطاقة 3: العمل المؤسسي والفندقي -->
                <div data-category="business" class="role-card p-7 rounded-3xl border border-snow/15 bg-snow/5 theme-card flex flex-col justify-between gap-6 transition-all">
                    <div class="space-y-3">
                        <div class="flex items-center justify-between">
                            <span class="text-xs font-mono px-3 py-1 rounded-full border border-current/25">OPERATIONS</span>
                            <span class="text-xs opacity-60">بغداد • كركوك • السليمانية</span>
                        </div>
                        <h3 class="font-heading font-bold text-2xl">العمل المؤسسي وإدارة بيئات الشركات والفنادق</h3>
                        <p class="text-sm sm:text-base theme-muted opacity-80 leading-relaxed">
                            خبرة ميدانية مكتسبة من العمل في فنادق وشركات رائدة في بغداد وكركوك والسليمانية، تشمل تنظيم سير العمل، التواصل الاحترافي مع العملاء، والتكيف مع مختلف البيئات المهنية.
                        </p>
                    </div>
                    <div class="flex flex-wrap gap-2 text-xs font-semibold">
                        <span class="px-3 py-1.5 rounded-xl border border-current/20">العمل المؤسسي</span>
                        <span class="px-3 py-1.5 rounded-xl border border-current/20">إدارة العمليات</span>
                        <span class="px-3 py-1.5 rounded-xl border border-current/20">التواصل المهني</span>
                    </div>
                </div>

                <!-- بطاقة 4: التحول الرقمي -->
                <div data-category="dev business" class="role-card p-7 rounded-3xl border border-snow/15 bg-snow/5 theme-card flex flex-col justify-between gap-6 transition-all">
                    <div class="space-y-3">
                        <div class="flex items-center justify-between">
                            <span class="text-xs font-mono px-3 py-1 rounded-full border border-current/25">DIGITAL TRANSFORMATION</span>
                            <span class="text-xs opacity-60">رؤية مستقبلية</span>
                        </div>
                        <h3 class="font-heading font-bold text-2xl">التحول الرقمي وبناء المشاريع التقنية</h3>
                        <p class="text-sm sm:text-base theme-muted opacity-80 leading-relaxed">
                            توظيف الخبرة الأكاديمية والعملية لمساعدة المشاريع والشركات على الانتقال من الأساليب التقليدية إلى الأنظمة الرقمية الحديثة ورفع كفاءة الإنتاجية.
                        </p>
                    </div>
                    <div class="flex flex-wrap gap-2 text-xs font-semibold">
                        <span class="px-3 py-1.5 rounded-xl border border-current/20">التحول الرقمي</span>
                        <span class="px-3 py-1.5 rounded-xl border border-current/20">تطوير المشاريع</span>
                        <span class="px-3 py-1.5 rounded-xl border border-current/20">استشارات تقنية</span>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- القسم الرابع: معرض الصور والعوالم التقنية (Visual Showcase) -->
    <section id="gallery-showcase" class="py-20 bg-snow text-obsidian theme-invert-section">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="mb-12">
                <span class="text-xs font-bold uppercase tracking-widest opacity-60 block mb-2">VISUAL WORLDS</span>
                <h2 class="font-heading font-black text-3xl sm:text-4xl">عوالمي التقنية والإبداعية</h2>
                <p class="text-sm sm:text-base opacity-75 mt-2">
                    لمحة بصرية عن المجالات التي أعمل بها وأشغف بتطويرها يومياً.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <!-- صورة 1: الذكاء الاصطناعي والبرمجة -->
                <div class="group rounded-3xl overflow-hidden border-2 border-current/15 relative h-80">
                    <img 
                        src="https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=800&q=80" 
                        onerror="this.src='https://placehold.co/600x800/09090B/FAFAFA?text=AI+SYSTEMS'"
                        alt="الذكاء الاصطناعي والبرمجة" 
                        class="w-full h-full object-cover duotone-img"
                    />
                    <div class="absolute inset-0 bg-gradient-to-t from-obsidian via-obsidian/30 to-transparent"></div>
                    <div class="absolute bottom-0 inset-x-0 p-6 text-snow">
                        <span class="text-[11px] font-mono opacity-75 block">01 / ARTIFICIAL INTELLIGENCE</span>
                        <h3 class="font-heading font-bold text-xl mt-1">الذكاء الاصطناعي والأنظمة الذكية</h3>
                    </div>
                </div>

                <!-- صورة 2: التصميم الجرافيكي وإنتاج الفيديو -->
                <div class="group rounded-3xl overflow-hidden border-2 border-current/15 relative h-80">
                    <img 
                        src="https://images.unsplash.com/photo-1574717024653-61fd2cf4d44d?auto=format&fit=crop&w=800&q=80" 
                        onerror="this.src='https://placehold.co/600x800/09090B/FAFAFA?text=VIDEO+DESIGN'"
                        alt="إنتاج الفيديو والتصميم الجرافيكي" 
                        class="w-full h-full object-cover duotone-img"
                    />
                    <div class="absolute inset-0 bg-gradient-to-t from-obsidian via-obsidian/30 to-transparent"></div>
                    <div class="absolute bottom-0 inset-x-0 p-6 text-snow">
                        <span class="text-[11px] font-mono opacity-75 block">02 / DIGITAL PRODUCTION</span>
                        <h3 class="font-heading font-bold text-xl mt-1">المونتاج والتصميم الجرافيكي</h3>
                    </div>
                </div>

                <!-- صورة 3: تطوير تطبيقات الموبايل والويب -->
                <div class="group rounded-3xl overflow-hidden border-2 border-current/15 relative h-80">
                    <img 
                        src="https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=800&q=80" 
                        onerror="this.src='https://placehold.co/600x800/09090B/FAFAFA?text=MOBILE+APPS'"
                        alt="تطبيقات الهواتف الذكية" 
                        class="w-full h-full object-cover duotone-img"
                    />
                    <div class="absolute inset-0 bg-gradient-to-t from-obsidian via-obsidian/30 to-transparent"></div>
                    <div class="absolute bottom-0 inset-x-0 p-6 text-snow">
                        <span class="text-[11px] font-mono opacity-75 block">03 / MOBILE & WEB</span>
                        <h3 class="font-heading font-bold text-xl mt-1">تطبيقات Android و iOS والويب</h3>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- القسم الخامس: مركز التواصل المباشر (Contact Hub) -->
    <section id="contact-hub" class="py-20 md:py-24 cyber-grid">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="rounded-3xl border-2 border-snow/20 bg-snow/5 theme-card p-8 sm:p-12 text-center space-y-8">
                <div class="inline-flex items-center justify-center w-16 h-16 rounded-2xl bg-snow text-obsidian theme-btn-primary mx-auto shadow-lg float-skull">
                    <svg class="w-9 h-9" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
                        <path d="M12 2a7 7 0 0 0-7 7c0 2.38 1.19 4.47 3 5.74V17a2 2 0 0 0 2 2h4a2 2 0 0 0 2-2v-2.26c1.81-1.27 3-3.36 3-5.74a7 7 0 0 0-7-7z"/>
                        <circle cx="9.2" cy="10.2" r="1.3" fill="currentColor"/>
                        <circle cx="14.8" cy="10.2" r="1.3" fill="currentColor"/>
                        <path d="M10 19v2m2-2v2m2-2v2"/>
                    </svg>
                </div>

                <div class="max-w-xl mx-auto space-y-3">
                    <h2 class="font-heading font-black text-3xl sm:text-4xl">تواصل مع بُراق جلال</h2>
                    <p class="text-sm sm:text-base theme-muted opacity-75">
                        سواء كان لديك مشروع برمجي، فكرة إبداعية، أو فرصة تعاون مهني، يسعدني تواصلك المباشر عبر القنوات التالية:
                    </p>
                </div>

                <!-- بطاقات التواصل الثلاث -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-5 text-right">
                    <!-- واتساب / هاتف -->
                    <div class="p-6 rounded-2xl border border-snow/15 bg-obsidian/60 theme-card flex flex-col justify-between gap-4">
                        <div>
                            <span class="text-xs opacity-60 block">الهاتف / واتساب أعمال</span>
                            <a href="tel:07807553915" dir="ltr" class="font-heading font-extrabold text-xl mt-1 inline-block hover:underline">
                                07807553915
                            </a>
                        </div>
                        <div class="flex gap-2">
                            <a href="https://wa.me/9647807553915" target="_blank" rel="noopener noreferrer" class="dance-btn-1 flex-1 py-2.5 px-3 rounded-xl bg-snow text-obsidian theme-btn-primary font-bold text-xs text-center">
                                واتساب مباشر
                            </a>
                            <button onclick="copyText('07807553915', 'تم نسخ الرقم: 07807553915')" class="py-2.5 px-3 rounded-xl border border-snow/20 theme-btn-secondary font-bold text-xs">
                                نسخ
                            </button>
                        </div>
                    </div>

                    <!-- البريد الإلكتروني -->
                    <div class="p-6 rounded-2xl border border-snow/15 bg-obsidian/60 theme-card flex flex-col justify-between gap-4">
                        <div class="overflow-hidden">
                            <span class="text-xs opacity-60 block">البريد الإلكتروني</span>
                            <a href="mailto:burakjalal4@gmail.com" dir="ltr" class="font-heading font-extrabold text-base sm:text-lg mt-1 block truncate hover:underline">
                                burakjalal4@gmail.com
                            </a>
                        </div>
                        <div class="flex gap-2">
                            <a href="mailto:burakjalal4@gmail.com" class="dance-btn-2 flex-1 py-2.5 px-3 rounded-xl bg-snow text-obsidian theme-btn-primary font-bold text-xs text-center">
                                إرسال إيميل
                            </a>
                            <button onclick="copyText('burakjalal4@gmail.com', 'تم نسخ البريد الإلكتروني')" class="py-2.5 px-3 rounded-xl border border-snow/20 theme-btn-secondary font-bold text-xs">
                                نسخ
                            </button>
                        </div>
                    </div>

                    <!-- إنستغرام @99csit -->
                    <div class="p-6 rounded-2xl border border-snow/15 bg-obsidian/60 theme-card flex flex-col justify-between gap-4">
                        <div>
                            <span class="text-xs opacity-60 block">إنستغرام الرسمي</span>
                            <a href="https://instagram.com/99csit" target="_blank" rel="noopener noreferrer" dir="ltr" class="font-heading font-extrabold text-xl mt-1 inline-block hover:underline">
                                @99csit
                            </a>
                        </div>
                        <div class="flex gap-2">
                            <a href="https://instagram.com/99csit" target="_blank" rel="noopener noreferrer" class="dance-btn-3 flex-1 py-2.5 px-3 rounded-xl bg-snow text-obsidian theme-btn-primary font-bold text-xs text-center">
                                فتح الحساب
                            </a>
                            <button onclick="copyText('99csit', 'تم نسخ معرف الإنستغرام: 99csit')" class="py-2.5 px-3 rounded-xl border border-snow/20 theme-btn-secondary font-bold text-xs">
                                نسخ
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- تذييل الصفحة -->
    <footer class="border-t border-snow/10 py-8 px-4 text-center text-xs opacity-70">
        <div class="max-w-6xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-4">
            <p>© 2026 بُراق جلال محمد — جميع الحقوق محفوظة.</p>
            <div class="flex items-center gap-4 font-semibold">
                <a href="https://instagram.com/99csit" target="_blank" rel="noopener noreferrer" class="hover:underline">@99csit</a>
                <span>•</span>
                <span>شمال العراق (السليمانية)</span>
            </div>
        </div>
    </footer>

    <!-- السكربت التفاعلي -->
    <script>
        // 1. تبديل الوضع الليلي والنهاري (Dark / Light Mode)
        const themeToggle = document.getElementById('theme-toggle');
        const sunIcon = document.getElementById('sun-icon');
        const moonIcon = document.getElementById('moon-icon');
        const themeLabel = document.getElementById('theme-label');
        const htmlEl = document.documentElement;

        function applyTheme(isLight) {
            if (isLight) {
                htmlEl.classList.add('light-theme');
                sunIcon.classList.add('hidden');
                moonIcon.classList.remove('hidden');
                themeLabel.textContent = 'وضع ليلي';
            } else {
                htmlEl.classList.remove('light-theme');
                sunIcon.classList.remove('hidden');
                moonIcon.classList.add('hidden');
                themeLabel.textContent = 'وضع نهاري';
            }
        }

        if (localStorage.getItem('burak_theme_v2') === 'light') {
            applyTheme(true);
        }

        themeToggle.addEventListener('click', () => {
            const nextIsLight = !htmlEl.classList.contains('light-theme');
            applyTheme(nextIsLight);
            localStorage.setItem('burak_theme_v2', nextIsLight ? 'light' : 'dark');
            showToast(nextIsLight ? 'تم التبديل إلى الوضع النهاري' : 'تم التبديل إلى الوضع الليلي');
        });

        // 2. قائمة الهاتف
        const mobileBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');

        mobileBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });

        mobileMenu.querySelectorAll('a').forEach(a => {
            a.addEventListener('click', () => mobileMenu.classList.add('hidden'));
        });

        // 3. تصفية بطاقات "ماذا يعمل بُراق؟"
        function filterRole(category, btn) {
            document.querySelectorAll('.role-tab').forEach(tab => {
                tab.classList.remove('bg-snow', 'text-obsidian', 'theme-btn-primary');
                tab.classList.add('border', 'border-snow/20', 'bg-snow/5', 'theme-btn-secondary');
            });

            btn.classList.remove('border', 'border-snow/20', 'bg-snow/5', 'theme-btn-secondary');
            btn.classList.add('bg-snow', 'text-obsidian', 'theme-btn-primary');

            document.querySelectorAll('.role-card').forEach(card => {
                const cats = card.getAttribute('data-category');
                if (category === 'all' || cats.includes(category)) {
                    card.classList.remove('hidden');
                } else {
                    card.classList.add('hidden');
                }
            });
        }

        // 4. نسخ النصوص وإظهار الإشعار
        let toastTimer;
        function copyText(text, msg) {
            try {
                const input = document.createElement('textarea');
                input.value = text;
                input.style.position = 'fixed';
                input.style.opacity = '0';
                document.body.appendChild(input);
                input.select();
                document.execCommand('copy');
                document.body.removeChild(input);
                showToast(msg);
            } catch (e) {
                showToast('يرجى النسخ يدوياً');
            }
        }

        function showToast(msg) {
            const toast = document.getElementById('toast');
            document.getElementById('toast-message').textContent = msg;
            toast.classList.remove('hidden');
            toast.classList.add('flex');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toast.classList.add('hidden');
                toast.classList.remove('flex');
            }, 2800);
        }
    </script>
</body>
</html>
