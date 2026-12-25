<script setup lang="ts">
import { getVersion } from '@tauri-apps/api/app'
import { invoke } from '@tauri-apps/api/core'
const openUrl = (url: string) => invoke('plugin:opener|open_url', { url })
import { ref, onMounted } from 'vue'
import { PhCopy, PhHeart, PhFolder, PhBookOpen, PhListBullets, PhInfo } from '@phosphor-icons/vue'
import { useMessage } from 'naive-ui'
const version = ref(''),
  msg = useMessage(),
  repo = 'https://github.com/I-love-miku/jmcomic-downloader'
onMounted(async () => (version.value = await getVersion()))
async function copy(feedback = false) {
  const text =
    'JM 漫画 v' +
    version.value +
    (feedback ? '\n系统：' + navigator.platform + '\n操作步骤：\n预期结果：\n实际结果：' : '')
  try {
    await navigator.clipboard.writeText(text)
    msg.success(feedback ? '已复制反馈模板' : '已复制版本信息')
  } catch {
    window.prompt('复制内容', text)
  }
}
</script>
<template>
  <h1>关于</h1>
  <div class="aboutPage">
    <img class="brandMark" src="./assets/JM.svg" alt="JM" />
    <h2>JM 漫画</h2>
    <button class="versionCopy" @click="copy()">
      版本 v{{ version }}
      <PhCopy />
    </button>
    <p>搜索与收藏漫画，按章节下载，导出 PDF 或 CBZ。</p>
    <div class="aboutGroup">
      <details>
        <summary>
          <PhListBullets />
          版本说明
          <span>v{{ version }}</span>
          <i>›</i>
        </summary>
        <ul>
          <li>切换页面时保留搜索列表和章节详情。</li>
          <li>在任务中心管理下载、导出进度。</li>
          <li>可独立配置漫画图片和封面域名。</li>
        </ul>
      </details>
      <button @click="openUrl(repo)">
        <PhFolder />
        项目主页
        <span>GitHub · I-love-miku</span>
        ↗
      </button>
      <button @click="copy(true)">
        <PhInfo />
        问题反馈
        <span>复制反馈模板</span>
        ›
      </button>
    </div>
    <div class="aboutGroup">
      <button @click="openUrl('https://github.com/lanyeeee/jmcomic-downloader')">
        <PhHeart />
        原项目与致谢
        <span>lanyeeee</span>
        ↗
      </button>
      <button @click="openUrl(repo + '/blob/main/LICENSE')">
        <PhBookOpen />
        开源许可
        <span>MIT License</span>
        ↗
      </button>
    </div>
    <small>原项目 © 2024–2026 lanyeeee</small>
  </div>
</template>
