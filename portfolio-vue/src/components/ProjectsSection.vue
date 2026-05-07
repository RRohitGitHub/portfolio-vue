<template>
  <section class="section" id="projects">
    <div class="section-label">Projects</div>

    <div class="projects-list">
      <!-- Loop over each project -->
      <div
        v-for="(project, i) in projects"
        :key="i"
        class="project-card"
      >
        <!-- Thumbnail / emoji icon -->
        <div class="project-img">{{ project.emoji }}</div>

        <!-- Project details -->
        <div class="project-body">
          <h3>
            <a :href="project.url" target="_blank">
              {{ project.name }}
              <span class="arrow">↗</span>
            </a>
          </h3>
          <p>{{ project.description }}</p>
          <!-- Tech tags -->
          <div class="project-tags">
            <span v-for="tag in project.tags" :key="tag" class="project-tag">{{ tag }}</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
defineProps({
  projects: Array,
})
</script>

<style scoped>
.projects-list { display: flex; flex-direction: column; gap: 2rem; }

/* Each project card */
.project-card {
  display: grid;
  grid-template-columns: 100px 1fr;
  gap: 1.5rem;
  padding: 1.25rem;
  border-radius: 8px;
  transition: background 0.2s, box-shadow 0.2s;
  cursor: default;
  margin: -1.25rem;
}
.project-card:hover {
  background: rgba(100, 255, 218, 0.04);
  box-shadow: inset 0 0 0 1px rgba(100, 255, 218, 0.08);
}

/* Thumbnail */
.project-img {
  width: 100px;
  height: 60px;
  border-radius: 4px;
  border: 1px solid rgba(100, 255, 218, 0.1);
  background: var(--surface);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
  flex-shrink: 0;
}

/* Title */
.project-body h3 {
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--text);
  margin-bottom: 0.5rem;
}
.project-body h3 a {
  color: var(--text);
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  gap: 0.3rem;
  transition: color 0.2s;
}
.project-card:hover .project-body h3 a { color: var(--accent); }

/* Description */
.project-body p {
  font-size: 0.85rem;
  color: var(--muted);
  line-height: 1.75;
  margin-bottom: 0.75rem;
  font-weight: 300;
}

/* Tags */
.project-tags { display: flex; flex-wrap: wrap; gap: 0.4rem; }
.project-tag {
  font-size: 0.72rem;
  padding: 0.2rem 0.75rem;
  background: rgba(100, 255, 218, 0.1);
  color: var(--accent);
  border-radius: 100px;
  font-weight: 500;
}

/* Arrow animation */
.arrow { display: inline-block; transition: transform 0.2s; }
.project-card:hover .arrow { transform: translate(3px, -3px); }
</style>
