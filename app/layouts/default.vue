<template>
  <div class="min-h-screen bg-dusk-50 text-dusk-900">
    <AppNavbar />

    <main class="mx-auto max-w-6xl px-6 py-12">
      <slot />
    </main>

    <footer class="bg-dusk-900 text-dusk-200">
      <div class="mx-auto flex max-w-6xl flex-col gap-4 px-6 py-12 md:flex-row md:items-end md:justify-between">
        <div>
          <p class="font-serif text-2xl text-white">Let's connect.</p>
          <p class="mt-2 text-sm text-dusk-400">ireneroseidea321@gmail.com</p>
        </div>
  
      </div>
    </footer>
  </div>
</template>