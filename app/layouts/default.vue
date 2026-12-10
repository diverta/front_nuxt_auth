<template>
    <ClientOnly>
        <v-app class="l-content_wrap" :class="{ 'p-dashboard': isLoggedIn, 'p-login': !isLoggedIn }">
            <v-navigation-drawer v-if="isLoggedIn" id="c-navi_side" v-model="drawer" theme="dark">
                <v-list>
                    <v-list-item v-for="item in items" :key="item.to" :to="localePath(item.to)" exact class="l-mainmenu_item">
                        <template #prepend>
                            <v-icon>{{ item.icon }}</v-icon>
                        </template>

                        <v-list-item-title v-text="item.titleLoggedIn || item.title" />
                    </v-list-item>
                </v-list>
            </v-navigation-drawer>

            <v-app-bar
                :color="isLoggedIn ? '#152e4d' : 'transparent'"
                theme="dark"
                height="64"
                :order="-1"
                :elevation="0"
                :absolute="!isLoggedIn"
                class="l-header_toolbar"
                :class="{ 'l-header_toolbar--guest': !isLoggedIn }"
            >
                <v-expand-x-transition>
                    <NuxtLinkLocale v-if="isLoggedIn && drawer" to="/" class="l-header_brand">
                        <img src="~/assets/images/logo.png?width=150" width="116" height="32" alt="Muzica" />
                    </NuxtLinkLocale>
                </v-expand-x-transition>
                <v-app-bar-nav-icon
                    v-if="isLoggedIn"
                    class="l-header_menu"
                    :icon="drawer ? 'mdi-menu-open' : 'mdi-menu'"
                    :aria-label="$t('common.toggle_navigation')"
                    :aria-expanded="Boolean(drawer)"
                    aria-controls="c-navi_side"
                    @click.stop="drawer = !drawer"
                />
                <v-spacer />
                <span v-if="isLoggedIn" class="l-header_user" :title="$t('common.hi') + authUser.name1">
                    {{ $t('common.hi') + authUser.name1 }}
                </span>
                <v-select
                    v-model="language"
                    class="l-header_lang"
                    theme="light"
                    bg-color="white"
                    :items="langOptions"
                    item-title="text"
                    item-value="value"
                    variant="outlined"
                    density="compact"
                    hide-details
                    :aria-label="$t('language')"
                />
                <v-btn v-if="isLoggedIn" icon="mdi-logout" variant="text" class="l-header_logout" :aria-label="$t('common.sign_out')" :title="$t('common.sign_out')" @click="handleLogout" />
            </v-app-bar>

            <v-main>
                <v-container class="l-content_inner" fluid>
                    <slot />
                </v-container>
            </v-main>
            <AppFooter />
        </v-app>
    </ClientOnly>
</template>

<script setup>
const { authUser, isLoggedIn, logout } = useAuth();
const { locale, setLocale } = useI18n();
const localePath = useLocalePath();
const router = useRouter();
const drawer = ref(null);

const language = computed({
    get: () => locale.value,
    set: (val) => {
        setLocale(val);
    }
});

const handleLogout = async () => {
    await logout();
    router.push(localePath('/'));
};

const langOptions = [
    { text: 'English', value: 'en' },
    { text: '日本語', value: 'ja' }
];
const items = useNavDrawerItems();
</script>
