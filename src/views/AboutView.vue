<script setup lang="ts">
import { computed, ref, watch, type Directive } from "vue";
import { useRoute, RouterLink } from "vue-router";
import { localizedProjects } from "../composable/useProjects.ts";
import { t } from "../composable/i18n.ts";
import LangSwitch from "../components/langswitch.vue";

const route = useRoute();
const scroller = ref<HTMLElement | null>(null);

const slug = computed(() => route.params.slug as string);

const idx = computed(() => localizedProjects.value.findIndex((p) => p.slug === slug.value));

const project = computed(() => localizedProjects.value[idx.value]);

watch(slug, () => {
  scroller.value?.scrollTo({ top: 0, behavior: "instant" });
});

const observers = new WeakMap<HTMLElement, IntersectionObserver>();

const vReveal: Directive<HTMLElement, number | undefined> = {
  beforeMount(el, binding) {
    el.classList.add(binding.modifiers.line ? "reveal-line" : "reveal");
    el.style.transitionDelay = `${binding.value ?? 0}ms`;
  },

  mounted(el) {
    const io = new IntersectionObserver(
      ([entry]) => {
        if (!entry?.isIntersecting) return;

        el.classList.add("reveal-in");
        io.disconnect();
      },
      {
        threshold: 0.15,
        rootMargin: "0px 0px -40px 0px",
      },
    );

    io.observe(el);
    observers.set(el, io);
  },

  unmounted(el) {
    observers.get(el)?.disconnect();
    observers.delete(el);
  },
};
</script>

<template>
  <div
    ref="scroller"
    class="w-full h-screen overflow-y-auto scroll-smooth scrollbar-custom bg-[#242424] flex flex-col items-center px-4 sm:px-6 lg:px-10"
  >
    <header
      class="sticky top-0 z-30 w-full max-w-6xl min-h-16 shrink-0 flex items-center justify-between gap-3 px-1 sm:px-5 bg-[#242424]/90 backdrop-blur-md border-b border-white/5"
    >
      <RouterLink
        :to="{ name: 'home' }"
        class="flex items-center gap-2 text-sm text-gray-400 hover:text-red-500 transition-colors duration-300 space-grotesk-text group"
      >
        <span
          class="material-symbols-outlined text-lg transition-transform duration-300 group-hover:-translate-x-1"
        >
          arrow_back
        </span>

        {{ t.project.back }}
      </RouterLink>

      <div class="flex items-center gap-3 sm:gap-5 shrink-0">
        <p
          class="hidden sm:block text-xs tracking-widest uppercase text-gray-500 space-grotesk-text"
        >
          {{ t.project.details }}
        </p>

        <LangSwitch />
      </div>
    </header>

    <main
      :key="slug"
      class="w-full max-w-6xl flex flex-col gap-12 sm:gap-16 lg:gap-20 pt-10 sm:pt-14 lg:pt-16 pb-16 sm:pb-24"
    >
      <template v-if="project">
        <section class="w-full flex flex-col gap-6 sm:gap-8">
          <div
            v-reveal="0"
            class="flex flex-wrap items-center gap-x-3 gap-y-2 text-xs tracking-wide uppercase"
          >
            <template v-for="(tag, i) in project.tags" :key="tag">
              <span v-if="i" class="text-gray-600">/</span>
              <span class="text-red-500 space-grotesk-text">
                {{ tag }}
              </span>
            </template>
          </div>

          <h1
            v-reveal="100"
            class="max-w-5xl text-4xl sm:text-5xl md:text-6xl lg:text-7xl text-white font-bold leading-[1.08] tracking-tight break-words space-grotesk-text"
          >
            {{ project.title }}
          </h1>

          <div
            class="w-full grid grid-cols-1 md:grid-cols-[minmax(0,1fr)_auto] gap-6 md:gap-12 items-end"
          >
            <p
              v-reveal="200"
              class="max-w-2xl text-sm sm:text-base lg:text-lg leading-relaxed text-gray-400 space-grotesk-text"
            >
              {{ project.description }}
            </p>

            <div v-reveal="300" class="flex flex-wrap items-center gap-3 md:justify-end">
              <a
                v-if="project.links.demo"
                :href="project.links.demo"
                target="_blank"
                rel="noopener noreferrer"
                class="bg-red-500 text-white py-2.5 px-4 rounded hover:bg-red-600 transition-colors duration-300 space-grotesk-text text-sm flex items-center gap-2"
              >
                <i class="fa-solid fa-arrow-up-right-from-square"></i>
                {{ t.project.demo }}
              </a>

              <a
                v-if="project.links.github"
                :href="project.links.github"
                target="_blank"
                rel="noopener noreferrer"
                class="border border-white/15 text-gray-300 py-2.5 px-4 rounded hover:border-red-500 hover:text-red-500 transition-colors duration-300 space-grotesk-text text-sm flex items-center gap-2"
              >
                <i class="fa-brands fa-github"></i>
                {{ t.project.github }}
              </a>
            </div>
          </div>

          <p
            v-if="project.links.demo"
            v-reveal="350"
            class="text-xs leading-relaxed text-gray-600 space-grotesk-text"
          >
            {{ t.project.warning }}
          </p>
        </section>

        
<section class="w-full">
  <div
    v-reveal
    class="relative w-full overflow-hidden rounded-lg border border-white/10 bg-[#191919]"
  >
    <!-- Video takes priority -->
    <video
      v-if="project.video"
      :src="project.video"
      autoplay
      loop
      muted
      playsinline
      preload="metadata"
      class="block w-full h-auto max-h-[75vh] object-contain"
    ></video>

    <!-- Multiple project images -->
    <div
      v-else-if="project.images?.length"
      class="grid grid-cols-1 gap-3 p-3 sm:gap-5 sm:p-5"
      :class="
        project.images.length === 2
          ? 'sm:grid-cols-2'
          : project.images.length >= 3
            ? 'sm:grid-cols-2'
            : 'grid-cols-1'
      "
    >
      <img
        v-for="(img, i) in project.images"
        :key="i"
        :src="img"
        :alt="`${project.title} screenshot ${i + 1}`"
        class="block w-full h-auto max-h-[75vh] object-contain rounded-md"
        loading="lazy"
      />
    </div>

    <!-- Single image fallback -->
    <img
      v-else-if="project.image"
      :src="project.image"
      :alt="project.title"
      class="block w-full h-auto max-h-[75vh] object-contain"
    />

    <!-- Empty state -->
    <div
      v-else
      class="w-full min-h-[260px] sm:min-h-[400px] flex flex-col items-center justify-center gap-3 px-6 py-12 text-center"
    >
      <i class="fa-regular fa-image text-3xl text-gray-600"></i>

      <span class="text-sm text-gray-500 space-grotesk-text">
        {{ project.imageLabel }}
      </span>
    </div>
  </div>
</section>


        <hr v-reveal.line class="w-full border-t border-white/10" />

        <section
          class="w-full grid grid-cols-1 lg:grid-cols-[minmax(0,1fr)_240px] gap-12 lg:gap-20 items-start"
        >
          <div class="min-w-0 flex flex-col gap-14 sm:gap-20">
            <div class="flex flex-col gap-5 sm:gap-6">
              <div v-reveal class="flex items-center gap-4">
                <span class="text-xs text-red-500 tracking-widest space-grotesk-text"> 01 </span>

                <span class="h-px w-8 bg-red-500/60"></span>

                <h2 class="text-xl sm:text-2xl lg:text-3xl text-white font-bold space-grotesk-text">
                  {{ t.project.problem }}
                </h2>
              </div>

              <p
                v-reveal="100"
                class="max-w-2xl text-sm sm:text-base leading-[1.9] text-gray-400 space-grotesk-text"
              >
                {{ project.problem }}
              </p>
            </div>

            <div class="flex flex-col gap-5 sm:gap-6">
              <div v-reveal class="flex items-center gap-4">
                <span class="text-xs text-red-500 tracking-widest space-grotesk-text"> 02 </span>

                <span class="h-px w-8 bg-red-500/60"></span>

                <h2 class="text-xl sm:text-2xl lg:text-3xl text-white font-bold space-grotesk-text">
                  {{ t.project.architecture }}
                </h2>
              </div>

              <p
                v-reveal="100"
                class="max-w-2xl text-sm sm:text-base leading-[1.9] text-gray-400 space-grotesk-text"
              >
                {{ project.architecture?.description }}
              </p>
            </div>
          </div>

          <aside
            v-reveal="150"
            class="w-full lg:sticky lg:top-24 flex flex-col gap-7 border-t border-white/10 lg:border-t-0 pt-6 lg:pt-0"
          >
            <div class="flex flex-col gap-2">
              <span class="text-xs tracking-widest uppercase text-gray-500 space-grotesk-text">
                {{ t.project.timeline }}
              </span>

              <span class="text-sm text-white space-grotesk-text">
                {{ project.timeline.start }}
                <span class="text-gray-600 mx-1">—</span>
                {{ project.timeline.end }}
              </span>
            </div>

            <div class="h-px w-full bg-white/10"></div>

            <div class="flex flex-col gap-3">
              <span class="text-xs tracking-widest uppercase text-gray-500 space-grotesk-text">
                {{ t.project.stack }}
              </span>

              <div class="flex flex-wrap gap-x-2 gap-y-2">
                <template v-for="(s, i) in project.stack" :key="s">
                  <span class="text-sm text-gray-300 space-grotesk-text">
                    {{ s
                    }}<span v-if="i !== project.stack.length - 1" class="text-red-500 ml-2">/</span>
                  </span>
                </template>
              </div>
            </div>
          </aside>
        </section>

        <section class="w-full flex flex-col gap-5 sm:gap-7">
          <div v-reveal class="flex items-center justify-between gap-4">
            <span class="text-xs tracking-widest uppercase text-gray-500 space-grotesk-text">
              System architecture
            </span>

            <span class="text-xs text-gray-600 space-grotesk-text"> 02 / Diagram </span>
          </div>

          <div
            v-reveal="100"
            class="w-full min-h-[180px] sm:min-h-[260px] flex items-center justify-center overflow-hidden rounded-lg border border-white/10 bg-[#191919] p-3 sm:p-6"
          >
            <img
              v-if="project.architecture?.diagram"
              :src="project.architecture.diagram"
              :alt="`${project.title} architecture diagram`"
              class="block w-full h-auto max-h-[75vh] object-contain"
            />

            <div
              v-else
              class="min-h-[180px] flex flex-col items-center justify-center gap-3 text-center px-4"
            >
              <i class="fa-solid fa-diagram-project text-2xl text-gray-600"></i>

              <span class="text-sm text-gray-500 space-grotesk-text">
                {{ project.imageLabel }}
              </span>
            </div>
          </div>
        </section>

        <hr v-reveal.line class="w-full border-t border-white/10" />

        <section class="w-full grid grid-cols-1 lg:grid-cols-[240px_minmax(0,1fr)] gap-8 lg:gap-20">
          <div v-reveal class="flex flex-col gap-3">
            <div class="flex items-center gap-4">
              <span class="text-xs text-red-500 tracking-widest space-grotesk-text"> 03 </span>

              <span class="h-px w-8 bg-red-500/60"></span>
            </div>

            <h2 class="text-xl sm:text-2xl text-white font-bold space-grotesk-text">
              {{ t.project.next }}
            </h2>
          </div>

          <div class="flex flex-col">
            <div
              v-for="(item, i) in project.improvements"
              :key="i"
              v-reveal="i * 100"
              class="group relative grid grid-cols-[40px_minmax(0,1fr)] gap-4 sm:gap-6 py-5 border-t border-white/10"
            >
              <span class="text-xs text-red-500 pt-0.5 space-grotesk-text">
                {{ String(i + 1).padStart(2, "0") }}
              </span>

              <p
                class="text-sm sm:text-base leading-relaxed text-gray-400 group-hover:text-gray-200 transition-colors duration-300 space-grotesk-text"
              >
                {{ item }}
              </p>
            </div>

            <div class="border-t border-white/10"></div>
          </div>
        </section>

        <footer
          v-reveal
          class="w-full flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 pt-4"
        >
          <p class="text-xs tracking-widest uppercase text-gray-600 space-grotesk-text">
            End of project
          </p>

          <RouterLink
            :to="{ name: 'home' }"
            class="w-fit flex items-center gap-2 text-sm text-red-500 hover:text-white transition-colors duration-300 space-grotesk-text group"
          >
            <span
              class="material-symbols-outlined text-lg transition-transform duration-300 group-hover:-translate-x-1"
            >
              arrow_back
            </span>

            {{ t.project.back }}
          </RouterLink>
        </footer>
      </template>

      <div
        v-else
        class="w-full min-h-[60vh] flex items-center justify-center text-gray-400 text-sm space-grotesk-text"
      >
        Project not found.
      </div>
    </main>
  </div>
</template>

<style scoped>
.reveal {
  opacity: 0;
  transform: translateY(24px);
  transition:
    opacity 0.7s ease,
    transform 0.7s ease;
}

.reveal-line {
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 0.9s ease;
}

.reveal-in {
  opacity: 1;
  transform: none;
}

@media (prefers-reduced-motion: reduce) {
  .reveal,
  .reveal-line {
    opacity: 1;
    transform: none;
    transition: none;
  }
}
</style>
