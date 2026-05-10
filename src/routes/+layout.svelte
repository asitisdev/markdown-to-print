<script lang="ts">
	import { page } from '$app/state';
	import '$lib/layout.css';

	let { children } = $props();

	$effect(() => {
		document.documentElement.lang = page.data.lang || 'en';
	});
</script>

{@render children()}
