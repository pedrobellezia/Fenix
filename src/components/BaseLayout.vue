<script setup lang="ts">
import {
  BookOpen,
  Home,
  Mail,
  MessageCircle,
  Stethoscope,
  User,
} from 'lucide-vue-next'
import { useRoute, useRouter } from 'vue-router';

const router = useRouter();
const route = useRoute();

function goTo(link: string) {
  router.push(link);
}

const navItems = [
  { label: 'Início', icon: Home, link: '/' },
  { label: 'Meu Perfil', icon: User, link: '/perfil' },
  { label: 'Fórum', icon: MessageCircle, link: '/forum' },
  { label: 'Profissionais', icon: Stethoscope, link: '/profissionais' },
  { label: 'Mensagens', icon: Mail, link: '/mensagens' },
  { label: 'Guia', icon: BookOpen, link: '/guide' },
]

</script>

<template>
  <div class="layout">
    <header>
      <h3>Fênix</h3>
      <p>Apoio em cada etapa da sua jornada</p>
    </header>

    <div class="container">
      <nav>
        <div>
          <button v-for="item in navItems" :key="`${item.label}`" :class="{ in_use: route.path === item.link }"
            type="button" @click="goTo(item.link)">
            <component :is="item.icon" />
            {{ item.label }}
          </button>
        </div>
      </nav>

      <main class="content">
        <div class="content-inner">
          <slot />
        </div>
      </main>
    </div>
  </div>
</template>

<style scoped>
.layout {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  font-family: Poppins, sans-serif;
}

header {
  background-color: #0aa674;
  padding-left: 5.1875rem;
  margin: 0;
  height: 5.5rem;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  justify-content: center;
  flex-shrink: 0;
}

.container {
  display: flex;
  flex: 1;
}

nav {
  background-color: #d1fae5;
  width: 12rem;
  flex-shrink: 0;
  overflow-y: auto;
}

nav div {
  display: flex;
  flex-direction: column;
  padding: 1rem;
}

nav button {
  all: unset;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  width: 100%;
  box-sizing: border-box;
  padding: 0.75rem 1rem;
  border-radius: 0.5rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
}

nav button:hover {
  background-color: rgba(16, 185, 129, 0.1);
}

nav button :deep(svg) {
  width: 1.2rem;
  height: 1.2rem;
  flex-shrink: 0;
}

.in_use {
  color: rgb(16, 185, 129);
  border-bottom: 0.1875rem solid rgb(16, 185, 129);
  border-top-left-radius: 0.5rem;
  border-bottom-left-radius: 0.5rem;
}

.content {
  flex: 1;
  padding: 2rem;
  background-color: #f9fafb;
  overflow-y: auto;
}

.content-inner {
  width: 100%;
  max-width: 900px;
  margin-inline: auto;
}
</style>