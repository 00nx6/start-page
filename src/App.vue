<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import EntertainmentView from './views/EntertainmentView.vue'

const view = ref('home')
const searchQuery = ref('')
const clock = ref('')

const weather = ref({ temp: '—', condition: '...', city: 'YOUR_LOCATION' })
const API_KEY = 'YOUR_API_KEY_HERE' // https://openweathermap.org/api
const LAT = 0
const LON = 0

async function fetchWeather() {
  try {
    const res = await fetch(
      `https://api.openweathermap.org/data/2.5/weather?lat=${LAT}&lon=${LON}&units=metric&appid=${API_KEY}`
    )
    const data = await res.json()
    weather.value = {
      temp: `${Math.round(data.main.temp)}°C`,
      condition: data.weather[0].main,
      city: `${data.name}, Zealand`,
    }
  } catch (e) {
    weather.value.condition = 'Unavailable'
  }
}
const entertainmentLinks = [
  { label: 'YouTube',  href: 'https://youtube.com',  expandable: false, subs: [] },
  { label: 'Netflix',  href: 'https://netflix.com',  expandable: false, subs: [] },
  {
    label: 'Steam', href: 'steam://open/store', expandable: true,
    subs: [
      { label: 'Store',     href: 'steam://open/store' },
      { label: 'Library',   href: 'steam://open/games' },
      { label: 'Community', href: 'https://steamcommunity.com' },
    ]
  },
  {
    label: 'SoundCloud', href: 'https://soundcloud.com', expandable: true,
    subs: [
      { label: 'u/Sewerperson', href: 'https://soundcloud.com/sewerperson' },
      { label: 'u/Aries',       href: 'https://soundcloud.com/aries' },
    ]
  },
  {
    label: 'Spotify', href: 'https://open.spotify.com', expandable: true,
    subs: [
      { label: 'Liked Songs', href: 'https://open.spotify.com/collection/tracks' },
      { label: 'Playlists',   href: 'https://open.spotify.com/collection/playlists' },
    ]
  },
]
const productivityLinks = [
  {
    label: 'GitHub', href: 'https://github.com', expandable: true,
    subs: [
      { label: '00nx8', href: 'https://github.com/00nx8' },
      { label: '00nx6', href: 'https://github.com/00nx6' },
    ]
  },
  { label: 'School', href: 'https://sd42.nl/', expandable: false, subs: [] },
  { label: 'Claude AI', href: 'https://claude.ai', expandable: false, subs: [] },
  { label: 'Open Code', href: 'vscode://', expandable: false, subs: [] },
]
const searchInputRef = ref(null)

function updateClock() {
  const now = new Date()
  const h = String(now.getHours()).padStart(2, '0')
  const m = String(now.getMinutes()).padStart(2, '0')
  clock.value = `${h}:${m}`
}
let clockInterval
onMounted(() => { 
  updateClock(); 
  clockInterval = setInterval(updateClock, 1000)

  // Global keypress listener
  window.addEventListener('keydown', handleGlobalKeydown)
})
onUnmounted(() => {
  clearInterval(clockInterval)
  window.removeEventListener('keydown', handleGlobalKeydown)
})

function handleSearch(e) {
  if (e.key === 'Enter' && searchQuery.value.trim()) {
    window.open(`https://duckduckgo.com/?q=${encodeURIComponent(searchQuery.value)}`, '_self')
  }
}

// Focus input and optionally submit if typing
function handleGlobalKeydown(e) {
  // Ignore if modifier keys or not on home view
  if (view.value !== 'home' || e.ctrlKey || e.metaKey || e.altKey) return

  // If input is not focused, focus it and insert the key
  if (document.activeElement !== searchInputRef.value) {
    searchInputRef.value.focus()
    // If it's a single character, insert it
    if (e.key.length === 1) {
      searchQuery.value += e.key
      // Move cursor to end
      setTimeout(() => {
        const el = searchInputRef.value
        el.setSelectionRange(el.value.length, el.value.length)
      }, 0)
      e.preventDefault()
    }
  }
}
</script>

<template>
  <div class="root">
    <!-- Background layers -->
    <div class="bg" />

    <!-- ── HOME ── -->
    <main v-if="view === 'home'" class="home">
      <div class="search-row">
        <span class="chevron">›</span>
        <input
          ref="searchInputRef"
          v-model="searchQuery"
          class="search-input"
          placeholder="Search with DuckDuckGo..."
          @keydown="handleSearch"
          spellcheck="false"
          autocomplete="off"
        />
        <div class="clock-box">{{ clock }}</div>
      </div>

      <div class="tiles">
        <button class="tile" @click="view = 'entertainment'" title="Entertainment">
          <svg class="tile-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.4">
            <rect x="2" y="2" width="20" height="20" rx="2"/>
            <line x1="8"  y1="2"  x2="8"  y2="22"/>
            <line x1="16" y1="2"  x2="16" y2="22"/>
            <line x1="2"  y1="8"  x2="22" y2="8"/>
            <line x1="2"  y1="16" x2="22" y2="16"/>
          </svg>
        </button>

        <button @click="view = 'productivity'" class="tile" title="Terminal">
          <svg class="tile-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6">
            <polyline points="4 17 10 11 4 5"/>
            <line x1="12" y1="19" x2="20" y2="19"/>
          </svg>
        </button>

        <div class="tile tile--weather">
          <span class="weather-temp">{{ weather.temp }}</span>
          <span class="weather-cond">· {{ weather.condition }}</span>
          <span class="weather-city">{{ weather.city }}</span>
        </div>
      </div>
    </main>

    <!-- ── ENTERTAINMENT (separate component) ── -->
    <EntertainmentView
      v-else-if="view != 'home'"
      @back="view = 'home'"
      :links="view === 'entertainment' ? entertainmentLinks : productivityLinks"
    />
    
  </div>
</template>
<style>
html, body, #app {
  margin: 0;
  padding: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
}
</style>

<style scoped>
.root {
  position: relative;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
  font-family: monospace;
  --gold-dim: rgba(141, 85, 11, 0.6);
  --gold:     var(--gold-dim);
  --panel-bg: rgba(240, 228, 200, 0.40);
  --b:        1.5px solid #c47a1a;
}

/* ── Background painting ── */
.bg {
  position: absolute;
  inset: 0;
  z-index: 0;
  background: url(/public/valley.png);
  background-size: cover;
  background-position: center;
}

/* ── Home ── */
main {
  position: absolute;
  inset: 0;
  z-index: 10;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.search-row {
  display: flex;
  align-items: stretch;
  width: 500px;
  backdrop-filter: blur(10px);
  border: var(--b);
  animation: slideUp 0.5s cubic-bezier(.22,1,.36,1) both;
}

.chevron {
  color: var(--gold);
  font-size: 1.5rem;
  padding: 0 14px;
  display: flex;
  align-items: center;
  user-select: none;
}

.search-input {
  flex: 1;
  background: transparent;
  border: none;
  outline: none;
  color: var(--gold);
  font-family: monospace;
  font-size: 1rem;
  letter-spacing: 0.03em;
  padding: 14px 6px;
}
.search-input::placeholder { color: var(--gold-dim); }

.clock-box {
  display: flex;
  align-items: center;
  border-left: var(--b);
  color: var(--gold);
  font-family: 'Courier New', monospace;
  font-size: 1.15rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  padding: 0 18px;
  white-space: nowrap;
}

.tiles {
  display: flex;
  width: 500px;
  border: var(--b);
  border-top: none;
  animation: slideUp 0.55s 0.07s cubic-bezier(.22,1,.36,1) both;
}

.tile {
  flex: 1;
  background: var(--panel-bg);
  backdrop-filter: blur(10px);
  border: none;
  color: var(--gold);
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 28px 0;
  transition: all 0.18s;
}
.tile:last-child { border-right: none; }
.tile:hover { background: rgba(196, 122, 26, 0.15); }

.tile-icon { width: 36px; height: 36px; }

.tile--weather {
  cursor: default;
  flex-direction: column;
  gap: 3px;
  padding: 18px 14px;
}
.tile--weather:hover { background: var(--panel-bg); }
.weather-temp { font-size: 1.1rem; font-weight: 700; color: var(--gold); }
.weather-cond { font-size: 0.88rem; color: var(--gold-dim); }
.weather-city { font-size: 0.8rem;  color: var(--gold-dim); }

@keyframes slideUp {
  from { opacity: 0; backdrop-filter: blur(0); transform: translateY(14px); }
  to   { opacity: 1; backdrop-filter: blur(14px); transform: translateY(0); }
}
</style>