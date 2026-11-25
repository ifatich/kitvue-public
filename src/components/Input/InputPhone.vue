<script setup>

import { ref, watch, nextTick } from 'vue';
import InputText from './InputText.vue';

defineOptions({ name: 'InputPhone', inheritAttrs: false });

const props = defineProps({
    label: {
        type: String,
        default: '',
    },
    phoneCode: {
        type: [String, Number],
        default: '',
    },
    phoneNumber: {
        type: [String, Number],
        default: '',
    },
    eror: {
        type: String,
        default: '',
    },
    error: {
        type: String,
        default: '',
    },
    required: {
        type: Boolean,
        default: false,
    },
    phoneCodeLength: {
        type: Number,
        default: 4, // Default panjang maksimal untuk phoneCode
    },
});

const emit = defineEmits(['update:phone-code', 'update:phone-number', 'update:phoneCode', 'update:phoneNumber']);

const phoneCode = ref(props.phoneCode !== undefined && props.phoneCode !== null ? String(props.phoneCode) : '');
const phoneNumber = ref(props.phoneNumber !== undefined && props.phoneNumber !== null ? String(props.phoneNumber) : '');
const errorMessage = ref('');

const phoneNumberInput = ref(null);

const validateInputs = () => {
    if (props.required) {
        if (!phoneCode.value || !phoneNumber.value) {
            errorMessage.value = props.error || props.eror || 'Input tidak boleh kosong';
        } else {
            errorMessage.value = '';
        }
    }
};

watch(() => props.phoneCode, (newVal) => {
    const str = newVal !== undefined && newVal !== null ? String(newVal) : '';
    if (str !== phoneCode.value) {
        phoneCode.value = str;
    }
});

watch(() => props.phoneNumber, (newVal) => {
    const str = newVal !== undefined && newVal !== null ? String(newVal) : '';
    if (str !== phoneNumber.value) {
        phoneNumber.value = str;
    }
});

watch(phoneCode, (newVal) => {
    if (newVal.length > props.phoneCodeLength) {
        phoneCode.value = newVal.slice(0, props.phoneCodeLength); // Batasi panjang phoneCode sesuai phoneCodeLength
    }
    emit('update:phone-code', phoneCode.value);
    emit('update:phoneCode', phoneCode.value);

    if (newVal.length === props.phoneCodeLength) {
        nextTick(() => {
            if (phoneNumberInput.value) {
                phoneNumberInput.value.focus();
            }
        });
    }

    validateInputs();
});

watch(phoneNumber, (newVal) => {
    emit('update:phone-number', newVal);
    emit('update:phoneNumber', newVal);
    validateInputs();
});
</script>

<template>
    <div class="input-phone">
        <label v-if="label" :for="$attrs.id ? $attrs.id + '-code' : undefined" class="form-label">
            {{ props.label }}
            <slot name="label-icon" />
        </label>

        <div class="content-phone">
            <InputText
                :id="$attrs.id ? $attrs.id + '-code' : undefined"
                placeholder="Kode Area"
                type="number"
                v-model="phoneCode"
                :maxlength="phoneCodeLength"
                class="input-phone-first"
            />
            <InputText
                ref="phoneNumberInput"
                :id="$attrs.id ? $attrs.id + '-number' : undefined"
                placeholder="Nomor Telepon"
                type="number"
                v-model="phoneNumber"
                class="input-phone-second"
            />
        </div>

        <div v-if="errorMessage" class="error-text">
            {{ errorMessage }}
        </div>
    </div>
</template>

<style lang="scss" scoped>
.input-phone {
    margin-bottom: 1rem;

    .content-phone {
        display: flex;
        gap: 8px;

        .input-phone-first {
            margin-bottom: 0px;
            width: 126px;
        }

        .input-phone-second {
            margin-bottom: 0px;
            width: 100%;
        }
    }

    .error-text {
        margin-top: 0.5rem;
        color: var(--g-kit-red-50);
        font-size: var(--g-kit-font-size-omega);
        line-height: var(--g-kit-line-height-omega);
        font-weight: var(--g-kit-font-weight-normal);
    }
}
</style>
