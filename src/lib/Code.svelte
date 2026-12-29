<script>
  import { onMount } from 'svelte'
  import Quiz from './quiz.svelte'

  let isQuiz = window.location.pathname.endsWith('/quiz.svelte')

  function goToQuiz(event) {
    event.preventDefault()
    window.history.pushState({}, '', '/quiz.svelte')
    isQuiz = true
  }

  onMount(() => {
    const handlePopState = () => {
      isQuiz = window.location.pathname.endsWith('/quiz.svelte')
    }

    window.addEventListener('popstate', handlePopState)
    return () => window.removeEventListener('popstate', handlePopState)
  })
</script>

{#if isQuiz}
  <Quiz />
{:else}
<main>
  <section class="card" aria-labelledby="page-title">
    <h1 id="page-title">Wait, I have to enter a handle?</h1>
    <details class="explanation">
      <summary>Why do I have to enter a handle?</summary>
      <p>Don’t worry, entering your game handle only takes a moment. It helps us identify your account and keep your handle secure. Enter your handle below to continue.</p>
    </details>

    <form onsubmit={goToQuiz}>
      <label for="handle">@handle</label>
      <div class="handle-input">
        <span aria-hidden="true">@</span>
        <input
          id="handle"
          name="handle"
          type="text"
          autocomplete="username"
          placeholder="Enter your handle"
          required
        />
      </div>
      <button type="submit">Enter</button>
    </form>
  </section>
</main>
{/if}

<style>
  :global(*) {
    box-sizing: border-box;
  }

  :global(body) {
    margin: 0;
    background: #f5f6f8;
    color: #111;
    font-family: sans-serif;
  }

  main {
    min-height: 100vh;
    display: grid;
    place-items: center;
    padding: 24px;
  }

  .card {
    width: min(100%, 480px);
    padding: clamp(24px, 6vw, 40px);
    border-radius: 16px;
    background: #fff;
    box-shadow: 0 8px 28px rgb(0 0 0 / 8%);
  }

  h1 {
    margin: 0 0 16px;
    font-size: clamp(1.5rem, 6vw, 2.25rem);
    line-height: 1.15;
    color: #000;
  }

  .explanation {
    margin-bottom: 28px;
    color: #454b55;
  }

  .explanation summary {
    cursor: pointer;
    font-weight: 600;
    line-height: 1.5;
  }

  .explanation p {
    margin: 12px 0 0;
    line-height: 1.6;
  }

  form {
    display: grid;
    gap: 10px;
  }

  label {
    margin-top: 8px;
    font-size: 0.95rem;
    font-weight: 600;
  }

  select,
  input,
  button {
    width: 100%;
    min-height: 48px;
    padding: 12px 14px;
    border: 1px solid #c9cdd4;
    border-radius: 8px;
    background: #fff;
    color: #111;
    font: inherit;
  }

  button {
    min-height: 48px;
    padding: 12px 14px;
    border: 0;
    border-radius: 8px;
    background: #315ee7;
    color: #fff;
    font: inherit;
    font-weight: 600;
    cursor: pointer;
  }

  button:hover {
    background: #244bc4;
  }

  .handle-input {
    display: flex;
    align-items: center;
    min-height: 48px;
    border: 1px solid #c9cdd4;
    border-radius: 8px;
    background: #fff;
  }

  .handle-input span {
    padding-left: 14px;
    color: #454b55;
  }

  .handle-input input {
    min-width: 0;
    border: 0;
    outline: 0;
  }

  select:focus,
  input:focus,
  .handle-input:focus-within {
    border-color: #315ee7;
    outline: 3px solid rgb(49 94 231 / 18%);
  }
</style>
