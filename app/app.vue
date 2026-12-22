<script setup lang="ts">
const items = [
  { label: 'Home', icon: 'pi pi-home', route: '/' },
  { label: 'Cats', icon: 'pi pi-heart', route: '/cats' },
  { label: 'Kittens', icon: 'pi pi-star', route: '/kittens' },
  { label: 'Nuustik', icon: 'pi pi-bookmark', route: '/kittens/nuustik' },
  { label: 'any cat name', icon: 'pi pi-tag', route: '/kittens/anycatnamehere' },
]
</script>

<template>
  <div>
    <Menubar :model="items">
      <template #item="{ item, props }">
        <NuxtLink
          v-if="item.route"
          v-slot="{ href, navigate, isActive }"
          :to="item.route"
          custom
        >
          <a
            v-ripple
            :href="href"
            v-bind="props.action"
            :class="{ 'font-bold': isActive }"
            @click="navigate"
          >
            <span :class="item.icon" />
            <span>{{ item.label }}</span>
          </a>
        </NuxtLink>
      </template>
    </Menubar>

    <NuxtRouteAnnouncer />

    <main style="padding: 1rem;">
      <NuxtPage />
    </main>
  </div>
</template>
