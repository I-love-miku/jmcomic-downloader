<script setup lang="ts">
import { ProgressData } from '../../../types.ts'
import {commands} from '../../../bindings'
import { computed } from 'vue'
import { useStore } from '../../../store.ts'

const store = useStore()

const completedProgresses = computed<[number, ProgressData][]>(() =>
  Array.from(store.progresses.entries())
    .filter(([, { state }]) => state === 'Completed')
    .sort((a, b) => {
      return b[1].totalImgCount - a[1].totalImgCount
    }),
)
</script>

<template>
  <div class="h-full flex flex-col gap-row-2 px-2 overflow-auto">
    <p v-if="!completedProgresses.length" class="emptyTasks">暂无已完成任务</p>
    <div
      class="jobline py-2 px-4 bg-gray-100 rounded-lg"
      v-for="[chapterId, { comic, chapterInfo }] in completedProgresses"
      :key="chapterId">
      <img loading="lazy" referrerpolicy="no-referrer" :src="`https://${store.config?.coverDomain||'cdn-msp3.18comic.vip'}/media/albums/${comic.id}_3x4.jpg`" alt=""/>
      <span class="text-ellipsis whitespace-nowrap overflow-hidden" :title="comic.name">
        {{ comic.name }}
      </span>
      <span class="text-ellipsis whitespace-nowrap overflow-hidden" :title="chapterInfo.chapterTitle">
        {{ chapterInfo.chapterTitle }}
      </span>
      <button @click="commands.showPathInFileManager(chapterInfo.chapterDownloadDir||comic.comicDownloadDir||store.config!.downloadDir)">打开目录</button>
      <button @click="store.progresses.delete(chapterId)">移除记录</button>
    </div>
  </div>
</template>
