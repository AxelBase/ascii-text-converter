<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Privacy Policy | ASCII ↔ Text Converter</title>
  <meta
    name="description"
    content="Our privacy policy for the ASCII ↔ Text Converter – a 100% client-side tool with zero data collection."
  />
  <meta property="og:title" content="Privacy Policy | ASCII ↔ Text Converter" />
  <meta
    property="og:description"
    content="Our privacy policy for the ASCII ↔ Text Converter – a 100% client-side tool with zero data collection."
  />
  <meta property="og:url" content="{base}/privacy" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container py-5 post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Privacy Policy</p>
  </div>

  <article class="prose">
    <h1>Privacy Policy</h1>

    <p class="post-meta">Effective Date: March 10, 2026</p>

    <h2>1. Introduction</h2>
    <p>Welcome to the <strong>ASCII ↔ Text Converter</strong>, a simple, open-source, client-side web utility. This Privacy Policy explains our practices regarding any information related to your use of the tool. We are deeply committed to user privacy and operate on a strict <strong>zero-data-collection</strong> model. Because the entire application runs exclusively in your browser, <strong>we never collect, store, transmit, or process any personal data or input content</strong>.</p>

    <h2>2. Information We Do Not Collect</h2>
    <p>We do not collect any of the following:</p>
    <ul>
      <li><strong>Personal Identifiable Information (PII)</strong> — names, email addresses, IP addresses, or any identifiers</li>
      <li><strong>Usage or Analytics Data</strong> — no tracking of visits, session duration, clicks, or behavior</li>
      <li><strong>Input Content</strong> — ASCII codes or text you enter is processed <strong>only locally</strong> in your browser and never leaves your device</li>
      <li><strong>Device or Browser Information</strong> — no logging of user-agent strings, screen resolution, location, or hardware details</li>
    </ul>
    <p>All conversion logic (using <em>String.fromCharCode</em> and <em>charCodeAt</em>) executes entirely client-side. There are no servers, APIs, or external endpoints involved.</p>

    <h2>3. How the Tool Operates</h2>
    <p>When you use the converter:</p>
    <ul>
      <li>All processing happens in your browser’s JavaScript engine</li>
      <li>Any text you type or paste remains in memory only for the duration of your session</li>
      <li>Copy-to-clipboard functionality uses the browser’s native Clipboard API</li>
      <li>The page may use temporary browser memory, but nothing is persisted after refresh or tab closure</li>
    </ul>
    <p>This architecture guarantees <strong>complete data isolation</strong> — your content is never exposed to us or any third party.</p>

    <h2>4. Third-Party Services & CDNs</h2>
    <p>We use Bootstrap via public CDN for styling. CDNs do not receive or store your input data. No analytics, advertising, or tracking scripts are included. The tool is fully static and hosted on GitHub Pages.</p>

    <h2>5. Cookies & Tracking Technologies</h2>
    <p><strong>No cookies</strong>, localStorage, sessionStorage, or any tracking technologies are used. The application is completely <strong>stateless</strong>.</p>

    <h2>6. Data Security</h2>
    <p>Since we collect nothing, there is no data to secure on our end. We recommend you:</p>
    <ul>
      <li>Use up-to-date browsers with good security defaults</li>
      <li>Avoid pasting highly sensitive content into any web tool (even client-side ones)</li>
      <li>Clear your clipboard after copying results if needed</li>
    </ul>

    <h2>7. Children’s Privacy</h2>
    <p>The tool is not directed to children under 13. We do not knowingly process data from children.</p>

    <h2>8. Changes to This Policy</h2>
    <p>We may revise this Privacy Policy occasionally. Updates will appear here with a new effective date. Continued use constitutes acceptance of changes.</p>

    <p class="italic-note">By using the ASCII ↔ Text Converter, you acknowledge that <strong>no personal data is ever collected</strong>. Your privacy is protected by design.</p>
  </article>
</div>

<style>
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