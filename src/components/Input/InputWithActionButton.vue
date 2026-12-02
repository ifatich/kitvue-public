<script setup>

	const props = defineProps({
    buttonTitle: {
        type: String,
        default: 'Button',
    },
    disabled: {
        type: Boolean,
        default: false,
    },
});

defineEmits(['click'])

</script>

<template>
	<div class="d-flex flex flex-row gap-3 align-items-end">
		<div class="input-molecule">
			<slot name="input"/>
		</div>
		<BButton size="md" :disabled="props.disabled" class="button-action" @click="$emit('click', $event)">{{ props.buttonTitle }}</BButton>
	</div>
</template>

<style lang="scss" scoped>
	
.input-molecule {
	width: 100%;
	position: relative;

	:deep(.group-input) {
		margin-bottom: 0px;
		position: relative;
	}

	// Mencegah helper-text atau error-text mendorong posisi vertikal tombol aksi
	:deep(.helper-text),
	:deep(.error-text) {
		position: absolute;
		left: 0;
		top: 100%;
		margin-top: 4px;
	}
}

.flex.align-items-end:has(:deep(.helper-text)),
.flex.align-items-end:has(:deep(.error-text)),
.d-flex.align-items-end:has(:deep(.helper-text)),
.d-flex.align-items-end:has(:deep(.error-text)) {
	margin-bottom: 22px;
}

.button-molecule {
	width: 300px;
}

.button-action {
	min-width: 120px;
	width: fit-content;
	height: 48px;
	white-space: nowrap;
	display: inline-flex !important;
	align-items: center !important;
	justify-content: center !important;
	flex-shrink: 0 !important;
	padding: 0 16px !important;
}
</style>