<script setup lang="ts">
import { ref, onMounted, onUnmounted } from "vue";
import { activeSection } from "../composable/active";
import LangSwitch from "./langswitch.vue";

defineProps<{
  stage?: number;
}>();

const isHover = ref(false);
let hoverTimeout: ReturnType<typeof setTimeout> | null = null;

function handleMouseMove(event: MouseEvent) {
  if (event.clientY <= window.innerHeight * 0.2) {
    if (hoverTimeout) {
      clearTimeout(hoverTimeout);
      hoverTimeout = null;
    }

    isHover.value = true;
  } else if (!hoverTimeout && isHover.value) {
    hoverTimeout = setTimeout(() => {
      isHover.value = false;
      hoverTimeout = null;
    }, 2000);
  }
}

onMounted(() => {
  window.addEventListener("mousemove", handleMouseMove);
});

onUnmounted(() => {
  window.removeEventListener("mousemove", handleMouseMove);

  if (hoverTimeout) {
    clearTimeout(hoverTimeout);
  }
});
</script>

<template>
  <header
    class="fixed top-0 left-0 z-50 w-full hidden md:flex justify-center px-6 transition-all duration-500"
    :class="
      stage === 1 && !isHover
        ? '-translate-y-full opacity-0 pointer-events-none'
        : 'translate-y-0 opacity-100'
    "
  >
    <div
      class="flex items-center justify-between w-full max-w-[1100px] h-12 px-5 py-7 rounded-b-xl border border-t-0 transition-all duration-500"
      :class="
        stage === 1
          ? 'bg-[#191919]/85 border-white/10 shadow-lg backdrop-blur-xl'
          : 'bg-[#242424]/75 border-transparent backdrop-blur-md'
      "
    >
      <a
        href="#home"
        class="shrink-0 text-lg font-bold text-white tracking-tight space-grotesk-text hover:text-red-500 transition-colors duration-300"
      >
        Rafi Pasya<span class="text-red-500">.</span>
      </a>

      <nav aria-label="Main navigation" class="flex items-center gap-8">
        <a
          href="#work"
          class="text-xs text-gray-400 hover:text-red-500 space-grotesk-text transition-colors duration-300"
          :class="{ '!text-red-500': activeSection === 'work' }"
        >
          Work
        </a>

        <a
          href="#experience"
          class="text-xs text-gray-400 hover:text-red-500 space-grotesk-text transition-colors duration-300"
          :class="{ '!text-red-500': activeSection === 'experience' }"
        >
          Experience
        </a>

        <a
          href="#stack"
          class="text-xs text-gray-400 hover:text-red-500 space-grotesk-text transition-colors duration-300"
          :class="{ '!text-red-500': activeSection === 'stack' }"
        >
          Stack
        </a>

        <a
          href="#contact"
          class="text-xs text-gray-400 hover:text-red-500 space-grotesk-text transition-colors duration-300"
          :class="{ '!text-red-500': activeSection === 'contact' }"
        >
          Contact
        </a>
      </nav>

      <div class="shrink-0">
        <LangSwitch />
      </div>
    </div>
  </header>

  <nav
    aria-label="Mobile navigation"
    class="fixed bottom-3 left-1/2 -translate-x-1/2 z-50 flex items-center w-[calc(100%-1.5rem)] max-w-[480px] gap-2 rounded-xl border border-white/10 bg-[#191919]/90 px-3 py-3 shadow-xl backdrop-blur-xl md:hidden"
  >
    <div class="flex flex-1 min-w-0 items-center justify-between gap-1">
      <a
        href="#work"
        class="flex-1 text-center text-[11px] text-gray-400 hover:text-red-500 space-grotesk-text transition-colors duration-300"
        :class="{ '!text-red-500': activeSection === 'work' }"
      >
        Work
      </a>

      <a
        href="#experience"
        class="flex-1 text-center text-[11px] text-gray-400 hover:text-red-500 space-grotesk-text transition-colors duration-300"
        :class="{ '!text-red-500': activeSection === 'experience' }"
      >
        Experience
      </a>

      <a
        href="#stack"
        class="flex-1 text-center text-[11px] text-gray-400 hover:text-red-500 space-grotesk-text transition-colors duration-300"
        :class="{ '!text-red-500': activeSection === 'stack' }"
      >
        Stack
      </a>

      <a
        href="#contact"
        class="flex-1 text-center text-[11px] text-gray-400 hover:text-red-500 space-grotesk-text transition-colors duration-300"
        :class="{ '!text-red-500': activeSection === 'contact' }"
      >
        Contact
      </a>
    </div>

    <div class="shrink-0 border-l border-white/15 pl-2">
      <LangSwitch />
    </div>
  </nav>
</template>
