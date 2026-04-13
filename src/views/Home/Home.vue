<script setup lang="ts">
import { Users } from 'lucide-vue-next'
import ShortCard from '../../components/ShortCard.vue';
import TesteLayout from '../../components/TesteLayout.vue'
import HappyMessage from './components/HappyMessage.vue';
</script>

<template>
  <TesteLayout>
    <template #default>
      <HappyMessage />
      <ShortCard 
        :icon="Users" 
        :title="'Comunidade'" 
        :description="'Conecte-se com outras mulheres e compartilhe experiências'" 

      />

    </template>
  </TesteLayout>
</template>

