<script lang="ts">
  const skillGroups = [
    { title: 'Backend', skills: ['Python', 'Java', 'Go', 'Django', 'Spring', 'FastAPI'] },
    { title: 'Frontend', skills: ['JavaScript', 'TypeScript', 'React', 'Next.js', 'Tailwind CSS'] },
    { title: 'Cloud & deployment', skills: ['Google Cloud', 'Docker', 'Podman', 'Nginx'] }
  ];
</script>

<section class="about" id="about" aria-labelledby="about-title">
  <div class="about-text">
    <h2 id="about-title">About</h2>
    <p class="about-summary">I’m Bimo, a software engineer interested in web applications, backend services, and cloud deployment.</p>

    <div class="about-details">
      <section class="about-block education" aria-labelledby="education-title">
        <h3 id="education-title">Education</h3>
        <h4>Bachelor of Computer Science</h4>
        <p>Universitas Indonesia, Depok | August 2021 - September 2025</p>
      </section>

      <section class="about-block experience" aria-labelledby="experience-title">
        <h3 id="experience-title">Experience</h3>
        <div>
          <h4>Backend Developer | Internship</h4>
          <p>PT. Inti Utama Solusindo (Pharos Group) | August 2024 - March 2025</p>
          <p>Jakarta, Indonesia</p>
        </div>
        <div>
          <h4>Cloud Computing Cohort | Apprenticeship</h4>
          <p>Bangkit Academy led by Google, Tokopedia, Gojek, &amp; Traveloka | February 2024 - July 2024</p>
          <p>Jakarta, Indonesia</p>
        </div>
      </section>

      <section class="skills" aria-labelledby="skills-title">
        <h3 id="skills-title">Skills</h3>
        <div class="skill-groups">
          {#each skillGroups as group}
            <div class="skill-group">
              <h4>{group.title}</h4>
              <ul>{#each group.skills as skill}<li>{skill}</li>{/each}</ul>
            </div>
          {/each}
        </div>
      </section>
    </div>
  </div>
</section>
