<template>
    <button class="theme-toggle"
            type="button"
            :title="isDark ? 'Switch to light mode' : 'Switch to dark mode'"
            :aria-label="isDark ? 'Switch to light mode' : 'Switch to dark mode'"
            @click="_toggle">
        <i :class="isDark ? 'fa-solid fa-sun' : 'fa-solid fa-moon'"/>
        <span v-if="!shrink" class="theme-toggle-label">{{ isDark ? 'Light mode' : 'Dark mode' }}</span>
    </button>
</template>

<script setup>
import {ref} from "vue"

const props = defineProps({
    shrink: Boolean
})

// The initial theme is applied by the inline script in index.html; read it back here.
const isDark = ref(document.documentElement.getAttribute('data-theme') === 'dark')

const _toggle = () => {
    isDark.value = !isDark.value
    if(isDark.value)
        document.documentElement.setAttribute('data-theme', 'dark')
    else
        document.documentElement.removeAttribute('data-theme')

    try { localStorage.setItem('theme', isDark.value ? 'dark' : 'light') } catch (e) {}
    window.dispatchEvent(new Event('themechange'))
}
</script>

<style lang="scss" scoped>
@import "/src/scss/_theming.scss";

button.theme-toggle {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    border: 1px solid $nav-contrast-20;
    border-radius: 20px;
    padding: 4px 12px;
    background-color: transparent;
    color: $nav-contrast-80;
    font-size: 0.85rem;
    transition: all ease-in-out 0.2s;

    &:hover {
        color: $nav-hover;
        border-color: $nav-hover;
    }
}
</style>
