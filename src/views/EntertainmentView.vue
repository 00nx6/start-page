<script setup>
defineEmits(['back'])
const props = defineProps({
  links: {String: String || bool || Array}
})

const links = props.links

</script>

<template>
  <main class="ent">
    <!-- Header / back -->
    <div class="ent-header" @click="$emit('back')">
      <svg class="back-arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
        <line x1="19" y1="12" x2="5" y2="12" />
        <polyline points="12 5 5 12 12 19" />
      </svg>
      <span class="ent-title">Entertainment</span>
    </div>

    <!-- Panel -->
    <div class="ent-panel">
      <!-- Inner inset frame -->
      <div class="inner-frame">
        <nav class="link-col">
          <div v-for="item in links" :key="item.label" class="link-group">
            <a :href="item.href" target="_blank" class="link-main">
              {{ item.label }}<span v-if="item.expandable" class="expand-arrow"> ↓</span>
            </a>
            <ul v-if="item.subs.length" class="sub-links">
              <li v-for="sub in item.subs" :key="sub.label">
                <a :href="sub.href" target="_blank" class="sub-link">
                  <span class="sub-marker">»</span>{{ sub.label }}
                </a>
              </li>
            </ul>
          </div>
        </nav>
      </div>

      <!-- Image -->
      <div class="img-col">
        <div class="img-frame" />
      </div>
    </div>
  </main>
</template>

<style scoped>
.ent {
  position: absolute;
  inset: 0;
  z-index: 10;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  justify-content: center;
  padding-left: 26vw;
  font-family: monospace;
  --gold: #c47a1a;
  --gold-dim: rgba(196, 122, 26, 0.6);
  --panel-bg: rgba(240, 228, 200, 0.40);
  --b: 1.5px solid #c47a1a;
  animation: slideUp 0.45s cubic-bezier(.22, 1, .36, 1) both;
}

/* Header */
.ent-header {
  display: flex;
  align-items: center;
  gap: 10px;
  color: var(--gold);
  cursor: pointer;
  margin-bottom: 8px;
  user-select: none;
  transition: opacity 0.15s;
}

.ent-header:hover {
  opacity: 0.7;
}

.back-arrow {
  width: 20px;
  height: 20px;
}

.ent-title {
  font-size: 1.3rem;
  font-weight: 600;
  letter-spacing: 0.05em;
  color: var(--gold);
}

/* Outer panel */
.ent-panel {
  display: flex;
  border: var(--b);
  background: var(--panel-bg);
  position: relative;
}

/* Push content above the blur layer */
.inner-frame,
.img-col {
  position: relative;
  z-index: 1;
}

/* Inner inset frame — open on the right */
.inner-frame {
  padding-inline: 2rem;
  border-right: none;
  margin: 10px 0 10px 10px;
}

/* Link column */
.link-col {
  padding: 26px 34px 26px 24px;
  display: flex;
  flex-direction: column;
  border-right: var(--b);
  min-width: 230px;
}

.link-group {
  margin-bottom: 20px;
}

.link-group:last-child {
  margin-bottom: 0;
}

.link-main {
  display: block;
  color: var(--gold);
  text-decoration: none;
  font-size: 1.25rem;
  letter-spacing: 0.02em;
  transition: opacity 0.15s;
}

.link-main:hover {
  opacity: 0.6;
}

.expand-arrow {
  font-size: 1rem;
}

.sub-links {
  list-style: none;
  margin-top: 6px;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.sub-link {
  color: var(--gold);
  text-decoration: none;
  font-size: 0.9rem;
  opacity: 0.72;
  transition: opacity 0.15s;
}

.sub-link:hover {
  opacity: 1;
}

.sub-marker {
  margin-right: 5px;
  font-size: 0.78rem;
}

/* Image column */
.img-col {
  padding: 22px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.img-frame {
  border: var(--b);
  width: 165px;
  height: 215px;
  overflow: hidden;
  background: #001a0e;
  
  background-image: url('/public/ChatGPT Image Feb 27, 2026, 08_15_04 PM.png');
  background-size: cover;
  background-position: center;
}

@keyframes slideUp {
  from {
    opacity: 0;
    backdrop-filter: blur(0);
    transform: translateY(14px);
  }

  to {
    opacity: 1;
    backdrop-filter: blur(14px);
    transform: translateY(0);
  }
}
</style>