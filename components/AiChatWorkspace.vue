<script setup lang="ts">
import { BookOpen, CircleAlert, House, MessageCircle, Paperclip, Send, Sparkles } from '@lucide/vue'

const props = defineProps<{ mode: 'assistant' | 'knowledge' }>()

const isKnowledge = computed(() => props.mode === 'knowledge')
const title = computed(() => isKnowledge.value ? '知识库问答' : 'AI 聊天助手')
const draft = ref('')
const knowledgeScope = ref<'personal' | 'temporary'>('personal')
const showUnavailable = ref(false)
let unavailableTimer: ReturnType<typeof setTimeout> | undefined

const prompts = computed(() => isKnowledge.value
  ? ['帮我梳理这个知识库的主要内容', '如何快速找到相关的学习资料？']
  : ['帮我梳理一个新的学习计划', '如何更清晰地解决一个复杂问题？'])

// 正式接口与可用性检测尚未确定；保留输入，不伪造回复或提交文件。
const submit = () => {
  if (!draft.value.trim()) return
  showUnavailable.value = true
  clearTimeout(unavailableTimer)
  unavailableTimer = setTimeout(() => { showUnavailable.value = false }, 3000)
}

onBeforeUnmount(() => clearTimeout(unavailableTimer))

// 普通回车发送；组合键换行，避免输入法选字时误发送。
const handleComposerKeydown = (event: KeyboardEvent) => {
  if (event.key !== 'Enter' || event.isComposing || event.keyCode === 229) return
  event.preventDefault()
  if (event.shiftKey || event.metaKey || event.ctrlKey || event.altKey) {
    const textarea = event.target as HTMLTextAreaElement
    if (textarea.value.length - (textarea.selectionEnd - textarea.selectionStart) >= textarea.maxLength) return
    textarea.setRangeText('\n', textarea.selectionStart, textarea.selectionEnd, 'end')
    textarea.dispatchEvent(new Event('input', { bubbles: true }))
    return
  }
  submit()
}
</script>

<template>
  <main class="workspace">
    <div v-if="showUnavailable" class="unavailable-toast" role="status"><CircleAlert :size="16" /> 服务不可用</div>
    <div class="workspace-body">
      <aside class="workspace-sidebar" aria-label="项目导航">
        <div class="sidebar-heading">
          <div class="sidebar-top"><span class="sidebar-mark"><Sparkles :size="17" /></span><div><strong>AI 工作空间</strong><small>CURRY CENTER</small></div></div>
          <NuxtLink to="/" class="home-link" aria-label="返回首页" title="返回首页"><House :size="17" /></NuxtLink>
        </div>
        <p class="sidebar-label">探索项目</p>
        <nav class="workspace-nav">
          <NuxtLink to="/projects/assistant" :class="{ active: !isKnowledge }"><MessageCircle :size="17" /> AI 聊天助手</NuxtLink>
          <NuxtLink to="/projects/knowledge" :class="{ active: isKnowledge }"><BookOpen :size="17" /> 知识库问答</NuxtLink>
        </nav>
        <div v-if="isKnowledge" class="knowledge-panel">
          <p class="sidebar-label">知识范围</p>
          <label class="scope-option"><input v-model="knowledgeScope" type="radio" value="personal" name="knowledge-scope"><span>我的知识库</span><small>默认</small></label>
          <label class="scope-option"><input v-model="knowledgeScope" type="radio" value="temporary" name="knowledge-scope"><span>临时知识库</span></label>
          <button v-if="knowledgeScope === 'temporary'" type="button" class="upload-button" disabled><Paperclip :size="15" /> 上传文档</button>
        </div>
      </aside>

      <section class="chat-panel" :aria-label="title">
        <div class="chat-header"><div><p>AI WORKSPACE</p><h1>{{ title }}</h1></div></div>
        <div class="chat-content">
          <div class="empty-state">
            <div class="empty-icon"><component :is="isKnowledge ? BookOpen : Sparkles" :size="27" :stroke-width="1.5" /></div>
            <p class="empty-eyebrow">{{ isKnowledge ? 'KNOWLEDGE Q&A' : 'AI ASSISTANT' }}</p>
            <h2>{{ isKnowledge ? '让知识，回应你的问题。' : '从一个问题开始。' }}</h2>
            <p class="empty-description">{{ isKnowledge ? '选择知识范围，探索与文档相关的内容。' : '记录灵感，梳理思路，寻找新的可能。' }}</p>
            <div class="suggestions" aria-label="示例问题">
              <button v-for="prompt in prompts" :key="prompt" type="button" @click="draft = prompt">{{ prompt }} <span>↗</span></button>
            </div>
          </div>
        </div>
        <div class="composer-area">
          <form class="composer" @submit.prevent="submit">
            <label for="chat-message" class="sr-only">输入消息</label>
            <textarea id="chat-message" v-model="draft" rows="2" maxlength="4000" :placeholder="isKnowledge ? '输入你想了解的问题…' : '输入你的问题或想法…'" @keydown="handleComposerKeydown" />
            <div class="composer-bottom"><span>{{ isKnowledge ? (knowledgeScope === 'personal' ? '我的知识库' : '临时知识库') : 'AI 聊天助手' }}</span><button type="submit" :disabled="!draft.trim()" aria-label="发送消息"><Send :size="17" /></button></div>
          </form>
        </div>
      </section>
    </div>
  </main>
</template>

<style scoped>
.workspace { width: min(1440px, 100%); height: max(100dvh, 650px); margin: 0 auto; display: flex; flex-direction: column; padding: 32px; }
.unavailable-toast { position: fixed; z-index: 1000; top: 24px; left: 50%; display: flex; align-items: center; gap: 8px; padding: 10px 16px; border: 1px solid #eadbc0; border-radius: 10px; color: #795b35; background: #fcf8ef; box-shadow: 0 8px 24px rgba(50, 45, 32, .12); font-size: 13px; white-space: nowrap; transform: translateX(-50%); }
.workspace-body { display: grid; flex: 1; min-height: 0; grid-template-columns: 245px minmax(0, 1fr); overflow: hidden; border: 1px solid #e0e8df; border-radius: 20px; background: rgba(255,255,255,.8); box-shadow: 0 20px 70px rgba(37, 68, 52, .06); }
.workspace-sidebar { display: flex; flex-direction: column; padding: 27px 18px; border-right: 1px solid #e8eee8; background: #f9fbf8; }
.sidebar-heading { display: flex; align-items: center; justify-content: space-between; gap: 8px; }
.sidebar-top { display: flex; align-items: center; gap: 11px; padding: 0 6px; }
.home-link { display: grid; flex: none; width: 36px; height: 36px; place-items: center; border-radius: 9px; color: #718b7b; text-decoration: none; }
.home-link:hover { color: #2f664b; background: #e7f0e6; }
.sidebar-mark { display: grid; width: 38px; height: 38px; place-items: center; border-radius: 12px; background: #dfece0; color: #3b7658; }
.sidebar-top strong, .sidebar-top small { display: block; }
.sidebar-top strong { color: #294738; font-size: 13px; }
.sidebar-top small { margin-top: 4px; color: #a4b2a7; font-size: 9px; letter-spacing: .1em; }
.sidebar-label { margin: 38px 8px 12px; color: #a3b0a7; font-size: 11px; font-weight: 700; }
.workspace-nav { display: grid; gap: 5px; }
.workspace-nav a { display: flex; align-items: center; gap: 10px; min-height: 42px; padding: 0 12px; border-radius: 9px; color: #71857a; font-size: 13px; text-decoration: none; }
.workspace-nav a.active { background: #e7f0e6; color: #2f664b; font-weight: 700; }
.workspace-nav a:hover { background: #edf3ec; }
.scope-option { display: flex; align-items: center; gap: 9px; padding: 10px 8px; color: #5b7164; font-size: 13px; cursor: pointer; }
.scope-option input { accent-color: #3b7958; }
.scope-option small { margin-left: auto; color: #9aa99f; }
.upload-button { display: flex; align-items: center; gap: 8px; width: 100%; margin-top: 10px; padding: 10px; border: 1px dashed #cfdcd1; border-radius: 9px; background: transparent; color: #8b9e91; font: inherit; font-size: 12px; cursor: not-allowed; }
.upload-button span { margin-left: auto; font-size: 10px; }
.chat-panel { display: flex; min-width: 0; min-height: 0; flex-direction: column; }
.chat-header { display: flex; align-items: center; justify-content: space-between; gap: 12px; padding: 22px 32px; border-bottom: 1px solid #edf1ec; }
.chat-header p { margin: 0 0 6px; color: #a1b0a6; font-size: 9px; font-weight: 700; letter-spacing: .14em; }
.chat-header h1 { margin: 0; color: #243c30; font-size: 16px; line-height: 1.3; }
.chat-content { display: grid; flex: 1; min-height: 0; overflow-y: auto; place-items: center; padding: 24px; }
.empty-state { width: min(520px, 100%); text-align: center; }
.empty-icon { display: grid; width: 64px; height: 64px; margin: 0 auto; place-items: center; border: 1px solid #dce9dd; border-radius: 20px; color: #4b8763; background: linear-gradient(145deg, #f3f8ef, #e3eee1); }
.empty-eyebrow { margin: 24px 0 10px; color: #91aa99; font-size: 10px; font-weight: 700; letter-spacing: .17em; }
.empty-state h2 { margin: 0; color: #254333; font-size: clamp(22px, 3vw, 30px); line-height: 1.35; }
.empty-description { margin: 12px 0 0; color: #8a9b90; font-size: 13px; line-height: 1.8; }
.suggestions { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 30px; }
.suggestions button { display: flex; align-items: center; justify-content: space-between; gap: 12px; min-height: 62px; padding: 13px; border: 1px solid #e4ece3; border-radius: 11px; color: #688070; background: #fbfcfa; font: inherit; font-size: 12px; line-height: 1.6; text-align: left; cursor: pointer; }
.suggestions button:hover { border-color: #a8c6ae; background: #f5f9f3; }
.suggestions button span { color: #8aa996; }
.composer-area { width: min(760px, 100%); margin: 0 auto; padding: 0 28px 24px; }
.composer { padding: 15px 16px 12px; border: 1px solid #dce7dc; border-radius: 15px; background: #fff; box-shadow: 0 8px 24px rgba(38, 83, 56, .05); }
.composer:focus-within { border-color: #86ad90; }
.composer textarea { display: block; width: 100%; min-height: 52px; max-height: 180px; resize: vertical; border: 0; outline: 0; color: #2c4537; background: transparent; font: inherit; font-size: 14px; line-height: 1.6; }
.composer textarea::placeholder { color: #adbbb0; }
.composer-bottom { display: flex; align-items: center; justify-content: space-between; color: #9aaa9e; font-size: 11px; }
.composer-bottom button { display: grid; width: 36px; height: 36px; place-items: center; border: 0; border-radius: 10px; color: #fff; background: #326d4e; cursor: pointer; }
.composer-bottom button:disabled { background: #d6e3d7; cursor: not-allowed; }
.sr-only { position: absolute; width: 1px; height: 1px; overflow: hidden; clip: rect(0, 0, 0, 0); white-space: nowrap; }
a:focus-visible, button:focus-visible, input:focus-visible { outline: 2px solid #397c59; outline-offset: 3px; }
@media (max-width: 700px) { .workspace { height: max(100dvh, 720px); padding: 12px; } .workspace-body { grid-template-columns: 1fr; grid-template-rows: auto minmax(0, 1fr); border-radius: 15px; } .workspace-sidebar { padding: 14px; border-right: 0; border-bottom: 1px solid #e8eee8; } .sidebar-heading { margin-bottom: 8px; } .workspace-sidebar > .sidebar-label { display: none; } .workspace-nav { grid-template-columns: 1fr 1fr; } .workspace-nav a { justify-content: center; } .knowledge-panel .sidebar-label { margin: 16px 8px 4px; } .knowledge-panel { display: flex; flex-wrap: wrap; align-items: center; gap: 0 8px; } .knowledge-panel .sidebar-label { width: 100%; } .upload-button { width: auto; margin: 4px 0; } .upload-button span { margin-left: 0; } .chat-header { padding: 17px 20px; } .chat-content { padding: 20px 18px; } .suggestions { grid-template-columns: 1fr; } .suggestions button { min-height: 48px; } .composer-area { padding: 0 16px 20px; } }
</style>
