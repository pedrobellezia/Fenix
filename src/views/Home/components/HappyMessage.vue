<script setup lang="ts">
import { Sun } from 'lucide-vue-next'
</script>
<template>
    <div class="happy-message">
        <Sun class="sun-icon" />
        <div>
            <h2>Mensagem do Dia</h2>
            <p>"Você é mais forte do que pensa. Cada dia é uma vitória, cada sorriso é uma conquista. Acredite em você!"</p>
        </div>
    </div>
</template>

<style scoped>
    .happy-message{
        tab-size: 4;
        font-feature-settings: normal;
        font-variation-settings: normal;
        line-height: inherit;
        font-family: 'Poppins', sans-serif;
        box-sizing: border-box;
        border-width: 0;
        border-style: solid;
        border-color: #e5e7eb;
        background-color: #10b981;
        box-shadow: 0 .5rem 2rem rgba(16, 185, 129, 0.15);
        border-radius: 1rem;
        padding: 2rem;
        color: rgb(255 255 255);
        display: flex;
    }
    .happy-message div{
        display: flex;
        flex-direction: column;
        gap: 0.5rem;
    }

    .sun-icon {
        width: 2rem;
        height: 2rem;
        color: #fef08a;
        stroke-width: 2.5;
        flex-shrink: 0;
        margin-right: 0.75rem;
    }
</style>