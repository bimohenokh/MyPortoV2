<script lang="ts">
  import resume from '../assets/BimoHenokhBarata_Resume.pdf';
  let menuOpen = $state(false);
  let light = $state(false);
  function toggleTheme() {
    light = !light;
    document.documentElement.classList.toggle('light', light);
  }
  function closeMenu() { menuOpen = false; }
</script>

<header class="header-fixed">
  <a href="#home" class="logo" onclick={closeMenu}><span>&lt;Bimo </span><span>Henokh </span><span>Barata/&gt;</span></a>
  <input checked={light} onchange={toggleTheme} class="container_toggle" type="checkbox" id="switch" name="mode" aria-label="Toggle light theme" />
  <label for="switch">Toggle light theme</label>
  <nav class={{ active: menuOpen }} aria-label="Main navigation">
    <a href="#home" onclick={closeMenu}>Home</a>
    <a href="#experience" onclick={closeMenu}>Experience</a>
    <a href="#projects" onclick={closeMenu}>Projects</a>
    <a href="#skills" onclick={closeMenu}>Skills</a>
    <a href="#contact" onclick={closeMenu}>Contact</a>
    <a href={resume} download class="button">Resume</a>
  </nav>
  <button class={menuOpen ? 'menu active' : 'menu'} type="button" aria-expanded={menuOpen} aria-label={menuOpen ? 'Close menu' : 'Open menu'} onclick={() => menuOpen = !menuOpen}></button>
</header>
