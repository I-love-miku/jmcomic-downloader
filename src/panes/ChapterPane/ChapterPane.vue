<script setup lang="ts">
import { ref, watch } from 'vue'
import { commands } from '../../bindings.ts'
import { useStore } from '../../store.ts'

import ChapterDownloadPanel from './components/ChapterDownloadPanel.vue'
import ChapterExportPanel from './components/ChapterExportPanel.vue'
import { computed } from 'vue'

export type ChapterPaneMode = 'download' | 'export'

const store = useStore()
const props = defineProps<{ source: string }>()
const comic = computed(() => store.details[props.source])

const chapterPaneMode = ref<ChapterPaneMode>('download')

watch(
  () => comic.value,
  () => {
    chapterPaneMode.value = 'download'
  },
)

async function reloadPickedComic() {
  if (comic.value === undefined) {
    return
  }

  const result = await commands.getComic(comic.value.id)
  if (result.status === 'error') {
    console.error(result.error)
    return
  }

  store.details[props.source] = result.data
}

async function showComicDownloadDirInFileManager() {
  if (comic.value === undefined) {
    return
  }

  const comicDownloadDir = comic.value.comicDownloadDir
  if (comicDownloadDir === undefined || comicDownloadDir === null) {
    console.error('comicDownloadDir的值为undefined或null')
    return
  }

  const result = await commands.showPathInFileManager(comicDownloadDir)
  if (result.status === 'error') {
    console.error(result.error)
  }
}
</script>

<template>
  <template v-if="comic">
    <div class="bookHero">
      <img
        :src="`https://${store.config?.coverDomain || 'cdn-msp3.18comic.vip'}/media/albums/${comic.id}_3x4.jpg`"
        referrerpolicy="no-referrer"
        alt="" />
      <div>
        <small>{{ comic.tags.slice(0, 6).join(' · ') }}</small>
        <h1>{{ comic.name }}</h1>
        <p>{{ comic.author.join('、') }}　·　JM{{ comic.id }}　·　全 {{ comic.chapterInfos.length }} 话</p>
        <div class="toolbar">
          <button class="orange" @click="commands.downloadComic(comic.id)">下载全部未下载章节</button>
          <button v-if="comic.isDownloaded" @click="showComicDownloadDirInFileManager">打开目录</button>
          <button @click="reloadPickedComic">刷新</button>
        </div>
      </div>
    </div>

    <ChapterDownloadPanel
      v-if="chapterPaneMode === 'download'"
      :source="source"
      v-model:chapter-pane-mode="chapterPaneMode"
      :reload="reloadPickedComic" />
    <ChapterExportPanel
      v-else
      :source="source"
      v-model:chapter-pane-mode="chapterPaneMode"
      :reload="reloadPickedComic" />
  </template>
</template>
