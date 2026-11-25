<template>
    <li class="dropdown-item-wrapper">
        <button type="button" class="dropdown-item d-flex justify-content-between align-items-center">
            <slot></slot>
        </button>
    </li>
</template>
<script lang="ts" setup>
</script>
<style lang="scss" scoped>
.dropdown-item-wrapper {
    list-style: none;
}

button.dropdown-item {
    width: 100%;
    padding: 0.625rem 0.875rem;
    font-size: 0.84rem;
    font-weight: 500;
    color: #1e293b;
    border: none;
    border-radius: 6px;
    background: transparent;
    cursor: pointer;
    transition: all 0.15s ease-in-out;
    text-align: left;
    gap: 0.75rem;

    &:hover {
        background-color: #f1f5f9;
        color: #0f172a;
    }

    &:focus-visible {
        outline: 2px solid var(--g-kit-lime-50, #00883e);
        outline-offset: -1px;
    }

    &:active {
        background-color: #e2e8f0;
    }
}
</style>