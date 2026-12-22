<script setup lang="ts">
import type { NavigationMenuItem } from '@nuxt/ui'

const route = useRoute()

const items = computed<NavigationMenuItem[]>(() => [
  {
    label: 'Home',
    to: '/',
    active: route.path === '/',
  },
  {
    label: 'Cats',
    to: '/cats',
    active: route.path === '/cats',
  },
  {
    label: 'Kittens',
    to: '/kittens',
    active: route.path === '/kittens',
  },
  {
    label: 'Nuustik',
    to: '/kittens/nuustik',
    active: route.path === '/kittens/nuustik',
  },
  {
    label: 'any cat name',
    to: '/kittens/anycatnamehere',
    active: route.path === '/kittens/anycatnamehere',
  },
])
</script>

<template>
  <UApp>
    <UHeader title="Blog">
      <UNavigationMenu :items="items" />

      <template #right>
        <UColorModeButton />
      </template>
    </UHeader>

    <NuxtRouteAnnouncer />

    <UContainer class="py-4">
      <NuxtPage />
    </UContainer>
  </UApp>
</template>
