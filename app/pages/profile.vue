<script setup lang="ts">
useHead({ title: 'Profile | Grace V. Dailo' })

const personalInfo = [
  { label: 'Name', value: 'Grace V. Dailo' },
  { label: 'Address', value: 'P3A-1 Ochoa Ext. Holy Redeemer, Butuan City' },
  { label: 'Contact Number', value: '09851988060' },
  { label: 'Email Address', value: 'gracedailo2006@gmail.com' }
]

const education = [
  { school: 'Jose T. Domingo Sr. Central Elementary School', period: '2018', level: 'Elementary' },
  { school: 'Agusan National High School', period: '2018 - 2024', level: 'Secondary' },
  { school: 'Caraga State University', period: '2024 - Present', level: 'College' }
]

const skills = [
  'Fast Typing',
  'Data Analysis',
  'Problem-Solving & Troubleshooting',
  'Collaboration'
]

const hobbies = [
  'Playing Games',
  'Watching K-Drama',
  'Playing Music',
  'Graphic Design',
  'Editing Advertising Content'
]
</script>

<template>
  <div class="space-y-8">
    <!-- Header -->
    <header class="flex flex-col items-center gap-6 rounded-3xl bg-gradient-to-r from-black to-neutral-700 p-8 text-white shadow-md sm:flex-row">
      <img
        src="/avatar.jpg"
        alt="Profile picture of Grace V. Dailo"
        class="h-28 w-28 rounded-full border-4 border-white/80 object-cover shadow-lg"
      />
      <div class="text-center sm:text-left">
        <h1 class="text-3xl font-bold">Grace V. Dailo</h1>
        <p class="mt-1 text-neutral-300">Aspiring Web Developer</p>
      </div>
    </header>

    <!-- Personal information -->
    <SectionCard title="Personal Information">
      <dl class="grid gap-4 sm:grid-cols-2">
        <div v-for="item in personalInfo" :key="item.label" class="rounded-xl bg-neutral-50 p-4">
          <dt class="text-xs font-semibold uppercase tracking-wider text-neutral-500">{{ item.label }}</dt>
          <dd class="mt-1 break-words font-medium text-neutral-900">{{ item.value }}</dd>
        </div>
      </dl>
    </SectionCard>

    <!-- Educational background -->
    <SectionCard title="Educational Background">
      <ol class="relative ml-3 space-y-6 border-l-2 border-neutral-200">
        <li v-for="item in education" :key="item.school" class="pl-6">
          <span class="absolute -left-[7px] mt-1.5 h-3 w-3 rounded-full bg-neutral-900 ring-4 ring-white"></span>
          <p class="text-xs font-semibold uppercase tracking-wider text-neutral-900">{{ item.period }}</p>
          <h3 class="font-semibold text-neutral-900">{{ item.school }}</h3>
          <p class="text-sm text-neutral-500">{{ item.level }}</p>
        </li>
      </ol>
    </SectionCard>

    <!-- Skills and hobbies -->
    <div class="grid gap-8 md:grid-cols-2">
      <SectionCard title="Skills and Interests">
        <ul class="flex flex-wrap gap-2">
          <li
            v-for="skill in skills"
            :key="skill"
            class="rounded-full bg-neutral-100 px-4 py-2 text-sm font-medium text-neutral-800"
          >
            {{ skill }}
          </li>
        </ul>
      </SectionCard>

      <SectionCard title="Hobbies">
        <ul class="flex flex-wrap gap-2">
          <li
            v-for="hobby in hobbies"
            :key="hobby"
            class="rounded-full bg-neutral-100 px-4 py-2 text-sm font-medium text-neutral-800"
          >
            {{ hobby }}
          </li>
        </ul>
      </SectionCard>
    </div>

    <div class="text-center">
      <NuxtLink to="/" class="text-sm font-medium text-neutral-900 hover:underline">&larr; Back to Home</NuxtLink>
    </div>
  </div>
</template>
