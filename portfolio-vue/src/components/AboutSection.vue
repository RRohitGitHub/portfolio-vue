<template>
  <section class="section" id="about">
    <!-- Sticky section label -->
    <div class="section-label">About</div>

    <!-- Paragraphs rendered dynamically -->
    <div class="about-text">
      <p v-for="(para, i) in paragraphs" :key="i" v-html="para"></p>
    </div>
  </section>
</template>

<script setup>
defineProps({
  paragraphs: Array, // Array of HTML strings (can contain <a> tags)
})
</script>

<style scoped>
.about-text p {
  font-size: 0.92rem;
  color: var(--muted);
  line-height: 1.85;
  margin-bottom: 1rem;
  font-weight: 300;
}
/* Teal links inside about text */
.about-text :deep(a) {
  color: var(--accent);
  text-decoration: none;
  border-bottom: 1px solid transparent;
  transition: border-color 0.2s;
}
.about-text :deep(a:hover) {
  border-color: var(--accent);
}
</style>
