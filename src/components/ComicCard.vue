<script setup lang="ts">
import { useMessage } from 'naive-ui'
const message = useMessage()
import { CategoryRespData, CategorySubRespData, commands } from '../bindings.ts'
import { useStore } from '../store.ts'
import IconButton from './IconButton.vue'
import { PhDownloadSimple, PhFolderOpen } from '@phosphor-icons/vue'

const store = useStore()

const props = defineProps<{
  source: string
  comicId: number
  comicTitle: string
  comicAuthor: string
  comicCategory: CategoryRespData
  comicCategorySub: CategorySubRespData
  comicDownloaded: boolean
  comicDownloadDir: string
}>()

async function pickComic() {
  const result = await commands.getComic(props.comicId)
  if (result.status === 'error') {
    message.error('操作失败，请查看日志')
    return
  }
  store.details[props.source] = result.data
}

async function downloadComic() {
  const result = await commands.downloadComic(props.comicId)
  if (result.status === 'error') {
    message.error('操作失败，请查看日志')
    return
  }
}

async function showComicDownloadDirInFileManager() {
  if (store.config === undefined) {
    return
  }
  const result = await commands.showPathInFileManager(props.comicDownloadDir)
  if (result.status === 'error') {
    message.error('操作失败，请查看日志')
  }
}
</script>

<template>
  <article tabindex="0" @click="pickComic" @keydown.enter.self="pickComic">
    <img
      loading="lazy"
      :src="`https://${store.config?.coverDomain || 'cdn-msp3.18comic.vip'}/media/albums/${comicId}_3x4.jpg`"
      referrerpolicy="no-referrer"
      alt="" />
    <div>
      <h3 :title="comicTitle">{{ comicTitle }}</h3>
      <small>{{ comicAuthor }} · {{ comicCategory.title }} {{ comicCategorySub.title }}</small>
    </div>
    <div class="quick" @click.stop>
      <IconButton v-if="comicDownloaded" title="打开下载目录" @click="showComicDownloadDirInFileManager">
        <PhFolderOpen :size="20" />
      </IconButton>
      <IconButton title="下载全部章节" @click="downloadComic"><PhDownloadSimple :size="20" /></IconButton>
    </div>
  </article>
</template>
