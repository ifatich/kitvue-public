<template>
    <div class="switch form-check form-switch custom-switch" style="padding: 0px;">
        <input 
            class="form-check-input" 
            type="checkbox" 
            :id="id" 
            :checked="modelValue" 
            @change="handleChange"
        >
        <label 
            tabindex="0"
            @keydown.enter.prevent="toggleValue" 
            class="custom-toggle" 
            :for="id">
        </label>
    </div>
</template>

<script>
    export default {
        name: "SwitchComponent",
        props: {
            id: {
                type: String,
                default: "switch",
            },
            modelValue: {
                type: Boolean,
                default: false,
            },
        },
        data() {
            return {
            isFocused: false,
            };
        },
        methods: {
            handleChange(event) {
                this.$emit('update:modelValue', event.target.checked);
            },
            toggleValue() {
                this.$emit("update:modelValue", !this.modelValue);
                },
        },
    };
</script>

<style scoped lang="scss">
.switch {
    position: relative;
    display: inline-flex;
    align-items: center;
    justify-content: flex-start;
    width: 40px;
    height: 24px;
    margin: 0;
    padding: 0;
    flex-shrink: 0;
    vertical-align: middle;

    label {
        &:focus {
            outline: var(--g-kit-lime-50) auto 1px;
        }
    }
}

.form-check-input {
    opacity: 0;
    width: 0;
    height: 0;
    display: none;
}

.custom-toggle {
    position: relative;
    display: block;
    width: 36px; /* Width of the track */
    height: 16px; /* Height of the track */
    margin: 0 2px;
    background-color: var(--g-kit-black-40, #cbd5e1);
    border-radius: 10px;
    cursor: pointer;
    transition: background-color 0.25s ease;
}

.custom-toggle::after {
    content: "";
    position: absolute;
    top: -2.5px; /* Center 21px knob vertically on 16px track */
    left: -2px;
    width: 21px; /* Diameter of the knob */
    height: 21px;
    background-color: white;
    border-radius: 50%;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
    transition: transform 0.25s ease, background-color 0.25s ease;
}

.form-check-input:checked + .custom-toggle::after {
    background-color: #00883e;
    transform: translateX(19px); /* Move knob precisely to right edge of track */
}

.form-check-input:checked + .custom-toggle {
    background-color: #00883e;
}
</style>