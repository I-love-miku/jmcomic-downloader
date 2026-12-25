<script setup lang="ts">
import { computed, nextTick, onMounted, ref, watch } from 'vue'
import { commands } from './bindings'
import { useMessage } from 'naive-ui'
import {
  PhMagnifyingGlass,
  PhCalendarBlank,
  PhHeart,
  PhDownloadSimple,
  PhSlidersHorizontal,
  PhListBullets,
  PhInfo,
  PhSquaresFour,
  PhUser,
  PhRows,
} from '@phosphor-icons/vue'
import LoginDialog from './dialogs/LoginDialog.vue'
import LogDialog from './dialogs/LogDialog.vue'
import SearchPane from './panes/SearchPane.vue'
import WeeklyPane from './panes/WeeklyPane.vue'
import FavoritePane from './panes/FavoritePane.vue'
import ChapterPane from './panes/ChapterPane/ChapterPane.vue'
import ProgressesPane from './panes/ProgressesPane/ProgressesPane.vue'
import Settings from './Settings.vue'
import About from './About.vue'
import { useStore } from './store'
import type { CurrentTabName } from './types'
import './desktop.css'
const store = useStore(),
  msg = useMessage()
const links = [
  ['search', '漫画搜索', PhMagnifyingGlass],
  ['weekly', '每周必看', PhCalendarBlank],
  ['favorite', '漫画收藏', PhHeart],
  ['tasks', '任务中心', PhDownloadSimple],
  ['settings', '设置', PhSlidersHorizontal],
  ['logs', '日志', PhListBullets],
  ['about', '关于', PhInfo],
] as const
const sources = ['search', 'weekly', 'favorite'] as const
const active = computed(() => store.currentTabName)
const isEmpty = computed(() => active.value === 'search' && !store.searchResult && !store.details.search)
const count = computed(() => [...store.progresses.values()].filter((p) => p.state !== 'Completed').length)
const weekly = ref(false),
  query = ref(''),
  search = ref<InstanceType<typeof SearchPane>>(),
  input = ref<HTMLInputElement>()
const logs = computed(() => active.value === 'logs')
function go(key: CurrentTabName) {
  if (key === active.value) return
  if (key === 'weekly') weekly.value = true
  store.currentTabName = key
  query.value = key === 'search' ? store.keyword : ''
}
async function submit() {
  const term = query.value.trim()
  if (!term) return
  go('search')
  query.value = term
  await search.value?.run(term)
}
function restart() {
  go('search')
  store.details.search = undefined
  store.searchResult = undefined
  store.keyword = query.value = ''
  store.reset++
  nextTick(() => search.value?.focus())
}
watch(
  () => store.keyword,
  (v) => {
    if (active.value === 'search') query.value = v
  },
)

onMounted(async () => {
  document.oncontextmenu = (e) => {
    if (!(e.target instanceof HTMLInputElement)) e.preventDefault()
  }
  document.onkeydown = (e) => {
    if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 'k') {
      e.preventDefault()
      if (isEmpty.value) search.value?.focus()
      else input.value?.focus()
    }
  }
  const cfg = await commands.getConfig()
  store.config = cfg
  watch(
    () => store.config,
    (config) => {
      if (!config) return
      const snapshot = JSON.parse(JSON.stringify(config))
      store.queueSave(async () => {
        try {
          const r = await commands.saveConfig(snapshot)
          if (r.status === 'error') msg.error('保存失败，请检查配置')
        }catch{
          msg.error('无法保存配置')
        }
        })
    },
    { deep: true },
  )
  if (cfg.username && cfg.password) {
    const r = await commands.login(cfg.username, cfg.password)
    if (r.status === 'ok') store.userProfile = r.data
  }
})
</script>
<template>
  <div class="desktop" v-if="store.config">
    <header>
      <strong>
        <img src="./assets/JM.svg" width="30" />
        JM 漫画
      </strong>
      <form v-show="!isEmpty" @submit.prevent="submit">
        <PhMagnifyingGlass />
        <input type="search" ref="input" v-model="query" placeholder="搜索漫画、作者或 JM 编号" />
        <kbd>⌘ / Ctrl K</kbd>
      </form>
    </header>
    <nav>
      <template v-for="[key, label, g] in links" :key="key">
        <small v-if="key === 'search' || key === 'favorite'">{{ key === 'search' ? '发现' : '我的' }}</small>
        <div v-if="key === 'settings'" style="flex: 1"></div>
        <button :class="{ active: key === active }" @click="go(key)">
          <component :is="g" />
          {{ label }}
          <b v-if="key === 'tasks' && count">{{ count }}</b>
        </button>
      </template>
      <button class="account" @click="store.login = true">
        <PhUser />
        {{ store.userProfile?.username || '账号登录' }}
      </button>
    </nav>
    <main>
      <template v-for="(key, i) in sources" :key="key">
        <div v-show="active === key && !store.details[key]" class="page">
          <div v-if="key !== 'search' || store.searchResult" class="toolbar">
            <h1>{{ links[i][1] }}</h1>
            <button v-if="key === 'search'" @click="restart">重新搜索</button>
            <button @click="store.list = !store.list" :title="store.list ? '网格' : '列表'">
              <PhSquaresFour v-if="store.list" />
              <PhRows v-else />
            </button>
          </div>
          <SearchPane
            v-if="key === 'search'"
            :key="store.reset"
            :ref="(el) => (search = el as InstanceType<typeof SearchPane>)" />
          <WeeklyPane v-if="key === 'weekly' && weekly" />
          <FavoritePane v-if="key === 'favorite'" />
        </div>
        <div class="page detailsPage" v-if="store.details[key]" v-show="active === key">
          <div class="toolbar">
            <button @click="store.details[key] = undefined">←　返回列表</button>
            <button v-if="key === 'search'" @click="restart">重新搜索</button>
          </div>
          <ChapterPane :key="store.details[key]?.id" :source="key" />
        </div>
      </template>
      <div class="page" v-show="active === 'tasks'">
        <h1>任务中心</h1>
        <ProgressesPane />
      </div>
      <Settings v-if="active === 'settings'" />
      <div class="page" v-show="logs">
        <h1>日志</h1>
        <LogDialog :showing="logs" />
      </div>
      <About v-if="active === 'about'" />
    </main>
    <LoginDialog v-model:showing="store.login" />
  </div>
</template>
