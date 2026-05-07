<template>
  <!-- Cursor glow overlay (follows mouse via CSS vars) -->
  <div class="cursor-glow"></div>

  <div class="layout">
    <!-- LEFT: Sticky panel -->
    <LeftPanel
      :name="person.name"
      :title="person.title"
      :tagline="person.tagline"
      :nav-items="navItems"
      :socials="socials"
      :active-section="activeSection"
    />

    <!-- RIGHT: Scrollable content -->
    <main class="right">
      <AboutSection :paragraphs="about.paragraphs" />
      <ExperienceSection :experiences="experiences" />
      <ProjectsSection :projects="projects" />

      <!-- Footer -->
      <footer class="footer">
        <p>
          Designed with <a href="https://claude.ai/" target="_blank">Claude</a> and
          coded in <a href="https://code.visualstudio.com" target="_blank">VS Code</a>.
          Built with <a href="https://vuejs.org" target="_blank">Vue 3</a> and
          <a href="https://vitejs.dev" target="_blank">Vite</a>.
          All text is set in the <a href="https://rsms.me/inter/" target="_blank">Inter</a> typeface.
        </p>
      </footer>
    </main>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import LeftPanel from './components/LeftPanel.vue'
import AboutSection from './components/AboutSection.vue'
import ExperienceSection from './components/ExperienceSection.vue'
import ProjectsSection from './components/ProjectsSection.vue'

// ─── ACTIVE SECTION (for nav highlight) ───────────────────────────
const activeSection = ref('about')

// ─── PERSONAL INFO ────────────────────────────────────────────────
const person = {
  name: 'Rohit Parab',
  title: 'Full Stack Developer',
  tagline: "I'm building to learn."
}

// ─── NAV ITEMS ────────────────────────────────────────────────────
const navItems = [
  { id: 'about',      label: 'About'      },
  { id: 'experience', label: 'Experience' },
  { id: 'projects',   label: 'Projects'   },
]

// ─── SOCIAL LINKS ─────────────────────────────────────────────────
const socials = [
  {
    name: 'GitHub',
    url: 'https://github.com',
    icon: `<svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 .297c-6.63 0-12 5.373-12 12 0 5.303 3.438 9.8 8.205 11.385.6.113.82-.258.82-.577
      0-.285-.01-1.04-.015-2.04-3.338.724-4.042-1.61-4.042-1.61-.546-1.385-1.335-1.755-1.335-1.755
      -1.087-.744.084-.729.084-.729 1.205.084 1.838 1.236 1.838 1.236 1.07 1.835 2.809 1.305 3.495.998
      .108-.776.417-1.305.76-1.605-2.665-.3-5.466-1.332-5.466-5.93 0-1.31.465-2.38 1.235-3.22
      -.135-.303-.54-1.523.105-3.176 0 0 1.005-.322 3.3 1.23a11.52 11.52 0 0 1 3.003-.404
      c1.02.005 2.045.138 3.003.404 2.28-1.552 3.285-1.23 3.285-1.23.645 1.653.24 2.873.12 3.176
      .765.84 1.23 1.91 1.23 3.22 0 4.61-2.805 5.625-5.475 5.92.42.36.81 1.096.81 2.22
      0 1.606-.015 2.896-.015 3.286 0 .315.21.69.825.57C20.565 22.092 24 17.592 24 12.297
      c0-6.627-5.373-12-12-12"/>
    </svg>`
  },
  {
    name: 'LinkedIn',
    url: 'https://linkedin.com',
    icon: `<svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
      <path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136
      2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267
      5.455v6.286zM5.337 7.433a2.062 2.062 0 0 1-2.063-2.065 2.064 2.064 0 1 1 2.063 2.065zm1.782
      13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24
      1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/>
    </svg>`
  },
  {
    name: 'Twitter',
    url: 'https://twitter.com',
    icon: `<svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
      <path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-4.714-6.231-5.401 6.231H2.744
      l7.73-8.835L1.254 2.25H8.08l4.253 5.622zm-1.161 17.52h1.833L7.084 4.126H5.117z"/>
    </svg>`
  },
  {
    name: 'Email',
    url: 'mailto:you@email.com',
    icon: `<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor"
      stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <rect width="20" height="16" x="2" y="4" rx="2"/>
      <path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"/>
    </svg>`
  },
]

// ─── ABOUT SECTION ────────────────────────────────────────────────
const about = {
  paragraphs: [
    `I'm a full-stack developer with a deep love for building <a href="#">accessible, pixel-perfect interfaces</a>. I enjoy working at the intersection of design and engineering — where great user experience meets clean, scalable code.`,
    `Currently, I'm focused on building modern web applications with <a href="#">React</a> and <a href="#">Node.js</a>, with a keen interest in performance and accessibility. I've shipped products ranging from real-time collaboration tools to AI-powered dashboards.`,
    `Previously, I've worked with startups and product studios, helping teams move fast without breaking things. I believe great software is built with empathy, curiosity, and a ridiculous attention to detail.`,
    `When I'm not at my keyboard, you'll find me hiking, reading sci-fi, or endlessly tweaking my dev setup.`,
  ]
}

// ─── EXPERIENCE DATA ──────────────────────────────────────────────
const experiences = [
  {
    date: '2022 — Present',
    role: 'Senior Developer',
    company: 'Company Name',
    url: '#',
    description: 'Lead development of scalable microservices and internal tooling. Partner closely with design and product to implement accessible, high-quality UIs. Mentored junior engineers and reduced deployment time by 40%.',
    tags: ['JavaScript', 'TypeScript', 'React', 'Node.js', 'PostgreSQL'],
  },
  {
    date: '2020 — 2022',
    role: 'Frontend Engineer',
    company: 'Another Co',
    url: '#',
    description: 'Built component libraries and design systems adopted across five products. Improved developer velocity and visual consistency. Collaborated on new feature development and performance optimizations.',
    tags: ['React', 'Next.js', 'HTML & SCSS', 'Figma'],
  },
  {
    date: '2019 — 2020',
    role: 'Junior Developer',
    company: 'Startup XYZ',
    url: '#',
    description: 'Developed responsive web interfaces and integrated third-party APIs for a fast-growing SaaS product. Worked closely with the founding team to ship features quickly and iterate on user feedback.',
    tags: ['JavaScript', 'REST APIs', 'CSS', 'WordPress'],
  },
]

// ─── PROJECTS DATA ────────────────────────────────────────────────
const projects = [
  {
    name: 'Project Alpha',
    emoji: '🚀',
    url: '#',
    description: 'A full-stack collaboration tool with real-time updates, smart notifications, and a drag-and-drop task board. Used by 500+ teams.',
    tags: ['React', 'Node.js', 'MongoDB', 'Socket.io'],
  },
  {
    name: 'Project Beta',
    emoji: '📊',
    url: '#',
    description: 'AI-powered analytics dashboard with custom D3.js chart components, real-time data streaming, and natural language query support.',
    tags: ['Python', 'FastAPI', 'D3.js', 'OpenAI'],
  },
  {
    name: 'Project Gamma',
    emoji: '🛒',
    url: '#',
    description: 'Mobile-first e-commerce platform with seamless Stripe checkout, inventory management, and a merchant analytics portal.',
    tags: ['Next.js', 'Stripe', 'PostgreSQL', 'Tailwind'],
  },
]

// ─── CURSOR GLOW (mouse tracking) ─────────────────────────────────
function onMouseMove(e) {
  document.documentElement.style.setProperty('--mx', e.clientX + 'px')
  document.documentElement.style.setProperty('--my', e.clientY + 'px')
}

// ─── INTERSECTION OBSERVER (active nav) ───────────────────────────
let observer = null

onMounted(() => {
  // Track mouse for cursor glow
  window.addEventListener('mousemove', onMouseMove)

  // Observe sections for active nav highlight
  const sections = document.querySelectorAll('section[id]')
  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          activeSection.value = entry.target.id
        }
      })
    },
    { threshold: 0.4 }
  )
  sections.forEach((s) => observer.observe(s))
})

onUnmounted(() => {
  window.removeEventListener('mousemove', onMouseMove)
  if (observer) observer.disconnect()
})
</script>

<style>
/* Cursor glow effect — follows mouse via CSS vars on <html> */
.cursor-glow {
  position: fixed;
  inset: 0;
  z-index: 0;
  pointer-events: none;
  background: radial-gradient(
    600px at var(--mx, 50%) var(--my, 30%),
    #1e40af12,
    transparent 80%
  );
  transition: background 0.05s;
}

/* Two-column layout */
.layout {
  display: flex;
  max-width: 1100px;
  margin: 0 auto;
  min-height: 100vh;
  padding: 0 3rem;
  gap: 4rem;
  position: relative;
}

/* Right scrollable panel */
.right {
  flex: 1;
  padding: 6rem 0;
  z-index: 1;
  min-width: 0;
}

/* Shared section styles */
.section {
  margin-bottom: 6rem;
}

/* Sticky section label with blur */
.section-label {
  font-size: 0.7rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  font-weight: 600;
  color: var(--text);
  margin-bottom: 2rem;
  position: sticky;
  top: 0;
  background: rgba(15, 23, 42, 0.85);
  backdrop-filter: blur(8px);
  padding: 1rem 0;
  z-index: 10;
}

/* Footer */
.footer {
  font-size: 0.78rem;
  color: var(--muted);
  line-height: 1.8;
  max-width: 480px;
}
.footer a {
  color: var(--text);
  text-decoration: none;
  font-weight: 500;
}
.footer a:hover { color: var(--accent); }

/* Mobile responsiveness */
@media (max-width: 768px) {
  .layout {
    flex-direction: column;
    padding: 0 1.5rem;
    gap: 2rem;
  }

  .right {
    padding: 2rem 0;
  }

  .section {
    margin-bottom: 4rem;
  }

  .section-label {
    margin-bottom: 1.5rem;
  }

  .footer {
    max-width: none;
  }
}
</style>
