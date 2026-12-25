<script setup lang="ts">
import {NInputNumber,NInput} from 'naive-ui'
import {useStore} from '../../../store'
const cfg=useStore().config!
const modes=[['System','系统代理'],['NoProxy','直连'],['Custom','自定义']] as const
const fields=[
 ['chapterConcurrency','章节并发数',1],
 ['imgConcurrency','图片并发数',1],
 ['chapterDownloadIntervalSec','章节下载间隔',0],
 ['imgDownloadIntervalSec','图片下载间隔',0],
 ['downloadAllFavoritesIntervalSec','收藏夹批量下载间隔',0]
] as const
</script>
<template>
<h3>代理设置</h3>
<div class="field">代理类型<div class="seg"><button v-for="[key,name] in modes" :key="key" :class="{active:cfg.proxyMode===key}" @click="cfg.proxyMode=key">{{name}}</button></div></div>
<div class="field" v-if="cfg.proxyMode==='Custom'">HTTP 代理
<div class="proxyFields"><n-input v-model:value="cfg.proxyHost" placeholder="代理主机"/><n-input-number :value="cfg.proxyPort" :min="1" :max="65535" :show-button="false" @update:value="n=>{if(n)cfg.proxyPort=n}"/></div></div>
<h3>下载速度</h3><small>修改并发数后重启应用生效。间隔设为 0 表示不等待。</small>
<div class="rateGrid">
<div class="field" v-for="[key,name,min] in fields" :key="key">
{{name}}
<n-input-number :value="cfg[key]" :min="min" :precision="0" @update:value="n=>{if(n!==null)cfg[key]=n}"><template #suffix v-if="!min">秒</template></n-input-number>
</div></div>
</template>
