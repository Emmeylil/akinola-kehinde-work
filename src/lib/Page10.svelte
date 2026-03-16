<div class="slide-container">
<!-- Background -->
<div class="bg-pattern"></div>
<!-- Header -->
<div class="w-full pt-10 px-16 z-10 mb-6">
<div class="flex items-center gap-3 mb-2">
<div class="h-1.5 w-12 bg-[#e29578] rounded-full"></div>
<p class="text-[#006d77] font-bold tracking-[0.2em] uppercase text-sm">Strategic Pillars</p>
</div>
<div class="flex justify-between items-end">
<div>
<h1 class="font-heading text-4xl font-bold text-[#006d77]">Opportunities &amp; Strategic Actions</h1>
<p class="text-gray-500 mt-2 text-lg">Key pathways to accelerating control and elimination.</p>
</div>
<!-- Visual Indicator -->
<div class="flex items-center gap-2 bg-white px-4 py-2 rounded-full border border-gray-100 shadow-sm">
<i class="fas fa-check-circle text-[#006d77]"></i>
<p class="text-sm font-medium text-gray-600">Action Oriented</p>
</div>
</div>
</div>
<!-- Main Content: 3x3 Grid -->
<div class="flex-1 px-16 pb-12 z-10 w-full overflow-hidden">
<div class="grid grid-cols-3 grid-rows-3 gap-5 h-full">
<!-- Card 1: School Deworming -->
<div class="strategy-card card-teal">
<div class="icon-circle">
<i class="fas fa-school"></i>
</div>
<div>
<h3 class="font-heading text-lg font-bold text-gray-800">School Deworming</h3>
<p class="text-sm text-gray-600 leading-relaxed">
                            Scale up targeted deworming programs in schools to improve child health and education outcomes.
                        </p>
</div>
</div>
<!-- Card 2: MDA -->
<div class="strategy-card card-coral">
<div class="icon-circle">
<i class="fas fa-capsules"></i>
</div>
<div>
<h3 class="font-heading text-lg font-bold text-gray-800">Mass Drug Admin</h3>
<p class="text-sm text-gray-600 leading-relaxed">
                            Strengthen coverage and adherence of preventative chemotherapy for at-risk populations.
                        </p>
</div>
</div>
<!-- Card 3: Vector Control -->
<div class="strategy-card card-teal">
<div class="icon-circle">
<i class="fas fa-mosquito"></i>
</div>
<div>
<h3 class="font-heading text-lg font-bold text-gray-800">Vector Control</h3>
<p class="text-sm text-gray-600 leading-relaxed">
                            Expand distribution of nets and integrate environmental management to reduce transmission.
                        </p>
</div>
</div>
<!-- Card 4: WASH -->
<div class="strategy-card card-coral">
<div class="icon-circle">
<i class="fas fa-faucet"></i>
</div>
<div>
<h3 class="font-heading text-lg font-bold text-gray-800">WASH Infrastructure</h3>
<p class="text-sm text-gray-600 leading-relaxed">
                            Invest in safe water supply, sanitation facilities, and hygiene promotion to cut infection routes.
                        </p>
</div>
</div>
<!-- Card 5: Community Engagement -->
<div class="strategy-card card-teal">
<div class="icon-circle">
<i class="fas fa-users"></i>
</div>
<div>
<h3 class="font-heading text-lg font-bold text-gray-800">Community Action</h3>
<p class="text-sm text-gray-600 leading-relaxed">
                            Deepen engagement and behavior change communication to foster local ownership.
                        </p>
</div>
</div>
<!-- Card 6: Partnerships -->
<div class="strategy-card card-coral">
<div class="icon-circle">
<i class="fas fa-handshake"></i>
</div>
<div>
<h3 class="font-heading text-lg font-bold text-gray-800">Global Partnerships</h3>
<p class="text-sm text-gray-600 leading-relaxed">
                            Leverage collaboration with NGOs, international donors, and private sectors for resources.
                        </p>
</div>
</div>
<!-- Card 7: Surveillance -->
<div class="strategy-card card-teal">
<div class="icon-circle">
<i class="fas fa-chart-line"></i>
</div>
<div>
<h3 class="font-heading text-lg font-bold text-gray-800">Data &amp; Surveillance</h3>
<p class="text-sm text-gray-600 leading-relaxed">
                            Enhance monitoring systems to track progress, identify hotspots, and guide decisions.
                        </p>
</div>
</div>
<!-- Card 8: Health System -->
<div class="strategy-card card-coral">
<div class="icon-circle">
<i class="fas fa-hospital-user"></i>
</div>
<div>
<h3 class="font-heading text-lg font-bold text-gray-800">System Integration</h3>
<p class="text-sm text-gray-600 leading-relaxed">
                            Embed NTD services into primary healthcare to ensure sustainability and broader reach.
                        </p>
</div>
</div>
<!-- Card 9: Early Intervention -->
<div class="strategy-card card-teal">
<div class="icon-circle">
<i class="fas fa-stethoscope"></i>
</div>
<div>
<h3 class="font-heading text-lg font-bold text-gray-800">Early Intervention</h3>
<p class="text-sm text-gray-600 leading-relaxed">
                            Promote early diagnosis and morbidity management to prevent permanent disability.
                        </p>
</div>
</div>
</div>
</div>
</div>

<style>
    .slide-container {
        width: 1280px;
        height: 720px;
        position: relative;
        overflow: hidden;
        display: flex;
        flex-direction: column;
        background-color: #F8FAFC;
    }

    .font-heading {
        font-family: 'Poppins', sans-serif;
    }

    /* Color Variables via Svelte classes */
    .bg-pattern {
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-image: 
            radial-gradient(circle at 100% 0%, rgba(226, 149, 120, 0.05) 0%, transparent 25%),
            radial-gradient(circle at 0% 100%, rgba(0, 109, 119, 0.05) 0%, transparent 25%);
        z-index: 0;
        pointer-events: none;
    }

    /* Strategy Card Styling */
    .strategy-card {
        background: white;
        border-radius: 12px;
        padding: 1rem 1.25rem;
        box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05), 0 2px 4px -1px rgba(0, 0, 0, 0.03);
        border: 1px solid #f1f5f9;
        display: flex;
        flex-direction: column;
        gap: 0.5rem;
        transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        position: relative;
        overflow: hidden;
    }

    .strategy-card::before {
        content: '';
        position: absolute;
        top: 0;
        left: 0;
        width: 4px;
        height: 100%;
        background-color: #006d77;
        opacity: 0;
        transition: opacity 0.3s ease;
    }

    .strategy-card.card-coral::before {
        background-color: #e29578;
    }

    .strategy-card:hover {
        transform: translateY(-4px);
        box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
        border-color: #e2e8f0;
    }

    .strategy-card:hover::before {
        opacity: 1;
    }

    .icon-circle {
        width: 42px;
        height: 42px;
        border-radius: 10px;
        display: flex;
        align-items: center;
        justify-content: center;
        margin-bottom: 0.25rem;
        font-size: 1.2rem;
        transition: all 0.3s ease;
    }

    .card-teal .icon-circle {
        background-color: rgba(0, 109, 119, 0.1);
        color: #006d77;
    }

    .card-coral .icon-circle {
        background-color: rgba(226, 149, 120, 0.1);
        color: #e29578;
    }

    .strategy-card:hover .icon-circle {
        transform: scale(1.1);
    }
</style>
