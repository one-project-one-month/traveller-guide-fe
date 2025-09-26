<script lang="ts">
	import ThemeButton from '$lib/components/ThemeButton.svelte';
	import { Button } from '$lib/components/ui/button';
</script>

<div class="p-4">
	<h1>Welcome to SvelteKit</h1>
	<p>
		Visit <a href="https://svelte.dev/docs/kit">svelte.dev/docs/kit</a> to read the documentation
	</p>
	<Button variant="default">Default</Button>
	<ThemeButton />
</div>
