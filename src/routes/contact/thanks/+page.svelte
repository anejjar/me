<script lang="ts">
	import PortfolioItem from '$lib/components/PortfolioItem.svelte';
	import { reveal } from '$lib/actions/reveal';
	import { projects, site, socials } from '$lib/config';

	const xUrl = socials.find((s) => s.url.includes('x.com'))?.url ?? 'https://x.com/anejjarlhoucine';
	const linkedinUrl = socials.find((s) => s.url.includes('linkedin.com'))?.url ?? 'https://www.linkedin.com/in/anejjar/';
</script>

<svelte:head>
	<title>Thanks — ANEJJAR Elhoucine</title>
	<meta name="robots" content="noindex" />
</svelte:head>

<!-- Thank you -->
<section class="container-custom py-16 md:py-24">
	<div class="max-w-2xl mx-auto text-center" role="status">
		<div class="grid place-items-center w-16 h-16 mx-auto mb-6 rounded-full bg-accent-muted text-accent">
			<svg class="w-8 h-8" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24" aria-hidden="true">
				<path stroke-linecap="round" stroke-linejoin="round" d="m4.5 12.75 6 6 9-13.5" />
			</svg>
		</div>
		<h1 class="text-4xl md:text-5xl font-bold mb-4">Thanks — message received!</h1>
		<p class="text-lg text-text-50 mb-8">
			I'll get back to you within 24 hours. Want to skip the wait? Book a quick call.
		</p>
		<div class="flex flex-col sm:flex-row gap-3 justify-center">
			<a href={site.bookingUrl} target="_blank" rel="noopener noreferrer" class="btn-primary">Book a 15-min call</a>
			<a href="/" class="btn-secondary">Back to home</a>
		</div>
	</div>
</section>

<!-- Follow -->
<section class="container-custom pb-16 md:pb-24">
	<div class="card p-6 md:p-8 max-w-2xl mx-auto flex flex-col md:flex-row md:items-center justify-between gap-6" use:reveal>
		<div>
			<h2 class="text-xl font-semibold mb-1">While you wait, follow along</h2>
			<p class="text-sm text-text-50">I share what I'm building, tips and new projects.</p>
		</div>
		<div class="flex flex-col sm:flex-row gap-3 shrink-0">
			<a href={xUrl} target="_blank" rel="noopener noreferrer" class="btn-secondary" aria-label="Follow on X">
				<svg class="w-4 h-4" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
					<path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z" />
				</svg>
				@anejjarlhoucine
			</a>
			<a href={linkedinUrl} target="_blank" rel="noopener noreferrer" class="btn-secondary" aria-label="Connect on LinkedIn">
				<svg class="w-4 h-4" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
					<path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 1 1 0-4.125 2.062 2.062 0 0 1 0 4.125zM7.119 20.452H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z" />
				</svg>
				LinkedIn
			</a>
		</div>
	</div>
</section>

<!-- Work -->
<section class="section border-t border-bg-100">
	<div class="container-custom">
		<div class="mb-12 md:mb-16" use:reveal>
			<span class="eyebrow">Selected work</span>
			<h2 class="section-title">Products I've shipped</h2>
			<p class="section-subtitle">Real products, live in production and used by real people.</p>
		</div>
		<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
			{#each projects as project, i}
				<div class="h-full" use:reveal={i * 80}><PortfolioItem {project} /></div>
			{/each}
		</div>
	</div>
</section>
