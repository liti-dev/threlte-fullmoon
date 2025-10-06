<script>
	import { Canvas } from '@threlte/core';
	import Scene from '$lib/components/Scene.svelte';
</script>

<Canvas>
	<!-- Completely black background -->
	<Scene />
</Canvas>

<style>
	:global(canvas) {
		display: block;
	}
</style>
