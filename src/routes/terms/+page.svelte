<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Terms and Conditions | ASCII ↔ Text Converter</title>
  <meta
    name="description"
    content="Terms of use for the ASCII ↔ Text Converter – a free, client-side, no-warranty utility."
  />
  <meta property="og:title" content="Terms and Conditions | ASCII ↔ Text Converter" />
  <meta
    property="og:description"
    content="Terms of use for the ASCII ↔ Text Converter – a free, client-side, no-warranty utility."
  />
  <meta property="og:url" content="{base}/terms" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container py-5 post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Terms and Conditions</p>
  </div>

  <article class="prose">
    <h1>Terms and Conditions</h1>

    <p class="post-meta">Effective Date: March 10, 2026</p>

    <h2>1. Acceptance of Terms</h2>
    <p>By accessing or using the <strong>ASCII ↔ Text Converter</strong> (the “Tool”), you agree to be bound by these Terms and Conditions. If you do not agree, please do not use the Tool. These terms may be updated; continued use constitutes acceptance of changes.</p>

    <h2>2. Description of Service</h2>
    <p>The Tool is a free, open-source, <strong>client-side</strong> web utility that converts between decimal ASCII codes and plain text in real time. All processing occurs in your browser using standard JavaScript methods. There is no server, account creation, login, or data submission required or possible.</p>

    <h2>3. Permitted Use</h2>
    <p>You may use the Tool for:</p>
    <ul>
      <li>Personal, educational, or professional conversion of ASCII codes and text</li>
      <li>Debugging, learning, or data inspection purposes</li>
      <li>Non-commercial and commercial internal use (no resale or redistribution of the Tool itself)</li>
    </ul>

    <h2>4. Prohibited Use</h2>
    <p>You agree <strong>not</strong> to:</p>
    <ul>
      <li>Attempt to reverse-engineer, decompile, or extract source code (beyond what is already public)</li>
      <li>Use the Tool to process or transmit illegal, harmful, or infringing content</li>
      <li>Impersonate any person or misrepresent affiliation</li>
      <li>Interfere with the Tool’s availability (e.g., via denial-of-service attempts)</li>
    </ul>

    <h2>5. No Data Collection – Your Responsibility</h2>
    <p>As a purely client-side application, we do not collect, store, or have access to any data you input. <strong>You are solely responsible</strong> for:</p>
    <ul>
      <li>Any sensitive or confidential information you choose to enter</li>
      <li>Securing your device and browser environment</li>
      <li>Any content you copy or export from the Tool</li>
    </ul>

    <h2>6. Intellectual Property</h2>
    <p>The Tool and its design are provided as-is. You may fork, modify, or host your own copy under applicable open-source licenses (if source is public). Our branding and domain remain our property.</p>

    <h2>7. Disclaimer of Warranties</h2>
    <p>The Tool is provided “<strong>as is</strong>” and “as available” without warranties of any kind, express or implied, including but not limited to accuracy, reliability, fitness for a particular purpose, or non-infringement. We do not guarantee that the Tool will be error-free, uninterrupted, or suitable for your needs.</p>

    <h2>8. Limitation of Liability</h2>
    <p>To the fullest extent permitted by law, we shall not be liable for any indirect, incidental, special, consequential, or punitive damages arising from use of or inability to use the Tool — even if advised of the possibility of such damages.</p>

    <h2>9. Termination</h2>
    <p>We may discontinue or restrict access to the Tool at any time without notice or liability.</p>

    <h2>10. Governing Law</h2>
    <p>These Terms are governed by the laws of the jurisdiction where the site is hosted, without regard to conflict-of-law principles.</p>

    <p class="italic-note">By using the ASCII ↔ Text Converter you accept these terms. Thank you for choosing a privacy-respecting, client-side tool.</p>
  </article>
</div>

<style>
  /* Identical style to privacy page – copy if you want to keep them consistent */
  .post-layout {
    max-width: 800px;
    padding-top: 2rem;
    padding-bottom: 4rem;
  }

  .breadcrumbs {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
    font-size: 0.9rem;
    color: #6c757d;
  }

  .breadcrumbs a {
    color: var(--brand-green);
  }

  .breadcrumbs a:hover {
    text-decoration: underline;
  }

  .breadcrumbs p {
    margin: 0;
  }

  .prose {
    line-height: 1.8;
  }

  .prose .post-meta {
    color: #6c757d;
    font-size: 0.9rem;
    margin-bottom: 2rem;
    border-bottom: 1px solid #dee2e6;
    padding-bottom: 1rem;
  }

  .prose h1,
  .prose h2 {
    color: var(--brand-green);
  }

  .prose h1 {
    font-size: 2.5rem;
    margin-bottom: 0.5rem;
  }

  .prose h2 {
    margin-top: 2.5rem;
    border-bottom: 1px solid #dee2e6;
    padding-bottom: 0.5rem;
  }

  .prose p {
    color: #212529;
  }

  .prose ul {
    list-style-type: '→ ';
    padding-left: 1.5rem;
    color: #212529;
  }

  .prose ul li::marker {
    color: var(--brand-green);
  }

  .prose ul li {
    padding-left: 0.5rem;
    margin-bottom: 0.5rem;
  }

  .prose .italic-note {
    font-style: italic;
    color: #6c757d;
    text-align: center;
    margin-top: 3rem;
  }
</style>