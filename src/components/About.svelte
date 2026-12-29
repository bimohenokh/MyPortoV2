<script lang="ts">
  const skillGroups = [
    { title: 'Infrastructure & Deployment', skills: ['Kubernetes', 'Terraform', 'CI/CD', 'AWS', 'Google Cloud', 'Docker', 'Podman', 'Nginx'] },
    { title: 'Backend', skills: ['Node.js', 'Python', 'Java', 'Go', 'Django', 'Spring', 'FastAPI'] },
    { title: 'Frontend', skills: ['JavaScript', 'TypeScript', 'React', 'Next.js', 'Tailwind CSS'] }
  ];
</script>

<section class="about" id="skills" aria-labelledby="skills-section-title">
  <div class="about-text">
    <h2 id="skills-section-title">Skills &amp; Education</h2>

    <div class="about-details">
      <section class="about-block education" aria-labelledby="education-title">
        <h3 id="education-title">Education</h3>
        <h4>Bachelor of Computer Science</h4>
        <p>Universitas Indonesia, Depok</p>
        <p class="education-date"><time datetime="2021-08">Aug 2021</time> – <time datetime="2025-09">Sep 2025</time></p>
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
