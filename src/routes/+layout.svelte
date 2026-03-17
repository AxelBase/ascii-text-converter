<script lang="ts">
    import "../app.css";
    import { base } from '$app/paths';
    import { fly, fade } from 'svelte/transition';
    
    const currentYear = new Date().getFullYear();
    let isDropdownOpen = false;
    
    function toggleDropdown() { isDropdownOpen = !isDropdownOpen; }
    function closeDropdown() { isDropdownOpen = false; }
    
    function clickOutside(node: HTMLElement) {
        const handleClick = (event: MouseEvent) => {
            if (node && !node.contains(event.target as Node)) {
                node.dispatchEvent(new CustomEvent('click_outside'));
            }
        };
        document.addEventListener('click', handleClick, true);
        return {
            destroy() { document.removeEventListener('click', handleClick, true); }
        };
    }
</script>

<header class="custom-navbar sticky-top shadow-sm">
    <nav class="container d-flex justify-content-between align-items-center py-3">
        <div class="d-flex align-items-center gap-3">
            <a href="{base}/" class="d-flex align-items-center text-decoration-none brand-group">
                <img src="{base}/AxelLab-Logo.ico" alt="Logo" class="logo-img" />
                <span class="brand-name ms-2">AxelBase</span>
            </a>

            <div class="position-relative" use:clickOutside on:click_outside={closeDropdown}>
                <button 
                    class="coffee-btn d-flex align-items-center gap-2"
                    on:click={toggleDropdown}
                >
                    <span class="d-none d-md-inline">Buy me a coffee</span>
                </button>

                {#if isDropdownOpen}
                    <div class="coffee-dropdown" transition:fly={{ y: 10, duration: 300 }}>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank"><span>$3</span> Small Coffee</a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank"><span>$5</span> Medium Coffee</a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank"><span>$10</span> Large Coffee</a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" class="custom-amt">Custom Amount</a>
						            <a
              href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9?label=AxelBase&message=Buy%20me%20a%20coffee"
              on:click={closeDropdown}
              class="custom-amt"
            >
              Buy via Crypto (Bitcoin)
            </a>

                    </div>
                {/if}
            </div>
        </div>

        <ul class="nav-links d-none d-lg-flex m-0 list-unstyled gap-4">
            <li><a href="{base}/">Home</a></li>
            <li><a href="{base}/#about">About</a></li>
            <li><a href="{base}/#how-to-use">How to use</a></li>
            <li><a href="{base}/#faq">FAQ</a></li>
            <li><a href="{base}/blog" class="blog-link">Blog</a></li>
        </ul>
    </nav>
</header>

<main>
    <slot />
</main>

<footer class="fixed-footer">
    <div class="container d-flex flex-column flex-md-row justify-content-between align-items-center">
        <p class="m-0">© {currentYear} AxelBase ASCII to Text Converter</p>
        <div class="d-flex gap-4">
            <a href="{base}/privacy">Privacy Policy</a>
            <a href="{base}/terms">Terms</a>
        </div>
    </div>
</footer>

<style>
    .custom-navbar {
        background: var(--glass-white);
        backdrop-filter: blur(10px);
        border-bottom: 1px solid rgba(6, 57, 113, 0.1);
    }

    .logo-img { height: 45px; transition: transform 0.5s ease; }
    .brand-group:hover .logo-img { transform: rotate(15deg) scale(1.1); }
    
    .brand-name {
        font-weight: 700;
        font-size: 1.5rem;
        color: var(--traffic-blue);
    }

    /* Coffee Button */
    .coffee-btn {
        background: var(--traffic-blue);
        color: white;
        border: none;
        padding: 8px 20px;
        border-radius: 50px;
        font-weight: 600;
        box-shadow: 0 4px 15px rgba(6, 57, 113, 0.2);
    }

    .coffee-btn:hover {
        background: var(--traffic-blue-light);
        transform: scale(1.05);
    }

    .coffee-dropdown {
        position: absolute;
        top: 120%;
        left: 0;
        width: 220px;
        background: white;
        border-radius: 20px;
        overflow: hidden;
        box-shadow: 0 10px 30px rgba(0,0,0,0.15);
        z-index: 1001;
    }

    .coffee-dropdown a {
        display: flex;
        justify-content: space-between;
        padding: 12px 20px;
        text-decoration: none;
        color: #444;
        font-weight: 500;
    }

    .coffee-dropdown a:hover {
        background: #f8f9fa;
        color: var(--traffic-blue);
        padding-left: 25px;
    }

    .coffee-dropdown span { color: var(--traffic-blue); font-weight: 700; }
    .custom-amt { border-top: 1px solid #eee; }

    /* Nav Links */
    .nav-links a {
        text-decoration: none;
        color: #555;
        font-weight: 600;
        position: relative;
    }

    .nav-links a:after {
        content: '';
        position: absolute;
        width: 0;
        height: 2px;
        bottom: -5px;
        left: 0;
        background-color: var(--traffic-blue);
        transition: width 0.3s;
    }

    .nav-links a:hover { color: var(--traffic-blue); }
    .nav-links a:hover:after { width: 100%; }

    .blog-link {
        background: rgba(6, 57, 113, 0.08);
        padding: 5px 15px;
        border-radius: 12px;
    }

    /* Footer */
    .fixed-footer {
        position: relative;
        bottom: 0;
        width: 100%;
        background: var(--traffic-blue);
        color: white;
        padding: 15px 0;
        font-size: 0.9rem;
        z-index: 1000;
    }

    .fixed-footer a { color: rgba(255,255,255,0.8); text-decoration: none; }
    .fixed-footer a:hover { color: white; }
</style>