<template>
    <button class="cursor-toggle"
            type="button"
            :class="{'cursor-toggle-active': isCustom}"
            :title="isCustom ? 'Use the normal cursor' : 'Activate LoL Legacy Cursor'"
            :aria-label="isCustom ? 'Use the normal cursor' : 'Activate LoL Legacy Cursor'"
            :aria-pressed="isCustom"
            @click="_toggle">
        <img :src="utils.resolvePath('images/cursors/gauntlet.png')" alt="" class="cursor-toggle-icon">
    </button>
</template>

<script setup>
import {ref} from "vue"
import {useUtils} from "/src/composables/utils.js"

const utils = useUtils()

const props = defineProps({
    shrink: Boolean
})

// The initial state is applied by the inline script in index.html; read it back here.
const isCustom = ref(document.documentElement.getAttribute('data-cursor') === 'gauntlet')

const _toggle = () => {
    isCustom.value = !isCustom.value
    if(isCustom.value)
        document.documentElement.setAttribute('data-cursor', 'gauntlet')
    else
        document.documentElement.removeAttribute('data-cursor')

    try { localStorage.setItem('cursor', isCustom.value ? 'gauntlet' : 'default') } catch (e) {}
}
</script>

<style lang="scss" scoped>
@import "/src/scss/_theming.scss";

button.cursor-toggle {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    border: 1px solid $nav-contrast-20;
    border-radius: 20px;
    padding: 2px 10px;
    background-color: transparent;
    color: $nav-contrast-80;
    font-size: 0.85rem;
    transition: all ease-in-out 0.2s;

    /* Phones and tablets have no mouse pointer, so the toggle would do nothing there */
    @media (hover: none), (pointer: coarse) {
        display: none;
    }

    &:hover {
        color: $nav-hover;
        border-color: $nav-hover;
    }

    &-active {
        border-color: #d4a640;
        color: #f0d58a;
    }
}

img.cursor-toggle-icon {
    width: 20px;
    height: 20px;
}
</style>
