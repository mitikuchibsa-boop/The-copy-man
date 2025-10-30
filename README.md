<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cibsaa Mitiku Tadese - Unstoppable Revenue Copy</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Font (Inter) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
    
    <!-- Custom Tailwind Configuration -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'primary-black': '#0A0A0A',
                        'card-dark': '#1A1A1A',
                        'border-subtle': '#2A2A2A',
                        'accent-cyan': '#00FFFF',
                        'accent-blue': '#3B82F6',
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    animation: {
                        'fade-in': 'fadeIn 0.5s ease-in-out',
                        'slide-up': 'slideUp 0.5s ease-out',
                    },
                    keyframes: {
                        fadeIn: {
                            '0%': { opacity: '0' },
                            '100%': { opacity: '1' },
                        },
                        slideUp: {
                            '0%': { transform: 'translateY(20px)', opacity: '0' },
                            '100%': { transform: 'translateY(0)', opacity: '1' },
                        }
                    }
                }
            }
        }
    </script>
    
    <!-- Custom CSS for gradients, shadows, and responsiveness -->
    <style>
        body {
            background-color: #0A0A0A;
            color: #F9FAFB;
            font-family: 'Inter', sans-serif;
            line-height: 1.6;
            /* Hide scrollbar for clean look, but allow scrolling */
            overflow-x: hidden; 
        }
        
        .hero-text {
            font-size: clamp(3rem, 8vw, 6rem);
            font-weight: 900;
            line-height: 1.1;
        }
        
        .section-heading {
            font-size: clamp(2.5rem, 5vw, 4rem);
            font-weight: 800;
            line-height: 1.1;
        }
        
        .card {
            /* Subtle deep background gradient for depth */
            background: linear-gradient(145deg, #1A1A1A, #151515);
            border: 1px solid #2A2A2A;
            border-radius: 16px;
            transition: all 0.3s ease;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
        }
        
        .card:hover {
            /* Lift effect on hover */
            transform: translateY(-5px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
            border-color: rgba(59, 130, 246, 0.3); /* Subtle blue border glow */
        }
        
        .btn-primary {
            /* Striking gradient background */
            background: linear-gradient(135deg, #00FFFF 0%, #3B82F6 100%);
            color: #0A0A0A;
            font-weight: 700;
            padding: 12px 32px;
            border-radius: 12px;
            transition: all 0.3s ease;
            /* Gradient shadow matching button */
            box-shadow: 0 4px 6px -1px rgba(0, 255, 255, 0.2), 0 2px 4px -1px rgba(0, 255, 255, 0.06);
        }
        
        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 15px -3px rgba(0, 255, 255, 0.3), 0 4px 6px -2px rgba(0, 255, 255, 0.05);
        }
        
        .btn-secondary {
            background: transparent;
            color: #D1D5DB;
            border: 1px solid #374151;
            font-weight: 600;
            padding: 12px 32px;
            border-radius: 12px;
            transition: all 0.3s ease;
        }
        
        .btn-secondary:hover {
            border-color: #00FFFF;
            color: #FFFFFF;
        }
        
        .floating-header {
            /* Transparent dark header with blur effect */
            backdrop-filter: blur(10px);
            background-color: rgba(10, 10, 10, 0.8);
            border-bottom: 1px solid #2A2A2A;
        }
        
        .gradient-text {
            /* Text filled with the Cyan/Blue gradient */
            background: linear-gradient(135deg, #00FFFF 0%, #3B82F6 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        
        .highlight-box {
            /* Highlight box for key messages */
            background: linear-gradient(135deg, rgba(0, 255, 255, 0.1) 0%, rgba(59, 130, 246, 0.1) 100%);
            border-left: 4px solid #00FFFF;
        }
        
        .stat-number {
            /* Large, gradient numbers for statistics */
            font-size: 3rem;
            font-weight: 800;
            background: linear-gradient(135deg, #00FFFF 0%, #3B82F6 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        
        /* Mobile Responsiveness */
        @media (max-width: 768px) {
            .hero-text {
                font-size: clamp(2.5rem, 10vw, 4rem);
            }
            
            .section-heading {
                font-size: clamp(2rem, 8vw, 3rem);
            }
        }
    </style>
</head>
<body class="antialiased">
    <!-- Floating Header -->
    <header class="floating-header fixed top-0 left-0 w-full z-50 py-4">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex justify-between items-center">
            <div class="flex items-center">
                <span class="text-xl font-bold text-white">Cibsaa M. Tadese</span>
                <span class="ml-2 text-xs bg-gradient-to-r from-cyan-500 to-blue-500 text-primary-black px-2 py-1 rounded-full font-bold">CMT</span>
            </div>
            
            <nav class="hidden md:flex space-x-8">
                <a href="#about" class="text-gray-400 hover:text-white font-medium transition-colors duration-300">The Problem</a>
                <a href="#services" class="text-gray-400 hover:text-white font-medium transition-colors duration-300">The Assets</a>
                <a href="#portfolio" class="text-gray-400 hover:text-white font-medium transition-colors duration-300">The Proof</a>
                <a href="#contact" class="text-gray-400 hover:text-white font-medium transition-colors duration-300">Contact</a>
            </nav>
            
            <button id="openFormButtonHeader" class="btn-primary text-sm">
                Book The Call
            </button>
        </div>
    </header>

    <!-- Main Content -->
    <main class="pt-20">
        <!-- Hero Section -->
        <section id="hero" class="min-h-screen flex items-center justify-center px-4 sm:px-6 lg:px-8 py-20 relative overflow-hidden">
            <div class="max-w-6xl mx-auto text-center animate-fade-in">
                <h1 class="hero-text mb-6">
                    I DON'T WRITE <span class="text-gray-400">COPY.</span>
                    <br>
                    I BUILD <span class="gradient-text">REVENUE ASSETS.</span>
                </h1>
                <p class="text-xl md:text-2xl text-gray-300 max-w-4xl mx-auto mb-10">
                    If your current sales pages, VSLs, and emails aren't converting, you have a <span class="font-semibold text-white">leak in your revenue engine.</span> I fix that leak.
                </p>
                <div class="flex flex-col sm:flex-row justify-center gap-4">
                    <button id="openFormButtonHero" class="btn-primary">
                        Fix My Funnel Now
                    </button>
                    <a href="#portfolio" class="btn-secondary">
                        See The Case Studies
                    </a>
                </div>
                
                <!-- Stats Section -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-8 mt-20 max-w-4xl mx-auto">
                    <div class="text-center">
                        <div class="stat-number">+47%</div>
                        <p class="text-gray-400">Average Conversion Increase</p>
                    </div>
                    <div class="text-center">
                        <div class="stat-number">$2.3M</div>
                        <p class="text-gray-400">Revenue Generated</p>
                    </div>
                    <div class="text-center">
                        <div class="stat-number">28</div>
                        <p class="text-gray-400">Successful Campaigns</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- About Me / The Problem Section -->
        <section id="about" class="py-24 px-4 sm:px-6 lg:px-8">
            <div class="max-w-6xl mx-auto">
                <h2 class="section-heading text-center mb-16">
                    You're Paying for <span class="gradient-text">Traffic</span>, Not Results.
                </h2>
                
                <div class="grid md:grid-cols-2 gap-12 items-center">
                    <div class="animate-slide-up">
                        <div class="highlight-box p-6 rounded-xl mb-8">
                            <p class="text-lg text-white font-medium">
                                <span class="text-cyan-400 font-bold">The Hard Truth:</span> Most of the copy in your funnel is *leisure reading*—it sounds nice but doesn't compel the click. You're wasting budget on traffic that hits your pages and bounces.
                            </p>
                        </div>
                        
                        <p class="text-xl text-white font-semibold mb-6">
                            I focus on one thing: <span class="text-cyan-400">Psychology-driven copy that links pain to your solution, making the purchase mandatory.</span>
                        </p>
                        
                        <ul class="space-y-4 text-gray-300">
                            <li class="flex items-start">
                                <!-- Check icon SVG -->
                                <svg class="w-5 h-5 text-cyan-400 mt-1 mr-3 flex-shrink-0" fill="currentColor" viewBox="0 0 20 20">
                                    <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"></path>
                                </svg>
                                <span>Deep customer psychology research</span>
                            </li>
                            <li class="flex items-start">
                                <svg class="w-5 h-5 text-cyan-400 mt-1 mr-3 flex-shrink-0" fill="currentColor" viewBox="0 0 20 20">
                                    <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"></path>
                                </svg>
                                <span>Conversion-focused copywriting</span>
                            </li>
                            <li class="flex items-start">
                                <svg class="w-5 h-5 text-cyan-400 mt-1 mr-3 flex-shrink-0" fill="currentColor" viewBox="0 0 20 20">
                                    <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"></path>
                                </svg>
                                <span>A/B testing and optimization</span>
                            </li>
                        </ul>
                    </div>
                    
                    <div class="animate-slide-up">
                        <div class="card p-6">
                            <div class="aspect-square rounded-xl overflow-hidden mb-6">
                                <!-- UPDATED: Using the user's uploaded image for the profile picture -->
                                <img src="1000006469.jpg" 
                                     alt="Cibsaa Mitiku Tadese Profile"
                                     class="w-full h-full object-cover"
                                     onerror="this.src='https://placehold.co/600x600/1A1A1A/FFFFFF?text=CMT+Profile'">
                            </div>
                            <div class="text-center">
                                <h3 class="text-xl font-bold text-white mb-2">Cibsaa Mitiku Tadese</h3>
                                <p class="text-cyan-400 font-medium mb-4">Revenue-Focused Copywriter</p>
                                <p class="text-gray-400 text-sm">Specializing in high-converting sales pages, VSL scripts, and email sequences that drive revenue growth.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Services / The Assets Section -->
        <section id="services" class="py-24 px-4 sm:px-6 lg:px-8 bg-gradient-to-b from-primary-black to-card-dark">
            <div class="max-w-6xl mx-auto">
                <h2 class="section-heading text-center mb-16">
                    The Assets I <span class="gradient-text">Deploy</span>
                </h2>
                
                <div class="grid md:grid-cols-3 gap-8">
                    <!-- Asset 1: Sales Pages -->
                    <div class="card p-8 animate-slide-up">
                        <div class="w-12 h-12 rounded-lg bg-gradient-to-r from-cyan-500 to-blue-500 flex items-center justify-center mb-6">
                            <!-- Document icon -->
                            <svg class="w-6 h-6 text-primary-black" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"></path>
                            </svg>
                        </div>
                        <h3 class="text-2xl font-bold text-white mb-4">SALES PAGES / LANDERS</h3>
                        <p class="text-gray-400 mb-6">Full copy, wireframes, and objection crushing bullets designed for maximum conversion.</p>
                        <div class="mt-auto">
                            <span class="inline-flex items-center text-cyan-400 font-bold">
                                Max CVR & AOV
                                <svg class="w-4 h-4 ml-1" fill="currentColor" viewBox="0 0 20 20">
                                    <path fill-rule="evenodd" d="M12.293 5.293a1 1 0 011.414 0l4 4a1 1 0 010 1.414l-4 4a1 1 0 01-1.414-1.414L14.586 11H3a1 1 0 110-2h11.586l-2.293-2.293a1 1 0 010-1.414z" clip-rule="evenodd"></path>
                                </svg>
                            </span>
                        </div>
                    </div>
                    
                    <!-- Asset 2: VSL Scripts -->
                    <div class="card p-8 animate-slide-up">
                        <div class="w-12 h-12 rounded-lg bg-gradient-to-r from-cyan-500 to-blue-500 flex items-center justify-center mb-6">
                            <!-- Video camera icon -->
                            <svg class="w-6 h-6 text-primary-black" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 10l4.553-2.276A1 1 0 0121 8.618v6.764a1 1 0 01-1.447.894L15 14M5 18h8a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v8a2 2 0 002 2z"></path>
                            </svg>
                        </div>
                        <h3 class="text-2xl font-bold text-white mb-4">VSL SCRIPTS</h3>
                        <p class="text-gray-400 mb-6">Video scripts built for maximum watch time and immediate conversion with psychological triggers.</p>
                        <div class="mt-auto">
                            <span class="inline-flex items-center text-cyan-400 font-bold">
                                High Lead-to-Sale Rate
                                <svg class="w-4 h-4 ml-1" fill="currentColor" viewBox="0 0 20 20">
                                    <path fill-rule="evenodd" d="M12.293 5.293a1 1 0 011.414 0l4 4a1 1 0 010 1.414l-4 4a1 1 0 01-1.414-1.414L14.586 11H3a1 1 0 110-2h11.586l-2.293-2.293a1 1 0 010-1.414z" clip-rule="evenodd"></path>
                                </svg>
                            </span>
                        </div>
                    </div>
                    
                    <!-- Asset 3: Email Automation -->
                    <div class="card p-8 animate-slide-up">
                        <div class="w-12 h-12 rounded-lg bg-gradient-to-r from-cyan-500 to-blue-500 flex items-center justify-center mb-6">
                            <!-- Mail icon -->
                            <svg class="w-6 h-6 text-primary-black" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path>
                            </svg>
                        </div>
                        <h3 class="text-2xl font-bold text-white mb-4">EMAIL AUTOMATION</h3>
                        <p class="text-gray-400 mb-6">Welcome, nurture, and promotional sequences that sell while you sleep with personalized touchpoints.</p>
                        <div class="mt-auto">
                            <span class="inline-flex items-center text-cyan-400 font-bold">
                                Massive LTV Increase
                                <svg class="w-4 h-4 ml-1" fill="currentColor" viewBox="0 0 20 20">
                                    <path fill-rule="evenodd" d="M12.293 5.293a1 1 0 011.414 0l4 4a1 1 0 010 1.414l-4 4a1 1 0 01-1.414-1.414L14.586 11H3a1 1 0 110-2h11.586l-2.293-2.293a1 1 0 010-1.414z" clip-rule="evenodd"></path>
                                </svg>
                            </span>
                        </div>
                    </div>
                </div>
                
                <div class="text-center mt-16">
                    <button id="openFormButtonService" class="btn-primary">
                        I Need These Assets
                    </button>
                </div>
            </div>
        </section>

        <!-- Portfolio / The Proof Section -->
        <section id="portfolio" class="py-24 px-4 sm:px-6 lg:px-8">
            <div class="max-w-6xl mx-auto">
                <h2 class="section-heading text-center mb-16">
                    The <span class="gradient-text">Proof</span> is in the Payout
                </h2>
                
                <!-- Testimonial -->
                <div class="max-w-4xl mx-auto mb-20">
                    <div class="card p-8 md:p-12 relative overflow-hidden">
                        <!-- Decorative background element for card depth -->
                        <div class="absolute top-0 right-0 w-32 h-32 bg-gradient-to-br from-cyan-500/10 to-blue-500/10 rounded-full -translate-y-16 translate-x-16"></div>
                        <div class="relative z-10">
                            <p class="text-2xl md:text-3xl text-white italic mb-8 leading-relaxed">
                                "The emails 
