<script setup lang="ts">
import { ref } from 'vue'
import { useStore } from '../../../store.ts'
import { NSwitch, NInput, NTooltip } from 'naive-ui'

const store = useStore()

const formats=['Jpeg','Png','Webp'] as const

const dirFmt = ref<string>(store.config?.dirFmt ?? '')

</script>

<template>
  <div v-if="store.config !== undefined" class="flex flex-col">
    <div class="field">下载格式<div class="seg"><button v-for="fmt in formats" :key="fmt" :class="{active:store.config.downloadFormat===fmt}" @click="store.config.downloadFormat=fmt">{{fmt==='Jpeg'?'JPG':fmt==='Webp'?'WebP':'PNG'}}</button></div></div>
 <div class="field">下载封面<n-switch v-model:value="store.config.shouldDownloadCover"/></div>
 <div class="dirTemplate"><b>下载目录格式</b>
    <n-tooltip placement="top" trigger="hover" :width="550">
      <div>
        可以用斜杠
        <span class="rounded bg-gray-500 px-1 text-white">/</span>
        来分隔目录层级
      </div>
      <div class="text-orange">至少要有两个层级，最后一层存放章节元数据，倒数第二层存放漫画元数据</div>
      <div class="font-semibold mt-2">可用字段：</div>
      <div class="grid grid-cols-2">
        <div>
          <span class="rounded bg-gray-500 px-1">comic_id</span>
          <span class="ml-2">漫画ID</span>
        </div>
        <div>
          <span class="rounded bg-gray-500 px-1">chapter_id</span>
          <span class="ml-2">章节ID</span>
        </div>
        <div>
          <span class="rounded bg-gray-500 px-1">comic_title</span>
          <span class="ml-2">漫画标题</span>
        </div>
        <div>
          <span class="rounded bg-gray-500 px-1">chapter_title</span>
          <span class="ml-2">章节标题</span>
        </div>
        <div>
          <span class="rounded bg-gray-500 px-1">author</span>
          <span class="ml-2">作者</span>
        </div>
        <div>
          <span class="rounded bg-gray-500 px-1">order</span>
          <span class="ml-2">章节在漫画里对应的序号</span>
        </div>
      </div>
      <div class="font-semibold mt-2">例如格式</div>
      <div class="bg-gray-200 rounded-md p-1 text-black w-fit">
        {author}/[{author}] {comic_title}({comic_id})/{order} - {chapter_title}
      </div>
      <div class="font-semibold">下载《蓦然回首》第1话会产生三层文件夹，分别是</div>
      <div class="flex gap-1 text-black">
        <span class="bg-gray-200 rounded-md px-2 w-fit">藤本树, 藤本タツキ</span>
        <span class="rounded bg-gray-500 px-1 text-white">/</span>
        <span class="bg-gray-200 rounded-md px-2 w-fit">[藤本树, 藤本タツキ] 蓦然回首(384524)</span>
        <span class="rounded bg-gray-500 px-1 text-white">/</span>
        <span class="bg-gray-200 rounded-md px-2 w-fit">1 - 第1话</span>
      </div>
      <template #trigger>
        <n-input
          v-model:value="dirFmt"
          size="medium"
          @blur="store.config.dirFmt = dirFmt"
          @keydown.enter="store.config.dirFmt = dirFmt" />
      </template>
    </n-tooltip>

    </div>
  </div>
</template>
