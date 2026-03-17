<script lang="ts">
    import { base } from '$app/paths';
    import { fly } from 'svelte/transition';

    const posts = [
        {
            href: '/blog/posts/post1',
            title: 'Introducing the ASCII ↔ Text Converter',
            description: 'An overview of this fully client-side, privacy-focused utility for instant bidirectional conversion between decimal ASCII codes and readable text.',
            tag: 'News'
        },
        {
            href: '/blog/posts/post2',
            title: 'How Live Conversion Works in the Browser',
            description: 'A technical look at real-time bidirectional updates using String.fromCharCode() and charCodeAt(), including event handling.',
            tag: 'Technical'
        },
        {
            href: '/blog/posts/post3',
            title: 'Getting Started: Using the Converter Effectively',
            description: 'Step-by-step guide to entering decimal codes, typing plain text, and using the copy-to-clipboard buttons for quick workflows.',
            tag: 'Guide'
        },
        {
            href: '/blog/posts/post4',
            title: 'Understanding Conversion Accuracy and Edge Cases',
            description: 'Explaining exact mapping for ASCII 0–127, graceful handling of invalid decimals, and why the tool guarantees 100% lossless results.',
            tag: 'Security'
        },
        {
            href: '/blog/posts/post5',
            title: 'Handling Large Inputs and Performance Tips',
            description: 'Insights into processing up to 100 million characters and why live updates remain responsive despite massive data loads.',
            tag: 'Performance'
        },
        {
            href: '/blog/posts/post6',
            title: 'Practical Use Cases for Developers and Students',
            description: 'Real-world scenarios: debugging binary data, analyzing protocol messages, and learning character encoding effectively.',
            tag: 'Education'
        },
        {
            href: '/blog/posts/post7',
            title: 'Advanced Techniques: Custom Workflows',
            description: 'Tips for combining the converter with other tools—scripting decimal dumps and inspecting control characters (0–31).',
            tag: 'Advanced'
        }
    ];
</script>

<svelte:head>
    <title>Blog | AxelBase Insights</title>
    <meta name="description" content="Explore guides, technical explanations, and practical tips for using the live ASCII ↔ Text Converter utility." />
</svelte:head>

<div class="container py-5 blog-index">
    <header class="blog-header text-center mb-5" in:fly={{ y: -20, duration: 600 }}>
        <h1 class="display-4 fw-bold mb-3" style="color: var(--traffic-blue)">
            AxelBase <span class="text-muted">Insights</span>
        </h1>
        <p class="lead text-muted mx-auto" style="max-width: 720px;">
            In-depth articles on character encoding, browser performance, and privacy-first developer tools.
            Built for the modern web—100% private, 100% client-side.
        </p>
    </header>

    <div class="posts-grid">
        {#each posts as post, i}
            <div in:fly={{ y: 20, duration: 600, delay: i * 100 }}>
                <a href="{base}{post.href}" class="card post-card h-100">
                    <div class="card-body p-4 d-flex flex-column">
                        <div class="tag-badge mb-3">{post.tag}</div>
                        <h2 class="post-title h4 fw-bold mb-3">
                            {post.title}
                        </h2>
                        <p class="post-description text-muted flex-grow-1">
                            {post.description}
                        </p>
                        <div class="read-more-wrapper mt-3">
                            <span class="read-more">
                                Read Article <i class="bi bi-arrow-right ms-1"></i>
                            </span>
                        </div>
                    </div>
                </a>
            </div>
        {/each}
    </div>
</div>

<style>
    .blog-index {
        padding-bottom: 8rem;
    }

    .blog-header {
        padding-bottom: 3rem;
    }

    .posts-grid {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
        gap: 2rem;
    }

    .post-card {
        text-decoration: none;
        background: white;
        border-radius: 25px; /* Bubbly shape */
        border: 2px solid transparent;
        box-shadow: 0 10px 30px rgba(6, 57, 113, 0.05);
        transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        overflow: hidden;
    }

    .post-card:hover {
        transform: translateY(-8px) scale(1.02);
        box-shadow: 0 20px 40px rgba(6, 57, 113, 0.12);
        border-color: rgba(6, 57, 113, 0.1);
    }

    .tag-badge {
        display: inline-block;
        padding: 4px 12px;
        background: rgba(6, 57, 113, 0.08);
        color: var(--traffic-blue);
        font-size: 0.75rem;
        font-weight: 700;
        text-transform: uppercase;
        letter-spacing: 1px;
        border-radius: 10px;
    }

    .post-title {
        color: #222;
        line-height: 1.3;
        transition: color 0.3s ease;
    }

    .post-card:hover .post-title {
        color: var(--traffic-blue);
    }

    .post-description {
        font-size: 0.95rem;
        line-height: 1.6;
    }

    .read-more {
        color: var(--traffic-blue);
        font-weight: 700;
        font-size: 0.9rem;
        display: flex;
        align-items: center;
        transition: gap 0.3s ease;
    }

    .post-card:hover .read-more {
        gap: 10px;
    }

    /* Arrow Icon Simulation if Bootstrap Icons aren't loaded */
    .read-more::after {
        content: ' →';
        transition: transform 0.3s ease;
    }

    .post-card:hover .read-more::after {
        transform: translateX(5px);
    }

    @media (max-width: 768px) {
        .posts-grid {
            grid-template-columns: 1fr;
        }
    }
</style>