<template>
    <ul v-if="items.length"
        class="inline-info-list text-1">
        <li v-for="item in items">
            <img v-if="item.img"
                 :src="utils.resolvePath(item.img)"
                 alt=""
                 class="inline-info-list-img">
            <i v-else :class="`${item.faIcon}`"/>
            <span v-html="item.value"/>
        </li>
    </ul>
</template>

<script setup>
import {useUtils} from "/src/composables/utils.js"

const utils = useUtils()

const props = defineProps({
    items: Array
})
</script>

<style lang="scss" scoped>
@import "/src/scss/_theming.scss";

ul.inline-info-list {
    display: flex;
    list-style: none;
    padding: 0 0 0 5px;

    li {
        color: lighten($nav-background, 10%);
        &:not(:last-child) {
            margin-right: 10px;
        }

        &:not(:last-child)::after {
            content: "𐄁";
            opacity: 0.4;
            margin-left: 9px;
        }
    }

    i {
        margin-right: 5px;
        text-align: center;
    }

    // White tile keeps dark wordmarks (e.g. Fractal) readable in dark mode.
    img.inline-info-list-img {
        height: 1.4em;
        width: auto;
        margin-right: 6px;
        padding: 3px 5px;
        vertical-align: middle;
        background-color: #fff;
        border-radius: 4px;
    }

    span {
        color: $light-7;
    }
}

ul.inline-info-list {
    @include media-breakpoint-down(xl) {
        flex-direction: column;
        padding: 0;
        li {
            margin-right: 0!important;
            margin-bottom: 7px;
            display: inline;

            &::after {
                display: none!important;
            }
        }

        i {
            min-width: 18px;
            text-align: center;
        }
    }

    @include media-breakpoint-down(lg) {
        li {
            margin-bottom: 5px;
        }
    }
}
</style>