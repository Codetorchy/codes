<script>
  import { page } from '$app/state';

  let { children } = $props();
  let menuOpen = $state(false);

  function closeMenu() {
    menuOpen = false;
  }
</script>

<header>
  <a href="/" onclick={closeMenu}>My App</a>

  <button onclick={() => (menuOpen = !menuOpen)} aria-label="Toggle Menu">
    {menuOpen ? '✖️' : '☰'}
  </button>

  {#if menuOpen}
    <nav>
      <a href="/" class:active={page.url.pathname === '/'} onclick={closeMenu}>Home</a>
      <a href="/code" class:active={page.url.pathname === '/code'} onclick={closeMenu}>Code</a>
      <a href="/quiz" class:active={page.url.pathname === '/quiz'} onclick={closeMenu}>Quiz</a>
    </nav>
  {/if}
</header>

<main>
  {@render children()}
</main>

<style>
  header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem;
    border-bottom: 1px solid #ddd;
  }

  nav {
    display: flex;
    gap: 1rem;
  }

  .active {
    font-weight: bold;
    text-decoration: underline;
  }
</style>
