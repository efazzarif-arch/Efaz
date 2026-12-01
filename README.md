# Efaz 
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Profile | Rajshahi Cantonment Public School and College</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com<img width="3307" height="2480" alt="940894642_1830389284666070_746840275885042020_n" src="https://github.com/user-attachments/assets/bdfd3557-ffd7-4ca4-a75c-e4ed2837c223" />
"></script>
    <!-- Google Fonts: Inter & Plus Jakarta Sans -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet">
    <!-- Font Awesome for clean icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Plus Jakarta Sans', 'sans-serif'],
                    },
                    colors: {
                        slate: {
                            850: '#151e2e',
                            900: '#0f172a',
                            950: '#080d17',
                        },
                        amber: {
                            450: '#f59e0b',
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-slate-950 text-slate-200 font-sans antialiased selection:bg-amber-500/30 selection:text-amber-200 overflow-x-hidden">

    <!-- Ambient Background Glows matching the sunset-horizon & ocean mood -->
    <div class="fixed inset-0 pointer-events-none overflow-hidden -z-10">
        <div class="absolute -top-40 -right-40 w-96 h-96 bg-amber-500/10 rounded-full blur-3xl"></div>
        <div class="absolute top-1/3 -left-40 w-[30rem] h-[30rem] bg-sky-500/10 rounded-full blur-3xl"></div>
        <div class="absolute bottom-0 right-1/4 w-96 h-96 bg-indigo-500/10 rounded-full blur-3xl"></div>
    </div>

    <!-- Navigation Header -->
    <header class="sticky top-0 z-40 backdrop-blur-md bg-slate-950/75 border-b border-slate-800/80">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <a href="#" class="flex items-center gap-3 group">
                <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-amber-400 to-orange-600 flex items-center justify-center text-slate-950 font-display font-extrabold text-sm shadow-lg shadow-amber-500/20 group-hover:scale-105 transition-transform">
                    38
                </div>
                <div>
                    <span class="font-display font-bold text-white tracking-tight block leading-none" id="nav-name">Student Portfolio</span>
                    <span class="text-[11px] text-slate-400 font-medium tracking-wider uppercase">RCPSC • Roll 38</span>
                </div>
            </a>

            <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-300">
                <a href="#about" class="hover:text-amber-400 transition-colors">About Me</a>
                <a href="#journey" class="hover:text-amber-400 transition-colors">Academic Journey</a>
                <a href="#college-life" class="hover:text-amber-400 transition-colors">Why I Love RCPSC</a>
            </nav>

            <button onclick="openEditModal()" class="inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-slate-800/90 hover:bg-slate-700 text-amber-300 border border-slate-700/80 text-xs sm:text-sm font-medium transition-all shadow-sm hover:shadow cursor-pointer">
                <i class="fa-solid fa-pen-to-square"></i>
                <span>Customize Profile</span>
            </button>
        </div>
    </header>

    <!-- Main Content -->
    <main class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-10 sm:py-16 space-y-24">

        <!-- Hero Section -->
        <section id="about" class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-center">
            <!-- Left Column: Intro & Quick Badges -->
            <div class="lg:col-span-7 space-y-6 order-2 lg:order-1">
                <div class="inline-flex items-center gap-2.5 px-3.5 py-1.5 rounded-full bg-amber-500/10 border border-amber-500/25 text-amber-300 text-xs font-semibold tracking-wide">
                    <span class="w-2 h-2 rounded-full bg-amber-400 animate-pulse"></span>
                    <span>Rajshahi Cantonment Public School and College</span>
                </div>

                <h1 class="font-display text-4xl sm:text-5xl lg:text-6xl font-extrabold text-white tracking-tight leading-[1.12]">
                    Chasing Horizons &amp; <span class="text-transparent bg-clip-text bg-gradient-to-r from-amber-300 via-orange-300 to-sky-300">Academic Excellence.</span>
                </h1>

                <p id="hero-bio" class="text-slate-300 text-base sm:text-lg leading-relaxed max-w-2xl">
                    Hi! I'm a proud student at <strong class="text-white font-semibold">Rajshahi Cantonment Public School and College</strong> (Roll <strong class="text-amber-300 font-semibold">#38</strong>) and an alumnus of the historic <strong class="text-white font-semibold">Cumilla Zilla School</strong>. Whether exploring open horizons on two wheels or striving for growth on campus, I value discipline, curiosity, and lifelong brotherhood.
                </p>

                <!-- Key Identity Pills -->
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-3.5 pt-2">
                    <div class="p-4 rounded-2xl bg-slate-900/90 border border-slate-800/90 hover:border-amber-500/40 transition-colors">
                        <div class="text-xs text-slate-400 uppercase tracking-wider font-semibold mb-1">College Roll</div>
                        <div class="font-display text-2xl font-extrabold text-amber-400">#38</div>
                        <div class="text-xs text-slate-400 mt-0.5">Active Scholar</div>
                    </div>

                    <div class="p-4 rounded-2xl bg-slate-900/90 border border-slate-800/90 hover:border-sky-500/40 transition-colors">
                        <div class="text-xs text-slate-400 uppercase tracking-wider font-semibold mb-1">Current Institution</div>
                        <div class="font-display text-sm font-bold text-white leading-snug">Rajshahi Cantonment Public School and College</div>
                    </div>

                    <div class="p-4 rounded-2xl bg-slate-900/90 border border-slate-800/90 hover:border-emerald-500/40 transition-colors">
                        <div class="text-xs text-slate-400 uppercase tracking-wider font-semibold mb-1">Alma Mater</div>
                        <div class="font-display text-sm font-bold text-white leading-snug">Cumilla Zilla School</div>
                    </div>
                </div>

                <div class="flex flex-wrap items-center gap-4 pt-2">
                    <a href="#college-life" class="px-6 py-3.5 rounded-xl bg-gradient-to-r from-amber-500 to-orange-500 hover:from-amber-400 hover:to-orange-400 text-slate-950 font-semibold text-sm shadow-lg shadow-amber-500/20 transition-all hover:-translate-y-0.5">
                        Explore My College Life
                    </a>
                    <a href="#journey" class="px-6 py-3.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-slate-200 border border-slate-700/80 font-medium text-sm transition-all">
                        My Academic Journey
                    </a>
                </div>
            </div>

            <!-- Right Column: Featured Photo Card -->
            <div class="lg:col-span-5 order-1 lg:order-2">
                <div class="relative group mx-auto max-w-md lg:max-w-none">
                    <!-- Decorative Frame Glow -->
                    <div class="absolute -inset-1.5 rounded-3xl bg-gradient-to-tr from-amber-500/30 via-sky-400/20 to-slate-700/30 blur-md opacity-80 group-hover:opacity-100 transition duration-500"></div>
                    
                    <div class="relative rounded-3xl overflow-hidden bg-slate-900 border border-slate-700/70 shadow-2xl">
                        <!-- Uploaded User Photo -->
                        <div class="aspect-[4/3] sm:aspect-[4/3] lg:aspect-[4/4] w-full overflow-hidden bg-slate-800 relative">
                            <img 
                                id="profile-photo"
                                src="934021024_1682154973561228_6704079344342857271_n.jpg" 
                                alt="Silhouetted rider in a black helmet by calm water at dusk"
                                class="w-full h-full object-cover object-center group-hover:scale-105 transition-transform duration-700 ease-out"
                                onerror="handleImageFallback(this)"
                            >
                            <!-- Quick Photo Change Trigger -->
                            <button onclick="openEditModal()" title="Swap Photo" class="absolute top-3.5 right-3.5 px-3 py-1.5 rounded-full bg-slate-950/75 hover:bg-slate-900 text-slate-200 hover:text-amber-300 border border-slate-700/80 backdrop-blur-md text-xs font-medium flex items-center gap-1.5 transition-all cursor-pointer shadow-lg">
                                <i class="fa-solid fa-camera text-amber-400"></i>
                                <span>Change Photo</span>
                            </button>
                        </div>

                        <!-- Subtle Bottom Overlay Info Bar -->
                        <div class="p-4 sm:p-5 bg-gradient-to-t from-slate-950 via-slate-900/95 to-slate-900/80 border-t border-slate-800/80 flex items-center justify-between">
                            <div>
                                <p class="text-xs text-amber-400 font-semibold uppercase tracking-wider">Dusk &amp; Horizon</p>
                                <p class="text-sm font-medium text-white" id="photo-caption">Roll 38 • Rajshahi Cantonment Public School and College</p>
                            </div>
                            <span class="w-10 h-10 rounded-full bg-slate-800/90 border border-slate-700 flex items-center justify-center text-amber-400">
                                <i class="fa-solid fa-helmet-safety"></i>
                            </span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Academic Journey Timeline Section -->
        <section id="journey" class="space-y-8">
            <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 border-b border-slate-800/80 pb-5">
                <div>
                    <span class="text-xs font-bold uppercase tracking-widest text-sky-400">Educational Path</span>
                    <h2 class="font-display text-2xl sm:text-3xl font-bold text-white mt-1">From Cumilla to Rajshahi</h2>
                </div>
                <p class="text-sm text-slate-400 max-w-md">
                    Two prestigious institutions shaping my values, character, and academic ambitions.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <!-- Previous School: Cumilla Zilla School -->
                <div class="group p-6 sm:p-8 rounded-3xl bg-slate-900/75 border border-slate-800 hover:border-sky-500/40 transition-all duration-300 relative overflow-hidden">
                    <div class="absolute top-0 right-0 p-6 opacity-5 group-hover:opacity-10 transition-opacity">
                        <i class="fa-solid fa-school text-7xl text-sky-400"></i>
                    </div>
                    <div class="flex items-center gap-3 mb-4">
                        <span class="px-3 py-1 rounded-full bg-sky-500/15 text-sky-300 border border-sky-500/25 text-xs font-semibold">
                            School Alma Mater
                        </span>
                        <span class="text-xs text-slate-400 font-medium">Foundation Years</span>
                    </div>
                    <h3 class="font-display text-xl sm:text-2xl font-bold text-white mb-2">
                        Cumilla Zilla School
                    </h3>
                    <p class="text-slate-300 text-sm sm:text-base leading-relaxed mb-5">
                        One of the oldest and most renowned educational institutions in Bangladesh. My years at Cumilla Zilla School built my core academic foundation, camaraderie, and pride in heritage.
                    </p>
                    <div class="flex flex-wrap gap-2 text-xs text-slate-400">
                        <span class="px-3 py-1.5 rounded-lg bg-slate-950/70 border border-slate-800"><i class="fa-solid fa-landmark text-sky-400 mr-1.5"></i>Historic Legacy</span>
                        <span class="px-3 py-1.5 rounded-lg bg-slate-950/70 border border-slate-800"><i class="fa-solid fa-users text-sky-400 mr-1.5"></i>Brotherhood</span>
                    </div>
                </div>

                <!-- Current College: Rajshahi Cantonment Public School and College -->
                <div class="group p-6 sm:p-8 rounded-3xl bg-gradient-to-br from-slate-900 to-slate-900/80 border border-amber-500/30 hover:border-amber-400/60 transition-all duration-300 relative overflow-hidden shadow-lg shadow-amber-500/5">
                    <div class="absolute top-0 right-0 p-6 opacity-5 group-hover:opacity-10 transition-opacity">
                        <i class="fa-solid fa-graduation-cap text-7xl text-amber-400"></i>
                    </div>
                    <div class="flex items-center gap-3 mb-4">
                        <span class="px-3 py-1 rounded-full bg-amber-500/15 text-amber-300 border border-amber-500/30 text-xs font-semibold">
                            Current Institution • Roll 38
                        </span>
                        <span class="text-xs text-emerald-400 font-medium flex items-center gap-1.5">
                            <span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span>Present
                        </span>
                    </div>
                    <h3 class="font-display text-xl sm:text-2xl font-bold text-white mb-2">
                        Rajshahi Cantonment Public School and College
                    </h3>
                    <p class="text-slate-300 text-sm sm:text-base leading-relaxed mb-5">
                        Continuing my higher secondary journey in Rajshahi, the City of Education. Recognized under Roll <strong class="text-amber-300">38</strong>, embracing strict discipline, modern learning, and inspiring mentorship.
                    </p>
                    <div class="flex flex-wrap gap-2 text-xs text-slate-300">
                        <span class="px-3 py-1.5 rounded-lg bg-slate-950/70 border border-slate-800"><i class="fa-solid fa-id-badge text-amber-400 mr-1.5"></i>Roll No: 38</span>
                        <span class="px-3 py-1.5 rounded-lg bg-slate-950/70 border border-slate-800"><i class="fa-solid fa-shield-halved text-amber-400 mr-1.5"></i>Cantonment Discipline</span>
                    </div>
                </div>
            </div>
        </section>

        <!-- What I Love About My College Section -->
        <section id="college-life" class="space-y-8">
            <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 border-b border-slate-800/80 pb-5">
                <div>
                    <span class="text-xs font-bold uppercase tracking-widest text-amber-400">Campus Highlights</span>
                    <h2 class="font-display text-2xl sm:text-3xl font-bold text-white mt-1">What I Love About My College</h2>
                    <p class="text-sm text-slate-400 mt-1">Rajshahi Cantonment Public School and College — why every day on campus feels special.</p>
                </div>
                <button onclick="openAddHighlightModal()" class="self-start sm:self-auto inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-amber-500/15 hover:bg-amber-500/25 text-amber-300 border border-amber-500/30 text-sm font-medium transition-all cursor-pointer">
                    <i class="fa-solid fa-plus"></i>
                    <span>Add What You Love</span>
                </button>
            </div>

            <!-- Interactive Cards Grid -->
            <div id="highlights-grid" class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <!-- Cards rendered dynamically by JS with initial curated RCPC highlights -->
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-800/80 bg-slate-950/90 mt-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-sm text-slate-400">
            <div class="flex items-center gap-2.5">
                <span class="px-2.5 py-1 rounded-lg bg-slate-900 border border-slate-800 text-amber-400 font-display font-bold text-xs">Roll 38</span>
                <span>Rajshahi Cantonment Public School and College</span>
            </div>
            <p class="text-xs text-slate-500">
                Proud Alumnus of Cumilla Zilla School • Crafted with pride
            </p>
        </div>
    </footer>

    <!-- Modal: Customize Profile Details -->
    <div id="edit-profile-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-950/80 backdrop-blur-sm">
        <div class="bg-slate-900 border border-slate-700/80 rounded-3xl max-w-lg w-full p-6 sm:p-7 shadow-2xl space-y-5">
            <div class="flex items-center justify-between border-b border-slate-800 pb-4">
                <h3 class="font-display text-lg font-bold text-white">Customize Your Profile</h3>
                <button onclick="closeEditModal()" class="w-8 h-8 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-400 hover:text-white flex items-center justify-center transition-colors cursor-pointer">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <form id="profile-form" class="space-y-4">
                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1.5">Update Profile Photo (Optional)</label>
                    <input type="file" id="input-photo" accept="image/*" class="w-full text-xs text-slate-300 file:mr-3 file:py-2 file:px-4 file:rounded-xl file:border-0 file:text-xs file:font-semibold file:bg-amber-500/15 file:text-amber-300 hover:file:bg-amber-500/25 bg-slate-950 border border-slate-800 rounded-xl p-1.5 cursor-pointer">
                </div>

                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1.5">Your Name or Nickname</label>
                    <input type="text" id="input-name" placeholder="e.g., Tanvir Ahmed" class="w-full px-4 py-2.5 rounded-xl bg-slate-950 border border-slate-800 focus:border-amber-500 focus:outline-none text-white text-sm">
                </div>

                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1.5">About Me / Bio</label>
                    <textarea id="input-bio" rows="4" class="w-full px-4 py-2.5 rounded-xl bg-slate-950 border border-slate-800 focus:border-amber-500 focus:outline-none text-white text-sm leading-relaxed"></textarea>
                </div>

                <div class="flex items-center justify-end gap-3 pt-2">
                    <button type="button" onclick="closeEditModal()" class="px-4 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300 text-sm font-medium transition-colors cursor-pointer">
                        Cancel
                    </button>
                    <button type="submit" class="px-5 py-2.5 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-950 font-semibold text-sm transition-colors cursor-pointer">
                        Save Changes
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- Modal: Add New College Favorite -->
    <div id="add-highlight-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-950/80 backdrop-blur-sm">
        <div class="bg-slate-900 border border-slate-700/80 rounded-3xl max-w-lg w-full p-6 sm:p-7 shadow-2xl space-y-5">
            <div class="flex items-center justify-between border-b border-slate-800 pb-4">
                <h3 class="font-display text-lg font-bold text-white">Add a College Favorite</h3>
                <button onclick="closeAddHighlightModal()" class="w-8 h-8 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-400 hover:text-white flex items-center justify-center transition-colors cursor-pointer">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <form id="highlight-form" class="space-y-4">
                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1.5">Title</label>
                    <input type="text" id="highlight-title" required placeholder="e.g., Morning Assembly & Campus Greenery" class="w-full px-4 py-2.5 rounded-xl bg-slate-950 border border-slate-800 focus:border-amber-500 focus:outline-none text-white text-sm">
                </div>

                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1.5">Why I Love It</label>
                    <textarea id="highlight-desc" required rows="3" placeholder="Share what makes this part of Rajshahi Cantonment Public School and College memorable..." class="w-full px-4 py-2.5 rounded-xl bg-slate-950 border border-slate-800 focus:border-amber-500 focus:outline-none text-white text-sm leading-relaxed"></textarea>
                </div>

                <div>
                    <label class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1.5">Icon Style</label>
                    <select id="highlight-icon" class="w-full px-4 py-2.5 rounded-xl bg-slate-950 border border-slate-800 focus:border-amber-500 focus:outline-none text-white text-sm">
                        <option value="fa-trophy">Achievement &amp; Sports</option>
                        <option value="fa-book-open">Academics &amp; Library</option>
                        <option value="fa-user-group">Friends &amp; Classmates</option>
                        <option value="fa-tree">Green Campus &amp; Environment</option>
                        <option value="fa-star">Special Campus Memory</option>
                    </select>
                </div>

                <div class="flex items-center justify-end gap-3 pt-2">
                    <button type="button" onclick="closeAddHighlightModal()" class="px-4 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300 text-sm font-medium transition-colors cursor-pointer">
                        Cancel
                    </button>
                    <button type="submit" class="px-5 py-2.5 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-950 font-semibold text-sm transition-colors cursor-pointer">
                        Add Card
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- Interactive Logic -->
    <script>
        // Default curated list of things loved about Rajshahi Cantonment Public School and College
        const defaultHighlights = [
            {
                id: 1,
                title: "Disciplined & Inspiring Environment",
                description: "The calm, clean, and well-organized cantonment atmosphere creates a focused mindset where punctuality, respect, and personal growth come naturally every single day.",
                icon: "fa-shield-halved",
                accent: "amber",
                likes: 12,
                liked: false
            },
            {
                id: 2,
                title: "Supportive & Dedicated Teachers",
                description: "Our teachers at Rajshahi Cantonment Public School and College go beyond textbooks—guiding us with patience, clarity, and encouragement to aim higher in both board exams and life.",
                icon: "fa-chalkboard-user",
                accent: "sky",
                likes: 18,
                liked: false
            },
            {
                id: 3,
                title: "Vibrant Campus & Co-Curricular Spirit",
                description: "From science fairs, debates, and cultural programs to annual sports on the lush green field, there is always energy and opportunity to showcase creativity.",
                icon: "fa-trophy",
                accent: "emerald",
                likes: 15,
                liked: false
            },
            {
                id: 4,
                title: "Lifelong Brotherhood & Classmates",
                description: "Sharing laughs between classes, helping each other with tough subjects, and building friendships that make Roll 38 feel part of an unforgettable batch.",
                icon: "fa-user-group",
                accent: "orange",
                likes: 21,
                liked: false
            }
        ];

        // Load state from localStorage safely
        let highlights = [];
        try {
            const saved = localStorage.getItem('rcpc_roll38_highlights');
            highlights = saved ? JSON.parse(saved) : [...defaultHighlights];
        } catch (e) {
            highlights = [...defaultHighlights];
        }

        function saveHighlights() {
            try {
                localStorage.setItem('rcpc_roll38_highlights', JSON.stringify(highlights));
            } catch (e) {
                // Ignore storage quota errors in restricted frames
            }
        }

        // Render all "What I Love About My College" cards
        function renderHighlights() {
            const grid = document.getElementById('highlights-grid');
            grid.innerHTML = '';

            highlights.forEach((item) => {
                const card = document.createElement('article');
                card.className = "group p-6 sm:p-7 rounded-3xl bg-slate-900/80 border border-slate-800/90 hover:border-amber-500/40 transition-all duration-300 flex flex-col justify-between shadow-sm hover:shadow-xl hover:-translate-y-1";

                card.innerHTML = `
                    <div>
                        <div class="flex items-start justify-between gap-4 mb-4">
                            <div class="w-12 h-12 rounded-2xl bg-amber-500/10 border border-amber-500/25 flex items-center justify-center text-amber-400 text-lg group-hover:scale-110 transition-transform">
                                <i class="fa-solid ${item.icon || 'fa-star'}"></i>
                            </div>
                            <div class="flex items-center gap-2">
                                <button onclick="toggleLike(${item.id})" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-semibold border transition-all cursor-pointer ${
                                    item.liked 
                                    ? 'bg-rose-500/15 border-rose-500/30 text-rose-400' 
                                    : 'bg-slate-950/70 border-slate-800 text-slate-400 hover:text-rose-400 hover:border-rose-500/30'
                                }" title="Appreciate this highlight">
                                    <i class="fa-${item.liked ? 'solid' : 'regular'} fa-heart"></i>
                                    <span>${item.likes}</span>
                                </button>
                                <button onclick="deleteHighlight(${item.id})" class="w-8 h-8 rounded-full bg-slate-950/70 border border-slate-800 text-slate-500 hover:text-rose-400 hover:border-rose-500/30 flex items-center justify-center text-xs transition-all cursor-pointer" title="Remove card">
                                    <i class="fa-solid fa-trash-can"></i>
                                </button>
                            </div>
                        </div>

                        <h3 class="font-display text-lg sm:text-xl font-bold text-white mb-2.5 group-hover:text-amber-300 transition-colors">
                            ${escapeHTML(item.title)}
                        </h3>
                        <p class="text-slate-300 text-sm sm:text-base leading-relaxed">
                            ${escapeHTML(item.description)}
                        </p>
                    </div>

                    <div class="mt-6 pt-4 border-t border-slate-800/70 flex items-center justify-between text-xs text-slate-500">
                        <span>RCPSC Campus Highlight</span>
                        <span class="text-amber-400/80 font-medium">Roll 38</span>
                    </div>
                `;
                grid.appendChild(card);
            });
        }

        function toggleLike(id) {
            highlights = highlights.map(item => {
                if (item.id === id) {
                    const liked = !item.liked;
                    return {
                        ...item,
                        liked,
                        likes: liked ? item.likes + 1 : item.likes - 1
                    };
                }
                return item;
            });
            saveHighlights();
            renderHighlights();
        }

        function deleteHighlight(id) {
            highlights = highlights.filter(item => item.id !== id);
            saveHighlights();
            renderHighlights();
        }

        // Stylized dusk-waterside rider SVG fallback if local file path is unavailable in sandboxed preview
        function handleImageFallback(imgEl) {
            imgEl.onerror = null;
            const svgFallback = `
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 800">
                    <defs>
                        <linearGradient id="sky" x1="0%" y1="0%" x2="100%" y2="100%">
                            <stop offset="0%" stop-color="#cbd5e1"/>
                            <stop offset="65%" stop-color="#e2e8f0"/>
                            <stop offset="100%" stop-color="#fed7aa"/>
                        </linearGradient>
                        <linearGradient id="sea" x1="0%" y1="0%" x2="0%" y2="100%">
                            <stop offset="0%" stop-color="#94a3b8"/>
                            <stop offset="50%" stop-color="#475569"/>
                            <stop offset="100%" stop-color="#1e293b"/>
                        </linearGradient>
                    </defs>
                    <rect width="800" height="460" fill="url(#sky)"/>
                    <polygon points="0,460 800,320 800,800 0,800" fill="url(#sea)"/>
                    <line x1="0" y1="460" x2="800" y2="320" stroke="#f8fafc" stroke-width="2" opacity="0.6"/>
                    <g fill="#090d16">
                        <path d="M210,800 L185,430 Q180,350 250,335 L360,340 Q415,360 420,440 L455,800 Z"/>
                        <ellipse cx="305" cy="235" rx="95" ry="105"/>
                        <path d="M225,180 Q310,115 395,195 L408,265 Q330,285 245,260 Z" fill="#1e293b"/>
                        <path d="M315,195 Q375,195 398,225 L395,268 Q340,262 315,245 Z" fill="#fef3c7" opacity="0.55"/>
                    </g>
                    <text x="400" y="755" text-anchor="middle" fill="#fbbf24" font-family="sans-serif" font-weight="700" font-size="16" letter-spacing="2">ROLL 38 • RAJSHAHI CANTONMENT PUBLIC SCHOOL AND COLLEGE</text>
                </svg>`;
            imgEl.src = 'data:image/svg+xml;charset=UTF-8,' + encodeURIComponent(svgFallback.trim());
        }

        // Prevent XSS when rendering user-added text
        function escapeHTML(str) {
            const div = document.createElement('div');
            div.textContent = str;
            return div.innerHTML;
        }

        // Profile Customization Modal Handlers
        const editModal = document.getElementById('edit-profile-modal');
        const addModal = document.getElementById('add-highlight-modal');

        function openEditModal() {
            document.getElementById('input-name').value = localStorage.getItem('rcpc_roll38_name') || '';
            document.getElementById('input-bio').value = document.getElementById('hero-bio').innerText.trim();
            editModal.classList.remove('hidden');
            editModal.classList.add('flex');
        }

        function closeEditModal() {
            editModal.classList.add('hidden');
            editModal.classList.remove('flex');
        }

        document.getElementById('profile-form').addEventListener('submit', function(e) {
            e.preventDefault();
            const newName = document.getElementById('input-name').value.trim();
            const newBio = document.getElementById('input-bio').value.trim();
            const photoInput = document.getElementById('input-photo');

            if (photoInput.files && photoInput.files[0]) {
                const reader = new FileReader();
                reader.onload = function(evt) {
                    const dataUrl = evt.target.result;
                    document.getElementById('profile-photo').src = dataUrl;
                    try { localStorage.setItem('rcpc_roll38_photo', dataUrl); } catch (err) {}
                };
                reader.readAsDataURL(photoInput.files[0]);
            }

            if (newName) {
                document.getElementById('nav-name').textContent = newName;
                document.getElementById('photo-caption').textContent = `${newName} • Roll 38 • RCPSC`;
                try { localStorage.setItem('rcpc_roll38_name', newName); } catch (err) {}
            }
            if (newBio) {
                document.getElementById('hero-bio').textContent = newBio;
                try { localStorage.setItem('rcpc_roll38_bio', newBio); } catch (err) {}
            }
            closeEditModal();
        });

        // Add College Favorite Modal Handlers
        function openAddHighlightModal() {
            document.getElementById('highlight-form').reset();
            addModal.classList.remove('hidden');
            addModal.classList.add('flex');
        }

        function closeAddHighlightModal() {
            addModal.classList.add('hidden');
            addModal.classList.remove('flex');
        }

        document.getElementById('highlight-form').addEventListener('submit', function(e) {
            e.preventDefault();
            const title = document.getElementById('highlight-title').value.trim();
            const description = document.getElementById('highlight-desc').value.trim();
            const icon = document.getElementById('highlight-icon').value;

            if (title && description) {
                highlights.unshift({
                    id: Date.now(),
                    title,
                    description,
                    icon,
                    likes: 1,
                    liked: true
                });
                saveHighlights();
                renderHighlights();
                closeAddHighlightModal();
            }
        });

        // Initialize saved profile settings on page load
        window.addEventListener('DOMContentLoaded', () => {
            try {
                const savedName = localStorage.getItem('rcpc_roll38_name');
                const savedBio = localStorage.getItem('rcpc_roll38_bio');
                const savedPhoto = localStorage.getItem('rcpc_roll38_photo');
                if (savedPhoto) {
                    document.getElementById('profile-photo').src = savedPhoto;
                }
                if (savedName) {
                    document.getElementById('nav-name').textContent = savedName;
                    document.getElementById('photo-caption').textContent = `${savedName} • Roll 38 • RCPSC`;
                }
                if (savedBio) {
                    document.getElementById('hero-bio').textContent = savedBio;
                }
            } catch (e) {}

            renderHighlights();
        });
    </script>
</body>
</html>
