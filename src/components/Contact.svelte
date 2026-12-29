<script lang="ts">
  import email from '../assets/email-icon.svg';
  import phone from '../assets/phone-icon.svg';
  import ContactForm from './ContactForm.svelte';
</script>

<section class="contact" id="contact">
  <header><h2>Contact</h2><p>Ready to get started on your project? </p><p>Contact me now.</p></header>
  <div class="contacts">
    <div><a href="mailto:bimo.barata2@gmail.com"><img src={email} alt="Email" /></a><a href="mailto:bimo.barata2@gmail.com">bimo.barata2@gmail.com</a></div>
    <div><a href="tel:+6285217073494"><img src={phone} alt="Phone No" /></a><a href="tel:+6285217073494">(+62) 852 1707 3494</a></div>
  </div>
  <ContactForm />
</section>
