<script setup lang="ts">
import { ArrowLeft, ArrowUpRight, BookOpen, Sparkles } from '@lucide/vue'

useHead({ title: '个人项目 - Curry 中心' })

const projects = [
  { number: '01', title: 'AI 聊天助手', description: '围绕问题展开对话，探索想法与解决思路。', label: 'AI ASSISTANT', to: '/projects/assistant', icon: Sparkles },
  { number: '02', title: '知识库问答', description: '结合知识库内容提问，找到有依据的回答。', label: 'KNOWLEDGE Q&A', to: '/projects/knowledge', icon: BookOpen }
]
</script>

<template>
  <main class="projects-page">
    <header class="projects-header">
      <NuxtLink class="back" to="/"><ArrowLeft :size="16" /> 返回首页</NuxtLink>
      <span>CURRY'S PERSONAL SPACE</span>
    </header>

    <section class="projects-content">
      <div class="intro-copy">
        <p class="eyebrow">SELECTED PROJECTS <span> / 01—02</span></p>
        <h1>个人项目<span>.</span></h1>
        <p class="lead">把想法变成可以体验的作品。<br>从这里开始探索。</p>
      </div>

      <div class="project-grid">
        <NuxtLink v-for="project in projects" :key="project.number" :to="project.to" class="project-card">
          <div class="card-top"><span>{{ project.number }} / {{ project.label }}</span><ArrowUpRight :size="19" /></div>
          <span class="card-icon"><component :is="project.icon" :size="25" :stroke-width="1.6" /></span>
          <div class="card-copy"><h2>{{ project.title }}</h2><p>{{ project.description }}</p></div>
          <div class="card-bottom"><span>查看项目</span></div>
        </NuxtLink>
      </div>
    </section>
    <footer class="projects-footer"><span>CURRY CENTER</span><span>持续探索，持续创造。</span></footer>
  </main>
</template>

<style scoped>
.projects-page { width: min(1180px, calc(100% - 64px)); min-height: 100dvh; margin: 0 auto; display: flex; flex-direction: column; }
.projects-header { display: flex; align-items: center; justify-content: space-between; gap: 16px; padding: 30px 0; border-bottom: 1px solid #dfe5df; }
.back { display: inline-flex; align-items: center; gap: 8px; font-size: 14px; font-weight: 650; color: #31594b; text-decoration: none; }
.projects-header > span, .projects-footer { color: #8b9a91; font-size: 10px; font-weight: 700; letter-spacing: .13em; }
.projects-content { flex: 1; padding: clamp(64px, 9vw, 118px) 0 90px; }
.intro-copy .eyebrow { color: #59776a; font-size: 11px; letter-spacing: .16em; }
.intro-copy .eyebrow span { color: #a0afa6; }
.intro-copy h1 { margin: 22px 0; color: #1b3029; font-size: clamp(48px, 6vw, 76px); line-height: 1.1; letter-spacing: -.04em; }
.intro-copy h1 span { color: #6a9b7c; }
.lead { margin: 0; color: #778980; font-size: 15px; line-height: 1.9; }
.project-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 18px; margin-top: 54px; }
.project-card { display: flex; min-height: 290px; flex-direction: column; padding: 27px; border: 1px solid #dfe7de; border-radius: 18px; background: rgba(255, 255, 255, .7); color: #1d332a; text-decoration: none; transition: transform .2s, border-color .2s, box-shadow .2s; }
.project-card:hover { transform: translateY(-4px); border-color: #9ab9a3; box-shadow: 0 16px 40px rgba(34, 79, 58, .08); }
.project-card:focus-visible, .back:focus-visible { outline: 2px solid #1f5d50; outline-offset: 4px; }
.card-top, .card-bottom { display: flex; align-items: center; justify-content: space-between; gap: 12px; }
.card-top { color: #8b9c91; font-size: 10px; font-weight: 700; letter-spacing: .1em; }
.card-top svg { color: #6c8e7b; }
.card-icon { display: grid; width: 54px; height: 54px; margin-top: 28px; place-items: center; border-radius: 15px; background: #e4eee5; color: #376d55; }
.card-copy h2 { margin: 22px 0 8px; font-size: 22px; }
.card-copy p { margin: 0; color: #809087; font-size: 14px; line-height: 1.7; }
.card-bottom { margin-top: auto; padding-top: 24px; color: #466e59; font-size: 12px; font-weight: 700; }
.projects-footer { display: flex; justify-content: space-between; gap: 12px; padding: 23px 0; border-top: 1px solid #dfe5df; }
@media (max-width: 700px) { .projects-page { width: calc(100% - 40px); } .projects-header > span { display: none; } .projects-content { padding: 64px 0; } .project-grid { grid-template-columns: 1fr; margin-top: 36px; } .project-card { min-height: 265px; } }
@media (prefers-reduced-motion: reduce) { .project-card { transition: none; } }
</style>
