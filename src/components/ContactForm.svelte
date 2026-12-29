<script lang="ts">
  import { onMount } from 'svelte';
  let email = $state('');
  let message = $state('');
  let captchaToken = $state('');
  let submitting = $state(false);
  let succeeded = $state(false);
  let error = $state('');
  let widget = $state<HTMLDivElement>();

  onMount(() => {
    const w = window as any;
    const render = () => {
      if (widget && w.grecaptcha) {
        w.grecaptcha.render(widget, {
          sitekey: '6LcT4XMrAAAAACdBf1zvp2oV72IFlE-FsrDyey4h',
          callback: (token: string) => captchaToken = token,
          'expired-callback': () => captchaToken = ''
        });
      }
    };
    if (w.grecaptcha) render();
    else {
      w.portfolioCaptchaReady = render;
      const script = document.createElement('script');
      script.src = 'https://www.google.com/recaptcha/api.js?onload=portfolioCaptchaReady&render=explicit';
      script.async = true;
      script.defer = true;
      document.head.appendChild(script);
    }
  });

  async function submit(event: SubmitEvent) {
    event.preventDefault();
    if (!captchaToken || submitting) return;
    submitting = true;
    error = '';
    try {
      const response = await fetch('https://formspree.io/f/movwrrvo', {
        method: 'POST',
        headers: { 'Accept': 'application/json', 'Content-Type': 'application/json' },
        body: JSON.stringify({ email, message, 'g-recaptcha-response': captchaToken })
      });
      if (!response.ok) {
        const result = await response.json().catch(() => ({}));
        throw new Error(result.errors?.map((item: { message: string }) => item.message).join(' ') || 'Unable to send your message. Please try again.');
      }
      succeeded = true;
    } catch (e) {
      error = e instanceof Error ? e.message : 'Unable to send your message. Please try again.';
      (window as any).grecaptcha?.reset();
      captchaToken = '';
    } finally { submitting = false; }
  }
</script>

{#if succeeded}
  <div class="form-success"><h3>Thanks for getting in touch!</h3><p>Email successfully sent!</p><button onclick={() => window.scrollTo({ top: 0, behavior: 'smooth' })}>Back to the top</button></div>
{:else}
  <div class="form-wrap">
    <h2>Get in touch using the form</h2>
    <form onsubmit={submit}>
      <input bind:value={email} placeholder="Email" id="email" type="email" name="email" required />
      <textarea bind:value={message} required placeholder="Send a message to get started." id="message" name="message"></textarea>
      <div class="captcha" bind:this={widget}></div>
      {#if error}<p class="form-error" role="alert">{error}</p>{/if}
      <button type="submit" disabled={submitting || !email || !message || !captchaToken}>{submitting ? 'Sending…' : 'Submit'}</button>
    </form>
  </div>
{/if}
