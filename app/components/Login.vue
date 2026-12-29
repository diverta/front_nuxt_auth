<template>
    <AuthPanel labelledby="sign-in-heading">
        <template #intro>
            <h1 class="heading" v-html="$t('login.welcomeback')" />
            <p>{{ $t('login.message') }}</p>
        </template>
        <template #aside>
            <div class="p-login_demo">
                <p>{{ $t('login.demoaccount') }}</p>
                <dl>
                    <dt>{{ $t('common.sitekey') }}</dt>
                    <dd>dev-nuxt-auth</dd>
                    <dt>{{ $t('common.id') }}</dt>
                    <dd>demo@kuroco-mail.app</dd>
                    <dt>{{ $t('common.password') }}</dt>
                    <dd>demo0512</dd>
                </dl>
            </div>
            <p class="p-login_secondary">
                {{ $t('common.no_account') }}
                <NuxtLinkLocale to="/signup/">{{ $t('signup.title') }}</NuxtLinkLocale>
            </p>
        </template>
        <h2 id="sign-in-heading">{{ $t('common.sign_in') }}</h2>
        <form @submit.prevent="handleLogin">
            <v-text-field
                v-model="sitekey"
                :label="$t('login.site_key')"
                variant="outlined"
                density="comfortable"
                color="#1777ca"
                hide-details="auto"
                autocomplete="off"
                :disabled="loading"
                required
            />
            <v-text-field
                v-model="formData.email"
                :label="$t('login.email')"
                type="email"
                variant="outlined"
                density="comfortable"
                color="#1777ca"
                hide-details="auto"
                autocomplete="username"
                :disabled="loading"
                required
            />
            <v-text-field
                v-model="formData.password"
                :label="$t('common.password')"
                :type="showsPassword ? 'text' : 'password'"
                variant="outlined"
                density="comfortable"
                color="#1777ca"
                hide-details="auto"
                autocomplete="current-password"
                :disabled="loading"
                required
            >
                <template #append-inner>
                    <v-btn
                        class="c-btn-icon"
                        :icon="showsPassword ? 'mdi-eye-off' : 'mdi-eye'"
                        :aria-label="$t('common.password')"
                        :aria-pressed="showsPassword"
                        :disabled="loading"
                        variant="text"
                        size="small"
                        type="button"
                        @click="showsPassword = !showsPassword"
                    />
                </template>
            </v-text-field>
            <div class="p-login_recovery">
                <NuxtLinkLocale to="/reminder/">{{ $t('login.forget_password') }}</NuxtLinkLocale>
            </div>
            <AppButton type="submit" block :loading="loading" :disabled="loading">
                {{ $t('common.sign_in') }}
            </AppButton>
        </form>
        <p class="p-login_note" v-html="$t('login.note')" />
    </AuthPanel>
</template>
<script setup>
const { t } = useI18n();
const snackbar = useSnackbar();
const { login } = useAuth();
const sitekey = ref(apiDomain.sitekey);
const formData = reactive({
    email: '',
    password: ''
});

const loading = ref(false);
const showsPassword = ref(false);

const handleLogin = async () => {
    if (loading.value) return;

    try {
        loading.value = true;
        setSitekey(sitekey.value);
        await login({ ...formData });
    } catch (e) {
        snackbar.add({
            type: 'error',
            text: e?.response?._data?.errors?.[0]?.message || t('slackbar.login_fail')
        });
    }
    loading.value = false;
};
</script>
