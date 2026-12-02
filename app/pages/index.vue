<script setup lang="ts">
useHead({ title: "Home | My Portfolio" });

const firstName = "Irene Rose";
const lastName = "Idea";
const skills = ["Web Development", "UI Design", "Databases", "Nuxt",];
</script>

<template>
  <div>
    <section class="grid items-center gap-12 md:grid-cols-2">
      <!-- left side: text -->
      <div>
        <p class="text-xs uppercase tracking-[0.3em] text-dusk-400">
          IT Student · 3rd Year
        </p>

        <h1 class="mt-6 font-serif text-6xl leading-none tracking-tight md:text-8xl">
          {{ firstName }}<br />{{ lastName }}
        </h1>

        <div class="mt-8 flex items-center gap-4">
          <span class="h-px w-12 bg-sunset-500"></span>
          <p class="text-xs uppercase tracking-[0.25em] text-dusk-700">
            Curious mind. Clean code.
          </p>
        </div>

        <p class="mt-6 max-w-md text-dusk-700">
          I am a third-year Information Technology student at Caraga State University - Main Campus with a passion for
          web development, UI design, and databases. I enjoy creating clean and
          efficient code while continuously learning and exploring new
          technologies.
        </p>

        <!-- welcome message -->
        <div class="mt-8 max-w-md border-l-4 border-neon bg-dusk-100 px-5 py-4">
          <p class="font-semibold">Welcome to my website!</p>
          <p class="text-sm text-dusk-700">
            Feel free to look around and get to know me on my profile page.
          </p>
        </div>

        <NuxtLink
          to="/profile"
          class="mt-8 inline-flex items-center gap-3 border border-dusk-900 px-6 py-3 text-xs uppercase tracking-[0.25em] transition hover:bg-dusk-900 hover:text-white"
        >
          View Profile <span>→</span>
        </NuxtLink>
      </div>

      <!-- right side: photo -->
      <div class="relative">
        <img
          src="/avatar.jpg"
          alt="My profile picture"
          class="h-[34rem] w-full rounded-t-[10rem] object-cover object-top shadow-xl"
        />
        <div
          class="absolute -left-4 top-10 flex h-24 w-24 items-center justify-center rounded-full border border-sunset-500 bg-dusk-50 text-center text-[10px] uppercase leading-tight tracking-widest text-sunset-500"
        >
          Always<br />learning
        </div>
      </div>
    </section>

    <!-- SKILLS STRIP -->
    <section
      class="mt-16 flex flex-wrap justify-center gap-x-6 gap-y-2 border-y border-dusk-200 py-5 text-xs uppercase tracking-[0.25em] text-dusk-700"
    >
      <template v-for="(skill, i) in skills" :key="skill">
        <span>{{ skill }}</span>
        <span v-if="i < skills.length - 1" class="text-sunset-500">·</span>
      </template>
    </section>
  </div>
</template>