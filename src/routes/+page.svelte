<script lang="ts">
  import { onMount } from "svelte";

  let activeFilter = "All";
  let showModal = false;
  let modalStep = 1;
  let newCrate = {
    name: "",
    description: "",
    vibe: "",
  };

  const filters = ["All", "Collaborative", "Public", "Private"];

  const crates = [
    {
      id: 1,
      name: "Chillhop Focus",
      image:
        "https://images.unsplash.com/photo-1614854262340-ab1ca7d079c7?w=400&h=400&fit=crop",
      timeSpent: "12h 30m",
      followers: 1500,
      collaborators: ["S Lee", "A Wong"],
      tasteScore: 8.7,
      type: "Public",
    },
    {
      id: 2,
      name: "Warm Cafe Vibes",
      image:
        "https://images.unsplash.com/photo-1511192336575-5a79af67a629?w=400&h=400&fit=crop",
      timeSpent: "8h 15m",
      followers: 1150,
      collaborators: ["A Wong"],
      tasteScore: 8.7,
      type: "Collaborative",
    },
    {
      id: 3,
      name: "Jazz Cafe Nights",
      image:
        "https://images.unsplash.com/photo-1514933651103-005eec06c04b?w=400&h=400&fit=crop",
      timeSpent: "6h 45m",
      followers: 30000,
      collaborators: [],
      tasteScore: 8.7,
      type: "Public",
    },
    {
      id: 4,
      name: "Road Trip Anthems",
      image: "bg-gradient-to-br from-orange-400 to-pink-500",
      timeSpent: "5h 45m",
      followers: 890,
      collaborators: ["S Lee", "A Wong"],
      tasteScore: 8.7,
      type: "Private",
    },
    {
      id: 5,
      name: "Study Beats - Lofi",
      image: "bg-gradient-to-br from-cyan-400 to-blue-500",
      timeSpent: "20h 10m",
      followers: 2900,
      collaborators: [],
      tasteScore: 9.1,
      type: "Collaborative",
    },
    {
      id: 6,
      name: "Midnight Sessions",
      image:
        "https://images.unsplash.com/photo-1611339555312-e607c8352fd7?w=400&h=400&fit=crop",
      timeSpent: "15h 30m",
      followers: 5200,
      collaborators: [],
      tasteScore: 9.3,
      type: "Public",
    },
  ];

  const socialActivity = [
    {
      id: 1,
      user: "Now Playing",
      icon: "🎵",
      color: "bg-purple-500",
      active: true,
    },
    {
      id: 2,
      user: "Suat Civik",
      icon: "👤",
      color: "bg-blue-500",
      active: false,
    },
    {
      id: 3,
      user: "3dt at Snippy",
      icon: "🎧",
      color: "bg-gray-600",
      active: false,
    },
    {
      id: 4,
      user: "Friends Listening",
      icon: "👥",
      color: "bg-orange-500",
      active: false,
    },
    {
      id: 5,
      user: "Morgan's Mix",
      icon: "🎼",
      color: "bg-pink-500",
      active: false,
    },
    {
      id: 6,
      user: "Salita-Stapp",
      icon: "🎹",
      color: "bg-indigo-500",
      active: false,
    },
  ];

  $: filteredCrates =
    activeFilter === "All"
      ? crates
      : crates.filter((c) => c.type === activeFilter);

  function handleCreateCrate() {
    if (modalStep < 3) {
      modalStep++;
    } else {
      closeModal();
      alert(`Crate "${newCrate.name}" created successfully!`);
    }
  }

  function closeModal() {
    showModal = false;
    modalStep = 1;
    newCrate = { name: "", description: "", vibe: "" };
  }
</script>

<div class="app">
  <!-- Header -->
  <header class="app-header">
    <div class="container">
      <h1 class="page-title">My Shelf / Crates 📦</h1>
    </div>
  </header>

  <div class="container">
    <div class="layout">
      <!-- Main Content -->
      <main class="main-content">
        <!-- Controls -->
        <div class="controls">
          <button
            on:click={() => {
              showModal = true;
              modalStep = 1;
            }}
            class="btn-primary"
            type="button"
          >
            <span class="btn-icon">+</span>
            Build New Crate
          </button>

          <div class="filters">
            {#each filters as filter}
              <button
                on:click={() => (activeFilter = filter)}
                class="filter-btn {activeFilter === filter ? 'active' : ''}"
                type="button"
              >
                {filter}
              </button>
            {/each}
          </div>
        </div>

        <h2 class="section-title">Crate Statistics</h2>

        <!-- Crates Grid -->
        <div class="crates-grid">
          {#each filteredCrates as crate}
            <div class="crate-card">
              <div class="crate-image">
                {#if crate.image.startsWith("bg-")}
                  <div class="gradient-cover {crate.image}">
                    <span class="cover-emoji"
                      >{crate.id === 4 ? "🎶" : "🦊"}</span
                    >
                  </div>
                {:else}
                  <img src={crate.image} alt={crate.name} />
                {/if}

                <button
                  type="button"
                  on:click|preventDefault={() => alert(`Playing ${crate.name}`)}
                  class="play-btn"
                  aria-label="Play {crate.name}"
                >
                  <svg
                    width="18"
                    height="18"
                    viewBox="0 0 24 24"
                    fill="currentColor"
                  >
                    <path d="M5 3v18l15-9-15-9z"></path>
                  </svg>
                </button>

                {#if crate.collaborators.length > 0}
                  <div class="avatar-stack">
                    {#each crate.collaborators as collab}
                      <div class="avatar">{collab.charAt(0)}</div>
                    {/each}
                  </div>
                {/if}
              </div>

              <div class="crate-body">
                <div class="crate-header">
                  <h3 class="crate-title">{crate.name}</h3>
                  <div class="status-dot"></div>
                </div>

                <div class="crate-meta">
                  <div>
                    Time Spent Curating: <strong>{crate.timeSpent}</strong>
                  </div>
                  <div>
                    Followers: <strong
                      >{crate.followers.toLocaleString()}</strong
                    >
                  </div>
                  <div>
                    Collaborators: <strong
                      >{crate.collaborators.length > 0
                        ? crate.collaborators.join(", ")
                        : "None"}</strong
                    >
                  </div>
                  <div class="taste-score">
                    <span class="score-badge">{crate.tasteScore}</span>
                    <span class="score-label">Taste</span>
                  </div>
                </div>
              </div>
            </div>
          {/each}
        </div>
      </main>

      <!-- Sidebar -->
      <aside class="sidebar">
        <div class="sidebar-header">
          <button type="button" class="menu-btn" aria-label="Menu">
            <svg
              width="20"
              height="20"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
            >
              <path d="M3 12h18M3 6h18M3 18h18"></path>
            </svg>
          </button>
          <div class="dots">
            {#each Array(4) as _}
              <div class="dot"></div>
            {/each}
          </div>
        </div>

        <h3 class="sidebar-title">Sotkks</h3>

        <div class="social-list">
          {#each socialActivity as activity}
            <div class="social-item {activity.active ? 'active' : ''}">
              <div class="social-avatar {activity.color}">
                <span>{activity.icon}</span>
              </div>
              <div class="social-info">
                <div class="social-name">{activity.user}</div>
                {#if activity.active}
                  <div class="social-status">Currently Playing...</div>
                {/if}
              </div>
              <svg
                class="chevron"
                width="16"
                height="16"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
              >
                <path d="M9 18l6-6-6-6"></path>
              </svg>
            </div>
          {/each}
        </div>

        <div class="collab-box">
          <h4 class="collab-title">Active Collab Crate:</h4>
          <p class="collab-desc">
            *Chillhop Focus* is active. See Activity Log.
          </p>
          <div class="collab-avatars">
            {#each ["S", "A", "J"] as initial}
              <div class="collab-avatar">{initial}</div>
            {/each}
            <div class="collab-count">+3</div>
          </div>
        </div>
      </aside>
    </div>
  </div>

  <!-- Modal -->
  {#if showModal}
    <div
      class="modal-overlay"
      on:click={closeModal}
      on:keydown={(e) => e.key === "Escape" && closeModal()}
    >
      <div class="modal" on:click|stopPropagation>
        <div class="modal-header">
          <h3 class="modal-title">Build Crate Flow (Step {modalStep} of 3)</h3>
          <button
            on:click={closeModal}
            class="modal-close"
            type="button"
            aria-label="Close"
          >
            <svg
              width="20"
              height="20"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
            >
              <path d="M18 6L6 18M6 6l12 12"></path>
            </svg>
          </button>
        </div>

        <p class="modal-desc">
          {#if modalStep === 1}Step 1: Name and characterize your new Crate.{/if}
          {#if modalStep === 2}Step 2: Upload or generate the Crate's cover art.{/if}
          {#if modalStep === 3}Step 3: Curate and organize your first tracks!{/if}
        </p>

        <div class="modal-body">
          {#if modalStep === 1}
            <input
              type="text"
              bind:value={newCrate.name}
              placeholder="Crate Name"
              class="input"
            />
            <textarea
              bind:value={newCrate.description}
              placeholder="Description (Optional)"
              rows="3"
              class="input textarea"
            ></textarea>
            <input
              type="text"
              bind:value={newCrate.vibe}
              placeholder="Vibe (e.g., Chillhop, Lo-fi, 90s Grunge)"
              class="input"
            />
          {:else if modalStep === 2}
            <div class="upload-box">
              <p class="upload-title">Upload Cover Art</p>
              <p class="upload-subtitle">Or use our AI generator!</p>
              <button type="button" class="upload-btn">Browse Files</button>
            </div>
          {:else if modalStep === 3}
            <div class="tracks-box">
              <p class="tracks-text">Drag & Drop Tracks Here</p>
            </div>
          {/if}
        </div>

        <div class="modal-footer">
          <button on:click={closeModal} class="btn-secondary" type="button"
            >Cancel</button
          >
          <button
            on:click={handleCreateCrate}
            class="btn-primary-modal"
            type="button"
          >
            {modalStep < 3 ? "Next" : "Finish"}
          </button>
        </div>
      </div>
    </div>
  {/if}
</div>

<style>
  :global(body) {
    margin: 0;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
      "Helvetica Neue", Arial, sans-serif;
    background: #f9fafb;
  }

  * {
    box-sizing: border-box;
  }

  /* Layout */
  .app {
    min-height: 100vh;
  }

  .app-header {
    background: white;
    border-bottom: 1px solid #e5e7eb;
    padding: 1.5rem 0;
  }

  .container {
    max-width: 1400px;
    margin: 0 auto;
    padding: 0 1.5rem;
  }

  .page-title {
    font-size: 2rem;
    font-weight: 800;
    margin: 0;
    color: #111827;
  }

  .layout {
    display: grid;
    grid-template-columns: 1fr;
    gap: 2rem;
    margin-top: 2rem;
  }

  @media (min-width: 1024px) {
    .layout {
      grid-template-columns: 1fr 320px;
    }
  }

  /* Main Content */
  .main-content {
    min-width: 0;
  }

  .controls {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    margin-bottom: 2rem;
  }

  @media (min-width: 640px) {
    .controls {
      flex-direction: row;
      align-items: center;
    }
  }

  .btn-primary {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.625rem 1.25rem;
    background: white;
    border: 2px solid #d1d5db;
    border-radius: 0.5rem;
    font-size: 0.875rem;
    font-weight: 600;
    color: #374151;
    cursor: pointer;
    transition: all 0.2s;
  }

  .btn-primary:hover {
    background: #f9fafb;
    border-color: #9ca3af;
  }

  .btn-icon {
    font-size: 1.125rem;
    font-weight: 400;
  }

  .filters {
    display: flex;
    gap: 0.5rem;
    flex-wrap: wrap;
  }

  .filter-btn {
    padding: 0.5rem 1rem;
    background: white;
    border: 1px solid #e5e7eb;
    border-radius: 0.5rem;
    font-size: 0.875rem;
    color: #6b7280;
    cursor: pointer;
    transition: all 0.2s;
  }

  .filter-btn:hover {
    background: #f9fafb;
  }

  .filter-btn.active {
    background: #e5e7eb;
    color: #111827;
    font-weight: 600;
  }

  .section-title {
    font-size: 1.25rem;
    font-weight: 700;
    margin: 0 0 1rem;
    color: #111827;
  }

  /* Crates Grid */
  .crates-grid {
    display: grid;
    grid-template-columns: 1fr;
    gap: 1.25rem;
    margin-bottom: 2rem;
  }

  @media (min-width: 640px) {
    .crates-grid {
      grid-template-columns: repeat(2, 1fr);
    }
  }

  @media (min-width: 1024px) {
    .crates-grid {
      grid-template-columns: repeat(2, 1fr);
    }
  }

  @media (min-width: 1280px) {
    .crates-grid {
      grid-template-columns: repeat(3, 1fr);
    }
  }

  .crate-card {
    background: white;
    border-radius: 1rem;
    overflow: hidden;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
    transition: all 0.3s;
    cursor: pointer;
  }

  .crate-card:hover {
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
    transform: translateY(-2px);
  }

  .crate-image {
    position: relative;
    height: 200px;
    overflow: hidden;
    background: #f3f4f6;
  }

  .crate-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
  }

  .gradient-cover {
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .bg-gradient-to-br {
    background: linear-gradient(to bottom right, var(--tw-gradient-stops));
  }

  .from-orange-400 {
    --tw-gradient-from: #fb923c;
    --tw-gradient-stops: var(--tw-gradient-from), var(--tw-gradient-to);
  }
  .to-pink-500 {
    --tw-gradient-to: #ec4899;
  }
  .from-cyan-400 {
    --tw-gradient-from: #22d3ee;
    --tw-gradient-stops: var(--tw-gradient-from), var(--tw-gradient-to);
  }
  .to-blue-500 {
    --tw-gradient-to: #3b82f6;
  }

  .cover-emoji {
    font-size: 3rem;
  }

  .play-btn {
    position: absolute;
    bottom: 0.75rem;
    right: 0.75rem;
    width: 2.5rem;
    height: 2.5rem;
    background: rgba(255, 255, 255, 0.95);
    border: none;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    opacity: 0;
    transition: opacity 0.3s;
    cursor: pointer;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
    color: #111827;
  }

  .play-btn svg {
    margin-left: 2px;
  }

  .crate-card:hover .play-btn {
    opacity: 1;
  }

  .avatar-stack {
    position: absolute;
    top: 0.75rem;
    left: 0.75rem;
    display: flex;
    gap: 0.25rem;
  }

  .avatar {
    width: 1.75rem;
    height: 1.75rem;
    background: #374151;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 0.625rem;
    font-weight: 700;
    color: white;
    border: 2px solid white;
  }

  .crate-body {
    padding: 1rem;
  }

  .crate-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    gap: 0.5rem;
    margin-bottom: 0.75rem;
  }

  .crate-title {
    font-size: 1rem;
    font-weight: 700;
    margin: 0;
    color: #111827;
  }

  .status-dot {
    width: 0.5rem;
    height: 0.5rem;
    background: #10b981;
    border-radius: 50%;
    margin-top: 0.375rem;
    flex-shrink: 0;
  }

  .crate-meta {
    font-size: 0.75rem;
    color: #6b7280;
    line-height: 1.5;
  }

  .crate-meta strong {
    color: #111827;
    font-weight: 600;
  }

  .taste-score {
    margin-top: 0.5rem;
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }

  .score-badge {
    display: inline-block;
    padding: 0.25rem 0.5rem;
    background: #4f46e5;
    color: white;
    border-radius: 0.375rem;
    font-weight: 700;
    font-size: 0.75rem;
  }

  .score-label {
    color: #6b7280;
    font-size: 0.75rem;
  }

  /* Sidebar */
  .sidebar {
    background: white;
    padding: 1.5rem;
    border-radius: 1rem;
    height: fit-content;
    position: sticky;
    top: 1.5rem;
  }

  @media (max-width: 1023px) {
    .sidebar {
      position: relative;
      top: 0;
    }
  }

  .sidebar-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 1.5rem;
  }

  .menu-btn {
    background: none;
    border: none;
    color: #6b7280;
    cursor: pointer;
    padding: 0.25rem;
  }

  .menu-btn:hover {
    color: #111827;
  }

  .dots {
    display: flex;
    gap: 0.375rem;
  }

  .dot {
    width: 0.375rem;
    height: 0.375rem;
    background: #d1d5db;
    border-radius: 50%;
  }

  .sidebar-title {
    font-size: 1.125rem;
    font-weight: 800;
    margin: 0 0 1rem;
    color: #111827;
  }

  .social-list {
    margin-bottom: 1.5rem;
  }

  .social-item {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    padding: 0.625rem;
    border-radius: 0.75rem;
    cursor: pointer;
    transition: background 0.2s;
  }

  .social-item:hover {
    background: #f9fafb;
  }

  .social-item.active {
    background: #f3f4f6;
    border: 1px solid #e5e7eb;
    margin: -1px;
  }

  .social-avatar {
    width: 2.5rem;
    height: 2.5rem;
    border-radius: 0.625rem;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.125rem;
    flex-shrink: 0;
  }

  .bg-purple-500 {
    background: #a855f7;
  }
  .bg-blue-500 {
    background: #3b82f6;
  }
  .bg-gray-600 {
    background: #4b5563;
  }
  .bg-orange-500 {
    background: #f97316;
  }
  .bg-pink-500 {
    background: #ec4899;
  }
  .bg-indigo-500 {
    background: #6366f1;
  }

  .social-info {
    flex: 1;
    min-width: 0;
  }

  .social-name {
    font-size: 0.875rem;
    font-weight: 600;
    color: #111827;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .social-status {
    font-size: 0.75rem;
    color: #6b7280;
  }

  .chevron {
    color: #d1d5db;
    flex-shrink: 0;
  }

  .social-item:hover .chevron {
    color: #9ca3af;
  }

  .collab-box {
    background: #f9fafb;
    border: 1px solid #e5e7eb;
    border-radius: 0.75rem;
    padding: 1rem;
  }

  .collab-title {
    font-size: 0.875rem;
    font-weight: 800;
    margin: 0 0 0.25rem;
    color: #111827;
  }

  .collab-desc {
    font-size: 0.75rem;
    color: #6b7280;
    margin: 0 0 0.75rem;
  }

  .collab-avatars {
    display: flex;
    gap: 0.5rem;
    align-items: center;
  }

  .collab-avatar {
    width: 2rem;
    height: 2rem;
    background: linear-gradient(135deg, #60a5fa, #a78bfa);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 0.75rem;
    font-weight: 700;
    color: white;
  }

  .collab-count {
    width: 2rem;
    height: 2rem;
    background: #e5e7eb;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 0.75rem;
    font-weight: 700;
    color: #374151;
  }

  /* Modal */
  .modal-overlay {
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.5);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 1rem;
    z-index: 50;
    backdrop-filter: blur(4px);
  }

  .modal {
    background: white;
    border-radius: 1.5rem;
    max-width: 28rem;
    width: 100%;
    padding: 2rem;
    box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1);
  }

  .modal-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 1rem;
  }

  .modal-title {
    font-size: 1.125rem;
    font-weight: 800;
    margin: 0;
    color: #111827;
  }

  .modal-close {
    background: none;
    border: none;
    color: #9ca3af;
    cursor: pointer;
    padding: 0.25rem;
    transition: color 0.2s;
  }

  .modal-close:hover {
    color: #6b7280;
  }

  .modal-desc {
    font-size: 0.875rem;
    color: #6b7280;
    margin: 0 0 1.5rem;
  }

  .modal-body {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    margin-bottom: 2rem;
  }

  .input {
    width: 100%;
    padding: 0.75rem 1rem;
    background: #f9fafb;
    border: 1px solid #e5e7eb;
    border-radius: 0.75rem;
    font-size: 0.875rem;
    font-weight: 500;
    transition: all 0.2s;
  }

  .input:focus {
    outline: none;
    background: white;
    border-color: #3b82f6;
    box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
  }

  .textarea {
    resize: none;
    font-family: inherit;
  }

  .upload-box,
  .tracks-box {
    height: 12rem;
    background: #f9fafb;
    border: 2px dashed #d1d5db;
    border-radius: 0.75rem;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 1rem;
  }

  .upload-title,
  .tracks-text {
    font-weight: 600;
    color: #111827;
    margin-bottom: 0.25rem;
  }

  .upload-subtitle {
    font-size: 0.875rem;
    color: #6b7280;
    margin-bottom: 0.75rem;
  }

  .upload-btn {
    font-size: 0.875rem;
    font-weight: 600;
    color: #3b82f6;
    background: none;
    border: none;
    cursor: pointer;
  }

  .upload-btn:hover {
    color: #2563eb;
  }

  .modal-footer {
    display: flex;
    justify-content: flex-end;
    gap: 0.75rem;
  }

  .btn-secondary {
    padding: 0.625rem 1.5rem;
    background: #f3f4f6;
    border: none;
    border-radius: 0.75rem;
    font-size: 0.875rem;
    font-weight: 600;
    color: #374151;
    cursor: pointer;
    transition: background 0.2s;
  }

  .btn-secondary:hover {
    background: #e5e7eb;
  }

  .btn-primary-modal {
    padding: 0.625rem 1.5rem;
    background: #3b82f6;
    border: none;
    border-radius: 0.75rem;
    font-size: 0.875rem;
    font-weight: 700;
    color: white;
    cursor: pointer;
    transition: background 0.2s;
    box-shadow: 0 4px 12px rgba(59, 130, 246, 0.3);
  }

  .btn-primary-modal:hover {
    background: #2563eb;
  }

  /* Responsive Adjustments */
  @media (max-width: 640px) {
    .page-title {
      font-size: 1.5rem;
    }

    .crate-image {
      height: 180px;
    }

    .sidebar {
      order: 2;
    }

    .main-content {
      order: 1;
    }
  }

  @media (max-width: 480px) {
    .container {
      padding: 0 1rem;
    }

    .page-title {
      font-size: 1.25rem;
    }

    .crates-grid {
      gap: 1rem;
    }

    .modal {
      padding: 1.5rem;
    }

    .modal-title {
      font-size: 1rem;
    }
  }

  /* Accessibility */
  button:focus-visible,
  .filter-btn:focus-visible,
  .input:focus-visible {
    outline: 2px solid #3b82f6;
    outline-offset: 2px;
  }

  /* Animations */
  @keyframes fadeIn {
    from {
      opacity: 0;
      transform: scale(0.95);
    }
    to {
      opacity: 1;
      transform: scale(1);
    }
  }

  .modal {
    animation: fadeIn 0.2s ease-out;
  }

  /* Print Styles */
  @media print {
    .sidebar,
    .controls,
    .app-header {
      display: none;
    }

    .crate-card {
      break-inside: avoid;
    }
  }
</style>
