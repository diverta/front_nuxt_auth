<template>
    <ClientOnly>
        <AuthPanel class="p-login_content--registration" labelledby="signup-heading">
            <template #intro>
                <h1 class="heading">{{ $t('signup.welcome_title') }}</h1>
                <p>{{ $t('signup.welcome_message') }}</p>
                <div class="p-login_actions">
                    {{ $t('signup.already_have_account') }}
                    <NuxtLinkLocale to="/">{{ $t('common.sign_in') }}</NuxtLinkLocale>
                </div>
            </template>

            <h2 id="signup-heading">{{ $t('signup.title') }}</h2>
            <p class="p-login_description">{{ $t('signup.text') }}</p>
            <v-progress-linear v-if="loading" indeterminate color="#1777ca" :aria-label="$t('common.loading')" />
            <ProfileForm :disabled="loading" @submit="handleSubmit">
                <template #headInput>
                    <FormKit
                        v-model="sitekey"
                        name="sitekey"
                        :label="$t('login.site_key')"
                        type="text"
                        :classes="{ outer: 'signup-form_elm-sitekey' }"
                        validation="required|length:0,100"
                        :validation-messages="{
                            required: $t('verify.required_field'),
                            length: $t('verify.text_maximum')
                        }"
                    />
                </template>
            </ProfileForm>
        </AuthPanel>
    </ClientOnly>
</template>
<script setup>
const { t } = useI18n();
const snackbar = useSnackbar();
const { register } = useAuth();
const loading = ref(false);
const sitekey = ref(apiDomain.sitekey);

const handleSubmit = async (formValues) => {
    if (loading.value) return;
    loading.value = true;
    setSitekey(sitekey.value);
    try {
        await register({
            ...formValues,
            // remove unnecessary fields
            sitekey: undefined,
            term: undefined
        });
    } catch (error) {
        snackbar.add({
            type: 'error',
            text: error?.response?._data?.errors?.[0]?.message || t('common.error')
        });
    } finally {
        loading.value = false;
    }
};
</script>
