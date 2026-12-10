<!--
SPDX-FileCopyrightText: 2025 The BAR Lobby Authors

SPDX-License-Identifier: MIT
-->

<template>
    <Accordion v-bind="$attrs">
        <slot />
    </Accordion>
</template>

<script lang="ts" setup>
// https://primefaces.org/primevue/accordion
import Accordion from "primevue/accordion";
</script>

<style lang="scss">
.p-accordion {
    display: flex;
    flex-direction: column;
    gap: var(--space-8);
    &-tab {
        display: flex;
        flex-direction: column;
        gap: var(--space-4);
    }
    &-header-link {
        display: flex;
        flex-direction: row;
        gap: var(--space-4);
    }
}
</style>
