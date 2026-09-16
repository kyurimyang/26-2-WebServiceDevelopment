<!-- src/routes/+layout.svelte -->
<script>
  import { page } from '$app/state';

  let { children } = $props();

  let path = $derived(page.url.pathname);
</script>

<svelte:head>
  <title>KYURIM's Mini Portfolio</title>
  <meta name="description" content="SvelteKit + Vercel mini portfolio" />
</svelte:head>

<nav>
  <a href="/" class:active={path === '/'}>Home</a>
  <a href="/about" class:active={path === '/about'}>About</a>
  <a href="/projects" class:active={path.startsWith('/projects')}>Projects</a>
</nav>

<main>
  {@render children()}
</main>

<style global>
  @import '../app.css';
</style>
