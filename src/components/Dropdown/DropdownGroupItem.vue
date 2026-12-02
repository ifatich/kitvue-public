<template>
    <div class="btn-group" ref="groupRef">
        <button 
            type="button" 
            class="btn-icon dropdown-toggle" 
            data-bs-toggle="dropdown" 
            data-bs-display="static" 
            :aria-expanded="isOpen"
            @click.stop="toggleDropdown"
        >
            <img :src="props.src" alt="">
        </button>
        <ul class="dropdown-menu dropdown-menu-lg-end rounded" :class="{ show: isOpen }">
            <slot></slot>
        </ul>
    </div>
</template>
<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const props = defineProps({
    src: {
        type: String,
        required: true
    }
})

const isOpen = ref(false)
const groupRef = ref(null)

const toggleDropdown = () => {
    isOpen.value = !isOpen.value
}

const handleClickOutside = (e) => {
    if (groupRef.value && !groupRef.value.contains(e.target)) {
        isOpen.value = false
    }
}

onMounted(() => {
    document.addEventListener('click', handleClickOutside)
})

onBeforeUnmount(() => {
    document.removeEventListener('click', handleClickOutside)
})
</script>
<style lang="scss" scoped>
    .btn-icon{
        background-color: transparent !important;
        padding: 0 !important;
        border: none !important;
    }
    .dropdown-menu.show{
        inset: unset;
        right: 0;
        left: auto;
        top:26px;
        width: auto;
        min-width: 193px;
        padding: 0 16px;
    }
</style>