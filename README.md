# afdal.doctor
`html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <!-- وسوم السيو الأساسية للظهور في محركات البحث -->
    <title>طبيبك | الدليل الطبي الشامل للأطباء والعيادات ومواعيد الحجز</title>
    <meta name="description" content="ابحث عن أفضل الأطباء في جميع التخصصات الطبية (باطنة، عظام، علاج طبيعي، أسنان، أطفال، جلدية، عيون، قلب). تعرف على المؤهلات العلمية، عناوين العيادات، أيام ومواعيد العمل، وأرقام الحجز المباشر.">
    <meta name="keywords" content="دليل الأطباء, حجز عيادات, أرقام أطباء, مواعيد العيادات, دكتور باطنة, دكتور عظام, دكتور أسنان, دكتور أطفال, علاج طبيعي, طبيبك">
    <meta name="robots" content="index, follow">
    <meta property="og:title" content="طبيبك | الدليل الطبي الشامل للأطباء والعيادات">
    <meta property="og:description" content="دليلك المنظم للوصول إلى الأطباء في كافة التخصصات بمؤهلاتهم وعناوينهم وأرقام الحجز المباشر.">
    <meta property="og:type" content="website">

    <!-- خطوط جوجل العربية الحديثة -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;500;600;700;800&family=Tajawal:wght@400;500;700&display=swap" rel="stylesheet">

    <!-- مكتبة Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- أيقونات Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Cairo', 'Tajawal', 'sans-serif'],
                    },
                    colors: {
                        teal: {
                            50: '#f0fdfa',
                            100: '#ccfbf1',
                            200: '#99f6e4',
                            500: '#14b8a6',
                            600: '#0d9488',
                            700: '#0f766e',
                            800: '#115e59',
                            900: '#134e4a',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        body {
            font-family: 'Cairo', 'Tajawal', sans-serif;
            background-color: #f8fafc;
            color: #0f172a;
        }
        /* إخفاء شريط التمرير الأفقي لأزرار التخصصات مع إبقاء التمرير سلساً */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
        .modal-backdrop {
            background-color: rgba(15, 23, 42, 0.65);
            backdrop-filter: blur(4px);
        }
    </style>
</head>
<body class="min-h-screen flex flex-col antialiased selection:bg-teal-100 selection:text-teal-900">

    <!-- الشريط العلوي الثابت (Header) -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 sm:h-20 flex items-center justify-between gap-3">
            <!-- الشعار واسم التطبيق -->
            <a href="#" onclick="resetAllFilters(); return false;" class="flex items-center gap-3 group focus:outline-none">
                <div class="w-10 h-10 sm:w-12 sm:h-12 rounded-2xl bg-gradient-to-br from-teal-600 to-teal-800 text-white flex items-center justify-center shadow-md group-hover:scale-105 transition-transform">
                    <i class="fa-solid fa-stethoscope text-xl sm:text-2xl"></i>
                </div>
                <div>
                    <span class="text-xl sm:text-2xl font-extrabold text-slate-900 tracking-tight block leading-none">
