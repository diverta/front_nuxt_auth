<template>
    <v-btn :to="destination" :variant="secondary ? 'outlined' : 'flat'" rounded="sm" class="c-btn" :class="secondary ? 'c-btn--secondary' : 'c-btn--primary'">
        <slot />
    </v-btn>
</template>

<script setup>
const props = defineProps({
    to: {
        type: String,
        default: undefined
    },
    secondary: Boolean
});

const localePath = useLocalePath();
const destination = computed(() => (props.to ? localePath(props.to) : undefined));
</script>
