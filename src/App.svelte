<script>
  import { onMount, tick } from 'svelte';
  import Page1 from './lib/Page1.svelte';
  import Page2 from './lib/Page2.svelte';
  import Page3 from './lib/Page3.svelte';
  import Page4 from './lib/Page4.svelte';
  import Page5 from './lib/Page5.svelte';
  import Page6 from './lib/Page6.svelte';
  import Page7 from './lib/Page7.svelte';
  import Page8 from './lib/Page8.svelte';
  import Page9 from './lib/Page9.svelte';
  import Page10 from './lib/Page10.svelte';
  import Page11 from './lib/Page11.svelte';
  import Page12 from './lib/Page12.svelte';
  import Page13 from './lib/Page13.svelte';
  
  import domtoimage from 'dom-to-image-more';
  import { jsPDF } from 'jspdf';
  // @ts-ignore
  import pptxgen from 'pptxgenjs';

  const slides = [
    Page1,
    Page2,
    Page3,
    Page4,
    Page5,
    Page6,
    Page7,
    Page8,
    Page9,
    Page10,
    Page11,
    Page12,
    Page13,
  ];

  let currentSlideIndex = 0;

  function nextSlide() {
    if (currentSlideIndex < slides.length - 1) {
      currentSlideIndex++;
    }
  }

  function prevSlide() {
    if (currentSlideIndex > 0) {
      currentSlideIndex--;
    }
  }

  // Add keyboard navigation
  function handleKeydown(event) {
    if (event.key === 'ArrowRight' || event.key === 'Space' || event.key === 'Enter') {
      nextSlide();
    } else if (event.key === 'ArrowLeft') {
      prevSlide();
    }
  }

  onMount(() => {
    window.addEventListener('keydown', handleKeydown);
    return () => {
      window.removeEventListener('keydown', handleKeydown);
    };
  });

  let isExporting = false;
  let slideContainer; 

  async function generatePDF() {
    if (isExporting) return;
    isExporting = true;
    
    try {
      console.log("Starting PDF generation...");
      const pdf = new jsPDF({
        orientation: 'landscape',
        unit: 'px',
        format: [1280, 720]
      });

      const originalIndex = currentSlideIndex;

      for (let i = 0; i < slides.length; i++) {
          console.log(`Capturing slide ${i + 1} / ${slides.length}`);
          currentSlideIndex = i;
          await tick(); 
          await new Promise(r => setTimeout(r, 800)); 

          // Capture the slide using dom-to-image-more
          const imgData = await domtoimage.toPng(slideContainer, {
              width: 1280,
              height: 720,
              style: {
                  transform: 'scale(1)',
                  transformOrigin: 'top left'
              }
          });
          
          if (i > 0) {
              pdf.addPage([1280, 720], 'landscape');
          }
          pdf.addImage(imgData, 'PNG', 0, 0, 1280, 720);
      }

      currentSlideIndex = originalIndex;
      pdf.save('Presentation_NTDs.pdf');
      console.log("PDF export complete.");
    } catch (error) {
      console.error("PDF Export Error:", error);
      alert("PDF Export failed: " + error.message);
    } finally {
      isExporting = false;
    }
  }

  async function generatePPT() {
    if (isExporting) return;
    isExporting = true;
    
    try {
      console.log("Starting PPT generation...");
      // @ts-ignore
      const pres = new pptxgen();
      pres.layout = 'LAYOUT_16x9';
      
      const originalIndex = currentSlideIndex;

      for (let i = 0; i < slides.length; i++) {
          console.log(`Capturing slide ${i + 1} / ${slides.length}`);
          currentSlideIndex = i;
          await tick(); 
          await new Promise(r => setTimeout(r, 800));

          const imgData = await domtoimage.toPng(slideContainer, {
              width: 1280,
              height: 720,
              style: {
                  transform: 'scale(1)',
                  transformOrigin: 'top left'
              }
          });
          
          const slide = pres.addSlide();
          slide.addImage({ data: imgData, x: 0, y: 0, w: "100%", h: "100%" });
      }

      currentSlideIndex = originalIndex;
      pres.writeFile({ fileName: 'Presentation_NTDs.pptx' });
      console.log("PPT export complete.");
    } catch (error) {
      console.error("PPT Export Error:", error);
      alert("PPT Export failed: " + error.message);
    } finally {
      isExporting = false;
    }
  }
</script>

<svelte:head>
  <title>Presentation</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet"/>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&display=swap" rel="stylesheet"/>
  <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet"/>
</svelte:head>

<main class="w-screen h-screen flex flex-col items-center justify-center bg-gray-900 overflow-hidden relative">
  <!-- Top Export Bar -->
  <div class="absolute top-6 right-6 flex items-center gap-3 z-50">
    <button 
      class="px-4 py-2 bg-red-600/90 hover:bg-red-500 text-white text-sm font-semibold rounded-lg shadow border border-red-500/50 backdrop-blur transition-all flex items-center gap-2 disabled:opacity-50 disabled:cursor-not-allowed"
      on:click={generatePDF}
      disabled={isExporting}
    >
      <i class="fas fa-file-pdf"></i>
      {isExporting ? 'Exporting...' : 'Export PDF'}
    </button>
    <button 
      class="px-4 py-2 bg-orange-600/90 hover:bg-orange-500 text-white text-sm font-semibold rounded-lg shadow border border-orange-500/50 backdrop-blur transition-all flex items-center gap-2 disabled:opacity-50 disabled:cursor-not-allowed"
      on:click={generatePPT}
      disabled={isExporting}
    >
      <i class="fas fa-file-powerpoint"></i>
      {isExporting ? 'Exporting...' : 'Export PPT'}
    </button>
  </div>

  <!-- Slide Wrapper -->
  <div class="slide-wrapper relative shadow-2xl overflow-hidden rounded-md bg-white" bind:this={slideContainer}>
    <!-- Component Rendering -->
    <svelte:component this={slides[currentSlideIndex]} />

    <!-- Slide Number Overlay (Optional / Helper) -->
    <div class="absolute bottom-4 right-4 text-xs font-mono font-bold text-gray-500 bg-white/50 px-2 py-1 flex items-center gap-1 rounded border border-gray-200 backdrop-blur z-50">
       <i class="fas fa-layer-group text-slate-400"></i>
       {currentSlideIndex + 1} / {slides.length}
    </div>
  </div>

  <!-- Navigation Controls (Bottom Bar) -->
  <div class="absolute bottom-8 left-1/2 transform -translate-x-1/2 flex items-center justify-center gap-6 bg-white/10 backdrop-blur-md px-6 py-3 rounded-full border border-white/20 shadow-xl z-50">
    <button 
      class="w-10 h-10 rounded-full flex items-center justify-center text-white bg-white/10 hover:bg-white/30 transition-colors disabled:opacity-30 disabled:cursor-not-allowed"
      on:click={prevSlide}
      disabled={currentSlideIndex === 0}
      title="Previous Slide (Left Arrow)"
    >
      <i class="fas fa-chevron-left"></i>
    </button>
    
    <div class="flex gap-2">
      <!-- Dot Indicators -->
      {#each slides as _, i}
        <button 
          class="w-3 h-3 rounded-full transition-all duration-300 {i === currentSlideIndex ? 'bg-amber-400 scale-125' : 'bg-white/40 hover:bg-white/70'}"
          on:click={() => currentSlideIndex = i}
          title={`Go to slide ${i + 1}`}
        ></button>
      {/each}
    </div>

    <button 
      class="w-10 h-10 rounded-full flex items-center justify-center text-white bg-white/10 hover:bg-white/30 transition-colors disabled:opacity-30 disabled:cursor-not-allowed"
      on:click={nextSlide}
      disabled={currentSlideIndex === slides.length - 1}
      title="Next Slide (Right Arrow, Space, Enter)"
    >
      <i class="fas fa-chevron-right"></i>
    </button>
  </div>
</main>

<style>
  :global(body) { 
    margin: 0; 
    padding: 0; 
    overflow: hidden; 
    font-family: 'Inter', sans-serif; 
  }
  
  .slide-wrapper {
    width: 1280px;
    height: 720px;
    /* Optional: Scale slide to fit smaller screens if needed 
       Transform scale can be added here based on window sizing */
  }
</style>
