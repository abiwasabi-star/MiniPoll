<script setup>
import { computed, ref, watch, onUnmounted } from 'vue';
import { usePage } from '@inertiajs/vue3';

const page = usePage();

const message = computed(() =>
    page.props.flash?.success || page.props.flash?.error
);

const isError = computed(() => !!page.props.flash?.error);

const visible = ref(false);
let timer = null;

watch(message, (newMessage) => {
    clearTimeout(timer);
    visible.value = !!newMessage;

    if (newMessage) {
        timer = setTimeout(() => {
            visible.value = false;
        }, isError.value ? 6000 : 4000);
    }
}, { immediate: true });

onUnmounted(() => clearTimeout(timer));
</script>

<template>
    <transition name="fade">
        <div
            v-if="visible && message"
            class="flash-message"
            :class="isError ? 'error' : 'success'"
        >
            <span>{{ message }}</span>
        </div>
    </transition>
</template>

<style scoped>
.flash-message {
    position: fixed;
    top: 20px;
    right: 20px;
    z-index: 9999;
    width: max-content;
    max-width: min(380px, calc(100vw - 40px));
    padding: 12px 18px;
    border-radius: 8px;
    text-align: left;
    font-size: 14px;
    line-height: 1.5;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
}

.success {
    background: #e7f7ed;
    color: #176b37;
    border: 1px solid #b7e4c7;
}

.error {
    background: #fdeaea;
    color: #a12626;
    border: 1px solid #f5b5b5;
}

.fade-enter-active,
.fade-leave-active {
    transition: opacity 0.3s ease, transform 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
    opacity: 0;
    transform: translateY(-8px);
}

@media (max-width: 480px) {
    .flash-message {
        top: 12px;
        right: 12px;
        left: 12px;
        width: auto;
        max-width: none;
    }
}
</style>
