<div class="slide-container">
<!-- Background Elements -->
<div class="bg-pattern"></div>
<div class="circle-large"></div>
<div class="circle-medium"></div>
<div class="accent-dot"></div>
<!-- Content Wrapper -->
<div class="relative z-10 flex flex-col h-full items-center justify-between py-10 px-16">
<!-- Header: Institution -->
<div class="text-center space-y-3 w-full">
<div class="flex items-center justify-center gap-3 text-[#e29578]">
<i class="fas fa-university text-2xl"></i>
<p class="uppercase tracking-[0.2em] text-sm font-bold">Pilar College of Health Technology</p>
</div>
<div class="flex justify-center">
<p class="text-xl text-white/90 font-light border-b-2 border-[#e29578] pb-2 px-10">Department of Community Health</p>
</div>
</div>
<!-- Main Title Section -->
<div class="text-center max-w-5xl space-y-6 flex flex-col items-center">
<div class="inline-block bg-[#e29578] text-white px-5 py-1.5 rounded-full text-sm font-bold uppercase tracking-wide shadow-md mb-2">
<p>Seminar Presentation</p>
</div>
<h1 class="font-heading text-6xl font-bold leading-[1.1] drop-shadow-xl text-white">
                    Combating Neglected Tropical Diseases (NTDs)
                </h1>
<p class="text-3xl text-[#83c5be] font-serif italic relative">
                    A Public Health Imperative
                </p>
</div>
<!-- Footer: Presenters & Date -->
<div class="w-full flex flex-col items-center gap-6 mt-4">
<p class="uppercase text-xs tracking-widest text-[#83c5be] font-semibold mb-[-10px]">Presented By</p>
<div class="flex justify-center gap-10 w-full max-w-5xl text-white">
<!-- Presenter 1 -->
<div class="flex flex-col items-center bg-white/5 backdrop-blur-md rounded-xl p-5 border border-white/10 w-[400px] hover:bg-white/10 transition-colors">
<div class="bg-[#e29578] w-10 h-10 rounded-full flex items-center justify-center mb-3 shadow-lg">
<i class="fas fa-user-md text-white text-lg"></i>
</div>
<p class="font-bold text-lg text-center mb-1">Akinola Omotayo Kehinde</p>
<p class="text-xs text-[#83c5be] font-mono tracking-wider bg-black/20 px-3 py-1 rounded-full">PCHT/CHEW/24-9019</p>
</div>
<!-- Presenter 2 -->
<div class="flex flex-col items-center bg-white/5 backdrop-blur-md rounded-xl p-5 border border-white/10 w-[400px] hover:bg-white/10 transition-colors">
<div class="bg-[#e29578] w-10 h-10 rounded-full flex items-center justify-center mb-3 shadow-lg">
<i class="fas fa-user-nurse text-white text-lg"></i>
</div>
<p class="font-bold text-lg text-center mb-1">Shoniregun Joy Anuoluwapo</p>
<p class="text-xs text-[#83c5be] font-mono tracking-wider bg-black/20 px-3 py-1 rounded-full">PCHT/CHEW/24-9087</p>
</div>
</div>
<div class="flex items-center gap-2 text-white opacity-60 text-sm mt-2 border-t border-white/10 pt-4 w-1/2 justify-center">
<i class="far fa-calendar-alt"></i>
<p>19 February, 2026</p>
</div>
</div>
</div>
</div>

<style>
    .slide-container { 
        width: 1280px; 
        height: 720px; 
        background-color: #006d77; 
        position: relative; 
        overflow: hidden; 
        display: flex; 
        flex-direction: column; 
    }
    .font-heading { font-family: 'Poppins', sans-serif; }
    
    /* Decorative Elements to replace gradients */
    .circle-large { 
        position: absolute; 
        top: -150px; 
        right: -150px; 
        width: 500px; 
        height: 500px; 
        border-radius: 50%; 
        background-color: rgba(226, 149, 120, 0.15); /* Coral with low opacity */
        z-index: 1; 
    }
    .circle-medium { 
        position: absolute; 
        bottom: -80px; 
        left: -80px; 
        width: 350px; 
        height: 350px; 
        border-radius: 50%; 
        background-color: rgba(255, 255, 255, 0.03); 
        z-index: 1; 
    }
    .accent-dot { 
        position: absolute; 
        top: 25%; 
        left: 15%; 
        width: 20px; 
        height: 20px; 
        border-radius: 50%; 
        background-color: #e29578; 
        opacity: 0.8; 
        z-index: 1; 
        box-shadow: 0 0 15px rgba(226, 149, 120, 0.6);
    }
    .bg-pattern {
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        /* Subtle medical cross pattern */
        background-image: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23ffffff' fill-opacity='0.03'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
        z-index: 0;
    }
</style>
