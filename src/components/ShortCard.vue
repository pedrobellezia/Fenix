<script setup lang="ts">
import type { Component } from 'vue'

defineProps<{
    icon: Component
    title: string
    description: string
}>()
</script>

<template>
    <div class="short-card">
        <component :is="icon" class="short-card__icon" />
        <h3>{{ title }}</h3>
        <p>{{ description }}</p>
    </div>
</template>

<style scoped>
    .short-card {
        tab-size: 4;
        font-feature-settings: normal;
        font-variation-settings: normal;
        line-height: inherit;
        font-family: 'Poppins', sans-serif;
        box-sizing: border-box;
        border-width: 0;
        border-style: solid;
        border-color: #e5e7eb;
        background: linear-gradient(135deg, #ecfdf5 0%, #d1fae5 100%);
        box-shadow: 0 .5rem 2rem rgba(16, 185, 129, 0.15);
        transition: all 0.3s ease;
        cursor: pointer;
        border-radius: .75rem;
        padding: 24px;
        max-width: 14.625rem;
    }

    h3{
        font-size: 16px;
        font-weight: 700;
        margin-bottom: 0.5rem;
    }

    .short-card__icon {
        width: 2rem;
        height: 2rem;
        color: rgb(212, 72, 143);
        margin-bottom: 0.5rem;
    }

</style>