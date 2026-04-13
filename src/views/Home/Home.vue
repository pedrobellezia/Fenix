<script setup lang="ts">
import { Info, Stethoscope, Users } from 'lucide-vue-next'
import ShortCard from '../../components/ShortCard.vue';
import TesteLayout from '../../components/TesteLayout.vue'
import HappyMessage from './components/HappyMessage.vue';

const shortCards = [
  {
    icon: Users,
    title: 'Comunidade',
    description: 'Conecte-se com outras mulheres e compartilhe experiências',
  },
  {
    icon: Stethoscope,
    title: 'Profissionais',
    description: 'Conecte-se com profissionais de saúde especializados em saúde da mulher',
  },
  {
    icon: Info,
    title: 'Informações',
    description: 'Saiba mais sobre procedimentos e tratamentos'
  }
]
</script>

<template>
  <TesteLayout>
    <template #default>
      <HappyMessage />
      
      <div  class="short-card-container">
        <ShortCard v-for="card in shortCards" :key="card.title" :icon="card.icon" :title="card.title" :description="card.description" />
      </div>

    </template>
  </TesteLayout>
</template>

<style scoped>
  .short-card-container {
    display: flex;
    justify-content: space-around;
    margin-top: 2rem;
    
  }
</style>