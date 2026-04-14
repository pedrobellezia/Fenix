<script setup lang="ts">
import { Heart, MessageCircle } from 'lucide-vue-next';



const props = defineProps<{
    nome: string
    date: string
    icon: string
    title: string
    description: string
    likes: number
    status: string
}>()
</script>

<template>
    <BaseLayout>
        <div class="post">
            <div class="top">
                <img :src="props.icon" alt="Avatar de {{ props.nome }}" class="avatar">
                <div>
                    <h4>{{ props.nome }}</h4>
                    <span style="color: rgb(107, 114, 128);">{{ props.date }}</span>
                </div>
                <span class="category">{{ props.status }}</span>
            </div>
            <h3>{{ props.title }}</h3>
            <p>{{ props.description }}</p>
            <div class="bottom">
                <button class="icon-button">
                    <Heart class="luci-icon" /> <span>{{ props.likes }}</span>
                </button>
                <button class="icon-button">
                    <MessageCircle class="luci-icon" /> <span>Responder</span>
                </button>
            </div>
        </div>
    </BaseLayout>
</template>

<style scoped>
.post {
    display: flex;
    flex-direction: column;
    box-sizing: border-box;
    border-style: solid;
    border-color: #e5e7eb;
    border-left: 4px solid #10b981;
    border-radius: .75rem;
    border-width: 1px;
    background-color: rgb(255 255 255);
    padding: 1.5rem;
}

h3 {
    color: rgb(31, 41, 55);
    margin-bottom: .5rem;
    font-size: 1.125rem;

}

.top {
    display: flex;
    align-items: center;
    gap: 1rem;
    justify-content: space-evenly;
    margin-bottom: .75rem;
}

.top>div {
    width: 100%;
}

.bottom {
    box-sizing: border-box;
    border-width: 0;
    border-style: solid;
    display: flex;
    align-items: center;
    gap: 1rem;
    border-top-width: 1px;
    border-color: rgb(252 231 243);
    padding-top: .75rem;
}

.avatar {
    width: 3rem;
    height: 3rem;
    border-radius: 50%;
    object-fit: cover;

}

.luci-icon {
    width: 1rem;
    height: 1rem;
    flex-shrink: 0;
}

.icon-button {
    all: unset;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    gap: .35rem;
    padding: 0;
    color: rgb(75, 85, 99);
    cursor: pointer;
    font-size: .875rem;
    line-height: 1;
}

.icon-button>span {
    color: rgb(75 85 99);
    font-size: .875rem;
    line-height: 1.25rem;
}

.category {
    box-sizing: border-box;
    border-width: 0;
    border-style: solid;
    border-color: #e5e7eb;
    background: linear-gradient(135deg, #10b981 0%, #059669 100%);
    color: white;
    padding: .25rem .75rem;
    border-radius: 20px;
    font-size: .75rem;
    font-weight: 600;
}

p {
    margin: 0;
    margin-bottom: 0.5rem;
}
</style>