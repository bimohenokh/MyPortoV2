<script lang="ts">
  import python from '../assets/python.svg'; import java from '../assets/java.svg';
  import htmlIcon from '../assets/html-icon.svg'; import cssIcon from '../assets/css-icon.svg';
  import jsIcon from '../assets/js-icon.svg'; import reactIcon from '../assets/react-icon.svg';
  import typescriptIcon from '../assets/typescript-icon.svg'; import bootstrapIcon from '../assets/bootstrap-icon.svg';
  import golangIcon from '../assets/golang-icon.svg'; import djangoIcon from '../assets/django-icon.svg';
  import springIcon from '../assets/spring-icon.svg'; import fastApiIcon from '../assets/fastapi-icon.svg';
  import nextJsIcon from '../assets/nextjs-icon.svg'; import tailwindIcon from '../assets/tailwind-icon.svg';
  import nginxIcon from '../assets/nginx-icon.svg'; import dockerIcon from '../assets/docker-icon.svg';
  import podmanIcon from '../assets/podman-icon.svg'; import googleCloudIcon from '../assets/googlecloud-icon.svg';
  const skills = [
    ['Python', python], ['Java', java], ['JavaScript', jsIcon], ['Typescript', typescriptIcon], ['Golang', golangIcon],
    ['Html', htmlIcon], ['Css', cssIcon], ['Django', djangoIcon], ['Spring', springIcon], ['FastApi', fastApiIcon],
    ['React', reactIcon], ['NextJs', nextJsIcon], ['Tailwind', tailwindIcon], ['bootstrap', bootstrapIcon],
    ['Nginx', nginxIcon], ['Docker', dockerIcon], ['Podman', podmanIcon], ['Google Cloud', googleCloudIcon]
  ];
</script>

<section class="about" id="about">
  <div class="about-text">
    <div data-aos="fade-right"><h2>About me</h2></div>
    <div data-aos="fade-right" data-aos-delay="100"><p>Hi there! I'm Bimo, an enthusiastic Software Engineer skilled in web development, dev ops development, and scalable software solutions</p></div>
    <div data-aos="fade-right" data-aos-delay="200" class="about-intro"><p>Experienced in building web applications and cloud solutions through my internship at PT. Inti Utama Solusindo and Bangkit Academy. I specialize in creating scalable backend services and efficient deployment pipelines while continuously learning new technologies.</p></div>
    <div data-aos="fade-right" data-aos-delay="400" class="education"><h3>Education:</h3><h4>Bachelor of Computer Science</h4><p>Universitas Indonesia, Depok | August 2021 - September 2025</p></div>
    <div data-aos="fade-right" data-aos-delay="550" class="experience">
      <h3>Experience:</h3>
      <div><h4>Backend Developer | Internship</h4><p>PT. Inti Utama Solusindo (Pharos Group) | August 2024 - March 2025</p><p>Jakarta, Indonesia</p></div>
      <div><h4>Cloud Computing Cohort | Apprenticeship</h4><p>Bangkit Academy led by Google, Tokopedia, Gojek, &amp; Traveloka | February 2024 - July 2024</p><p>Jakarta, Indonesia</p></div>
    </div>
    <div data-aos="fade-right" data-aos-delay="400"><h3>Here are my main skills:</h3></div>
    <div class="hard-skills">{#each skills as [name, icon], i}<div class="hability"><div data-aos="fade-up" data-aos-delay={i * 50}><img src={icon} alt={name} /></div></div>{/each}</div>
  </div>
</section>
