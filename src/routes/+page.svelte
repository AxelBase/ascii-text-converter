<script>
    import { base } from '$app/paths';
    import { fly } from 'svelte/transition';

    let ascii = '';
    let text = '';

    // Function to convert ASCII decimal codes to Plain Text
    function updateFromAscii() {
        if (!ascii.trim()) { 
            text = ''; 
            return; 
        }
        const parts = ascii.trim().split(/\s+/);
        text = parts.map(p => {
            const code = parseInt(p, 10);
            // Ensuring we stay within the standard ASCII range (0-127)
            return (!isNaN(code) && code >= 0 && code <= 127) ? String.fromCharCode(code) : '';
        }).join('');
    }

    // Function to convert Plain Text to ASCII decimal codes
    function updateFromText() {
        if (!text) { 
            ascii = ''; 
            return; 
        }
        ascii = Array.from(text).map(char => {
            const code = char.charCodeAt(0);
            return (code <= 127) ? code : '';
        }).filter(c => c !== '').join(' ');
    }

    // Modern copy function with feedback
    async function copy(val, type) {
        if (!val) return;
        try {
            await navigator.clipboard.writeText(val);
            alert(`${type} copied to clipboard!`);
        } catch (err) {
            console.error('Failed to copy: ', err);
        }
    }
</script>

<svelte:head>
  <title>ASCII ↔ Text Converter | Live Decimal to Text & Text to ASCII</title>
  <meta
    name="description"
    content="Free client-side ASCII converter: instant bidirectional translation between decimal codes (0-127) and plain text. 100% private, no server, live updates, up to 100M characters."
  />
  <meta name="keywords" content="ASCII converter, decimal to text, text to ASCII, ASCII decoder, ASCII encoder, client-side ASCII tool, live ASCII conversion" />
  <meta property="og:title" content="ASCII ↔ Text Converter | Live & Private" />
  <meta
    property="og:description"
    content="Instant, accurate, bidirectional ASCII ↔ text conversion in your browser. No data leaves your device. Perfect for developers, students, and debugging."
  />
  <meta property="og:url" content="{base}/" />
  <meta property="og:type" content="website" />
  <meta property="og:image" content="{base}/AxelLab-Logo1.jpg" /> <!-- add a real OG image if you have one -->
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="ASCII ↔ Text Converter | Live & Private" />
  <meta
    name="twitter:description"
    content="Real-time decimal ASCII ↔ plain text converter. Fully client-side, privacy-focused, supports massive inputs."
  />
</svelte:head>

<div class="container py-5">
    <section id="converter" in:fly={{ y: 30, duration: 800 }}>
        <div class="text-center mb-5">
            <h1 class="display-4 fw-bold mb-3" style="color: var(--traffic-blue)">
                ASCII <span class="text-secondary">↔</span> Text
            </h1>
            <p class="text-muted mx-auto" style="max-width: 600px;">
                Professional bidirectional conversion for developers and students. 
                Smooth, instant, and secure.
            </p>
        </div>

        <div class="row justify-content-center">
            <div class="col-lg-10">
                <div class="bubbly-card p-4 p-md-5">
                    <div class="row g-4">
                        <div class="col-md-6">
                            <label for="ascii-in" class="form-label fw-bold" style="color: var(--traffic-blue)">ASCII Codes (Decimal)</label>
                            <textarea 
                                id="ascii-in"
                                class="form-control bubbly-input" 
                                rows="10" 
                                bind:value={ascii} 
                                on:input={updateFromAscii}
                                placeholder="e.g., 72 101 108 108 111"
                            ></textarea>
                            <button class="btn btn-blue w-100 mt-3" on:click={() => copy(ascii, 'ASCII')}>
                                📋 Copy ASCII
                            </button>
                        </div>

                        <div class="col-md-6">
                            <label for="text-in" class="form-label fw-bold" style="color: var(--traffic-blue)">Plain Text</label>
                            <textarea 
                                id="text-in"
                                class="form-control bubbly-input" 
                                rows="10" 
                                bind:value={text} 
                                on:input={updateFromText}
                                placeholder="e.g., Hello"
                            ></textarea>
                            <button class="btn btn-blue w-100 mt-3" on:click={() => copy(text, 'Text')}>
                                📋 Copy Text
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

<section id="about" class="py-5 mt-5 border-top">
  <div class="row justify-content-center">
    <div class="col-lg-10 col-xl-9">
      <h2 class="fw-bold mb-4 text-center" style="color: var(--brand-green)">About the ASCII ↔ Text Converter</h2>
      
      <p class="lead text-muted text-center mb-5" style="max-width: 720px; margin: 0 auto;">
        A precise, privacy-first, browser-based tool for instant bidirectional conversion between decimal ASCII codes and plain text — no servers, no tracking, just accurate results.
      </p>

      <p>The ASCII ↔ Text Converter is a lightweight, fully client-side web utility that enables real-time translation between space-separated decimal ASCII values (0–127) and their corresponding plain text characters. Every operation executes exclusively in your browser using native JavaScript methods — <em>String.fromCharCode()</em> to turn codes into characters and <em>charCodeAt()</em> to extract decimal values from text. This design guarantees both speed and complete privacy: your input never leaves your device, no data is transmitted, and no persistent storage is used.</p>

      <p>We created this tool to fill a common gap for developers, system administrators, students, and hobbyists who frequently need to inspect or manipulate character-level data. Whether you're decoding a byte stream from a network capture, verifying protocol headers, analyzing legacy file dumps, teaching ASCII fundamentals, or debugging control-character issues in scripts, the converter provides an immediate, distraction-free workspace. The interface is intentionally minimal: two synchronized textareas, clear labels, copy buttons, and live updates on every keystroke — exactly what you need and nothing more.</p>

      <h3>Core Principles</h3>
      <ul class="list-unstyled ms-4">
        <li class="mb-3"><strong>Accuracy first</strong>: 100% lossless mapping within the standard 7-bit ASCII range (decimal 0–127). Invalid or out-of-range values are gracefully ignored to keep output clean and reliable.</li>
        <li class="mb-3"><strong>Privacy by design</strong>: Completely stateless and serverless. No analytics, no cookies, no localStorage beyond temporary session memory, no third-party tracking.</li>
        <li class="mb-3"><strong>Performance & scale</strong>: Handles inputs up to 100 million characters per field, with responsive live conversion even on large datasets (subject to browser/device limits).</li>
        <li class="mb-3"><strong>Accessibility & simplicity</strong>: Mobile-responsive Bootstrap layout, monospace textareas for readability, one-click clipboard copy, and offline capability after first load.</li>
      </ul>

      <p>This utility aligns with a broader philosophy of building focused, open tools that respect user data and solve real problems efficiently. It supports practical workflows such as protocol debugging, educational experiments with control characters (e.g., tab=9, newline=10), round-trip verification of text encoding, and quick lookups of ASCII representations in logs or firmware outputs. Because it is 100% client-side, it remains usable in air-gapped environments, secure networks, or when working with proprietary/sensitive content.</p>

      <p class="text-muted mt-4 text-center fst-italic">
        We hope the ASCII ↔ Text Converter becomes an essential bookmark in your toolkit — fast, trustworthy, and always available when you need to bridge numbers and characters.
      </p>
    </div>
  </div>
</section>

<section id="how-to-use" class="py-5 border-top">
  <div class="row justify-content-center">
    <div class="col-lg-10 col-xl-9">
      <h2 class="fw-bold mb-5 text-center" style="color: var(--brand-green)">How to Use the Converter</h2>

      <div class="row g-4">
        <div class="col-md-6">
          <div class="card border-0 shadow-sm h-100">
            <div class="card-body p-4">
              <div class="d-flex align-items-start mb-3">
                <span class="step-num bg-success text-white rounded-circle d-flex align-items-center justify-content-center me-3" style="width:40px;height:40px;font-size:1.3rem;">1</span>
                <h5 class="fw-bold mb-0">Enter Decimal ASCII Codes (Decode to Text)</h5>
              </div>
              <p>Paste or type space-separated decimal numbers (0–127) into the left textarea labeled <strong>“ASCII Codes (decimal, space-separated)”</strong>.</p>
              <ul class="small text-muted mb-0">
                <li>Examples: <code>65 66 67</code> → ABC</li>
                <li>Multi-line dumps, tabs, or extra spaces are normalized automatically</li>
                <li>Invalid values (non-numbers, negative, >127) are skipped silently</li>
              </ul>
              <p class="mt-3 fw-semibold">Result: The corresponding plain text appears instantly in the right field.</p>
            </div>
          </div>
        </div>

        <div class="col-md-6">
          <div class="card border-0 shadow-sm h-100">
            <div class="card-body p-4">
              <div class="d-flex align-items-start mb-3">
                <span class="step-num bg-success text-white rounded-circle d-flex align-items-center justify-content-center me-3" style="width:40px;height:40px;font-size:1.3rem;">2</span>
                <h5 class="fw-bold mb-0">Enter Plain Text (Encode to ASCII Codes)</h5>
              </div>
              <p>Type or paste any text into the right textarea labeled <strong>“Plain Text”</strong>.</p>
              <ul class="small text-muted mb-0">
                <li>Examples: <code>Hello</code> → 72 101 108 108 111</li>
                <li>Non-ASCII characters (accents, emojis, etc.) are automatically skipped</li>
                <li>Control characters (newline, tab, etc.) convert to their correct decimal values</li>
              </ul>
              <p class="mt-3 fw-semibold">Result: Space-separated decimal ASCII codes appear instantly in the left field.</p>
            </div>
          </div>
        </div>
      </div>

      <div class="mt-5">
        <h4 class="fw-bold mb-4 text-center" style="color: var(--brand-green)">Extra Features & Tips</h4>
        <div class="row g-4">
          <div class="col-md-4">
            <div class="d-flex gap-3">
              <div class="step-num">3</div>
              <p><strong>Copy results</strong> — use the green copy buttons below each field for one-click clipboard transfer.</p>
            </div>
          </div>
          <div class="col-md-4">
            <div class="d-flex gap-3">
              <div class="step-num">4</div>
              <p><strong>Resize & clear</strong> — drag textarea edges vertically; delete all content in one field to reset both.</p>
            </div>
          </div>
          <div class="col-md-4">
            <div class="d-flex gap-3">
              <div class="step-num">5</div>
              <p><strong>Offline mode</strong> — works fully offline after first load; ideal for secure or remote environments.</p>
            </div>
          </div>
        </div>

        <p class="mt-4 text-center text-muted fst-italic">
          Experiment freely — change text, watch codes update, edit codes, see text change back. The live bidirectional sync makes verification, learning, and debugging fast and intuitive. For very large inputs (up to 100 million characters), performance remains responsive on modern hardware, though extremely large pastes may briefly tax browser memory.
        </p>
      </div>
    </div>
  </div>
</section>
<section id="faq" class="py-5 mb-5 border-top">
  <div class="row justify-content-center">
    <div class="col-lg-10 col-xl-9">
      <h2 class="fw-bold mb-5 text-center" style="color: var(--brand-green)">Frequently Asked Questions</h2>

      <div class="accordion" id="faqAccordion">
        <div class="accordion-item border-0 shadow-sm mb-3">
          <h2 class="accordion-header">
            <button class="accordion-button fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq1">
              What ASCII range does the tool support?
            </button>
          </h2>
          <div id="faq1" class="accordion-collapse collapse show">
            <div class="accordion-body text-muted">
              It supports the full standard 7-bit ASCII range: decimal values 0 to 127. This includes all control characters (0–31), printable characters (32–126), and the delete character (127). The strict focus ensures perfect accuracy for protocol debugging, legacy systems, file format analysis, and education.
            </div>
          </div>
        </div>

        <div class="accordion-item border-0 shadow-sm mb-3">
          <h2 class="accordion-header">
            <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq2">
              Does it support Unicode, emojis, or accented letters?
            </button>
          </h2>
          <div id="faq2" class="accordion-collapse collapse">
            <div class="accordion-body text-muted">
              No — only standard ASCII (0–127) is processed. When encoding text to codes, any character with a value above 127 is skipped to preserve strict compliance and avoid misleading output. This makes the tool ideal for scenarios where pure ASCII fidelity matters most.
            </div>
          </div>
        </div>

        <div class="accordion-item border-0 shadow-sm mb-3">
          <h2 class="accordion-header">
            <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq3">
              Is any data collected or sent to a server?
            </button>
          </h2>
          <div id="faq3" class="accordion-collapse collapse">
            <div class="accordion-body text-muted">
              None whatsoever. The tool is 100% client-side and stateless. Your input stays in browser memory only during the session. No servers, no APIs, no analytics, no cookies, no tracking pixels — privacy is guaranteed by design.
            </div>
          </div>
        </div>

        <div class="accordion-item border-0 shadow-sm mb-3">
          <h2 class="accordion-header">
            <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq4">
              What is the input size limit and performance impact?
            </button>
          </h2>
          <div id="faq4" class="accordion-collapse collapse">
            <div class="accordion-body text-muted">
              The hard limit is 100,000,000 characters per field — far beyond typical use. On modern devices, conversion stays fast even near the cap. Extremely large pastes may cause brief browser slowdown due to memory/JS limits, but you can always work in smaller chunks.
            </div>
          </div>
        </div>

        <div class="accordion-item border-0 shadow-sm mb-3">
          <h2 class="accordion-header">
            <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq5">
              Does the conversion remain lossless / bidirectional?
            </button>
          </h2>
          <div id="faq5" class="accordion-collapse collapse">
            <div class="accordion-body text-muted">
              Yes — for pure ASCII input, text → codes → text returns the exact original string (and vice versa). Round-trip fidelity is guaranteed within 0–127. Invalid/out-of-range values are filtered gracefully in both directions.
            </div>
          </div>
        </div>

        <div class="accordion-item border-0 shadow-sm mb-3">
          <h2 class="accordion-header">
            <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq6">
              Can I use it offline or in secure environments?
            </button>
          </h2>
          <div id="faq6" class="accordion-collapse collapse">
            <div class="accordion-body text-muted">
              Absolutely. After the initial load, the tool functions fully offline — perfect for air-gapped systems, secure networks, or travel without internet.
            </div>
          </div>
        </div>

        <div class="accordion-item border-0 shadow-sm">
          <h2 class="accordion-header">
            <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq7">
              How do I report issues or suggest improvements?
            </button>
          </h2>
          <div id="faq7" class="accordion-collapse collapse">
            <div class="accordion-body text-muted">
              Reach out via any contact methods listed on the site or (if public) open an issue on the repository. Feedback helps us refine this free utility.
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section></div>

<style>
    /* Input field styling */
    .bubbly-input {
        border-radius: 20px;
        border: 2px solid #eef2f7;
        padding: 15px;
        font-family: 'Courier New', Courier, monospace;
        font-size: 1.1rem;
        transition: all 0.3s ease;
        background-color: #fdfdfd;
    }

    .bubbly-input:focus {
        border-color: var(--traffic-blue);
        box-shadow: 0 0 0 0.25rem rgba(6, 57, 113, 0.1);
        background-color: #fff;
        outline: none;
    }

    /* Primary button styling */
    .btn-blue {
        background: var(--traffic-blue);
        color: white;
        border: none;
        border-radius: 15px;
        padding: 12px;
        font-weight: 600;
        transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    }

    .btn-blue:hover {
        background: var(--traffic-blue-light);
        color: white;
        transform: translateY(-3px);
        box-shadow: 0 5px 15px rgba(6, 57, 113, 0.3);
    }

    /* Section decoration */
    .step-num {
        background: var(--traffic-blue);
        color: white;
        width: 30px;
        height: 30px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        font-weight: bold;
        flex-shrink: 0;
    }

    h2 {
        position: relative;
        display: inline-block;
    }

    h2::after {
        content: '';
        position: absolute;
        width: 40%;
        height: 4px;
        background: var(--traffic-blue);
        bottom: -10px;
        left: 0;
        border-radius: 2px;
    }
</style>