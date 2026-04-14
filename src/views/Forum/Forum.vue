<script setup lang="ts">
import BaseLayout from '../../components/BaseLayout.vue';
import Post from './components/Post.vue';
const posts = [
    {
        nome: 'Bruna',
        date: '2 horas atrás',
        icon: "https://uxwing.com/wp-content/themes/uxwing/download/peoples-avatars/woman-user-circle-icon.png",
        title: 'Estou em cepuração na cepom',
        description: 'sei la jaja penso num bgl legal pra botar aqui',
        likes: 12,
        comments: 4,
        status: 'online'
    },
    {
        nome: 'Bruna',
        date: '2 horas atrás',
        icon: "https://uxwing.com/wp-content/themes/uxwing/download/peoples-avatars/woman-user-circle-icon.png",
        title: 'Estou em cepuração na cepom',
        description: 'sei la jaja penso num bgl legal pra botar aqui',
        likes: 12,
        comments: 4,
        status: 'online'
    },
]
</script>

<template>
    <BaseLayout>
        <div class="posts-container">
            <Post v-for="post in posts" :key="post.title" :nome="post.nome" :date="post.date" :icon="post.icon"
                :title="post.title" :description="post.description" :likes="post.likes" :comments="post.comments"
                :status="post.status" />
        </div>
    </BaseLayout>
</template>

<style scoped>
    .posts-container {
        display: flex;
        flex-direction: column;
        gap: 1.5rem;
    }
</style>