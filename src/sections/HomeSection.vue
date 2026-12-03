<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

// 生日目标时间：2027-04-20 00:00（首尔时间，UTC+9）
const TARGET = new Date('2027-04-20T00:00:00+09:00').getTime()

const now = ref(Date.now())
let timer = null

const remaining = computed(() => {
  const diff = Math.max(0, TARGET - now.value)
  return {
    days: Math.floor(diff / 86_400_000),
    hours: Math.floor(diff / 3_600_000) % 24,
    minutes: Math.floor(diff / 60_000) % 60,
    seconds: Math.floor(diff / 1_000) % 60,
  }
})

// 个位数补零：01、02 这种两位格式
const pad = (n) => String(n).padStart(2, '0')
const display = computed(() => ({
  days: pad(remaining.value.days),
  hours: pad(remaining.value.hours),
  minutes: pad(remaining.value.minutes),
  seconds: pad(remaining.value.seconds),
}))

// 西雅图雨丝（左半边）与首尔樱花花瓣（右半边）
const rainDrops = ref([])
const petals = ref([])

onMounted(() => {
  timer = setInterval(() => {
    now.value = Date.now()
  }, 1000)

  rainDrops.value = Array.from({ length: 32 }, () => ({
    left: Math.random() * 50,
    delay: -(Math.random() * 2.5),
    duration: 0.7 + Math.random() * 0.7,
    height: 14 + Math.random() * 16,
    opacity: 0.4 + Math.random() * 0.3,
  }))

  petals.value = Array.from({ length: 18 }, () => ({
    left: 50 + Math.random() * 48,
    delay: -(Math.random() * 8),
    duration: 7 + Math.random() * 6,
    size: 10 + Math.random() * 10,
    opacity: 0.6 + Math.random() * 0.4,
  }))
})

onUnmounted(() => {
  if (timer) clearInterval(timer)
})
</script>

<template>
  <section
    id="home"
    class="relative h-[100dvh] snap-start overflow-y-auto overflow-x-hidden"
  >
    <!-- 双城背景：左西雅图雨雾，右首尔樱花 -->
    <div class="city-bg absolute inset-0"></div>

    <!-- 雨丝层（左） -->
    <div class="absolute inset-0 overflow-hidden" aria-hidden="true">
      <span
        v-for="(d, i) in rainDrops"
        :key="'rain-' + i"
        class="rain-drop"
        :style="{
          left: d.left + '%',
          height: d.height + 'px',
          opacity: d.opacity,
          animationDelay: d.delay + 's',
          animationDuration: d.duration + 's',
        }"
      ></span>
    </div>

    <!-- 樱花层（右） -->
    <div class="absolute inset-0 overflow-hidden" aria-hidden="true">
      <span
        v-for="(p, i) in petals"
        :key="'petal-' + i"
        class="petal"
        :style="{
          left: p.left + '%',
          width: p.size + 'px',
          height: p.size + 'px',
          opacity: p.opacity,
          animationDelay: p.delay + 's',
          animationDuration: p.duration + 's',
        }"
      ></span>
    </div>

    <!-- 内容 -->
    <div
      class="relative z-10 mx-auto flex h-full max-w-3xl flex-col items-center px-6 pt-24 text-center"
    >
      <h1 class="font-script home-title">Jay's Birthday</h1>
      <p class="mt-3 text-sm tracking-[0.35em] text-ink-soft">Jay020420</p>

      <div class="mt-10 w-full max-w-sm rounded-3xl bg-white/55 px-6 py-6 backdrop-blur-sm">
        <p class="text-sm text-ink-soft">{{ $t('home.countdown') }}</p>
        <div class="mt-4 flex items-stretch justify-center gap-2">
          <div class="flex min-w-[64px] flex-col items-center rounded-2xl border border-rose-soft/40 bg-white/60 px-3 py-3">
            <span class="text-2xl font-semibold tabular-nums">{{ display.days }}</span>
            <span class="mt-1 text-xs text-ink-soft">{{ $t('home.days') }}</span>
          </div>
          <div class="flex min-w-[64px] flex-col items-center rounded-2xl border border-rose-soft/40 bg-white/60 px-3 py-3">
            <span class="text-2xl font-semibold tabular-nums">{{ display.hours }}</span>
            <span class="mt-1 text-xs text-ink-soft">{{ $t('home.hours') }}</span>
          </div>
          <div class="flex min-w-[64px] flex-col items-center rounded-2xl border border-rose-soft/40 bg-white/60 px-3 py-3">
            <span class="text-2xl font-semibold tabular-nums">{{ display.minutes }}</span>
            <span class="mt-1 text-xs text-ink-soft">{{ $t('home.minutes') }}</span>
          </div>
          <div class="flex min-w-[64px] flex-col items-center rounded-2xl border border-rose-soft/40 bg-white/60 px-3 py-3">
            <span class="text-2xl font-semibold tabular-nums">{{ display.seconds }}</span>
            <span class="mt-1 text-xs text-ink-soft">{{ $t('home.seconds') }}</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
