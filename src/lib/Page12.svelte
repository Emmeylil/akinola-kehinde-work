<div class="slide-container">
<!-- Left Panel: The Core Statement -->
<div class="left-panel">
<div class="left-bg-pattern"></div>
<div class="relative z-10">
<div class="w-16 h-16 bg-white rounded-2xl flex items-center justify-center text-[#006d77] text-3xl mb-8 shadow-lg">
<i class="fas fa-shield-virus"></i>
</div>
<h1 class="font-heading text-5xl font-bold leading-tight mb-6">
                    Preventable &amp;<br/>
<span class="text-[#e29578]">Treatable.</span>
</h1>
<p class="text-lg text-blue-100 font-light leading-relaxed mb-12">
                    NTDs are not inevitable. While they persist due to complex environmental and social determinants, the tools to eliminate them already exist.
                </p>
<!-- Final Message / Collective Responsibility -->
<div class="cta-box">
<div class="cta-icon">
<i class="fas fa-bullhorn"></i>
</div>
<p class="text-xs font-bold uppercase tracking-widest text-[#e29578] mb-2">Final Message</p>
<p class="font-heading font-bold text-xl mb-1">Collective Responsibility</p>
<p class="text-sm text-blue-100 leading-relaxed">
                        Fighting NTDs is not just for health workers. It requires the active participation of the entire community, government, and partners.
                    </p>
</div>
</div>
</div>
<!-- Right Panel: Key Takeaways -->
<div class="right-panel">
<i class="fas fa-clipboard-check right-bg-deco"></i>
<!-- Header -->
<div class="w-full z-10 mb-8">
<div class="flex items-center gap-3 mb-2">
<div class="h-1.5 w-12 bg-[#e29578] rounded-full"></div>
<p class="text-[#006d77] font-bold tracking-[0.2em] uppercase text-sm">Conclusion</p>
</div>
<h2 class="font-heading text-4xl font-bold text-[#006d77]">Key Takeaways</h2>
</div>
<!-- List of Takeaways -->
<div class="flex-1 z-10 flex flex-col justify-center">
<!-- Item 1 -->
<div class="takeaway-item">
<div class="check-icon-box">
<i class="fas fa-check"></i>
</div>
<div>
<h3 class="font-bold text-gray-800 text-lg mb-1">Root Causes Persist</h3>
<p class="text-gray-600 text-sm leading-relaxed">
                            Despite medical advances, diseases linger due to poverty, poor sanitation, and environmental factors.
                        </p>
</div>
</div>
<!-- Item 2 -->
<div class="takeaway-item border-l-4 border-[#e29578]">
<div class="check-icon-box" style="color: #e29578; background-color: rgba(226, 149, 120, 0.1);">
<i class="fas fa-check"></i>
</div>
<div>
<h3 class="font-bold text-gray-800 text-lg mb-1">Holistic Solutions</h3>
<p class="text-gray-600 text-sm leading-relaxed">
                            Prioritize a combination of awareness, hygiene, safe water, sanitation, and vector control.
                        </p>
</div>
</div>
<!-- Item 3 -->
<div class="takeaway-item">
<div class="check-icon-box">
<i class="fas fa-check"></i>
</div>
<div>
<h3 class="font-bold text-gray-800 text-lg mb-1">Consistent Intervention</h3>
<p class="text-gray-600 text-sm leading-relaxed">
                            Mass Drug Administration (MDA) and school deworming must be consistent and reach all at-risk groups.
                        </p>
</div>
</div>
<!-- Item 4 -->
<div class="takeaway-item border-l-4 border-[#e29578]">
<div class="check-icon-box" style="color: #e29578; background-color: rgba(226, 149, 120, 0.1);">
<i class="fas fa-check"></i>
</div>
<div>
<h3 class="font-bold text-gray-800 text-lg mb-1">Breaking the Cycle</h3>
<p class="text-gray-600 text-sm leading-relaxed">
                            Integrated, data-driven programs are essential to break the cycle of poverty and disease.
                        </p>
</div>
</div>
</div>
<!-- Page Number / Footer Element -->
<div class="mt-auto flex justify-end items-center z-10 pt-4">
<div class="text-gray-400 text-sm font-medium">
                    Combating NTDs <span class="mx-2">•</span> 2026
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
        background-color: #F8FAFC;
    }

    .font-heading {
        font-family: 'Poppins', sans-serif;
    }

    /* Left Panel Styling */
    .left-panel {
        background-color: #006d77;
        width: 40%;
        height: 100%;
        position: relative;
        display: flex;
        flex-direction: column;
        justify-content: center;
        padding: 4rem;
        color: white;
        z-index: 10;
    }

    /* SVG Pattern for Left Panel (No Gradients) */
    .left-bg-pattern {
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-image: url("data:image/svg+xml,%3Csvg width='40' height='40' viewBox='0 0 40 40' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='%23ffffff' fill-opacity='0.05' fill-rule='evenodd'%3E%3Cpath d='M0 40L40 0H20L0 20M40 40V20L20 40'/%3E%3C/g%3E%3C/svg%3E");
        z-index: 0;
    }

    /* Right Panel Styling */
    .right-panel {
        width: 60%;
        height: 100%;
        padding: 3rem 4rem;
        display: flex;
        flex-direction: column;
        position: relative;
    }

    /* Takeaway Item Styling */
    .takeaway-item {
        display: flex;
        align-items: flex-start;
        margin-bottom: 1.5rem;
        background: white;
        padding: 1.25rem;
        border-radius: 12px;
        box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
        border-left: 5px solid #006d77;
        transition: transform 0.2s ease;
    }

    .takeaway-item:hover {
        transform: translateX(5px);
        box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
    }

    .takeaway-item:last-child {
        margin-bottom: 0;
    }

    .check-icon-box {
        background-color: rgba(0, 109, 119, 0.1);
        color: #006d77;
        width: 32px;
        height: 32px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        margin-right: 1rem;
        flex-shrink: 0;
        margin-top: 2px;
    }

    /* Call to Action Box */
    .cta-box {
        background-color: rgba(255, 255, 255, 0.1);
        border: 1px solid rgba(255, 255, 255, 0.2);
        border-radius: 16px;
        padding: 1.5rem;
        margin-top: auto;
        position: relative;
        backdrop-filter: blur(5px);
    }

    .cta-icon {
        position: absolute;
        top: -20px;
        right: 20px;
        background-color: #e29578;
        color: white;
        width: 40px;
        height: 40px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        box-shadow: 0 4px 6px rgba(0,0,0,0.2);
        font-size: 18px;
    }

    /* Decorative Background for Right Panel */
    .right-bg-deco {
        position: absolute;
        bottom: -50px;
        right: -50px;
        font-size: 300px;
        color: rgba(0, 109, 119, 0.03);
        z-index: 0;
        pointer-events: none;
    }
</style>
