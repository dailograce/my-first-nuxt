<script setup lang="ts">
useHead({ title: 'Home | Grace V. Dailo' })

const highlights = [
  { title: 'Student', text: 'Currently studying at Caraga State University.' },
  { title: 'Problem Solver', text: 'Strong in data analysis, troubleshooting, and collaboration.' },
  { title: 'Creative', text: 'Enjoys graphic design and editing advertising content.' }
]
</script>

<template>
  <div>
    <!-- Hero -->
    <section
      class="flex flex-col-reverse items-center gap-10 rounded-3xl border border-neutral-200 bg-white p-8 shadow-sm md:flex-row md:p-14"
    >
      <div class="flex-1 text-center md:text-left">
        <p class="mb-3 inline-block rounded-full bg-neutral-100 px-4 py-1 text-sm font-medium text-neutral-900">
          Welcome to my personal website
        </p>
        <h1 class="text-4xl font-extrabold tracking-tight text-neutral-900 md:text-5xl">
          Hi, I'm <span class="text-neutral-900">Grace V. Dailo</span>
        </h1>
        <p class="mt-3 text-xl font-medium text-neutral-600">Aspiring Web Developer</p>
        <p class="mt-5 max-w-xl leading-relaxed text-neutral-600">
          I am a student at Caraga State University who enjoys building clean, useful web
          experiences. Thank you for visiting. Feel free to look around and learn more about me.
        </p>
        <div class="mt-8 flex flex-wrap justify-center gap-3 md:justify-start">
          <NuxtLink
            to="/profile"
            class="rounded-full bg-neutral-900 px-6 py-3 text-sm font-semibold text-white shadow transition hover:bg-black"
          >
            View My Profile
          </NuxtLink>
          <a
            href="mailto:gracedailo2006@gmail.com"
            class="rounded-full border border-neutral-300 px-6 py-3 text-sm font-semibold text-neutral-700 transition hover:border-black hover:text-black"
          >
            Contact Me
          </a>
        </div>
      </div>

      <img
        src="/avatar.jpg"
        alt="Profile picture of Grace V. Dailo"
        class="h-52 w-52 rounded-full border-4 border-white object-cover shadow-xl ring-4 ring-neutral-200 md:h-64 md:w-64"
      />
    </section>

    <!-- Highlights -->
    <section class="mt-8 grid gap-6 sm:grid-cols-3">
      <div
        v-for="item in highlights"
        :key="item.title"
        class="rounded-2xl border border-neutral-200 bg-white p-6 shadow-sm"
      >
        <h3 class="font-semibold text-neutral-900">{{ item.title }}</h3>
        <p class="mt-2 text-sm text-neutral-600">{{ item.text }}</p>
      </div>
    </section>
  </div>
</template>
