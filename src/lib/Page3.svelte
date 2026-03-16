<div class="slide-container">
<!-- Background Decoration -->
<div class="deco-shape"></div>
<!-- Header -->
<div class="w-full pt-10 px-16 z-10">
<div class="flex items-center gap-3 mb-2">
<div class="h-1.5 w-12 bg-[#e29578] rounded-full"></div>
<p class="text-[#006d77] font-bold tracking-[0.2em] uppercase text-sm">Overview</p>
</div>
<h1 class="font-heading text-5xl font-bold text-[#006d77] leading-tight">
                Introduction to <br/>Neglected Tropical Diseases
            </h1>
</div>
<!-- Main Content -->
<div class="flex-1 px-16 py-6 flex gap-12 z-10">
<!-- Left Column: Text Content -->
<div class="w-7/12 flex flex-col justify-center space-y-8">
<!-- Section 1: Definition -->
<div>
<h2 class="font-heading text-2xl font-bold text-[#e29578] mb-4 flex items-center gap-2">
<i class="fas fa-question-circle"></i> What are NTDs?
                    </h2>
<div class="space-y-3 text-gray-700 text-lg leading-relaxed">
<p class="bullet-point">A diverse group of communicable diseases caused by viruses, bacteria, parasites, fungi, and toxins.</p>
<p class="bullet-point">Disproportionately affect impoverished communities in tropical and subtropical regions.</p>
<p class="bullet-point">Characterized by complex epidemiology: many are vector-borne, have animal reservoirs, and involve intricate life cycles.</p>
</div>
</div>
<!-- Section 2: Importance -->
<div class="bg-white p-5 rounded-xl border-l-4 border-[#006d77] shadow-sm">
<h2 class="font-heading text-xl font-bold text-[#006d77] mb-2">Why they matter</h2>
<p class="text-gray-600 text-lg">
                        These diseases cause devastating health, social, and economic consequences, effectively trapping communities in perpetual cycles of poverty and hindering development.
                    </p>
</div>
</div>
<!-- Right Column: Key Statistics (Cards) -->
<div class="w-5/12 flex flex-col justify-center gap-6">
<!-- Stat Card 1 -->
<div class="stat-card bg-white p-6 rounded-xl shadow-md border-t-4 border-[#e29578] relative overflow-hidden">
<div class="absolute -right-4 -top-4 text-9xl text-gray-50 opacity-10 rotate-12">
<i class="fas fa-users"></i>
</div>
<div class="relative z-10">
<div class="flex items-center gap-3 mb-1">
<i class="fas fa-globe-americas text-[#e29578] text-xl"></i>
<p class="text-sm font-bold text-gray-500 uppercase tracking-wide">Global Reach</p>
</div>
<p class="font-heading text-5xl font-bold text-[#006d77] mb-1">&gt;1 Billion</p>
<p class="text-gray-600 font-medium">People affected worldwide</p>
</div>
</div>
<!-- Stat Card 2 -->
<div class="stat-card bg-white p-6 rounded-xl shadow-md border-t-4 border-[#006d77] relative overflow-hidden">
<div class="absolute -right-4 -top-4 text-9xl text-gray-50 opacity-10 rotate-12">
<i class="fas fa-hand-holding-medical"></i>
</div>
<div class="relative z-10">
<div class="flex items-center gap-3 mb-1">
<i class="fas fa-prescription-bottle-alt text-[#006d77] text-xl"></i>
<p class="text-sm font-bold text-gray-500 uppercase tracking-wide">Need for Intervention</p>
</div>
<p class="font-heading text-5xl font-bold text-[#e29578] mb-1">~1.5 Billion</p>
<p class="text-gray-600 font-medium">People require preventive or curative care</p>
</div>
</div>
<!-- Stat Card 3 -->
<div class="stat-card bg-gradient-to-br from-[#006d77] to-[#005f6b] p-6 rounded-xl shadow-md relative overflow-hidden text-white">
<div class="absolute -right-4 -top-4 text-9xl text-white opacity-10 rotate-12">
<i class="fas fa-map-marker-alt"></i>
</div>
<div class="relative z-10">
<p class="font-heading text-2xl font-bold mb-2">Primary Target</p>
<p class="text-white/90 text-lg leading-snug">
                            Mainly prevalent among <span class="font-bold text-[#ffcdb2]">impoverished communities</span> in tropical areas lacking safe water and sanitation.
                        </p>
</div>
</div>
</div>
</div>
<!-- Footer Source -->
<div class="absolute bottom-4 right-16 z-20">
<p class="text-xs text-gray-400 italic">Source: World Health Organization (WHO) Data</p>
</div>
</div>

<style>
    .slide-container { 
        width: 1280px; 
        height: 720px; 
        background-color: #F8FAFC; 
        position: relative; 
        overflow: hidden; 
        display: flex; 
        flex-direction: column; 
    }
    .font-heading { font-family: 'Poppins', sans-serif; }
    
    /* Decorative Elements */
    .deco-shape {
        position: absolute;
        top: 0;
        right: 0;
        width: 40%;
        height: 100%;
        background-color: #E6F3F4; /* Very light teal */
        clip-path: polygon(20% 0, 100% 0, 100% 100%, 0% 100%);
        z-index: 0;
    }
    
    .stat-card {
        transition: transform 0.3s ease, box-shadow 0.3s ease;
    }
    .stat-card:hover {
        transform: translateY(-5px);
        box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.1), 0 8px 10px -6px rgba(0, 0, 0, 0.1);
    }

    .bullet-point {
        position: relative;
        padding-left: 1.5rem;
    }
    .bullet-point::before {
        content: "•";
        color: #e29578;
        font-weight: bold;
        font-size: 1.5rem;
        position: absolute;
        left: 0;
        top: -0.2rem;
    }
</style>
