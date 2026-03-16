<div class="slide-container">
<!-- Background Elements -->
<div class="absolute inset-0 bg-diagonal-stripes z-0"></div>
<div class="caution-symbol"><i class="fas fa-exclamation-triangle"></i></div>
<!-- Header -->
<div class="w-full pt-10 px-16 z-10 mb-6">
<div class="flex items-center gap-3 mb-2">
<div class="h-1.5 w-12 bg-[#e29578] rounded-full"></div>
<p class="text-[#006d77] font-bold tracking-[0.2em] uppercase text-sm">Barriers &amp; Roadblocks</p>
</div>
<h1 class="font-heading text-4xl font-bold text-[#006d77]">Challenges to Control and Elimination</h1>
<p class="text-gray-500 mt-2 text-lg">Key obstacles hindering the eradication of Neglected Tropical Diseases.</p>
</div>
<!-- Main Grid Content -->
<div class="flex-1 px-16 pb-12 z-10 w-full">
<div class="grid grid-cols-4 grid-rows-2 gap-5 h-full">
<!-- Card 1: Awareness -->
<div class="barrier-card">
<div class="icon-wrapper">
<i class="fas fa-bullhorn"></i>
</div>
<h3 class="font-heading text-lg font-bold text-gray-800 mb-2">Low Awareness</h3>
<p class="text-sm text-gray-600 leading-relaxed">
                        Limited community knowledge regarding disease transmission, symptoms, and prevention methods.
                    </p>
</div>
<!-- Card 2: Poverty -->
<div class="barrier-card">
<div class="icon-wrapper">
<i class="fas fa-wallet"></i>
</div>
<h3 class="font-heading text-lg font-bold text-gray-800 mb-2">Poverty &amp; Resources</h3>
<p class="text-sm text-gray-600 leading-relaxed">
                        Financial constraints limit access to healthcare and essential resources for affected families.
                    </p>
</div>
<!-- Card 3: Geography -->
<div class="barrier-card">
<div class="icon-wrapper">
<i class="fas fa-map-marked-alt"></i>
</div>
<h3 class="font-heading text-lg font-bold text-gray-800 mb-2">Geographic Isolation</h3>
<p class="text-sm text-gray-600 leading-relaxed">
                        Many endemic villages are in remote, riverine, or hard-to-reach areas, complicating logistics.
                    </p>
</div>
<!-- Card 4: Cultural -->
<div class="barrier-card">
<div class="icon-wrapper">
<i class="fas fa-hands-wash"></i>
</div>
<h3 class="font-heading text-lg font-bold text-gray-800 mb-2">Cultural Resistance</h3>
<p class="text-sm text-gray-600 leading-relaxed">
                        Fear of free medications or reliance on traditional beliefs can lead to refusal of treatment.
                    </p>
</div>
<!-- Card 5: Infrastructure -->
<div class="barrier-card">
<div class="icon-wrapper">
<i class="fas fa-tint-slash"></i>
</div>
<h3 class="font-heading text-lg font-bold text-gray-800 mb-2">Poor Infrastructure</h3>
<p class="text-sm text-gray-600 leading-relaxed">
                        Lack of safe water supply and proper sanitation facilities drives transmission cycles.
                    </p>
</div>
<!-- Card 6: Workforce -->
<div class="barrier-card">
<div class="icon-wrapper">
<i class="fas fa-user-nurse"></i>
</div>
<h3 class="font-heading text-lg font-bold text-gray-800 mb-2">Health Worker Gaps</h3>
<p class="text-sm text-gray-600 leading-relaxed">
                        Shortage of trained health personnel to implement mass drug administration and care.
                    </p>
</div>
<!-- Card 7: Funding -->
<div class="barrier-card">
<div class="icon-wrapper">
<i class="fas fa-hand-holding-usd"></i>
</div>
<h3 class="font-heading text-lg font-bold text-gray-800 mb-2">Funding Shortages</h3>
<p class="text-sm text-gray-600 leading-relaxed">
                        Insufficient and inconsistent financial support for long-term elimination programs.
                    </p>
</div>
<!-- Card 8: Biology -->
<div class="barrier-card">
<div class="icon-wrapper">
<i class="fas fa-dna"></i>
</div>
<h3 class="font-heading text-lg font-bold text-gray-800 mb-2">Biological Complexity</h3>
<p class="text-sm text-gray-600 leading-relaxed">
                        Vectors, animal reservoirs, and complex parasite life cycles make control difficult.
                    </p>
</div>
</div>
</div>
</div>

<style>
    .slide-container { 
        width: 1280px; 
        height: 720px; 
        position: relative; 
        background-color: #F8FAFC; 
        overflow: hidden; 
        display: flex; 
        flex-direction: column; 
    }
    .font-heading { font-family: 'Poppins', sans-serif; }
    
    /* Custom Colors */
    :global(.text-teal) { color: #006d77; }
    :global(.bg-teal) { background-color: #006d77; }
    :global(.text-coral) { color: #e29578; }
    :global(.bg-coral) { background-color: #e29578; }
    :global(.border-coral) { border-color: #e29578; }
    
    /* Background Pattern - using SVG here natively in Svelte or direct CSS is safe */
    .bg-diagonal-stripes {
        background-color: #f8fafc;
        background-image: repeating-linear-gradient(45deg, #f1f5f9 25%, transparent 25%, transparent 75%, #f1f5f9 75%, #f1f5f9), repeating-linear-gradient(45deg, #f1f5f9 25%, #f8fafc 25%, #f8fafc 75%, #f1f5f9 75%, #f1f5f9);
        background-position: 0 0, 10px 10px;
        background-size: 20px 20px;
        opacity: 0.5;
    }

    /* Card Styles */
    .barrier-card {
        background: white;
        border-radius: 12px;
        padding: 1.25rem;
        box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05), 0 2px 4px -1px rgba(0, 0, 0, 0.03);
        border-top: 4px solid #e29578; /* Coral top border indicating warning/barrier */
        display: flex;
        flex-direction: column;
        transition: transform 0.2s ease;
        position: relative;
        height: 100%;
    }
    
    .barrier-card:hover {
        transform: translateY(-3px);
        box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
    }

    .icon-wrapper {
        width: 48px;
        height: 48px;
        border-radius: 50%;
        background-color: rgba(226, 149, 120, 0.1);
        color: #e29578;
        display: flex;
        align-items: center;
        justify-content: center;
        font-size: 1.25rem;
        margin-bottom: 0.75rem;
    }

    /* Decorative Elements */
    :global(.caution-tape) {
        position: absolute;
        top: 0;
        right: 0;
        width: 150px;
        height: 150px;
        overflow: hidden;
        z-index: 0;
        opacity: 0.1;
    }
    
    .caution-symbol {
        position: absolute;
        bottom: -50px;
        right: -20px;
        font-size: 200px;
        color: #e29578;
        opacity: 0.03;
        transform: rotate(-15deg);
        z-index: 0;
    }
</style>
