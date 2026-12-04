<script setup lang="ts">
const { data: health, status: healthStatus } = await useLazyFetch<{ status: string }>('/api/health', { key: 'home-health' })

useHead({
  title: 'Curry 中心'
})

const cursorElement = ref<HTMLElement | null>(null)
const cursorVisible = ref(false)

const moveOrb = (event: PointerEvent) => {
  if (event.pointerType === 'touch' || !cursorElement.value) return
  if (event.target instanceof Element && event.target.closest('.home-links')) {
    cursorVisible.value = false
    return
  }
  cursorElement.value.style.setProperty('--cursor-x', `${event.clientX}px`)
  cursorElement.value.style.setProperty('--cursor-y', `${event.clientY}px`)
  cursorVisible.value = true
}
</script>

<template>
  <main class="page-shell home-page" @pointermove="moveOrb" @pointerleave="cursorVisible = false">
    <div ref="cursorElement" class="orb-trail" :class="{ 'is-visible': cursorVisible }" aria-hidden="true">
      <div class="follow-orb follow-orb--trail" />
      <div class="follow-orb follow-orb--front" />
    </div>
    <section class="hero home-hero">
      <div class="hero-orb" aria-hidden="true">
        <div class="hero-orb-texture" />
      </div>
      <div class="hero-main">
        <div class="hero-content">
          <p class="eyebrow">CURRY'S PERSONAL SPACE</p>
          <h1>Curry 中心</h1>
          <p class="intro">记录学习与思考，探索技术与创造。<br />欢迎来到我的个人空间。</p>
        </div>
        <div class="status-panel" role="status">
          <p class="panel-label">系统状态</p>
          <div class="status-row">
            <span class="dot" :class="{ 'dot--inactive': health?.status !== 'online' }" />
            <strong>{{ health?.status === 'online' ? 'online' : healthStatus === 'error' ? 'unavailable' : 'checking' }}</strong>
          </div>
          <p class="panel-copy">{{ health?.status === 'online' ? '网站服务运行正常。' : healthStatus === 'error' ? '暂时无法获取服务状态。' : '正在检查网站服务。' }}</p>
        </div>
      </div>
      <nav class="home-links" aria-label="首页导航" @pointerenter="cursorVisible = false">
        <button class="home-link home-link--project" type="button" disabled>个人项目</button>
        <NuxtLink class="home-link home-link--articles" to="/library">阅读文章</NuxtLink>
      </nav>
    </section>

  </main>
</template>

<style scoped>
.home-page {
  width: 100%;
  min-height: 100vh;
  min-height: 100dvh;
  padding: 0;
}

.home-hero {
  position: relative;
  isolation: isolate;
  overflow: hidden;
  display: grid;
  flex: none;
  grid-template-columns: minmax(0, 1fr);
  grid-template-rows: minmax(0, 1fr) auto;
  gap: 0;
  width: 100%;
  min-height: 100vh;
  min-height: 100dvh;
  padding: max(32px, env(safe-area-inset-top)) max(24px, calc((100vw - 1120px) / 2)) max(32px, env(safe-area-inset-bottom));
}

.home-hero > .hero-main,
.home-hero > .home-links {
  position: relative;
  z-index: 1;
}

.hero-main {
  display: grid;
  grid-template-columns: minmax(0, 1.35fr) minmax(240px, 0.65fr);
  gap: 24px;
  align-items: center;
  align-self: center;
}

.home-hero .status-panel {
  justify-self: center;
  border: 0;
  border-radius: 0;
  background: transparent;
  box-shadow: none;
  padding: 16px;
  text-align: center;
}

.home-hero .status-row {
  justify-content: center;
}

.home-hero .status-panel .panel-label {
  margin-bottom: 14px;
}

.home-hero .status-panel .panel-copy {
  margin-top: 14px;
}

.dot--inactive {
  background: #a4aaa6;
  box-shadow: 0 0 0 7px rgba(120, 128, 123, 0.12);
}

.home-links {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  margin: 0 calc(-1 * max(24px, (100vw - 1120px) / 2)) calc(-1 * max(32px, env(safe-area-inset-bottom)));
}

.home-link {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  min-width: 0;
  min-height: 80px;
  border: 0;
  padding: 18px 12px calc(18px + env(safe-area-inset-bottom));
  font: inherit;
  font-size: 16px;
  font-weight: 700;
  text-decoration: none;
}

.home-link--project {
  background: #dce6df;
  color: #435b51;
}

.home-link--articles {
  background: #1f5d50;
  color: #fff;
}

.home-link--articles:hover {
  background: #174a3f;
}

.home-link:focus-visible {
  outline: 2px solid #1f5d50;
  outline-offset: 5px;
}

.home-link:disabled {
  cursor: not-allowed;
}

.hero-orb {
  position: absolute;
  z-index: 0;
  left: 76%;
  top: 50%;
  width: clamp(210px, 29vw, 370px);
  aspect-ratio: 1;
  border-radius: 50%;
  pointer-events: none;
  overflow: hidden;
  opacity: 0.46;
  transform: translate(-50%, -50%);
  background: radial-gradient(circle at 30% 25%, #fffdf4 0%, #deede2 22%, #8eb9a9 55%, #3e756b 85%, #26594e 100%);
  box-shadow: inset -28px -36px 65px rgba(25, 74, 64, 0.26), inset 12px 14px 30px rgba(255, 255, 255, 0.7), 0 28px 65px rgba(42, 91, 78, 0.13);
}

.orb-trail {
  position: fixed;
  z-index: 100;
  inset: 0;
  pointer-events: none;
  opacity: 0;
  transition: none;
}

.orb-trail.is-visible {
  opacity: 1;
}

.follow-orb {
  position: absolute;
  left: 0;
  top: 0;
  width: 116px;
  height: 116px;
  border-radius: 50%;
  pointer-events: none;
  transform: translate3d(calc(var(--cursor-x, -100px) - 50%), calc(var(--cursor-y, -100px) - 50%), 0);
  transition: transform 0.18s cubic-bezier(0.2, 0.75, 0.25, 1);
  will-change: transform;
  background: radial-gradient(circle at 30% 25%, rgba(255, 255, 255, 0.96), rgba(186, 224, 203, 0.8) 35%, rgba(58, 126, 105, 0.72) 75%, rgba(32, 87, 75, 0.85));
  box-shadow: inset -4px -5px 9px rgba(18, 71, 56, 0.25), 0 5px 16px rgba(30, 91, 72, 0.2);
}

.follow-orb--trail {
  width: 80px;
  height: 80px;
  opacity: 0.65;
  transition-duration: 0.55s;
}

.hero-orb-texture {
  position: absolute;
  inset: 0;
  border-radius: inherit;
  opacity: 0.32;
  background: repeating-radial-gradient(ellipse at 32% 30%, transparent 0 12px, rgba(255, 255, 255, 0.48) 13px 14px, transparent 15px 25px);
  transform: rotate(-24deg) scale(1.15, 0.86);
}

@media (hover: none), (pointer: coarse) {
  .orb-trail {
    display: none;
  }

  .hero-orb {
    left: 80%;
    top: 24%;
    width: 215px;
    opacity: 0.3;
  }
}

@media (max-width: 700px) {
  .hero-main {
    grid-template-columns: 1fr;
    gap: 24px;
  }

  .home-hero .status-panel {
    justify-self: start;
    max-width: 320px;
    padding: 0;
    text-align: left;
  }

  .home-hero .status-row {
    justify-content: flex-start;
  }

  .home-hero .status-panel .panel-label {
    margin-bottom: 10px;
  }

  .home-hero .status-panel .panel-copy {
    margin-top: 10px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .orb-trail {
    display: none;
  }
}
</style>
