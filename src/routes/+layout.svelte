<script lang="ts">
	import './styles.css';
	import { PUBLIC_UMAMI_WEBSITE_ID, PUBLIC_UMAMI_WEBSITE_URL } from '$env/static/public';
	import type { Snippet } from 'svelte';

	let { children }: { children: Snippet } = $props();
</script>

<svelte:head>
	<!-- Umami Analytics Tracking Tags -->
	<script
		async
		defer
		data-website-id={PUBLIC_UMAMI_WEBSITE_ID}
		src={PUBLIC_UMAMI_WEBSITE_URL}
	></script>
</svelte:head>

<main>
	{@render children()}
</main>
