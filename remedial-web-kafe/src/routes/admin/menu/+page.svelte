<script lang="ts">
  import { onMount } from "svelte";
  import {
    listMenu,
    createMenu,
    updateMenu,
    deleteMenu,
    ApiError,
    type Menu,
    type KategoriMenu,
  } from "#lib/api.ts";

  let daftarMenu = $state<Menu[]>([]);
  let memuat = $state(true);
  let mengirim = $state(false);
  let pesan = $state("");
  let adaGalat = $state(false);
  let galatField = $state<{ field: string; message: string }[]>([]);
  let galatMuat = $state("");

  const fieldGalat = $derived(new Set(galatField.map((g) => g.field)));

  let editId = $state<number | null>(null);
  let nama = $state("");
  let kategori = $state<KategoriMenu>("Kopi");
  let harga = $state(15000);
  let stok = $state(10);

  async function muat() {
    memuat = true;
    galatMuat = "";
    try {
      daftarMenu = await listMenu();
    } catch (e) {
      galatMuat = e instanceof ApiError ? e.message : "Gagal memuat daftar menu.";
    } finally {
      memuat = false;
    }
  }

  onMount(muat);

  function resetForm() {
    editId = null;
    nama = "";
    kategori = "Kopi";
    harga = 15000;
    stok = 10;
    galatField = [];
  }

  function mulaiEdit(item: Menu) {
    editId = item.id;
    nama = item.nama;
    kategori = item.kategori;
    harga = item.harga;
    stok = item.stok;
    pesan = "";
    adaGalat = false;
    galatField = [];
  }

  async function simpan(event: SubmitEvent) {
    event.preventDefault();
    mengirim = true;
    pesan = "";
    adaGalat = false;
    galatField = [];

    const payload = {
      nama,
      kategori,
      harga: Number(harga),
      stok: Number(stok),
    };

    try {
      if (editId !== null) {
        await updateMenu(editId, payload);
        pesan = "Menu berhasil diperbarui.";
      } else {
        await createMenu(payload);
        pesan = "Menu baru berhasil ditambahkan.";
      }
      resetForm();
      await muat();
    } catch (e) {
      adaGalat = true;
      if (e instanceof ApiError) {
        pesan = e.message;
        galatField = e.errors;
      } else {
        pesan = "Terjadi kesalahan tak terduga.";
      }
    } finally {
      mengirim = false;
    }
  }

  async function hapus(id: number) {
    if (!confirm("Yakin ingin menghapus menu ini?")) return;
    pesan = "";
    adaGalat = false;
    try {
      await deleteMenu(id);
      if (editId === id) resetForm();
      pesan = "Menu berhasil dihapus.";
      await muat();
    } catch (e) {
      adaGalat = true;
      pesan = e instanceof ApiError ? e.message : "Gagal menghapus menu.";
    }
  }
</script>

<svelte:head>
  <title>Kelola Menu | Kafe Kampus</title>
</svelte:head>

<div class="admin-grid">
  <section class="panel form-panel">
    <h2>{editId !== null ? `Edit Menu #${editId}` : "Tambah Menu"}</h2>

    <form onsubmit={simpan} novalidate class="form-menu">
      <label for="menu-nama">
        Nama Menu
        <input
          id="menu-nama"
          type="text"
          bind:value={nama}
          placeholder="Contoh: Es Kopi Susu"
          aria-invalid={fieldGalat.has("nama") || undefined}
          aria-describedby={fieldGalat.has("nama") ? "daftar-galat" : undefined}
        />
      </label>

      <label for="menu-kategori">
        Kategori
        <select id="menu-kategori" bind:value={kategori}>
          <option value="Kopi">Kopi</option>
          <option value="Non-Kopi">Non-Kopi</option>
          <option value="Makanan">Makanan</option>
        </select>
      </label>

      <div class="row-2">
        <label for="menu-harga">
          Harga (Rp)
          <input
            id="menu-harga"
            type="number"
            bind:value={harga}
            aria-invalid={fieldGalat.has("harga") || undefined}
            aria-describedby={fieldGalat.has("harga") ? "daftar-galat" : undefined}
          />
        </label>

        <label for="menu-stok">
          Stok
          <input
            id="menu-stok"
            type="number"
            bind:value={stok}
            aria-invalid={fieldGalat.has("stok") || undefined}
            aria-describedby={fieldGalat.has("stok") ? "daftar-galat" : undefined}
          />
        </label>
      </div>

      <div class="aksi-form">
        <button type="submit" class="btn-primary" disabled={mengirim}>
          {#if mengirim}
            Menyimpan...
          {:else if editId !== null}
            Simpan Perubahan
          {:else}
            Tambah Menu
          {/if}
        </button>

        {#if editId !== null}
          <button type="button" class="btn-ghost" onclick={resetForm}>Batal</button>
        {/if}
      </div>
    </form>

    {#if pesan}
      <p class="pesan" class:is-error={adaGalat || galatField.length > 0} role="status" aria-live="polite">
        {pesan}
      </p>
    {/if}

    {#if galatField.length > 0}
      <ul class="galat" id="daftar-galat">
        {#each galatField as g (g.field + g.message)}
          <li><strong>{g.field}</strong>: {g.message}</li>
        {/each}
      </ul>
    {/if}
  </section>

  <section class="panel table-panel">
    <div class="panel-head">
      <h2>Daftar Menu</h2>
      <span class="count">{daftarMenu.length} item</span>
    </div>

    {#if memuat}
      <p class="muted">Memuat data menu...</p>
    {:else if galatMuat}
      <div class="load-error" role="alert">
        <p>{galatMuat}</p>
        <button type="button" class="btn-sm" onclick={muat}>Muat Ulang</button>
      </div>
    {:else if daftarMenu.length === 0}
      <p class="muted">Belum ada menu di database.</p>
    {:else}
      <div class="table-wrap">
        <table class="tabel-menu">
          <thead>
            <tr>
              <th>Menu</th>
              <th>Harga</th>
              <th>Stok</th>
              <th class="right">Aksi</th>
            </tr>
          </thead>
          <tbody>
            {#each daftarMenu as item (item.id)}
              <tr class:editing={editId === item.id}>
                <td>
                  <div class="item-name">{item.nama}</div>
                  <div class="item-cat">{item.kategori}</div>
                </td>
                <td class="nowrap">Rp {item.harga.toLocaleString("id-ID")}</td>
                <td>
                  <span class="stok-tag" class:habis={item.stok === 0}>
                    {item.stok}
                  </span>
                </td>
                <td class="aksi-kolom">
                  <button type="button" class="btn-sm" onclick={() => mulaiEdit(item)}>Edit</button>
                  <button type="button" class="btn-sm danger" onclick={() => hapus(item.id)}>
                    Hapus
                  </button>
                </td>
              </tr>
            {/each}
          </tbody>
        </table>
      </div>
    {/if}
  </section>
</div>
