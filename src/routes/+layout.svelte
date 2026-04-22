<script lang="ts">
	import { browser } from '$app/environment';
	import { onMount } from 'svelte';
	import './layout.css';

	let { children } = $props();

	onMount(() => {
		if (!browser || !('serviceWorker' in navigator)) return;

		void navigator.serviceWorker.register('/service-worker.js');
	});
</script>

<svelte:head>
	<title>Display Text</title>
	<meta name="theme-color" content="#000000" />
	<meta name="apple-mobile-web-app-capable" content="yes" />
	<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
	<link rel="manifest" href="/manifest.webmanifest" />
	<link rel="icon" href="/icon-192.png" sizes="192x192" type="image/png" />
	<link rel="apple-touch-icon" href="/icon-192.png" />
</svelte:head>
{@render children()}
