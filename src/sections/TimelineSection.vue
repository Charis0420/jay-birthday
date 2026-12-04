<script setup>
import { computed } from 'vue'
import { useI18n } from 'vue-i18n'

const { tm } = useI18n()
const nodes = tm('timeline.nodes')

// 左右排布：最后一个「拿到大赏」放右边
const side = ['left', 'right', 'left', 'right', 'right']

// 卡片内照片位置：第 3 张（左）照片在文字右边，其余照片在左
const mediaFirst = [true, true, false, true, true]

// 中线折线坐标（viewBox 100×100）
const ZX = [46, 54, 45, 55, 47]
const ZY = [10, 30, 50, 70, 90]

// 折线：节点间直接连线
const pathD = computed(() => {
  const pts = ZX.map((x, i) => ({ x, y: ZY[i] }))
  return pts.map((p, i) => `${i === 0 ? 'M' : 'L'} ${p.x} ${p.y}`).join(' ')
})

// 视频：src/assets/videos/node-4.mp4 / node-5.mp4（或 webm）
const videoModules = import.meta.glob('../assets/videos/node-*.{mp4,webm}', {
  eager: true,
  query: '?url',
  import: 'default',
})
// 照片：src/assets/timeline/node-1.webp … node-5.webp
const photoModules = import.meta.glob('../assets/timeline/node-*.webp', {
  eager: true,
  query: '?url',
  import: 'default',
})

const videoMap = {}
Object.keys(videoModules).forEach((k) => {
  const m = k.match(/node-(\d+)\.(mp4|webm)/)
  if (m) videoMap[Number(m[1]) - 1] = videoModules[k]
})
const photoMap = {}
Object.keys(photoModules).forEach((k) => {
  const m = k.match(/node-(\d+)\.webp/)
  if (m) photoMap[Number(m[1]) - 1] = photoModules[k]
})

// 每个节点：有视频优先视频，否则照片，再否则占位
const mediaList = computed(() =>
  Array.from({ length: 5 }, (_, i) => {
    if (videoMap[i]) return { type: 'video', url: videoMap[i] }
    if (photoMap[i]) return { type: 'photo', url: photoMap[i] }
    return { type: 'empty', url: null }
  }),
)
</script>

<template>
  <section
    id="timeline"
    class="timeline-bg flex h-[100dvh] snap-start flex-col justify-start overflow-y-auto px-6 pb-10 pt-20"
  >
    <header class="px-2 text-center">
      <h2 class="font-script text-3xl font-semibold md:text-4xl">{{ $t('timeline.title') }}</h2>
    </header>

    <div class="relative mx-auto mt-10 w-full max-w-md">
      <!-- 中间细灰棕铅笔折线（保持不动） -->
      <svg
        class="absolute inset-0 h-full w-full"
        viewBox="0 0 100 100"
        preserveAspectRatio="none"
        aria-hidden="true"
      >
        <path
          :d="pathD"
          fill="none"
          stroke="#9c8a83"
          stroke-width="1.1"
          stroke-linecap="round"
          stroke-linejoin="round"
          opacity="0.8"
        />
      </svg>

      <div
        v-for="(node, index) in nodes"
        :key="index"
        class="relative flex min-h-[170px] items-center"
      >
        <!-- 折线圆点：铅笔描边 + 浅粉填色 -->
        <span
          class="absolute left-1/2 top-1/2 h-3.5 w-3.5 -translate-x-1/2 -translate-y-1/2 rounded-full border-2 border-[#9c8a83] bg-blush"
        ></span>

        <template v-if="side[index] === 'left'">
          <div class="w-full md:w-1/2 md:pr-8">
            <article class="tl-card tl-card--left">
              <div
                class="flex items-start gap-3"
                :class="mediaFirst[index] ? '' : 'flex-row-reverse'"
              >
                <div class="tl-card-media">
                  <video
                    v-if="mediaList[index].type === 'video'"
                    class="tl-media"
                    :src="mediaList[index].url"
                    muted
                    loop
                    autoplay
                    playsinline
                  ></video>
                  <img
                    v-else-if="mediaList[index].type === 'photo'"
                    class="tl-media"
                    :src="mediaList[index].url"
                    :alt="node.title"
                  />
                  <div v-else class="tl-empty-text">待补照片</div>
                </div>
                <div
                  class="min-w-0 flex-1"
                  :class="mediaFirst[index] ? 'text-right' : 'text-left'"
                >
                  <p class="text-xs tracking-wide text-rose-soft">{{ node.date }}</p>
                  <h3 class="mt-0.5 font-hand text-lg font-semibold leading-tight">{{ node.title }}</h3>
                  <p class="mt-1 text-[13px] leading-relaxed text-ink-soft">{{ node.desc }}</p>
                </div>
              </div>
            </article>
          </div>
          <div class="w-1/2"></div>
        </template>

        <template v-else>
          <div class="hidden md:block md:w-1/2 order-1"></div>
          <div class="w-full md:w-1/2 md:order-2 md:pl-8">
            <article class="tl-card tl-card--right">
              <div class="flex items-start gap-3">
                <div class="tl-card-media">
                  <video
                    v-if="mediaList[index].type === 'video'"
                    class="tl-media"
                    :src="mediaList[index].url"
                    muted
                    loop
                    autoplay
                    playsinline
                  ></video>
                  <img
                    v-else-if="mediaList[index].type === 'photo'"
                    class="tl-media"
                    :src="mediaList[index].url"
                    :alt="node.title"
                  />
                  <div v-else class="tl-empty-text">待补照片</div>
                </div>
                <div class="min-w-0 flex-1 text-left">
                  <p class="text-xs tracking-wide text-rose-soft">{{ node.date }}</p>
                  <h3 class="mt-0.5 font-hand text-lg font-semibold leading-tight">{{ node.title }}</h3>
                  <p class="mt-1 text-[13px] leading-relaxed text-ink-soft">{{ node.desc }}</p>
                </div>
              </div>
            </article>
          </div>
        </template>
      </div>
    </div>
  </section>
</template>
