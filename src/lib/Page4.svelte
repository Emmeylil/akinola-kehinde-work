<div class="slide-container">
<!-- Background Decorations -->
<div class="deco-blob-top"></div>
<div class="deco-blob-bottom"></div>
<!-- Header -->
<div class="w-full pt-10 px-16 z-10 mb-6">
<div class="flex items-center gap-3 mb-2">
<div class="h-1.5 w-12 bg-[#e29578] rounded-full"></div>
<p class="text-[#006d77] font-bold tracking-[0.2em] uppercase text-sm">Disease Profile</p>
</div>
<h1 class="font-heading text-4xl font-bold text-[#006d77]">Examples of Common NTDs</h1>
<p class="text-gray-500 mt-2 text-lg">Key characteristics and symptoms of major neglected tropical diseases.</p>
</div>
<!-- Main Grid Content -->
<div class="flex-1 px-16 pb-12 z-10 w-full">
<div class="grid grid-cols-3 grid-rows-2 gap-6 h-full">
<!-- Card 1: River Blindness -->
<div class="disease-card card-border-teal p-6">
<div class="icon-circle bg-teal-light text-teal">
<i class="fas fa-eye-slash text-2xl"></i>
</div>
<h3 class="font-heading text-xl font-bold text-gray-800 mb-2">Onchocerciasis</h3>
<p class="text-xs font-semibold text-teal uppercase tracking-wide mb-3">River Blindness</p>
<p class="text-gray-600 text-sm leading-relaxed">
                        Caused by the parasitic worm <em>Onchocerca volvulus</em>. Symptoms include severe chronic itching, skin disfigurement, and visual impairment leading to permanent blindness.
                    </p>
</div>
<!-- Card 2: Elephantiasis -->
<div class="disease-card card-border-coral p-6">
<div class="icon-circle bg-coral-light text-coral">
<i class="fas fa-walking text-2xl"></i>
</div>
<h3 class="font-heading text-xl font-bold text-gray-800 mb-2">Lymphatic Filariasis</h3>
<p class="text-xs font-semibold text-coral uppercase tracking-wide mb-3">Elephantiasis</p>
<p class="text-gray-600 text-sm leading-relaxed">
                        Infection damages the lymphatic system, leading to abnormal enlargement of body parts (limbs and genitals), causing pain, severe disability, and social stigma.
                    </p>
</div>
<!-- Card 3: Guinea-Worm -->
<div class="disease-card card-border-teal p-6">
<div class="icon-circle bg-teal-light text-teal">
<i class="fas fa-worm text-2xl"></i>
</div>
<h3 class="font-heading text-xl font-bold text-gray-800 mb-2">Dracunculiasis</h3>
<p class="text-xs font-semibold text-teal uppercase tracking-wide mb-3">Guinea-Worm Disease</p>
<p class="text-gray-600 text-sm leading-relaxed">
                        Contracted by drinking water contaminated with parasite-infected fleas. Characterized by the painful emergence of a worm through the skin, usually on the leg.
                    </p>
</div>
<!-- Card 4: Leprosy -->
<div class="disease-card card-border-coral p-6">
<div class="icon-circle bg-coral-light text-coral">
<i class="fas fa-biohazard text-2xl"></i>
</div>
<h3 class="font-heading text-xl font-bold text-gray-800 mb-2">Leprosy</h3>
<p class="text-xs font-semibold text-coral uppercase tracking-wide mb-3">Hansen’s Disease</p>
<p class="text-gray-600 text-sm leading-relaxed">
                        A chronic infectious disease affecting the skin, peripheral nerves, mucosal surfaces of the upper respiratory tract, and eyes. Can cause severe disfigurement if untreated.
                    </p>
</div>
<!-- Card 5: Chagas Disease -->
<div class="disease-card card-border-teal p-6">
<div class="icon-circle bg-teal-light text-teal">
<i class="fas fa-heart-broken text-2xl"></i>
</div>
<h3 class="font-heading text-xl font-bold text-gray-800 mb-2">Chagas Disease</h3>
<p class="text-xs font-semibold text-teal uppercase tracking-wide mb-3">American Trypanosomiasis</p>
<p class="text-gray-600 text-sm leading-relaxed">
                        Transmitted by "kissing bugs." Early stage has mild symptoms, but chronic stage can lead to serious cardiac and digestive complications (enlarged heart/colon).
                    </p>
</div>
<!-- Card 6: Chikungunya -->
<div class="disease-card card-border-coral p-6">
<div class="icon-circle bg-coral-light text-coral">
<i class="fas fa-mosquito text-2xl"></i>
</div>
<h3 class="font-heading text-xl font-bold text-gray-800 mb-2">Chikungunya</h3>
<p class="text-xs font-semibold text-coral uppercase tracking-wide mb-3">Viral Disease</p>
<p class="text-gray-600 text-sm leading-relaxed">
                        A viral disease transmitted by mosquitoes. Causes fever and severe, often debilitating joint pain. The name comes from a word meaning "to become contorted."
                    </p>
</div>
</div>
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
    .deco-blob-top {
        position: absolute;
        top: -100px;
        right: -50px;
        width: 400px;
        height: 400px;
        border-radius: 50%;
        background-color: rgba(0, 109, 119, 0.05); /* Teal low opacity */
        z-index: 0;
    }
    .deco-blob-bottom {
        position: absolute;
        bottom: -100px;
        left: -50px;
        width: 300px;
        height: 300px;
        border-radius: 50%;
        background-color: rgba(226, 149, 120, 0.08); /* Coral low opacity */
        z-index: 0;
    }

    /* Card Styling */
    .disease-card {
        background-color: white;
        border-radius: 1rem;
        box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
        transition: all 0.3s ease;
        position: relative;
        overflow: hidden;
        display: flex;
        flex-direction: column;
        height: 100%;
        border: 1px solid #f1f5f9;
    }
    
    /* Hover Effect */
    /* Since we avoid animations, we'll use a subtle static design that looks interactive */
    
    .icon-circle {
        display: flex;
        align-items: center;
        justify-content: center;
        width: 3.5rem;
        height: 3.5rem;
        border-radius: 9999px;
        margin-bottom: 1rem;
    }

    .card-border-teal { border-top: 4px solid #006d77; }
    .card-border-coral { border-top: 4px solid #e29578; }
    
    .text-teal { color: #006d77; }
    .text-coral { color: #e29578; }
    .bg-teal-light { background-color: rgba(0, 109, 119, 0.1); }
    .bg-coral-light { background-color: rgba(226, 149, 120, 0.1); }
</style>
