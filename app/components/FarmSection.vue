<template>
  <section ref="root" class="overflow-hidden bg-[#E8EEE4] py-24 md:py-32">
    <div class="mx-auto max-w-7xl px-5 md:px-10">
      <div class="flex flex-col justify-between gap-6 md:flex-row md:items-end">
        <div>
          <p class="mb-6 inline-flex items-center gap-2 rounded-full bg-white/70 px-4 py-2 text-xs font-semibold" data-reveal><span class="h-1.5 w-1.5 rounded-full bg-forest" /> In the field</p>
          <h2 class="display text-4xl md:text-5xl lg:text-6xl" data-lines><span class="line-mask"><span class="line-inner">Harvested by hand,</span></span><span class="line-mask"><span class="line-inner italic text-leaf">row by row.</span></span></h2>
        </div>
        <p class="max-w-sm text-ink/70" data-reveal>Freshness starts long before the pack-house. Our pickers work the rows by hand, so only the right produce makes it into the bucket.</p>
      </div>

      <!-- main stage: crossfading photos with a slow zoom -->
      <div class="relative mt-12 aspect-[4/3] overflow-hidden rounded-[2rem] bg-forest sm:aspect-[16/9]" data-clip>
        <button v-for="(s, i) in farmShots" :key="s.src" class="fm-slide absolute inset-0 block h-full w-full cursor-zoom-in" :class="act === i ? 'is-on' : ''" :tabindex="act === i ? 0 : -1" :aria-hidden="act !== i" :aria-label="s.cap + '. Open larger'" @click="open({ type: 'lightbox', index: i, items: farmShots })">
          <img :src="asset(s.src)" :alt="s.alt" width="1600" height="897" loading="lazy" decoding="async" class="fm-img absolute inset-0 h-full w-full object-cover" />
        </button>
        <span class="pointer-events-none absolute inset-0 bg-gradient-to-t from-forest/85 via-forest/10 to-transparent" />
        <div class="pointer-events-none absolute inset-x-0 bottom-0 flex items-end justify-between gap-4 p-5 text-cream md:p-8">
          <div :key="act" class="fm-cap">
            <span class="eyebrow rounded-full bg-lime px-3 py-1.5 text-forest">{{ farmShots[act].tag }}</span>
            <span class="display mt-3 block max-w-lg text-xl md:text-4xl">{{ farmShots[act].cap }}</span>
          </div>
          <span class="display hidden shrink-0 text-3xl tabular-nums md:block"><span class="text-lime">0{{ act + 1 }}</span><span class="text-cream/60"> / 0{{ farmShots.length }}</span></span>
        </div>
      </div>

      <!-- picker: thumbnails with a progress bar on the active one -->
      <ul class="mt-3 grid grid-cols-4 gap-2 md:mt-4 md:gap-4" role="list">
        <li v-for="(s, i) in farmShots" :key="s.thumb">
          <button class="fm-thumb group relative block aspect-[16/10] w-full overflow-hidden rounded-xl bg-forest md:rounded-2xl" :class="act === i ? 'is-on' : ''" :aria-label="'Show photo ' + (i + 1) + ': ' + s.cap" :aria-current="act === i" @click="act = i">
            <img :src="asset(s.thumb)" alt="" width="480" height="269" loading="lazy" decoding="async" class="absolute inset-0 h-full w-full object-cover transition-transform duration-500 group-hover:scale-105" />
            <span class="absolute inset-0 bg-forest/40 transition-opacity duration-300" :class="act === i ? 'opacity-0' : 'opacity-100 group-hover:opacity-20'" />
            <span class="absolute inset-x-0 bottom-0 h-1 origin-left bg-lime transition-transform duration-500" :class="act === i ? 'scale-x-100' : 'scale-x-0'" />
          </button>
        </li>
      </ul>
    </div>
  </section>
</template>
<script setup lang="ts">
import { farmShots } from '~/data'
const asset = useAsset(); const { open } = useModal()
const act = ref(0)
const root = ref<HTMLElement>()
const { arm } = useAutoplay(root, () => { act.value = (act.value + 1) % farmShots.length }, 5000)
watch(act, arm)
</script>
<style>
.fm-slide { opacity: 0; transition: opacity 1s var(--ease); }
.fm-slide.is-on { opacity: 1; }
.fm-img { transform: scale(1.08); transition: transform 6s linear; }
.fm-slide.is-on .fm-img { transform: scale(1); }
.fm-cap { animation: fmcap .6s var(--ease) both; }
@keyframes fmcap { from { opacity: 0; transform: translateY(14px); } }
.fm-thumb { outline-offset: 3px; }
.fm-thumb.is-on { box-shadow: 0 0 0 2px #0E2A1C; }
@media (prefers-reduced-motion: reduce) { .fm-slide, .fm-img, .fm-cap { transition: none; animation: none; transform: none; } }
html.a11y-still .fm-img { transition: none; transform: none; }
</style>
