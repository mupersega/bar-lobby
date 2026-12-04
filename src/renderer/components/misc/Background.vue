<!--
SPDX-FileCopyrightText: 2025 The BAR Lobby Authors

SPDX-License-Identifier: MIT
-->

<template>
    <div class="fullsize background">
        <div class="fullsize background__overlay" :class="{ active: blur }" />
    </div>
</template>

<script lang="ts" setup>
defineProps<{
    blur?: boolean;
}>();
</script>

<style lang="scss" scoped>
@use "@renderer/styles/_mixins.scss" as *;
.background {
    @include fullsize;
    left: 0;
    top: 0;
    background: var(--background);
    background-size: cover;
    background-position: center;
    z-index: -1;
    transition: 1s ease-in-out;
    &__overlay {
        background-color: var(--scrim-4);
        backdrop-filter: blur(0px);
        z-index: -1;
        transition:
            background-color 0.4s ease-in-out,
            backdrop-filter 0.4s ease-in-out;
        &.active {
            background-color: var(--scrim-3);
            backdrop-filter: blur(7px) saturate(90%);
        }
    }
}
</style>
