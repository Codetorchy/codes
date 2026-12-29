<svelte:head>
  <title>CodeTorchy Quizzes</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
</svelte:head>

<main>
  <section class="signin-card" aria-labelledby="page-title">
    <div class="brand-mark" aria-hidden="true">🔥</div>
    <h1 id="page-title">CodeTorchy Quizzes</h1>
    <p class="intro">Enter your game PIN to join the quiz.</p>

    <form class="signin-form" onsubmit={(event) => event.preventDefault()}>
      <label for="game-pin">Game PIN</label>
      <input
        id="game-pin"
        name="gamePin"
        type="text"
        placeholder="Enter Game PIN"
        inputmode="numeric"
        autocomplete="off"
      />
      <button class="signin-button" type="submit">
        <svg aria-hidden="true" viewBox="0 0 24 24" fill="none">
          <path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2" />
          <circle cx="9" cy="7" r="4" />
          <path d="M22 21v-2a4 4 0 0 0-3-3.87M16 3.13a4 4 0 0 1 0 7.75" />
        </svg>
        <span>Join class!!</span>
      </button>
    </form>
  </section>
</main>

<style>
  :global(*) {
    box-sizing: border-box;
  }

  :global(body) {
    margin: 0;
    background: #dbeafe;
    color: #172033;
    font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  }

  main {
    display: grid;
    min-height: 100vh;
    place-items: center;
    padding: 24px;
  }

  .signin-card {
    width: min(100%, 400px);
    padding: 36px;
    border: 1px solid #d8eaff;
    border-radius: 20px;
    background: #fff;
    box-shadow: 0 18px 50px rgb(37 99 235 / 9%);
    text-align: center;
  }

  .brand-mark {
    margin-bottom: 12px;
    background: linear-gradient(135deg, #e11d48 0%, #09090b 100%);
    background-clip: text;
    -webkit-background-clip: text;
    color: transparent;
    -webkit-text-fill-color: transparent;
    font-size: 36px;
    line-height: 1;
  }

  h1 {
    margin: 0;
    font-size: clamp(23px, 5vw, 28px);
    letter-spacing: -0.04em;
  }

  .intro {
    margin: 10px 0 28px;
    color: #64748b;
    font-size: 15px;
  }

  .signin-form {
    display: flex;
    flex-direction: column;
    gap: 12px;
    text-align: left;
  }

  label {
    font-size: 14px;
    font-weight: 650;
  }

  input {
    width: 100%;
    padding: 13px 14px;
    border: 1px solid #cbdff5;
    border-radius: 10px;
    background: #fff;
    color: #172033;
    font: inherit;
    font-size: 16px;
  }

  input::placeholder {
    color: #94a3b8;
  }

  input:focus-visible {
    outline: 3px solid #bfdbfe;
    outline-offset: 2px;
  }

  .signin-button {
    display: inline-flex;
    width: fit-content;
    min-width: 150px;
    align-items: center;
    justify-content: center;
    gap: 10px;
    align-self: center;
    margin-top: 8px;
    padding: 13px 22px;
    border: 0;
    border-radius: 10px;
    background: #2563eb;
    color: #fff;
    font: inherit;
    font-size: 16px;
    font-weight: 650;
    cursor: pointer;
    transition: background 150ms ease, transform 150ms ease;
  }

  .signin-button:hover {
    background: #1d4ed8;
    transform: translateY(-1px);
  }

  .signin-button svg {
    width: 20px;
    height: 20px;
    stroke: currentColor;
    stroke-width: 2;
    stroke-linecap: round;
    stroke-linejoin: round;
  }

  .signin-button:focus-visible {
    outline: 3px solid #93c5fd;
    outline-offset: 3px;
  }

  @media (max-width: 480px) {
    .signin-card {
      padding: 28px 22px;
    }
  }
</style>
