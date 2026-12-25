<script setup lang="tsx">
import { ProgressData } from '../../../types.ts'
import { ref, watchEffect, computed, nextTick, useTemplateRef, defineComponent, PropType } from 'vue'
import { PartialSelectionOptions, SelectionArea, SelectionEvent } from '@viselect/vue'
import { commands } from '../../../bindings.ts'
import { DropdownOption, NDropdown, NIcon, NProgress, ProgressProps } from 'naive-ui'
import { useStore } from '../../../store.ts'
import {
  PhPause,
  PhChecks,
  PhTrash,
  PhCaretRight,
  PhCloudArrowDown,
  PhClock,
  PhWarningCircle,
} from '@phosphor-icons/vue'

const store = useStore()

const selectionOptions: PartialSelectionOptions = {
  selectables: '.uncompleted-progresses-selection-container .selectable',
  features: { deselectOnBlur: true },
  boundaries: '.uncompleted-progresses-selection-container',
}
const selectionAreaRef = useTemplateRef('selectionAreaRef')
const selectedIds = ref<Set<number>>(new Set())
const selectableRefs = useTemplateRef('selectableRefs')

const uncompletedProgresses = computed<[number, ProgressData][]>(() =>
  Array.from(store.progresses.entries())
    .filter(([, { state }]) => state !== 'Completed')
    .sort((a, b) => b[1].totalImgCount - a[1].totalImgCount),
)

watchEffect(() => {
  // 只保留未完成的章节id
  const uncompletedIds = new Set(uncompletedProgresses.value.map(([chapterId]) => chapterId))
  for (const id of selectedIds.value) {
    if (!uncompletedIds.has(id)) {
      selectedIds.value.delete(id)
    }
  }
})

function extractIds(elements: Element[]): number[] {
  return elements
    .map((element) => element.getAttribute('data-key'))
    .filter(Boolean)
    .map(Number)
}

function updateSelectedIds({
  store: {
    changed: { added, removed },
  },
}: SelectionEvent) {
  extractIds(added).forEach((id) => selectedIds.value.add(id))
  extractIds(removed).forEach((id) => selectedIds.value.delete(id))
}

function unselectAll({ event, selection }: SelectionEvent) {
  if ((event?.target as HTMLElement)?.closest?.("button"))return
  if (!event?.ctrlKey && !event?.metaKey) {
    selection.clearSelection()
    selectedIds.value.clear()
  }
}

const dropdownX = ref<number>(0)
const dropdownY = ref<number>(0)
const dropdownShowing = ref<boolean>(false)
const dropdownOptions: DropdownOption[] = [
  {
    label: '全选',
    key: 'select-all',
    icon: () => (
      <NIcon size="20">
        <PhChecks />
      </NIcon>
    ),
    props: {
      onClick: () => {
        if (selectionAreaRef.value === undefined || selectableRefs.value === null) {
          dropdownShowing.value = false
          return
        }
        const selection = selectionAreaRef.value?.selection
        if (selection === undefined) {
          dropdownShowing.value = false
          return
        }
        selection.select(selectableRefs.value.map((ref) => ref?.$el))
        dropdownShowing.value = false
      },
    },
  },
  {
    label: '继续',
    key: 'resume',
    icon: () => (
      <NIcon size="20">
        <PhCaretRight />
      </NIcon>
    ),
    props: {
      onClick: () => {
        selectedIds.value.forEach(async (chapterId) => {
          const result = await commands.resumeDownloadTask(chapterId)
          if (result.status === 'error') {
            console.error(result.error)
          }
        })
        dropdownShowing.value = false
      },
    },
  },
  {
    label: '暂停',
    key: 'pause',
    icon: () => (
      <NIcon size="20">
        <PhPause />
      </NIcon>
    ),
    props: {
      onClick: () => {
        selectedIds.value.forEach(async (chapterId) => {
          const progressData = store.progresses.get(chapterId)
          if (progressData === undefined) {
            return
          }
          const { state } = progressData
          if (state === 'Completed' || state === 'Failed') {
            return
          }

          const result = await commands.pauseDownloadTask(chapterId)
          if (result.status === 'error') {
            console.error(result.error)
          }
        })
        dropdownShowing.value = false
      },
    },
  },
  {
    label: '删除',
    key: 'cancel',
    icon: () => (
      <NIcon size="20">
        <PhTrash />
      </NIcon>
    ),
    props: {
      onClick: () => {
        selectedIds.value.forEach(async (chapterId) => {
          const result = await commands.deleteDownloadTask(chapterId)
          if (result.status === 'error') {
            console.error(result.error)
          }
        })
        dropdownShowing.value = false
      },
    },
  },
]

async function showDropdown(e: MouseEvent) {
  dropdownShowing.value = false
  await nextTick()
  dropdownShowing.value = true
  dropdownX.value = e.clientX
  dropdownY.value = e.clientY
}

const UncompletedProgress = defineComponent({
  name: 'UncompletedProgress',
  props: {
    p: {
      type: Object as PropType<ProgressData>,
      required: true,
    },
  },
  setup(props) {
    async function onDoubleClick() {
      const chapterId = props.p.chapterInfo.chapterId
      if (props.p.state === 'Downloading' || props.p.state === 'Pending') {
        const result = await commands.pauseDownloadTask(chapterId)
        if (result.status === 'error') {
          console.error(result.error)
        }
      } else if (props.p.state === 'Paused') {
        const result = await commands.resumeDownloadTask(chapterId)
        if (result.status === 'error') {
          console.error(result.error)
        }
      } else {
        const progressData = store.progresses.get(chapterId)
        if (progressData === undefined) {
          return
        }
        const { comic } = progressData
        const result = await commands.createDownloadTask(comic, chapterId)
        if (result.status === 'error') {
          console.error(result.error)
        }
      }
    }

    function onContextMenu() {
      const chapterId = props.p.chapterInfo.chapterId
      if (selectedIds.value.has(chapterId)) {
        return
      }
      selectedIds.value.clear()
      selectedIds.value.add(chapterId)
    }

    const progressStatus = computed<ProgressProps['status']>(() => {
      if (props.p.state === 'Completed') {
        return 'success'
      } else if (props.p.state === 'Paused') {
        return 'warning'
      } else if (props.p.state === 'Failed') {
        return 'error'
      } else {
        return 'default'
      }
    })

    const colorClass = computed<string>(() => {
      if (props.p.state === 'Downloading') {
        return 'text-blue-500'
      } else if (props.p.state === 'Pending') {
        return 'text-gray-500'
      } else if (props.p.state === 'Paused') {
        return 'text-yellow-500'
      } else if (props.p.state === 'Failed') {
        return 'text-red-500'
      } else if (props.p.state === 'Completed') {
        return 'text-green-500'
      }

      return ''
    })

    const ProgressContent = () => {
      if (Number.isNaN(props.p.percentage)) {
        return <div class="ml-auto">{props.p.indicator}</div>
      }

      return (
        <NProgress
          class={colorClass.value}
          status={progressStatus.value}
          percentage={props.p.percentage}
          processing={props.p.state === 'Downloading'}>
          {props.p.indicator}
        </NProgress>
      )
    }

    return () => (
      <div
        class={[
          'selectable p-3 mb-2 rounded-lg',
          selectedIds.value.has(props.p.chapterInfo.chapterId) ? 'selected shadow-md' : 'hover:bg-gray-1',
        ]}
        onDblclick={onDoubleClick}
        onContextmenu={onContextMenu}>
        <div class="jobline">
          <img loading="lazy" referrerpolicy="no-referrer" alt="" src={`https://${store.config?.coverDomain||'cdn-msp3.18comic.vip'}/media/albums/${props.p.comic.id}_3x4.jpg`} />
          <div class="text-ellipsis whitespace-nowrap overflow-hidden" title={props.p.comic.name}>
            {props.p.comic.name}
          </div>
          <div class="text-ellipsis whitespace-nowrap overflow-hidden" title={props.p.chapterInfo.chapterTitle}>
            {props.p.chapterInfo.chapterTitle}
          </div>
          <button type="button" onClick={onDoubleClick} onDblclick={e=>e.stopPropagation()}>{props.p.state==='Failed'?'重试':props.p.state==='Paused'?'继续':'暂停'}</button>
          <button type="button" onClick={()=>commands.deleteDownloadTask(props.p.chapterInfo.chapterId)} onDblclick={e=>e.stopPropagation()}>移除</button>
        </div>
        <div class={`flex items-center mt-1 ${colorClass.value}`}>
          <NIcon class={[colorClass.value, 'mr-2']} size={20}>
            {props.p.state === 'Downloading' && <PhCloudArrowDown />}
            {props.p.state === 'Pending' && <PhClock />}
            {props.p.state === 'Paused' && <PhPause />}
            {props.p.state === 'Failed' && <PhWarningCircle />}
          </NIcon>
          <ProgressContent />
        </div>
      </div>
    )
  },
})
function toggleAll(){
 const wasSelected=selectedIds.value.size
 selectionAreaRef.value?.selection?.clearSelection()
 selectedIds.value.clear()
 if(!wasSelected)for(const [id] of uncompletedProgresses.value)selectedIds.value.add(id)
}
async function batch(action:'pause'|'resume'|'remove'){
 for(const id of [...selectedIds.value]){
 const task=store.progresses.get(id)
 if(!task)continue
 if(action==='remove')await commands.deleteDownloadTask(id)
 if(action==='pause'&&['Pending','Downloading'].includes(task.state))await commands.pauseDownloadTask(id)
 if(action==='resume'&&task.state==='Paused')await commands.resumeDownloadTask(id)
 }
}
</script>

<template>
  <div class="uncompleted-progresses-selection-container h-full flex flex-col px-2" @contextmenu="showDropdown">
    <SelectionArea ref="selectionAreaRef" :options="selectionOptions" @move="updateSelectedIds" @start="unselectAll" />
    <div class="toolbar"><small>拖动框选 · 右键菜单 · 双击暂停或继续</small>
<button @click="toggleAll">{{selectedIds.size?'取消选择':'全选'}}</button>
<button :disabled="!selectedIds.size" @click="batch('pause')">暂停</button>
<button :disabled="!selectedIds.size" @click="batch('resume')">继续</button>
<button :disabled="!selectedIds.size" @click="batch('remove')">移除</button></div>
<p v-if="!uncompletedProgresses.length" class="emptyTasks">暂无未完成任务</p>
    <div class="h-full select-none">
      <UncompletedProgress
        ref="selectableRefs"
        v-for="[chapterId, p] in uncompletedProgresses"
        :key="chapterId"
        :data-key="chapterId"
        :p="p" />
    </div>
    <n-dropdown
      placement="bottom-start"
      trigger="manual"
      :x="dropdownX"
      :y="dropdownY"
      :options="dropdownOptions"
      :show="dropdownShowing"
      :on-clickoutside="() => (dropdownShowing = false)" />
  </div>
</template>

<style scoped>
.uncompleted-progresses-selection-container {
  @apply select-none overflow-auto;
}

.uncompleted-progresses-selection-container .selected {
  @apply bg-[rgb(204,232,255)];
}

:global(.selection-area) {
  @apply bg-[rgba(46,115,252,0.5)];
}
</style>
