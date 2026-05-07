<template>
  <!-- Left sticky panel: name, title, nav, socials -->
  <aside class="left">
    <div>
      <!-- Personal Info -->
      <div class="left-top">
        <img src="../assets/profile.jpg" alt="Profile Photo" class="profile-photo" />
        <h1>{{ name }}</h1>
        <h2>{{ title }}</h2>
        <p>{{ tagline }}</p>
      </div>

      <!-- Navigation links -->
      <nav>
        <ul>
          <li
            v-for="item in navItems"
            :key="item.id"
            :class="{ active: activeSection === item.id }"
          >
            <a :href="'#' + item.id" @click="$emit('nav-click', item.id)">
              <span class="nav-line"></span>
              {{ item.label }}
            </a>
          </li>
        </ul>
      </nav>
    </div>

    <!-- Social Icons -->
    <div class="socials">
      <a v-for="social in socials" :key="social.name" :href="social.url" :title="social.name" target="_blank">
        <span v-html="social.icon"></span>
      </a>
    </div>
  </aside>
</template>

<script setup>
// Props passed from App.vue
defineProps({
  name: String,
  title: String,
  tagline: String,
  navItems: Array,
  socials: Array,
  activeSection: String,
})

defineEmits(['nav-click'])
</script>

<style scoped>
/* LEFT PANEL — sticky, full height */
.left {
  position: sticky;
  top: 0;
  height: 100vh;
  width: 340px;
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding: 6rem 0;
  z-index: 1;
}

/* Name / Title / Tagline */
.left-top h1 {
  font-size: 2.2rem;
  font-weight: 600;
  color: var(--text);
  letter-spacing: -0.02em;
  margin-bottom: 0.4rem;
  line-height: 1.1;
}
.left-top h2 {
  font-size: 1rem;
  font-weight: 500;
  color: var(--text);
  margin-bottom: 1rem;
}
.left-top p {
  font-size: 0.88rem;
  color: var(--muted);
  max-width: 260px;
  line-height: 1.7;
}

/* Profile Photo */
.profile-photo {
  width: 120px;
  height: 120px;
  border-radius: 50%;
  object-fit: cover;
  margin-bottom: 1rem;
  border: 2px solid var(--accent);
}

/* Navigation */
nav { margin-top: 3rem; }
nav ul { list-style: none; display: flex; flex-direction: column; gap: 0; }
nav ul li a {
  display: flex;
  align-items: center;
  gap: 1rem;
  font-size: 0.75rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  font-weight: 500;
  color: var(--muted);
  text-decoration: none;
  padding: 0.5rem 0;
  transition: color 0.2s;
}

/* Animated nav line */
nav ul li a .nav-line {
  display: block;
  width: 32px;
  height: 1px;
  background: var(--muted);
  transition: width 0.3s, background 0.2s;
}
nav ul li a:hover { color: var(--text); }
nav ul li a:hover .nav-line { width: 64px; background: var(--text); }

/* Active state */
nav ul li.active a { color: var(--text); }
nav ul li.active a .nav-line { width: 64px; background: var(--text); }

/* Socials */
.socials { display: flex; gap: 1.25rem; }
.socials a { color: var(--muted); text-decoration: none; transition: color 0.2s; }
.socials a:hover { color: var(--accent); }

/* Mobile adjustments */
@media (max-width: 768px) {
  .left {
    position: static;
    width: 100%;
    height: auto;
    padding: 2rem 0;
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
  }

  .left-top {
    margin-bottom: 2rem;
  }

  .left-top h1 {
    font-size: 1.8rem;
  }

  .left-top h2 {
    font-size: 0.9rem;
  }

  .left-top p {
    max-width: none;
  }

  nav {
    margin-top: 2rem;
  }

  nav ul {
    justify-content: center;
  }

  .socials {
    margin-top: 2rem;
  }
}
</style>
