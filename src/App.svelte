<script lang="ts">
  import { onMount } from 'svelte';
  import AOS from 'aos';
  import Header from './components/Header.svelte';
  import Hero from './components/Hero.svelte';
  import About from './components/About.svelte';
  import Projects from './components/Projects.svelte';
  import Contact from './components/Contact.svelte';
  import Footer from './components/Footer.svelte';

  onMount(() => {
    AOS.init({ duration: 1000, once: true, offset: 100 });
  });
</script>

<Header />
<main>
  <Hero />
  <About />
  <Projects />
  <Contact />
</main>
<Footer />
