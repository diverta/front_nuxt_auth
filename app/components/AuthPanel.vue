<template>
    <section class="p-login_content elevation-3" :aria-labelledby="labelledby">
        <v-row no-gutters>
            <v-col cols="12" md="5">
                <aside class="p-login_intro">
                    <img src="~/assets/images/logo.png?width=150" class="p-login_logo" alt="Muzica" />
                    <div class="p-login_intro-text">
                        <slot name="intro" />
                    </div>
                    <slot name="aside" />
                </aside>
            </v-col>
            <v-col cols="12" md="7">
                <div class="p-login_form">
                    <slot />
                </div>
            </v-col>
        </v-row>
    </section>
</template>

<script setup>
defineProps({
    labelledby: {
        type: String,
        required: true
    }
});
</script>
