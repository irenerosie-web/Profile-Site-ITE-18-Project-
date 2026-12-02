<template>
  <nav class="border-b border-dusk-200">
    <div class="mx-auto flex max-w-6xl items-center justify-between px-6 py-5">
      <NuxtLink to="/" class="text-xs font-semibold uppercase tracking-[0.3em] text-dusk-900">
        My Portfolio
      </NuxtLink>

      <ul class="flex gap-8 text-xs uppercase tracking-[0.25em]">
        <li>
          <NuxtLink
            to="/"
            class="text-dusk-700 hover:text-sunset-500"
            active-class="!text-sunset-500"
          >
            Home
          </NuxtLink>
        </li>
        <li>
          <NuxtLink
            to="/profile"
            class="text-dusk-700 hover:text-sunset-500"
            active-class="!text-sunset-500"
          >
            Profile
          </NuxtLink>
        </li>
      </ul>
    </div>
  </nav>
</template>