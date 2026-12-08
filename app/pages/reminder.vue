<template>
    <AuthPanel labelledby="reminder-heading">
        <Head>
            <Meta property="og:title" content="Reminder" />
            <Meta property="og:description" content="Reminder page" />
        </Head>
        <template #intro>
            <h1 class="heading">{{ $t('reminder.welcome_title') }}</h1>
            <p>{{ $t('reminder.welcome_message') }}</p>
            <div class="p-login_actions">
                <NuxtLinkLocale to="/">{{ $t('reminder.back_to_login') }}</NuxtLinkLocale>
            </div>
        </template>
        <template #aside>
            <p class="p-login_secondary">
                {{ $t('reminder.sign_up') }}
                <NuxtLinkLocale to="/signup/">{{ $t('signup.title') }}</NuxtLinkLocale>
            </p>
        </template>

        <template v-if="pageState === 1">
            <h2 id="reminder-heading">{{ $t('reminder.password_reset') }}</h2>
            <form @submit.prevent="reminder">
                <p class="p-login_description">{{ $t('reminder.send_email') }}</p>
                <v-text-field
                    v-model="formData.email"
                    :label="$t('login.email')"
                    type="email"
                    autocomplete="email"
                    variant="outlined"
                    density="comfortable"
                    color="#1777ca"
                    hide-details="auto"
                    :disabled="loading1"
                    required
                />
                <v-btn type="submit" color="#152e4d" size="large" rounded="sm" block :loading="loading1" :disabled="loading1">
                    {{ $t('reminder.reset') }}
                </v-btn>
            </form>
        </template>
        <template v-else-if="pageState === 2">
            <h2 id="reminder-heading">{{ $t('reminder.set_password') }}</h2>
            <v-form ref="form2" @submit.prevent="set_password">
                <v-text-field
                    v-model="formData.temporaryPassword"
                    :label="$t('reminder.temp_password')"
                    :rules="[rules.required]"
                    type="password"
                    autocomplete="off"
                    variant="outlined"
                    density="comfortable"
                    color="#1777ca"
                    hide-details="auto"
                    :disabled="loading2"
                />
                <v-text-field
                    v-model="formData.password"
                    :label="$t('reminder.new_password')"
                    :rules="[rules.required, rules.password_min]"
                    :type="password_show ? 'text' : 'password'"
                    :hint="$t('reminder.rule')"
                    autocomplete="new-password"
                    variant="outlined"
                    density="comfortable"
                    color="#1777ca"
                    hide-details="auto"
                    :disabled="loading2"
                >
                    <template #append-inner>
                        <v-btn
                            :icon="password_show ? 'mdi-eye-off' : 'mdi-eye'"
                            :aria-label="$t('reminder.new_password')"
                            :aria-pressed="password_show"
                            :disabled="loading2"
                            variant="text"
                            size="small"
                            type="button"
                            @click="password_show = !password_show"
                        />
                    </template>
                </v-text-field>
                <v-text-field
                    v-model="formData.confirmPassword"
                    :label="$t('reminder.conf_password')"
                    :rules="[rules.required, rules.password_min, rules.password2]"
                    :type="password_show2 ? 'text' : 'password'"
                    :hint="$t('reminder.rule')"
                    autocomplete="new-password"
                    variant="outlined"
                    density="comfortable"
                    color="#1777ca"
                    hide-details="auto"
                    :disabled="loading2"
                >
                    <template #append-inner>
                        <v-btn
                            :icon="password_show2 ? 'mdi-eye-off' : 'mdi-eye'"
                            :aria-label="$t('reminder.conf_password')"
                            :aria-pressed="password_show2"
                            :disabled="loading2"
                            variant="text"
                            size="small"
                            type="button"
                            @click="password_show2 = !password_show2"
                        />
                    </template>
                </v-text-field>
                <v-btn type="submit" color="#152e4d" size="large" rounded="sm" block :loading="loading2" :disabled="loading2">
                    {{ $t('reminder.submit') }}
                </v-btn>
            </v-form>
        </template>
        <template v-else-if="pageState === 3">
            <h2 id="reminder-heading">{{ $t('reminder.password_reset') }}</h2>
            <div class="p-login_confirmation" role="status">
                <v-icon icon="mdi-email-check-outline" size="40" aria-hidden="true" />
                <p class="p-login_description" v-html="$t('reminder.send_emailed')" />
                <v-btn :to="localePath('/')" color="#152e4d" size="large" rounded="sm" block>
                    {{ $t('common.sign_in') }}
                </v-btn>
            </div>
        </template>
    </AuthPanel>
</template>
<script setup>
const route = useRoute();
const router = useRouter();
const token = route.query.token;
const snackbar = useSnackbar();
const pageState = ref(1);
const loading1 = ref(false);
const loading2 = ref(false);
const password_show = ref(false);
const password_show2 = ref(false);
const form2 = ref(null);
const { t } = useI18n();
const localePath = useLocalePath();

const rules = {
    required: (v) => !!v || t('reminder.required'),
    password_min: (v) => v.length >= 8 || t('reminder.word_count'),
    password2: (v) => v === formData.password || t('reminder.conf_error')
};

const formData = reactive({
    email: '',
    temporaryPassword: '',
    password: '',
    confirmPassword: ''
});

onMounted(() => {
    if (token) {
        pageState.value = 2;
    }
});

const reminder = async () => {
    if (loading1.value) return;
    loading1.value = true;
    try {
        const response = await $fetch(`${apiDomain.baseURL}/rcms-api/1/reminder`, {
            method: 'POST',
            server: false,
            body: {
                email: formData.email
            }
        });

        pageState.value = 3;
        snackbar.add({
            type: 'success',
            text: t('reminder.password_sent')
        });
    } catch (error) {
        snackbar.add({
            type: 'error',
            text: error?.response?._data?.errors?.[0]?.message || t('reminder.invalid_email')
        });
    }
    loading1.value = false;
};

const set_password = async () => {
    if (loading2.value) return;
    const isValid = await form2.value?.validate();
    if (!isValid?.valid) {
        return;
    }
    loading2.value = true;
    try {
        const response = await $fetch(`${apiDomain.baseURL}/rcms-api/1/reminder`, {
            method: 'POST',
            server: false,
            body: {
                token,
                temp_pwd: formData.temporaryPassword,
                login_pwd: formData.password
            }
        });

        snackbar.add({
            type: 'success',
            text: t('reminder.already_updated')
        });

        router.push(localePath('/'));
    } catch (error) {
        snackbar.add({
            type: 'error',
            text: error?.response?._data?.errors?.[0]?.message || t('common.error')
        });
    }
    loading2.value = false;
};
</script>
