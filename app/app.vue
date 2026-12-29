<template>
    <NuxtLayout>
        <div>
            <NuxtPage />
            <!-- <h1>{{ $t('hello', { name: 'vue-i18n' }) }}</h1> -->
        </div>
    </NuxtLayout>
    <ClientOnly>
        <NuxtSnackbar />
    </ClientOnly>
</template>

<script setup>
updateApiDomainFromLocalStorage();
await useAuth().profile();
</script>
