<script>
	import '../app.css';
</script>

<main>
	<slot />
</main>

<style>
	:global(html, body) {
		height: 100%;
		margin: 0;
		padding: 0;
		overflow: hidden;
	}

	main {
		height: 100vh;
		width: 100vw;
	}
</style>
