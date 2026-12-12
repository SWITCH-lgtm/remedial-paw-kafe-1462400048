<script lang="ts">
  import type { Snippet } from "svelte";
  import { page } from "$app/state";
  import favicon from "#lib/assets/favicon.svg";
  import { sesi } from "#lib/auth.svelte.ts";
  import "../app.css";

  let { children }: { children: Snippet } = $props();
</script>

<svelte:head>
  <link rel="icon" href={favicon} />
</svelte:head>

<header class="navbar">
  <div class="nav-inner">
    <a href="/" class="brand">
      <span class="dot" aria-hidden="true"></span>
      Kafe Kampus
    </a>

    <nav class="nav-links" aria-label="Navigasi utama">
      <a href="/" aria-current={page.url.pathname === "/" ? "page" : undefined}>
        Beranda
      </a>
      <a
        href="/menu"
        aria-current={page.url.pathname === "/menu" ? "page" : undefined}
      >
        Katalog Menu
      </a>
      <a
        href="/admin/menu"
        aria-current={page.url.pathname.startsWith("/admin") ? "page" : undefined}
      >
        Admin
      </a>
      {#if !sesi.token}
        <a
          href="/login"
          class="nav-cta"
          aria-current={page.url.pathname === "/login" ? "page" : undefined}
        >
          Masuk
        </a>
      {/if}
    </nav>
  </div>
</header>

<main class="container">
  {@render children()}
</main>

<footer class="site-footer">
  <p>Kafe Kampus · Remedial Praktikum Pengembangan Aplikasi Web</p>
</footer>
