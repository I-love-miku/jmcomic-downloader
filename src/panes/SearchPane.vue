<script setup lang="ts">
import { ref, computed, onUnmounted } from 'vue'
import { NSelect,NPagination, useMessage } from 'naive-ui'
import { PhBookOpen, PhMagnifyingGlass } from '@phosphor-icons/vue'
import { commands, type SearchSort } from '../bindings'
import { useStore } from '../store'
import ComicCard from '../components/ComicCard.vue'
const store = useStore(),
  msg = useMessage(),
  input = ref<HTMLInputElement>(),
  page = ref(1),
  sort = ref<SearchSort>('Latest'),
  busy = ref(false),
  category = ref(''),
  grid = ref<HTMLElement>()
const categories = computed(() => [
  ...new Set(store.searchResult?.content.map((x) => x.category.title).filter(Boolean)),
])
const items = computed(() =>
  store.searchResult?.content.filter((x) => !category.value || x.category.title === category.value),
)
let serial = 0
onUnmounted(() => serial++)
async function run(text: string, n = 1) {
  const term = text.trim()
  if (!term) return
  const id = ++serial
  busy.value = true
  try {
    const r = await commands.search(term, n, sort.value)
    if (serial !== id) return
    if (r.status === 'error') {
      msg.error('搜索失败，请检查网络设置与日志')
      return
    }
    store.details.search = undefined
    store.keyword = term
    page.value = n
    category.value = ''
    if ('Comic' in r.data) {
      store.searchResult = undefined
      store.details.search = r.data.Comic
    } else store.searchResult = r.data.SearchResult
    if (grid.value) grid.value.scrollTop = 0
  } finally {
    if (serial === id) busy.value = false
  }
}
function changeSort(value:SearchSort){sort.value=value;run(store.keyword)}
defineExpose({ run, focus: () => input.value?.focus() })
</script>
<template>
  <div v-if="!store.searchResult" class="landing">
    <div class="art">
      <PhBookOpen />
      <PhMagnifyingGlass />
    </div>
    <h1>漫画搜索</h1>
    <p>输入漫画名称、作者或 JM 编号</p>
    <form @submit.prevent="run(store.keyword)">
      <PhMagnifyingGlass />
      <input ref="input" v-model="store.keyword" placeholder="搜索漫画、作者或编号" type="search" />
      <button :disabled="busy">{{ busy ? '搜索中…' : '搜索' }}</button>
    </form>
  </div>
  <template v-else>
    <div class="toolbar">
<n-select style="width:180px" v-model:value="category" :options="[{label:'本页全部分类',value:''},...categories.map(c=>({label:c||'',value:c||''}))]"/>
      <small>{{ busy ? '搜索中…' : store.searchResult.total + ' 个结果' }}</small>
      <n-select style="width:150px" v-model:value="sort" :options="[{label:'最新',value:'Latest'},{label:'最多点击',value:'View'},{label:'最多图片',value:'Picture'},{label:'最多爱心',value:'Like'}]" @update:value="changeSort"/>
    </div>
    <div class="shelf" ref="grid" :class="{ compact: store.list }">
      <ComicCard
        v-for="c in items"
        :key="c.id"
        source="search"
        :comic-id="c.id"
        :comic-title="c.name"
        :comic-author="c.author"
        :comic-category="c.category"
        :comic-category-sub="c.categorySub"
        :comic-downloaded="c.isDownloaded"
        :comic-download-dir="c.comicDownloadDir" />
      <p v-if="!items?.length">没有匹配的漫画</p>
    </div>
    <n-pagination
      v-if="store.searchResult.total > 80"
      :page-count="Math.ceil(store.searchResult.total / 80)"
      :page="page"
      @update:page="run(store.keyword, $event)" />
  </template>
</template>
