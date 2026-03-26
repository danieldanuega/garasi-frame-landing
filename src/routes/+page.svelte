<script lang="ts">
    import {DotLottieSvelte} from '@lottiefiles/dotlottie-svelte';
    import {
        Palette,
        Ruler,
        Brush,
        Box,
        Truck,
        Clock,
        Instagram,
        Phone,
        MessageCircle,
        ArrowRight,
        Users,
        User
    } from '@lucide/svelte';
    import {onMount} from 'svelte';

    let visible = $state(false);

    onMount(() => {
        visible = true;
    });

    const products = [
        {
            title: "Custom Sizes",
            description: "Any size you need, from standard formats to bespoke dimensions.",
            icon: Ruler
        },
        {
            title: "Wide Material Range",
            description: "Premium wood, elegant metals, and durable synthetic materials.",
            icon: Box
        },
        {
            title: "Rich Color Palette",
            description: "Choose from dozens of finishes to match your interior design.",
            icon: Palette
        },
        {
            title: "Unique Designs",
            description: "Classic, minimalist, modern, or ornate - we have it all.",
            icon: Brush
        }
    ];

    const categories = [
        {
            name: "Individual",
            features: ["Custom size", "Custom color", "Custom material", "1 Week process"],
            icon: User
        },
        {
            name: "Reseller",
            features: ["Bulk ordering", "Competitive pricing", "Exclusive collections", "Ready-to-ship sizes"],
            icon: Users
        }
    ];
</script>

<div class="min-h-screen font-lexend pb-24">
  <!-- Hero Section -->
  <header class="flex flex-col-reverse lg:flex-row items-center justify-between pt-12 lg:pt-24 gap-12">
    <div class="flex-1 space-y-6 text-center lg:text-left">
      <div class="space-y-1 overflow-hidden">
        <h1 class="text-7xl md:text-8xl lg:text-9xl font-bold tracking-tighter transition-all duration-1000 transform {visible ? 'translate-y-0 opacity-100' : 'translate-y-20 opacity-0'}">
          Garasi
        </h1>
        <h1 class="text-7xl md:text-8xl lg:text-9xl font-bold tracking-tighter text-primary/80 transition-all duration-1000 delay-200 transform {visible ? 'translate-y-0 opacity-100' : 'translate-y-20 opacity-0'}">
          Frame
        </h1>
      </div>
      <p class="text-xl md:text-2xl text-muted-foreground font-funnel max-w-2xl transition-all duration-1000 delay-500 {visible ? 'opacity-100' : 'opacity-0'}">
        Tempat dimana momen indahmu yang diabadikan disimpan dan dipajang dengan indah.
      </p>
      <div
          class="flex flex-wrap justify-center lg:justify-start gap-4 pt-4 transition-all duration-1000 delay-700 {visible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-10'}">
        <a class="bg-primary text-primary-foreground px-8 py-4 rounded-full font-semibold flex items-center gap-2 hover:scale-105 transition-transform"
           href="#contact">
          Contact Us
          <ArrowRight size={20}/>
        </a>
        <a class="border border-primary/20 hover:bg-primary/5 px-8 py-4 rounded-full font-semibold transition-all"
           href="#about">
          Learn More
        </a>
      </div>
    </div>
    <div
        class="flex-1 w-full max-w-lg lg:max-w-xl transition-all duration-1000 delay-300 {visible ? 'opacity-100 scale-100' : 'opacity-0 scale-90'}">
      <div class="aspect-square relative flex items-center justify-center">
        <!-- DotLottie Animation -->
        <div class="w-full h-full">
          <DotLottieSvelte
              autoplay
              loop
              src="/home.lottie"
          />
        </div>
        <!-- Decorative background circle -->
        <div class="absolute -z-10 w-4/5 h-4/5 bg-primary/5 rounded-full blur-3xl animate-pulse"></div>
      </div>
    </div>
  </header>

  <!-- About Section -->
  <section class="mt-32 md:mt-48 space-y-12" id="about">
    <div class="max-w-3xl">
      <h2 class="text-4xl md:text-5xl font-bold mb-6">Redefining the way you frame your memories.</h2>
      <p class="text-xl text-muted-foreground font-funnel leading-relaxed">
        At Garasi Frame, we believe that every photograph, artwork, and certificate deserves a home as unique as the
        memory it holds.
        Whether you're looking for a single custom frame for your living room or bulk orders for your retail business,
        we provide handcrafted excellence with a wide range of materials and designs.
      </p>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
      {#each products as product, i}
        <div
            class="p-8 border border-border rounded-3xl space-y-4 hover:border-primary/40 transition-colors bg-card hover:shadow-xl hover:shadow-primary/5 group"
            style="transition-delay: {i * 100}ms">
          <div
              class="w-12 h-12 rounded-2xl bg-primary/10 flex items-center justify-center text-primary group-hover:scale-110 transition-transform">
            <product.icon size={24}/>
          </div>
          <h3 class="text-xl font-bold">{product.title}</h3>
          <p class="text-muted-foreground font-funnel">{product.description}</p>
        </div>
      {/each}
    </div>
  </section>

  <!-- Categories Section -->
  <section
      class="mt-32 md:mt-48 bg-primary/5 -mx-8 md:-mx-16 lg:-mx-24 px-8 md:px-16 lg:px-24 py-24 rounded-[3rem] md:rounded-[4rem]">
    <div class="text-center mb-16 space-y-4">
      <h2 class="text-4xl md:text-5xl font-bold">Tailored for Everyone</h2>
      <p class="text-muted-foreground font-funnel max-w-xl mx-auto text-lg">
        We serve both individual art lovers and retail partners with specific services tailored to their needs.
      </p>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-5xl mx-auto">
      {#each categories as category}
        <div
            class="bg-card p-10 rounded-[2.5rem] border border-border shadow-sm hover:shadow-lg transition-all relative overflow-hidden group">
          <div
              class="absolute top-0 right-0 p-8 text-primary/10 transition-transform group-hover:scale-110 group-hover:rotate-12">
            <category.icon size={120}/>
          </div>
          <h3 class="text-2xl font-bold mb-6 flex items-center gap-3">
            <category.icon size={24}/> {category.name}
          </h3>
          <ul class="space-y-4 relative z-10">
            {#each category.features as feature}
              <li class="flex items-center gap-3 font-funnel">
                <div class="w-5 h-5 rounded-full bg-primary/20 flex items-center justify-center text-primary">
                  <Clock size={12}/>
                </div>
                {feature}
              </li>
            {/each}
          </ul>
        </div>
      {/each}
    </div>
  </section>

  <!-- Process Info -->
  <section
      class="mt-32 flex flex-col md:flex-row items-center justify-between gap-12 border border-primary/10 rounded-[3rem] p-12 bg-card overflow-hidden">
    <div class="space-y-4 max-w-xl">
      <div
          class="inline-flex items-center gap-2 bg-primary/10 text-primary px-4 py-2 rounded-full text-sm font-bold uppercase tracking-wider">
        <Clock size={16}/>
        Standard Delivery
      </div>
      <h2 class="text-3xl md:text-4xl font-bold">Quick Turnaround</h2>
      <p class="text-muted-foreground font-funnel text-lg">
        We understand your memories can't wait. Our individual custom orders are processed within <strong>1
        week</strong>,
        ensuring high quality with efficient delivery.
      </p>
    </div>
    <div class="flex-shrink-0">
      <div class="w-48 h-48 bg-primary/5 rounded-full flex items-center justify-center relative">
        <Truck class="text-primary animate-bounce" size={80}/>
        <div class="absolute inset-0 border-4 border-dashed border-primary/20 rounded-full animate-spin-slow"></div>
      </div>
    </div>
  </section>

  <!-- Contact Section -->
  <section class="mt-48 text-center space-y-12" id="contact">
    <div class="space-y-4">
      <h2 class="text-5xl md:text-6xl font-bold tracking-tighter">Get in Touch</h2>
      <p class="text-muted-foreground font-funnel text-xl max-w-2xl mx-auto">
        Ready to frame your next big moment? Reach out to us through any of these platforms.
      </p>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-3 gap-6 max-w-4xl mx-auto">
      <a class="flex flex-col items-center p-10 border border-border rounded-3xl hover:bg-primary/5 hover:border-primary/40 transition-all group"
         href="https://instagram.com/garasiframe"
         target="_blank">
        <div
            class="w-16 h-16 rounded-2xl bg-[#E4405F]/10 text-[#E4405F] flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
          <Instagram size={32}/>
        </div>
        <span class="font-bold text-xl">Instagram</span>
        <span class="text-muted-foreground font-funnel mt-2">@garasiframe</span>
      </a>

      <a class="flex flex-col items-center p-10 border border-border rounded-3xl hover:bg-primary/5 hover:border-primary/40 transition-all group"
         href="https://wa.me/628123456789"
         target="_blank">
        <div
            class="w-16 h-16 rounded-2xl bg-[#25D366]/10 text-[#25D366] flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
          <MessageCircle size={32}/>
        </div>
        <span class="font-bold text-xl">WhatsApp</span>
        <span class="text-muted-foreground font-funnel mt-2">Chat with us</span>
      </a>

      <a class="flex flex-col items-center p-10 border border-border rounded-3xl hover:bg-primary/5 hover:border-primary/40 transition-all group"
         href="tel:+628123456789">
        <div
            class="w-16 h-16 rounded-2xl bg-primary/10 text-primary flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
          <Phone size={32}/>
        </div>
        <span class="font-bold text-xl">Direct Call</span>
        <span class="text-muted-foreground font-funnel mt-2">Voice call</span>
      </a>
    </div>
  </section>

  <!-- Footer -->
  <footer
      class="mt-48 pt-12 border-t border-border flex flex-col md:flex-row justify-between items-center gap-8 text-muted-foreground font-funnel">
    <div class="flex items-center gap-2">
      <span class="font-lexend font-bold text-foreground">Garasi Frame</span>
      <span>© 2026. All rights reserved.</span>
    </div>
    <div class="flex gap-8">
      <a class="hover:text-primary transition-colors" href="#">Privacy Policy</a>
      <a class="hover:text-primary transition-colors" href="#">Terms of Service</a>
      <a class="hover:text-primary transition-colors" href="#about">About Us</a>
    </div>
  </footer>
</div>

<style>
    @keyframes spin-slow {
        from {
            transform: rotate(0deg);
        }
        to {
            transform: rotate(360deg);
        }
    }

    .animate-spin-slow {
        animation: spin-slow 12s linear infinite;
    }
</style>
