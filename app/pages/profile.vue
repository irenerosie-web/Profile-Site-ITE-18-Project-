<script setup lang="ts">
useHead({ title: "Profile | My Portfolio" });

const info = [
  { label: "Full Name", value: "Irene Rose T. Idea" },
  { label: "Age", value: "20" },
  { label: "Birthday", value: "February 05, 2006" },
  { label: "Location", value: "Bading Butuan City, Philippines" },
  { label: "Email", value: "ireneroseidea321@gmail.com" },
];

const education = [
  {
    school: "Caraga State University - Main Campus",
    program: "Bachelor of Science in Information Technology",
    year: "2023 - Present (3rd Year)",
  },
  {
    school: "Butuan City School of Arts and Trades",
    program: "General Academic Strand (GAS)",
    year: "2021 - 2023",
  },
  {
    school: "Butuan City School of Arts and Trades",
    program: "Junior High School",
    year: "2017 - 2021",
  },
];

const skills = ["HTML", "CSS", "JavaScript", "Vue", "Nuxt", "Tailwind CSS", "SQL"];
const interests = ["Web Development", "UI Design", "Databases", "Traveling"];
const hobbies = [
  { icon: "🎧", name: "Listening to music" },
  { icon: "📖", name: "Reading books" },
  { icon: "📸", name: "Taking photos" },
  { icon: "🎮", name: "Gaming" },
];
</script>

<template>
  <div class="space-y-16">
    <!-- PAGE HEADER -->
    <header>
      <p class="text-xs uppercase tracking-[0.3em] text-dusk-400">About me</p>
      <h1 class="mt-3 font-serif text-5xl tracking-tight md:text-6xl">
        My Profile
      </h1>
      <div class="mt-5 h-px w-16 bg-sunset-500"></div>
    </header>

    <!-- PERSONAL INFORMATION -->
    <section class="grid gap-8 md:grid-cols-[1fr_2fr]">
      <h2 class="font-serif text-3xl">Personal Information</h2>

      <dl class="divide-y divide-dusk-200 border-y border-dusk-200">
        <div
          v-for="item in info"
          :key="item.label"
          class="flex flex-col gap-1 py-4 sm:flex-row sm:justify-between"
        >
          <dt class="text-xs uppercase tracking-[0.25em] text-dusk-400">
            {{ item.label }}
          </dt>
          <dd class="text-dusk-900">{{ item.value }}</dd>
        </div>
      </dl>
    </section>

    <!-- EDUCATIONAL BACKGROUND -->
    <section class="grid gap-8 md:grid-cols-[1fr_2fr]">
      <h2 class="font-serif text-3xl">Educational Background</h2>

      <div class="space-y-6">
        <div
          v-for="item in education"
          :key="item.school"
          class="border-l-2 border-sunset-500 bg-dusk-100 px-6 py-5"
        >
          <p class="text-xs uppercase tracking-[0.25em] text-sunset-500">
            {{ item.year }}
          </p>
          <p class="mt-2 font-serif text-xl">{{ item.school }}</p>
          <p class="mt-1 text-sm text-dusk-700">{{ item.program }}</p>
        </div>
      </div>
    </section>

    <!-- SKILLS AND INTERESTS -->
    <section class="grid gap-8 md:grid-cols-[1fr_2fr]">
      <h2 class="font-serif text-3xl">Skills and Interests</h2>

      <div class="space-y-8">
        <div>
          <h3 class="mb-3 text-xs uppercase tracking-[0.25em] text-dusk-400">
            Skills
          </h3>
          <div class="flex flex-wrap gap-2">
            <span
              v-for="skill in skills"
              :key="skill"
              class="border border-dusk-700 px-4 py-2 text-sm text-dusk-700 transition hover:bg-dusk-900 hover:text-white"
            >
              {{ skill }}
            </span>
          </div>
        </div>

        <div>
          <h3 class="mb-3 text-xs uppercase tracking-[0.25em] text-dusk-400">
            Interests
          </h3>
          <div class="flex flex-wrap gap-2">
            <span
              v-for="interest in interests"
              :key="interest"
              class="bg-neon/10 px-4 py-2 text-sm text-neon"
            >
              {{ interest }}
            </span>
          </div>
        </div>
      </div>
    </section>

    <!-- HOBBIES -->
    <section class="grid gap-8 md:grid-cols-[1fr_2fr]">
      <h2 class="font-serif text-3xl">Hobbies</h2>

      <div class="grid gap-4 sm:grid-cols-2">
        <div
          v-for="hobby in hobbies"
          :key="hobby.name"
          class="flex items-center gap-4 border border-dusk-200 bg-white/50 px-5 py-4"
        >
          <span class="text-2xl">{{ hobby.icon }}</span>
          <span class="text-dusk-900">{{ hobby.name }}</span>
        </div>
      </div>
    </section>

    <!-- BACK LINK -->
    <NuxtLink
      to="/"
      class="inline-flex items-center gap-3 text-xs uppercase tracking-[0.25em] text-dusk-700 hover:text-sunset-500"
    >
      ← Back to Home
    </NuxtLink>
  </div>
</template>