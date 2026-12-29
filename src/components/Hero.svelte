<script lang="ts">
  import linkedin from '../assets/linkedin.svg';
  import github from '../assets/github.svg';
  import whatsapp from '../assets/whatsapp.svg';
  import hello from '../assets/Hello.gif';
</script>

<section class="hero" id="home">
  <div class="hero-text">
    <p data-aos="fade-up">Hello <img src={hello} alt="Hello" width="20" />, I'm</p>
    <h1 data-aos="fade-up" data-aos-delay="200">Bimo Henokh Barata</h1>
    <h3 data-aos="fade-up" data-aos-delay="400">Software Engineer</h3>
    <p class="small-resume" data-aos="fade-up" data-aos-delay="600"></p>
    <div data-aos="fade-up" data-aos-delay="800"><a href="#contact" class="button">Contact</a></div>
    <div class="social-media" data-aos="fade-up" data-aos-delay="1000">
      <a href="https://www.linkedin.com/in/bimo-henokh-barata-311333235/" target="_blank" rel="noreferrer"><img src={linkedin} alt="LinkedIn" /></a>
      <a href="https://github.com/bimohenokh/" target="_blank" rel="noreferrer"><img src={github} alt="GitHub" /></a>
      <a href="https://api.whatsapp.com/send/?phone=%2B6285217073494&text=Hello+Bimo+I+found+your+contact+through+portfolio+site.%0A%0A" target="_blank" rel="noreferrer"><img src={whatsapp} alt="WhatsApp" /></a>
    </div>
  </div>
</section>
