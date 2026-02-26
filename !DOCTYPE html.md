<!DOCTYPE html>  
<html lang="en">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Smart Education Center | Biratchowk, Nepal</title>  
    <script src="https://cdn.tailwindcss.com"></script>  
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">  
    <script>  
        tailwind.config = {  
            theme: {  
                extend: {  
                    colors: {  
                        'smart-blue': '#1e3a8a',  
                        'smart-orange': '#f97316',  
                        'smart-green': '#22c55e',  
                    }  
                }  
            }  
        }  
    </script>  
    <style>  
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap');  
        body { font-family: 'Inter', sans-serif; scroll-behavior: smooth; }  
        .gradient-heading {  
            background: linear-gradient(90deg, #1e3a8a, #f97316);  
            -webkit-background-clip: text;  
            -webkit-text-fill-color: transparent;  
        }  
        .course-card { transition: all 0.3s ease; border-top: 4px solid transparent; }  
        .course-card:hover { transform: translateY(-5px); border-top-color: #f97316; }  
        .scroll-mt { scroll-margin-top: 5rem; }  
    </style>  
</head>  
<body class="bg-slate-50 text-slate-900">  
  
    <nav class="fixed w-full z-50 bg-white/90 backdrop-blur-md border-b border-slate-200">  
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">  
            <div class="flex justify-between h-20 items-center">  
                <div class="flex items-center space-x-3">  
                    <div class="bg-smart-blue p-2 rounded-lg">  
                        <i class="fas fa-user-graduate text-white text-xl"></i>  
                    </div>  
                    <div>  
                        <span class="text-xl md:text-2xl font-bold tracking-tight text-smart-blue block leading-none">SMART</span>  
                        <span class="text-xs font-bold text-smart-orange tracking-widest uppercase">Education Center</span>  
                    </div>  
                </div>  
                  
                <div class="hidden md:flex space-x-8 font-semibold text-slate-700">  
                    <a href="#home" class="hover:text-smart-orange transition">Home</a>  
                    <a href="#courses" class="hover:text-smart-orange transition">Programs</a>  
                    <a href="#about" class="hover:text-smart-orange transition">About</a>  
                    <a href="#contact" class="hover:text-smart-orange transition">Contact</a>  
                </div>  
  
                <div class="hidden md:block">  
                    <a href="tel:+9779807038512" class="bg-smart-orange text-white px-6 py-2.5 rounded-full font-bold hover:bg-orange-600 transition shadow-lg shadow-orange-200">Call Now</a>  
                </div>  
  
                <button id="menu-toggle" class="md:hidden text-smart-blue focus:outline-none">  
                    <i class="fas fa-bars text-2xl"></i>  
                </button>  
            </div>  
        </div>  
          
        <div id="mobile-menu" class="hidden md:hidden bg-white border-b border-slate-200 px-4 py-6 space-y-4 shadow-xl">  
            <a href="#home" class="block text-slate-700 font-bold text-lg">Home</a>  
            <a href="#courses" class="block text-slate-700 font-bold text-lg">Programs</a>  
            <a href="#about" class="block text-slate-700 font-bold text-lg">About Us</a>  
            <a href="#contact" class="block text-slate-700 font-bold text-lg">Contact</a>  
            <a href="tel:+9779807038512" class="block bg-smart-blue text-white p-3 rounded-xl text-center font-bold">Call Now</a>  
        </div>  
    </nav>  
  
    <section id="home" class="pt-32 pb-20 px-4 bg-white scroll-mt">  
        <div class="max-w-7xl mx-auto flex flex-col lg:flex-row items-center gap-12">  
            <div class="lg:w-1/2 text-center lg:text-left">  
                <h1 class="text-4xl lg:text-6xl font-extrabold leading-tight mb-6 text-smart-blue">  
                    Empowering Minds for <br>  
                    <span class="text-smart-orange">Academic Excellence</span>  
                </h1>  
                <p class="text-lg text-slate-600 mb-8 max-w-xl mx-auto lg:mx-0">  
                    From SEE to Master's Tuition, Advance Computer Courses, and Language Training, we prepare students for professional careers through expert guidance and practical training.  
                </p>  
                <div class="flex flex-col sm:flex-row justify-center lg:justify-start gap-4">  
                    <a href="#courses" class="bg-smart-blue text-white px-8 py-4 rounded-xl font-bold hover:bg-blue-900 transition flex items-center justify-center shadow-xl">  
                        View All Courses <i class="fas fa-arrow-right ml-2"></i>  
                    </a>  
                    <a href="#contact" class="border-2 border-smart-green text-smart-green px-8 py-4 rounded-xl font-bold hover:bg-smart-green hover:text-white transition flex items-center justify-center">  
                        Contact Office  
                    </a>  
                </div>  
                <div class="mt-10 flex items-center justify-center lg:justify-start space-x-4">  
                    <span class="flex items-center text-sm font-semibold text-slate-500 bg-slate-100 px-3 py-1 rounded-full border border-slate-200">  
                        <i class="fas fa-map-marker-alt text-smart-orange mr-2"></i> Biratchowk, Nepal  
                    </span>  
                    <span class="flex items-center text-sm font-semibold text-slate-500 bg-slate-100 px-3 py-1 rounded-full border border-slate-200">  
                        <i class="fas fa-certificate text-smart-green mr-2"></i> Certified Center  
                    </span>  
                </div>  
            </div>  
            <div class="lg:w-1/2 relative">  
                <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-full h-full bg-smart-orange/10 rounded-full blur-3xl"></div>  
                <div class="bg-white p-3 rounded-3xl shadow-2xl relative overflow-hidden border border-slate-100">  
                    <img src="https://images.unsplash.com/photo-1524178232363-1fb2b075b655?auto=format&fit=crop&w=800&q=80" alt="Education" class="rounded-2xl w-full h-[450px] object-cover">  
                    <div class="absolute bottom-8 right-8 bg-white p-4 rounded-2xl shadow-xl border border-slate-100 hidden md:block">  
                        <div class="flex items-center space-x-3">  
                            <div class="w-12 h-12 bg-smart-green rounded-full flex items-center justify-center text-white">  
                                <i class="fas fa-users"></i>  
                            </div>  
                            <div>  
                                <p class="text-xs text-slate-500 uppercase font-bold tracking-tighter">New Batch</p>  
                                <p class="text-sm font-bold">Enrollment Open!</p>  
                            </div>  
                        </div>  
                    </div>  
                </div>  
            </div>  
        </div>  
    </section>  
  
    <section id="about" class="py-20 bg-smart-blue text-white scroll-mt">  
        <div class="max-w-7xl mx-auto px-4">  
            <div class="grid md:grid-cols-2 gap-12">  
                <div class="bg-white/10 p-8 rounded-3xl backdrop-blur-sm border border-white/10">  
                    <div class="w-16 h-16 bg-smart-orange rounded-2xl flex items-center justify-center text-3xl mb-6 shadow-lg shadow-smart-orange/30">  
                        <i class="fas fa-bullseye"></i>  
                    </div>  
                    <h3 class="text-3xl font-bold mb-4">Our Mission 🎯</h3>  
                    <p class="text-blue-100 leading-relaxed text-lg">  
                        To provide quality education and practical skill-based training that empowers students for academic excellence and professional success.  
                    </p>  
                </div>  
                <div class="bg-white/10 p-8 rounded-3xl backdrop-blur-sm border border-white/10">  
                    <div class="w-16 h-16 bg-smart-green rounded-2xl flex items-center justify-center text-3xl mb-6 shadow-lg shadow-smart-green/30">  
                        <i class="fas fa-eye"></i>  
                    </div>  
                    <h3 class="text-3xl font-bold mb-4">Our Vision 👁️</h3>  
                    <p class="text-blue-100 leading-relaxed text-lg">  
                        To become the leading educational institute in Biratchowk, recognized for academic excellence, innovation, and student success.  
                    </p>  
                </div>  
            </div>  
        </div>  
    </section>  
  
    <section id="courses" class="py-24 bg-slate-50 scroll-mt">  
        <div class="max-w-7xl mx-auto px-4">  
            <div class="text-center mb-16">  
                <h2 class="text-smart-orange font-bold tracking-widest uppercase text-sm mb-4">Our Curriculum</h2>  
                <h3 class="text-4xl font-extrabold text-smart-blue">Computer & Academic Programs</h3>  
            </div>  
  
            <div class="grid md:grid-cols-3 lg:grid-cols-4 gap-6 mb-16">  
                <div class="course-card bg-white p-6 rounded-2xl shadow-sm border border-slate-200">  
                    <span class="text-xs font-bold text-smart-orange uppercase">45 Days</span>  
                    <h5 class="text-lg font-bold mt-2 mb-3">Basic Operator</h5>  
                    <p class="text-slate-500 text-sm">Foundational computing skills.</p>  
                </div>  
                <div class="course-card bg-white p-6 rounded-2xl shadow-sm border border-slate-200">  
                    <span class="text-xs font-bold text-smart-orange uppercase">90 Days</span>  
                    <h5 class="text-lg font-bold mt-2 mb-3">Graphic Design</h5>  
                    <p class="text-slate-500 text-sm">Photoshop & CorelDraw mastery.</p>  
                </div>  
                <div class="course-card bg-white p-6 rounded-2xl shadow-sm border border-slate-200">  
                    <span class="text-xs font-bold text-smart-orange uppercase">60 Days</span>  
                    <h5 class="text-lg font-bold mt-2 mb-3">Accounting</h5>  
                    <p class="text-slate-500 text-sm">Tally & Busy training.</p>  
                </div>  
                <div class="course-card bg-white p-6 rounded-2xl shadow-sm border border-slate-200">  
                    <span class="text-xs font-bold text-smart-orange uppercase">45 Days</span>  
                    <h5 class="text-lg font-bold mt-2 mb-3">AI Automation</h5>  
                    <p class="text-slate-500 text-sm">Modern workflow tools.</p>  
                </div>  
            </div>  
  
            <div class="grid md:grid-cols-2 gap-12">  
                <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-200">  
                    <h4 class="text-2xl font-bold mb-6 text-smart-blue">Tuition & Bridge Course</h4>  
                    <p class="text-slate-600 mb-4">Grade 10 to Master's: Science & Management</p>  
                    <span class="inline-block bg-blue-100 text-smart-blue px-4 py-1 rounded-full text-sm font-bold">Enroll Now</span>  
                </div>  
                <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-200">  
                    <h4 class="text-2xl font-bold mb-6 text-smart-orange">Languages & Abroad Study</h4>  
                    <p class="text-slate-600 mb-4">Japanese, Korean, English, and Abroad Counseling.</p>  
                    <span class="inline-block bg-orange-100 text-smart-orange px-4 py-1 rounded-full text-sm font-bold">Free Counseling</span>  
                </div>  
            </div>  
        </div>  
    </section>  
  
    <section id="contact" class="py-24 bg-white scroll-mt">  
        <div class="max-w-7xl mx-auto px-4">  
            <div class="grid md:grid-cols-2 gap-16">  
                <div>  
                    <h2 class="text-smart-orange font-bold uppercase tracking-widest text-sm mb-4">Contact Us</h2>  
                    <h3 class="text-4xl font-extrabold text-smart-blue mb-10">Get in Touch</h3>  
                    <div class="space-y-6">  
                        <div class="flex items-center space-x-4">  
                            <div class="w-12 h-12 bg-smart-blue text-white rounded-xl flex items-center justify-center">  
                                <i class="fas fa-map-marker-alt"></i>  
                            </div>  
                            <p class="font-semibold">Biratchowk, Nepal (Opposite NIC ASIA)</p>  
                        </div>  
                        <div class="flex items-center space-x-4">  
                            <div class="w-12 h-12 bg-smart-green text-white rounded-xl flex items-center justify-center">  
                                <i class="fas fa-phone"></i>  
                            </div>  
                            <p class="font-semibold">+977-9807038512</p>  
                        </div>  
                    </div>  
                </div>  
                  
                <div class="bg-slate-50 p-8 rounded-3xl border border-slate-200">  
                    <form id="enrollmentForm" class="space-y-4">  
                        <input type="text" placeholder="Full Name" class="w-full px-4 py-3 rounded-xl border border-slate-300 outline-none" required>  
                        <input type="tel" placeholder="Mobile Number" class="w-full px-4 py-3 rounded-xl border border-slate-300 outline-none" required>  
                        <select class="w-full px-4 py-3 rounded-xl border border-slate-300 outline-none">  
                            <option>Select Course</option>  
                            <option>Computer Course</option>  
                            <option>Language Class</option>  
                            <option>Tuition</option>  
                        </select>  
                        <button type="submit" class="w-full bg-smart-blue text-white py-4 rounded-xl font-bold hover:bg-blue-900 transition">Send Inquiry</button>  
                    </form>  
                </div>  
            </div>  
        </div>  
    </section>  
  
    <a href="https://wa.me/9779807038512" target="_blank" class="fixed bottom-6 right-6 z-50 bg-green-500 text-white p-4 rounded-full shadow-2xl hover:bg-green-600 transition">  
        <i class="fab fa-whatsapp text-2xl"></i>  
    </a>  
  
    <footer class="bg-slate-950 text-slate-400 py-10 text-center text-sm">  
        <p>&copy; 2026 Smart Education Center, Biratchowk. All rights reserved.</p>  
    </footer>  
  
    <script>  
        const menuToggle = document.getElementById('menu-toggle');  
        const mobileMenu = document.getElementById('mobile-menu');  
        menuToggle.addEventListener('click', () => mobileMenu.classList.toggle('hidden'));  
          
        document.getElementById('enrollmentForm').addEventListener('submit', (e) => {  
            e.preventDefault();  
            alert('Thank you! Your inquiry has been sent.');  
            e.target.reset();  
        });  
    </script>  
</body>  
</html>  
