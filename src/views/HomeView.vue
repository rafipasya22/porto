
<script setup lang="ts">
import Nav from "../components/Nav.vue";
import {
  computed,
  onMounted,
  ref,
  type Directive,
  onBeforeUnmount,
} from "vue";
import { activeSection } from "../composable/active.ts";
import { RouterLink } from "vue-router";
import { localizedProjects as projects } from "../composable/useProjects.ts";
import { t } from "../composable/i18n.ts";

const stage = ref<0 | 1>(0);
const openGroup = ref<number | null>(null);
const preview = ref<{ title: string; src: string } | null>(null);

const observers = new WeakMap<HTMLElement, IntersectionObserver>();

const vReveal: Directive<HTMLElement, number | undefined> = {
  beforeMount(el, binding) {
    el.classList.add("reveal");
    el.style.transitionDelay = `${binding.value ?? 0}ms`;
  },

  mounted(el) {
    const io = new IntersectionObserver(
      ([entry]) => {
        if (!entry?.isIntersecting) return;

        el.classList.add("reveal-in");
        io.disconnect();
      },
      { threshold: 0.15, rootMargin: "0px 0px -40px 0px" },
    );

    io.observe(el);
    observers.set(el, io);
  },

  unmounted(el) {
    observers.get(el)?.disconnect();
    observers.delete(el);
  },
};

function splitLabel(label: string) {
  const [num, ...rest] = label.split(" / ");
  return { num, rest: rest.join(" / ") };
}

const labels = computed(() => ({
  work: splitLabel(t.value.work.label),
  experience: splitLabel(t.value.experience.label),
  stack: splitLabel(t.value.stack.label),
  contact: splitLabel(t.value.contact.label),
}));

function openPreview(title: string, src: string) {
  preview.value = { title, src };
}

function closePreview() {
  preview.value = null;
}

function onKey(e: KeyboardEvent) {
  if (e.key === "Escape") closePreview();
}

function toggleGroup(i: number) {
  openGroup.value = openGroup.value === i ? null : i;
}

const publications = [
  {
    waktu: "2026",
    title:
      "Implementation of Steganography Encryption and Decryption Methods on Digital Images in Web-Based Applications · Jurnal Processor",
    desc: "Reyhan Mochamad Fabian, Yosua Adriel Tamba, Muhammad Rifki Lathif, Muhamad Rafi Pasya Martadisastra, dkk.",
  },
  {
    waktu: "2024",
    title:
      "Pengembangan Model Pohon Keputusan untuk Menentukan Jurusan Pada SMA Menggunakan Bahasa C++ · JTEKSIS",
    desc: "Rangga Ali Mustofa, Muhamad Rafi Pasya Martadisastra, dkk",
  },
];

const groups = computed(() => [
  {
    title: "Internships and Organization Experience",
    items: t.value.experiences.map((e) => ({
      waktu: e.waktu,
      title: `${e.pos} · ${e.company}`,
      desc: e.desc,
    })),
  },
  {
    title: "Certifications",
    items: t.value.certificates.map((c) => ({
      waktu: `${c.DateStart} - ${c.DateEnd}`,
      title: `${c.Title}`,
      desc: `${c.Issuer}`,
    })),
  },
  {
    title: "Publications",
    items: publications,
  },
]);

const scroller = ref<HTMLElement | null>(null);

const sectionIds = ["home", "work", "experience", "stack", "contact"];

const skill = [
  {
    group: "Frontend / Mobile",
    items: ["HTML & CSS", "Vue.js", "React Native", "TypeScript"],
  },
  {
    group: "Backend & Data",
    items: ["Python", "FastAPI", "SQL", "PostgreSQL", "Supabase"],
  },
  {
    group: "AI, Embedded & Tools",
    items: ["TensorFlow/Keras", "C++", "Arduino/ESP32", "Docker", "Git"],
  },
];

const contacts = computed(() => [
  {
    icon: "fa-solid fa-envelope",
    label: "rafipas101@gmail.com",
    href: "mailto:rafipas101@gmail.com",
  },
  {
    icon: "fa-brands fa-linkedin",
    label: "LinkedIn",
    href: "https://www.linkedin.com/in/muhamadrafipasya",
  },
  {
    icon: "fa-brands fa-github",
    label: "GitHub",
    href: "https://github.com/rafipasya22/",
  },
  {
    icon: "fa-solid fa-file-pdf",
    label: t.value.contact.resume,
    href: "/cv.pdf",
    preview: "/cv.pdf",
  },
]);

function updateActive() {
  const el = scroller.value;
  if (!el) return;

  const line = el.getBoundingClientRect().top + el.clientHeight * 0.4;

  let current = sectionIds[0]!;

  for (const id of sectionIds) {
    const s = document.getElementById(id);
    if (s && s.getBoundingClientRect().top <= line) current = id;
  }

  if (el.scrollTop + el.clientHeight >= el.scrollHeight - 2) {
    current = sectionIds.at(-1)!;
  }

  activeSection.value = current;
  stage.value = el.scrollTop > 100 ? 1 : 0;
}

onMounted(() => {
  updateActive();
  toggleGroup(0);
  window.addEventListener("keydown", onKey);
});

onBeforeUnmount(() => {
  window.removeEventListener("keydown", onKey);
});
</script>

<template>
  <div class="w-full h-screen bg-[#242424] flex flex-col items-center justify-start relative">
    <Nav :stage="stage" />

    <div
      ref="scroller"
      @scroll.passive="updateActive"
      class="w-full flex-1 min-h-0 scroll-smooth scrollbar-custom z-10 overflow-y-auto"
    >
      <section id="home" class="relative min-h-[100svh] w-full overflow-hidden bg-[#242424]">
        <div
          class="absolute inset-0 pointer-events-none"
          style="
            background:
              radial-gradient(ellipse at 80% 45%, rgba(115, 25, 25, 0.3) 0%, transparent 45%),
              radial-gradient(ellipse at 5% 10%, rgba(100, 30, 30, 0.12) 0%, transparent 40%);
          "
        ></div>

        <div
          class="relative z-10 max-w-[1440px] min-h-[100svh] mx-auto px-6 sm:px-10 md:px-14 lg:px-20 flex flex-col justify-center pt-28 pb-12 md:pt-32 md:pb-16"
        >
          <div class="grid grid-cols-1 md:grid-cols-12 gap-12 lg:gap-16 items-center">
            <div class="md:col-span-12 flex flex-col items-start">
              <div v-reveal="100" class="flex items-center gap-3 mb-7">
                <span class="w-8 h-px bg-red-500"></span>
                <span
                  class="text-xs sm:text-sm text-red-400 tracking-[0.2em] space-grotesk-text uppercase"
                >
                  {{ t.hero.eyebrow }}
                </span>
              </div>

              <h1
                v-reveal="200"
                class="w-full text-[clamp(2.5rem,6vw,4rem)] text-white font-bold leading-[1.05] tracking-[-0.045em] space-grotesk-text"
              >
                {{ t.hero.title }}
                <span class="text-red-500">.</span>
              </h1>

              <p
                v-reveal="300"
                class="max-w-3xl mt-7 text-xs sm:text-xs md:text-xs text-gray-400 leading-[1.9] space-grotesk-text"
              >
                {{ t.hero.subtitle }}
              </p>

              <div v-reveal="400" class="flex flex-wrap items-center gap-3 mt-9">
                <a
                  href="#work"
                  class="inline-flex items-center gap-3 bg-red-500 text-white px-6 py-3.5 rounded-lg text-sm font-medium hover:bg-red-600 hover:-translate-y-1 transition-all duration-300 space-grotesk-text"
                >
                  {{ t.hero.viewWork }}
                  <i class="fa-solid fa-arrow-down text-xs"></i>
                </a>

                <a
                  href="/cv.pdf"
                  @click.prevent="openPreview(t.hero.resume, '/cv.pdf')"
                  class="inline-flex items-center gap-3 border border-white/15 text-gray-200 px-6 py-3.5 rounded-lg text-sm hover:bg-white/5 hover:border-white/30 transition-all duration-300 space-grotesk-text"
                >
                  {{ t.hero.resume }}
                  <i class="fa-solid fa-arrow-up-right-from-square text-xs"></i>
                </a>
              </div>

              <div
                v-reveal="500"
                class="flex flex-wrap items-center gap-x-6 gap-y-4 mt-10 pt-7 border-t border-white/10 w-full"
              >
                <a
                  v-for="c in contacts"
                  :key="c.label"
                  :href="c.href"
                  @click="c.preview && ($event.preventDefault(), openPreview(c.label, c.preview))"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 text-xs sm:text-sm text-gray-500 hover:text-red-400 transition-colors duration-300 space-grotesk-text"
                >
                  <i :class="c.icon"></i>
                  {{ c.label }}
                  <i class="fa-solid fa-arrow-up-right-from-square text-[9px]"></i>
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="work" class="w-full flex flex-col gap-14 pt-24 pb-24 px-5 sm:px-8 md:px-10">
        <div v-reveal class="flex flex-col gap-4">
          <div class="text-sm text-gray-400 space-grotesk-text">
            <span class="text-red-500">{{ labels.work.num }}</span>
            / {{ labels.work.rest }}
          </div>

          <div class="flex flex-col md:flex-row md:items-end md:justify-between gap-4">
            <h2
              class="text-xl sm:text-2xl md:text-4xl text-white font-bold tracking-tight space-grotesk-text"
            >
              {{ t.work.title }}<span class="text-red-500">.</span>
            </h2>
          </div>
        </div>

        <div class="flex flex-col">
          <article
            v-for="(p, i) in projects"
            :key="p.slug"
            v-reveal="i * 120"
            class="grid grid-cols-1 md:grid-cols-12 gap-7 md:gap-12 items-center py-10 md:py-16 px-10 border-t border-white/10"
          >
            <RouterLink
              :to="{ name: 'project', params: { slug: p.slug } }"
              :aria-label="`View ${p.title}`"
              :class="[
                'group relative block md:col-span-7 overflow-hidden rounded-xl bg-[#191919] border border-white/10',
                p.images?.length > 1
                  ? 'aspect-[4/3] md:aspect-[5/4]'
                  : 'aspect-[16/10] md:aspect-[16/8]',
                i % 2 === 0 ? 'md:order-1' : 'md:order-2',
              ]"
            >
              <div
                v-if="p.images?.length"
                class="absolute inset-0 flex items-center justify-center gap-3 sm:gap-6 p-5 sm:p-8 bg-gradient-to-br from-[#292020] to-[#171717]"
              >
                <img
                  v-for="(img, index) in p.images"
                  :key="index"
                  :src="img"
                  :alt="`${p.title} screenshot ${index + 1}`"
                  class="w-1/2 max-h-full max-w-[260px] object-contain rounded-lg shadow-xl transition-transform duration-700"
                  :class="index === 0 ? 'group-hover:-translate-y-2' : 'group-hover:translate-y-2'"
                />
              </div>

              <img
                v-else-if="p.image"
                :src="p.image"
                :alt="p.title"
                class="absolute inset-0 w-full h-full object-contain p-3 sm:p-5 transition-transform duration-700 group-hover:scale-[1.04]"
              />

              <div
                v-else
                class="absolute inset-0 flex items-center justify-center text-gray-500 text-sm"
              >
                {{ p.imageLabel }}
              </div>

              <div
                class="absolute bottom-5 right-5 w-10 h-10 rounded-full bg-white text-black flex items-center justify-center opacity-0 translate-y-2 group-hover:opacity-100 group-hover:translate-y-0 transition-all duration-300"
              >
                <i class="fa-solid fa-arrow-up-right-from-square"></i>
              </div>
            </RouterLink>

            <div
              :class="[
                'md:col-span-5 flex flex-col items-start gap-6',
                i % 2 === 0 ? 'md:order-2' : 'md:order-1',
              ]"
            >
              <div class="flex items-center gap-3">
                <span class="text-sm text-red-500 font-medium space-grotesk-text">
                  {{ String(i + 1).padStart(2, "0") }}
                </span>
                <span class="w-8 h-px bg-white/20"></span>
                <span class="text-xs text-gray-500 uppercase tracking-[0.15em] space-grotesk-text">
                  {{ t.work.selected }}
                </span>
              </div>

              <h3
                class="text-lg sm:text-xl md:text-2xl font-bold text-white leading-tight tracking-tight space-grotesk-text transition-colors duration-300 group-hover:text-red-400"
              >
                {{ p.title }}
              </h3>

              <p class="text-xs sm:text-sm text-gray-400 leading-relaxed space-grotesk-text">
                {{ p.overview }}
              </p>

              <div class="flex flex-wrap gap-x-4 gap-y-2">
                <span
                  v-for="s in p.stack"
                  :key="s"
                  class="text-xs text-gray-300 space-grotesk-text"
                >
                  {{ s }}
                </span>
              </div>

              <div class="flex items-center gap-6 pt-2">
                <RouterLink
                  :to="{ name: 'project', params: { slug: p.slug } }"
                  class="group/link inline-flex items-center gap-2 text-sm text-white border-b border-red-500 pb-1 hover:text-red-400 transition-colors space-grotesk-text"
                >
                  {{ t.work.open }}
                  <i
                    class="fa-solid fa-arrow-right text-xs transition-transform duration-300 group-hover/link:translate-x-1"
                  ></i>
                </RouterLink>

                <a
                  v-if="p.links.demo"
                  :href="p.links.demo"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 text-sm text-gray-400 hover:text-white transition-colors space-grotesk-text"
                >
                  {{ t.work.liveDemo }}
                  <i class="fa-solid fa-arrow-up-right-from-square text-xs"></i>
                </a>
              </div>
            </div>
          </article>
        </div>
      </section>

      <section id="experience" class="w-full py-24 px-5 sm:px-8 md:px-10">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-10 md:gap-12">
          <div v-reveal class="md:col-span-4 flex flex-col gap-3">
            <div class="text-sm text-gray-400 space-grotesk-text">
              <span class="text-red-500">{{ labels.experience.num }}</span>
              / {{ labels.experience.rest }}
            </div>

            <h2 class="text-3xl md:text-4xl text-white font-bold tracking-tight space-grotesk-text">
              {{ t.experience.title }}<span class="text-red-500">.</span>
            </h2>

            <p class="text-sm text-gray-500 leading-relaxed max-w-xs space-grotesk-text mt-2">
              {{ t.experience.subtitle }}
            </p>
          </div>

          <div class="md:col-span-8 flex flex-col gap-3">
            <div v-for="(g, gi) in groups" :key="g.title" v-reveal="gi * 120" class="group/item">
              <button
                type="button"
                @click="toggleGroup(gi)"
                :aria-expanded="openGroup === gi"
                class="relative w-full flex items-center justify-between gap-5 px-5 py-6 text-left cursor-pointer group"
              >
                <div class="flex items-center gap-5">
                  <span class="text-xs text-red-500 space-grotesk-text">
                    0{{ gi + 1 }}
                  </span>

                  <h3
                    class="text-lg sm:text-xl font-semibold space-grotesk-text transition-colors duration-300"
                    :class="
                      openGroup === gi ? 'text-red-400' : 'text-white group-hover:text-red-400'
                    "
                  >
                    {{ g.title }}
                  </h3>

                  <span class="text-xs text-gray-600">
                    {{ g.items.length.toString().padStart(2, "0") }}
                  </span>
                </div>

                <span
                  class="flex items-center justify-center w-5 h-5 shrink-0 transition-transform duration-300 ease-in-out"
                  :style="{
                    transform: openGroup === gi ? 'rotate(45deg)' : 'rotate(0deg)',
                  }"
                >
                  <i class="fa-solid fa-plus text-sm text-red-500"></i>
                </span>

                <span
                  class="absolute bottom-0 left-0 h-px w-full bg-red-500 origin-left transition-transform duration-500 ease-in-out"
                  :class="openGroup === gi ? 'scale-x-100' : 'scale-x-0 group-hover:scale-x-100'"
                ></span>
              </button>

              <div
                class="grid transition-[grid-template-rows] duration-300 ease-in-out"
                :class="openGroup === gi ? 'grid-rows-[1fr]' : 'grid-rows-[0fr]'"
              >
                <div class="overflow-hidden">
                  <div
                    v-for="item in g.items"
                    :key="item.title"
                    class="grid grid-cols-1 sm:grid-cols-[130px_1fr] gap-3 sm:gap-6 py-6 px-5 border-b border-white/5"
                  >
                    <span class="text-xs text-gray-500 space-grotesk-text pt-1">
                      {{ item.waktu }}
                    </span>

                    <div class="flex flex-col items-start gap-3">
                      <h4
                        class="text-base sm:text-lg text-white font-semibold leading-snug space-grotesk-text"
                      >
                        {{ item.title }}
                      </h4>

                      <p class="text-sm text-gray-400 leading-relaxed space-grotesk-text">
                        {{ item.desc }}
                      </p>

                      <a
                        v-if="
                          g.title === 'Certifications' ||
                          g.title === 'Internships and Organization Experience'
                        "
                        :href="`/sertif/${item.title}.pdf`"
                        @click.prevent="openPreview(item.title, `/sertif/${item.title}.pdf`)"
                        class="inline-flex items-center gap-2 text-xs text-red-400 hover:text-white transition-colors duration-300 space-grotesk-text"
                      >
                        <i class="fa-regular fa-file-pdf"></i>
                        {{ t.cert.label }}
                        <i class="fa-solid fa-arrow-up-right-from-square text-[9px]"></i>
                      </a>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="stack" class="w-full py-24 px-5 sm:px-8 md:px-10">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-10 md:gap-12">
          <div v-reveal class="md:col-span-4 flex flex-col gap-3">
            <div class="text-sm text-gray-400 space-grotesk-text">
              <span class="text-red-500">{{ labels.stack.num }}</span>
              / {{ labels.stack.rest }}
            </div>

            <h2 class="text-3xl md:text-4xl text-white font-bold tracking-tight space-grotesk-text">
              {{ t.stack.title }}<span class="text-red-500">.</span>
            </h2>

            <p class="text-sm text-gray-500 leading-relaxed max-w-xs space-grotesk-text mt-2">
              {{ t.stack.subtitle }}
            </p>
          </div>

          <div class="md:col-span-8 flex flex-col">
            <div
              v-for="(g, gi) in skill"
              :key="g.group"
              v-reveal="gi * 120"
              class="grid grid-cols-1 sm:grid-cols-[180px_1fr] gap-5 py-8 border-t border-white/10"
            >
              <div class="flex items-start gap-4">
                <span class="text-xs text-red-500 font-medium space-grotesk-text">
                  0{{ gi + 1 }}
                </span>

                <h3 class="text-sm text-gray-400 space-grotesk-text">
                  {{ g.group }}
                </h3>
              </div>

              <div class="flex flex-wrap gap-x-3 gap-y-3">
                <span
                  v-for="(item, index) in g.items"
                  :key="item"
                  class="text-base sm:text-lg text-gray-200 space-grotesk-text hover:text-red-400 transition-colors duration-300"
                >
                  {{ item
                  }}<span v-if="index !== g.items.length - 1" class="text-gray-700 ml-3">/</span>
                </span>
              </div>
            </div>

            <div class="border-t border-white/10"></div>
          </div>
        </div>
      </section>

      <section
        id="contact"
        class="relative w-full overflow-hidden pt-24 pb-10 px-5 sm:px-8 md:px-10"
      >
        <div
          class="absolute right-0 top-10 w-96 h-96 rounded-full pointer-events-none"
          style="background: radial-gradient(circle, rgba(180, 30, 30, 0.12), transparent 70%)"
        ></div>

        <div class="relative z-10 max-w-[1440px] mx-auto">
          <div class="text-sm text-gray-400 space-grotesk-text">
            <span class="text-red-500">{{ labels.contact.num }}</span>
            / {{ labels.contact.rest }}
          </div>

          <div class="grid grid-cols-1 md:grid-cols-12 gap-10 mt-12">
            <div class="md:col-span-9 flex flex-col items-start">
              <h2
                v-reveal="100"
                class="text-2xl sm:text-4xl md:text-5xl text-white font-bold leading-[1.08] tracking-tight space-grotesk-text"
              >
                {{ t.contact.title }}<span class="text-red-500">.</span>
              </h2>

              <p
                v-reveal="200"
                class="max-w-xl mt-7 text-xs sm:text-xs text-gray-400 leading-relaxed space-grotesk-text"
              >
                {{ t.contact.subtitle }}
              </p>

              <a
                href="mailto:rafipas101@gmail.com"
                v-reveal="300"
                class="group inline-flex items-center gap-4 mt-10 pb-3 border-b border-red-500 text-white hover:text-red-400 transition-colors duration-300 space-grotesk-text"
              >
                <span class="text-sm sm:text-base">rafipas101@gmail.com</span>

                <i
                  class="fa-solid fa-arrow-up-right-from-square text-sm transition-transform duration-300 group-hover:translate-x-1 group-hover:-translate-y-1"
                ></i>
              </a>
            </div>

            <div class="md:col-span-3 flex flex-col gap-5 md:pt-2">
              <span class="text-xs uppercase tracking-[0.2em] text-gray-500 space-grotesk-text">
                {{ t.contact.elsewhere }}
              </span>

              <a
                v-for="(c, ci) in contacts.filter((c) => !c.href.startsWith('mailto:'))"
                :key="c.label"
                :href="c.href"
                @click="c.preview && ($event.preventDefault(), openPreview(c.label, c.preview))"
                :target="c.preview ? undefined : '_blank'"
                :rel="c.preview ? undefined : 'noopener noreferrer'"
                v-reveal="200 + ci * 100"
                class="group flex items-center justify-between gap-3 py-3 border-b border-white/10 text-gray-400 hover:text-red-400 transition-colors duration-300 space-grotesk-text"
              >
                <span class="flex items-center gap-3 text-sm">
                  <i :class="c.icon"></i>
                  {{ c.label }}
                </span>

                <i
                  class="fa-solid fa-arrow-up-right-from-square text-[10px] opacity-50 group-hover:opacity-100"
                ></i>
              </a>
            </div>
          </div>

          <div
            v-reveal="500"
            class="mt-28 pt-6 border-t border-white/10 flex flex-col sm:flex-row justify-between gap-4 text-xs text-gray-500 space-grotesk-text"
          >
            <span>© 2026 Rafi Pasya.</span>

            <a
              href="#home"
              class="inline-flex items-center gap-2 hover:text-red-400 transition-colors"
            >
              {{ t.contact.backToTop }}
              <i class="fa-solid fa-arrow-up"></i>
            </a>
          </div>
        </div>
      </section>
    </div>
  </div>

  <Teleport to="body">
    <Transition name="fade">
      <div
        v-if="preview"
        class="fixed inset-0 z-50 flex items-center justify-center bg-black/70 p-4"
        role="dialog"
        aria-modal="true"
        @click.self="closePreview"
      >
        <div
          class="w-full max-w-4xl h-[85vh] bg-[#242424] border border-red-900 rounded-xl-lg flex flex-col overflow-hidden"
        >
          <div
            class="flex flex-row items-center justify-between gap-4 px-5 py-3 border-b border-gray-700"
          >
            <h3 class="text-base text-white font-bold truncate space-grotesk-text">
              {{ preview.title }}
            </h3>

            <div class="flex flex-row items-center gap-3 shrink-0">
              <a
                :href="preview.src"
                :download="`${preview.title}.pdf`"
                class="bg-red-500 text-white py-1.5 px-3 rounded-xl hover:bg-red-600 space-grotesk-text flex flex-row items-center gap-2 text-sm"
              >
                <i class="fa-solid fa-download"></i>
                Download
              </a>

              <button
                type="button"
                @click="closePreview"
                aria-label="Close"
                class="text-gray-300 hover:text-red-500 cursor-pointer flex"
              >
                <span class="material-symbols-outlined">close</span>
              </button>
            </div>
          </div>

          <iframe
            :src="preview.src"
            :title="preview.title"
            class="flex-1 w-full bg-white"
          ></iframe>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

.reveal {
  opacity: 0;
  transform: translateY(24px);
  transition:
    opacity 0.7s ease,
    transform 0.7s ease;
}

.reveal-in {
  opacity: 1;
  transform: none;
}

@media (prefers-reduced-motion: reduce) {
  .reveal {
    opacity: 1;
    transform: none;
    transition: none;
  }
}
</style>
