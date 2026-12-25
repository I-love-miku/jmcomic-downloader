<script setup lang="ts">
import { ref, reactive } from 'vue'
import { open } from '@tauri-apps/plugin-dialog'
import { NSelect,NInputNumber,NSwitch,useMessage } from 'naive-ui'
import { useStore } from './store'
import DownloadSettings from './dialogs/SettingsDialog/components/DownloadSettings.vue'
import NetworkSettings from './dialogs/SettingsDialog/components/NetworkSettings.vue'
import { commands } from './bindings'
import { appDataDir } from '@tauri-apps/api/path'
const store = useStore(),
  cfg = store.config!,
  tab = ref(0),
  msg = useMessage()
const apiOptions = ['www.cdnutc.cc','www.cdngwc.net','www.cdngwc.club','www.cdnutc.me'].map((host,i)=>({label:'线路 '+(i+1)+' · '+host,value:'Domain'+(i+1)})).concat({label:'自定义',value:'Custom'})
const imageOptions=['cdn-msp2.jmdanjonproxy.vip','cdn-msp.jmapiproxy3.cc','cdn-msp2.jmapiproxy3.cc','cdn-msp.jmdanjonproxy.xyz'].map(value=>({label:value,value}))
const strategies=[{label:'跳过已有文件',value:'SkipExisting'},{label:'跳过曾导出章节',value:'SkipExported'},{label:'每次重新导出',value:'None'}]
const checking=ref(false)
const probing=ref('')
async function probe(host:string){
 if(probing.value)return
 probing.value=host
 try{
 const ok=await commands.probeImageHost(host)
 if(ok)msg.success(host+' 可连接，具体图片以实际下载为准')
 else msg.warning(host+' 暂时无法确认连接')
 }finally{probing.value=''}
}
async function testApi(){
 checking.value=true
 try{await store.waitForConfig()

 const r=await commands.getWeeklyInfo()
 if(r.status==='ok')msg.success('每周必看接口可用（含内置备用线路）')
 else msg.warning('请求失败，请检查线路和代理')
 }finally{checking.value=false}
}
const hosts = reactive([
  {
    key: 'imageDomain' as const,
    label: '漫画图片下载地址',
    fallback: 'cdn-msp2.jmdanjonproxy.vip',
    custom: !!cfg.imageDomain,
    text: cfg.imageDomain,
  },
  {
    key: 'coverDomain' as const,
    label: '封面下载地址',
    fallback: 'cdn-msp3.18comic.vip',
    custom: !!cfg.coverDomain,
    text: cfg.coverDomain,
  },
])
function enableCustom(h: (typeof hosts)[number]){
 h.custom=true
 if(h.text)apply(h)
}
function apply(h: (typeof hosts)[number]) {
  const name = h.text
    .trim()
    .toLowerCase()
    .replace(/^https:\/\//, '')
    .replace(/\/$/, '')
  if (
    !name.includes('.') ||
    name.length > 253 ||
    name.split('.').some((p) => !/^([a-z0-9]|[a-z0-9][a-z0-9-]{0,61}[a-z0-9])$/.test(p))
  ) {
    msg.warning('请输入域名，不包含路径或端口')
    return
  }
  h.text = name
  cfg[h.key] = name
}
async function dir(key: 'downloadDir' | 'exportDir') {
  const selected = await open({ directory: true })
  if (selected) cfg[key] = selected
}
async function configDir() {
  await commands.showPathInFileManager(await appDataDir())
}
</script>
<template>
  <div class="settings">
    <h1>设置</h1>
    <div class="seg">
      <button
        v-for="(name, i) in ['下载', '网络', '导出', '日志与账号']"
        :key="name"
        :class="{ active: tab === i }"
        @click="tab = i">
        {{ name }}
      </button>
    </div>
    <div class="surface">
      <template v-if="tab === 0">
        <div class="field">
          下载目录
          <button class="pathButton" :title="cfg.downloadDir" @click="dir('downloadDir')">{{ cfg.downloadDir }}</button>
        </div>
        <DownloadSettings />
      </template>
      <template v-if="tab === 1">
        <h3>服务地址</h3>
        <div class="field">
          API 线路
          <div class="apiSelect"><n-select v-model:value="cfg.apiDomainMode" :options="apiOptions"/><button :disabled="checking" @click="testApi">{{checking?'检测中…':'检测连接'}}</button></div>
        </div>
        <div v-if="cfg.apiDomainMode === 'Custom'" class="field">
          自定义 API 域名
          <input
            :value="cfg.customApiDomain"
            @change="cfg.customApiDomain = ($event.target as HTMLInputElement).value.trim()" />
        </div>
        <div v-for="h in hosts" :key="h.key" class="host">
          <div class="field">
            {{ h.label }}
            <div class="apiSelect"><button :disabled="!!probing" @click="probe(cfg[h.key]||h.fallback)">{{probing===(cfg[h.key]||h.fallback)?'检测中…':'检测连接'}}</button>
            <div class="seg">
              <button
                :class="{ active: !h.custom }"
                @click="
                  h.custom = false;
                  cfg[h.key] = ''
                ">
                默认
              </button>
              <button :class="{ active: h.custom }" @click="enableCustom(h)">自定义</button>
            </div></div>
          </div>
          <div v-if="h.custom && h.key==='imageDomain'" class="imageOptions">
<n-select filterable tag :options="imageOptions" :value="h.text||null" placeholder="选择备用线路，或输入域名后按回车" @update:value="v=>{h.text=v;apply(h)}"/>
</div>
<div v-else class="url">
            https://
            <input
              v-if="h.custom"
              v-model="h.text"
              placeholder="cdn.example.com"
              @keydown.enter="apply(h)"
              @change="apply(h)" />
            <span v-else>{{ h.fallback }}</span>
          </div>
          <small v-if="h.custom">当前使用 {{ cfg[h.key] || h.fallback }}</small>
        </div>
        <NetworkSettings />
      </template>
      <template v-if="tab === 2">
        <div class="field">
          导出目录
          <button class="pathButton" :title="cfg.exportDir" @click="dir('exportDir')">{{ cfg.exportDir }}</button>
        </div>
        <div class="field">
          PDF 创建并发数
<n-input-number :min="1" :precision="0" :value="cfg.createPdfConcurrency" @update:value="v=>{if(v)cfg.createPdfConcurrency=v}"/>
        </div>
        <div class="field"><div>创建后自动合并 PDF<small>手选章节不合并</small></div><n-switch disabled :value="false"/></div>
        <div class="field"><div>整部导出策略<small>手选章节始终重新导出</small></div><n-select v-model:value="cfg.exportSkipMode" :options="strategies"/></div>
      </template>
      <template v-if="tab === 3">
        <div class="field">
          输出文件日志
          <n-switch v-model:value="cfg.enableFileLogger"/>
        </div>
        <div class="field">
          {{ store.userProfile?.username || '未登录' }}
          <button @click="store.login = true">账号登录</button>
        </div>
        <div class="field">
          登录信息
          <button
            @click="
              cfg.username = '';
              cfg.password = ''
            ">
            清除记住的账号密码
          </button>
        </div>
      </template>
    </div>
    <button @click="configDir">打开配置目录</button>
  </div>
</template>
