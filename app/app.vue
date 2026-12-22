<script setup lang="ts">
const route = useRoute()
const activeRoute = computed(() => route.path)

const items = [
  { label: 'Home', path: '/' },
  { label: 'Cats', path: '/cats' },
  { label: 'Kittens', path: '/kittens' },
  { label: 'Nuustik', path: '/kittens/nuustik' },
  { label: 'any cat name', path: '/kittens/anycatnamehere' },
]
</script>

<template>
  <div>
    <el-menu
      mode="horizontal"
      :default-active="activeRoute"
      :router="true"
      :ellipsis="false"
    >
      <el-menu-item
        v-for="item in items"
        :key="item.path"
        :index="item.path"
      >
        {{ item.label }}
      </el-menu-item>
    </el-menu>

    <NuxtRouteAnnouncer />

    <main style="padding: 1rem;">
      <NuxtPage />
    </main>
  </div>
</template>
