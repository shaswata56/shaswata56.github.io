<template>
  <section class="about" id="about">
    <a href="#about">
      <h2 class="text-2xl font-bold name">About Me</h2>
    </a>
    <p>
      Go-first systems engineer based in Dhaka. I've been writing code since
      high school, started with C and Linux, and gradually worked my way up the
      stack. These days I build security-critical backends and turn heavyweight
      legacy systems into lean, scalable services — mostly in Go, C#, and
      Python. At Orbitax I rewrote the production Identity Provider in Go, solo,
      and architected the backend of XatBot, an AI tax assistant.
    </p>
    <p>
      I enjoy understanding how things work at a low level, and equally how
      different systems integrate, communicate, and give rise to something new.
      Outside of work I'm into the outdoors, reading, and the occasional
      late-night rabbit hole.
    </p>
    <p>
      On the side I do security research — coordinated vulnerability
      disclosure to open-source maintainers, with advisory reports
      currently in triage. I'm credited as a remediation developer on
      <a href="https://github.com/advisories/GHSA-2g46-22mc-6gwp" target="_blank" rel="noopener noreferrer">CVE-2026-85393</a>,
      a high-severity RSA signature forgery in node-forge. My reporting also
      contributed to security hardening in
      <a href="https://github.com/steveukx/git-js/releases/tag/simple-git%404.1.0" target="_blank" rel="noopener noreferrer">simple-git 4.1</a>,
      and I had a
      <a href="https://github.com/leon-ai/leon/pull/594" target="_blank" rel="noopener noreferrer">path-traversal fix</a>
      merged into the Leon AI assistant. I also play Hack The Box.
    </p>
    <div class="stats-row" ref="statsRow">
      <div class="stat">
        <span class="stat-num">{{ displayStats[0] }}+</span>
        <span class="stat-label">Years Exp</span>
      </div>
      <div class="stat">
        <span class="stat-num">{{ displayStats[1] }}+</span>
        <span class="stat-label">Projects</span>
      </div>
      <div class="stat">
        <span class="stat-num">{{ displayStats[2] }}+</span>
        <span class="stat-label">Languages</span>
      </div>
    </div>
  </section>
</template>

<script>
const STATS = [5, 15, 10];

export default {
  name: "AboutSection",
  data() {
    return {
      // Server-rendered with the real numbers, so crawlers and no-JS readers never see zeros.
      displayStats: [...STATS],
    };
  },
  mounted() {
    if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;
    // Already on screen: leave the numbers alone rather than resetting what's been read.
    if (this.$refs.statsRow.getBoundingClientRect().top < window.innerHeight) return;
    // Otherwise count up as the row's top edge enters, before the numbers themselves are visible.
    this._observer = new IntersectionObserver(([entry]) => {
      if (!entry.isIntersecting) return;
      this._observer.disconnect();
      this.runCountUp();
    });
    this._observer.observe(this.$refs.statsRow);
  },
  beforeUnmount() {
    this._observer?.disconnect();
  },
  methods: {
    runCountUp() {
      const duration = 800;
      const start = performance.now();
      const easeOut = (t) => 1 - Math.pow(1 - t, 3);
      const tick = (now) => {
        const t = Math.min(Math.max((now - start) / duration, 0), 1);
        this.displayStats = STATS.map(v => Math.round(easeOut(t) * v));
        if (t < 1) requestAnimationFrame(tick);
      };
      requestAnimationFrame(tick);
    },
  },
};
</script>

<style scoped>
p {
  font-family: "Inter", "Inter Fallback", "ui-sans-serif", system-ui, sans-serif;
  font-size: 0.95rem;
  line-height: 1.75;
}

.stats-row {
  display: flex;
  gap: 2rem;
  margin-top: 1.25rem;
  padding-top: 1.25rem;
  border-top: 1px solid var(--border-color);
}

.stat {
  display: flex;
  flex-direction: column;
  gap: 0.15rem;
}

.stat-num {
  font-family: "Inter", "Inter Fallback", "ui-sans-serif", system-ui, sans-serif;
  font-size: 1.5rem; /* 24px = "large text" for WCAG, so the gold link colour passes contrast */
  font-weight: 600;
  color: var(--link-color);
  line-height: 1;
}

.stat-label {
  font-family: "Inter", "Inter Fallback", "ui-sans-serif", system-ui, sans-serif;
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--accent-text-color);
}
</style>
