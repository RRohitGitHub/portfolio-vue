<template>
  <section class="section" id="experience">
    <div class="section-label">Experience</div>

    <div class="exp-list">
      <!-- Loop over each experience item -->
      <div
        v-for="(exp, i) in experiences"
        :key="i"
        class="exp-card"
      >
        <!-- Left: date range -->
        <div class="exp-date">{{ exp.date }}</div>

        <!-- Right: role details -->
        <div class="exp-body">
          <h3>
            <a :href="exp.url" target="_blank">
              {{ exp.role }} · {{ exp.company }}
              <span class="arrow">↗</span>
            </a>
          </h3>
          <p>{{ exp.description }}</p>
          <!-- Tech tags -->
          <div class="exp-tags">
            <span v-for="tag in exp.tags" :key="tag" class="exp-tag">{{ tag }}</span>
          </div>
        </div>
      </div>
    </div>

    <!-- Resume link -->
    <a href="#" class="resume-link">View Full Résumé <span class="arrow">↗</span></a>
  </section>
</template>

<script setup>
defineProps({
  experiences: Array,
})
</script>

<style scoped>
.exp-list { display: flex; flex-direction: column; gap: 2rem; }

/* Each experience card */
.exp-card {
  display: grid;
  grid-template-columns: 100px 1fr;
  gap: 1.5rem;
  padding: 1.25rem;
  border-radius: 8px;
  transition: background 0.2s, box-shadow 0.2s;
  cursor: default;
  margin: -1.25rem;
}
.exp-card:hover {
  background: rgba(100, 255, 218, 0.04);
  box-shadow: inset 0 0 0 1px rgba(100, 255, 218, 0.08);
}

/* Date */
.exp-date {
  font-size: 0.72rem;
  color: var(--muted);
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  padding-top: 0.25rem;
  white-space: nowrap;
}

/* Role / Company */
.exp-body h3 {
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--text);
  margin-bottom: 0.1rem;
  line-height: 1.4;
}
.exp-body h3 a {
  color: var(--text);
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  gap: 0.3rem;
  transition: color 0.2s;
}
.exp-card:hover .exp-body h3 a { color: var(--accent); }

.exp-body p {
  font-size: 0.85rem;
  color: var(--muted);
  line-height: 1.75;
  margin-top: 0.6rem;
  margin-bottom: 1rem;
  font-weight: 300;
}

/* Tags */
.exp-tags { display: flex; flex-wrap: wrap; gap: 0.4rem; }
.exp-tag {
  font-size: 0.72rem;
  padding: 0.2rem 0.75rem;
  background: rgba(100, 255, 218, 0.1);
  color: var(--accent);
  border-radius: 100px;
  font-weight: 500;
}

/* Arrow animation */
.arrow { display: inline-block; transition: transform 0.2s; }
.exp-card:hover .arrow { transform: translate(3px, -3px); }

/* Resume link */
.resume-link {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  margin-top: 2rem;
  margin-left: 1.25rem;
  font-size: 0.85rem;
  font-weight: 500;
  color: var(--text);
  text-decoration: none;
  transition: gap 0.2s, color 0.2s;
}
.resume-link:hover { color: var(--accent); gap: 0.7rem; }
</style>
