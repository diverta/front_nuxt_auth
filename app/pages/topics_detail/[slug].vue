<template>
    <PageLoading :loading="loading">
        <template v-if="topicsDetail">
            <!-- <v-row> -->
            <v-col>
                <div class="d-flex justify-space-between mb-6" flat tile>
                    <div flat>
                        <v-row>
                            <v-col class="pt-0">
                                <h1 class="mt-3 mb-3">
                                    {{ topicsDetail.subject }}
                                </h1>
                                <span class="c-badge">
                                    {{ topicsDetail.contents_type_nm }}
                                </span>
                            </v-col>
                        </v-row>
                    </div>
                    <!-- For favorite -->
                    <div class="text-right mt-2">
                        <div>{{ topicsDetail.inst_ymdhi.slice(0, 10) }}</div>
                        <v-btn
                            icon="mdi-star"
                            variant="text"
                            class="c-btn-icon"
                            :color="favoriteColor"
                            :aria-label="$t(favoriteColor === 'grey' ? 'detail.add_favorite' : 'detail.remove_favorite')"
                            :aria-pressed="favoriteColor !== 'grey'"
                            @click="onClickToggleFavorite"
                        />
                    </div>
                </div>

                <!-- Wysiwyg contents -->
                <v-row v-if="topicsDetail && topicsDetail.contents" class="p-article_content">
                    <v-container fluid>
                        <v-card v-for="(subtitle, index) in topicsDetail.subtitles" :key="index" class="mx-auto" max-width="7000">
                            <v-card-title class="c-heading_h2">{{ subtitle }}</v-card-title>
                            <v-card-text>
                                <div class="text--primary" v-html="topicsDetail.contents"></div>
                            </v-card-text>
                        </v-card>
                    </v-container>
                </v-row>

                <!-- extension contents -->
                <v-row v-for="(item, idx) in items" :key="idx" class="p-article_content">
                    <TopicsDetail v-if="item" v-bind="item" />
                </v-row>
            </v-col>
            <v-col></v-col>

            <!-- </v-row> -->
            <div class="text-center col mt-5">
                <AppButton to="/topics_list" secondary prepend-icon="mdi-arrow-left">
                    {{ $t('common.back_to_listing') }}
                </AppButton>
            </div>
        </template>
    </PageLoading>
</template>
<script setup>
const { authUser } = useAuth();
const { t } = useI18n();
const route = useRoute();
const topicsDetail = ref(null);
const loading = ref(true);
const favoriteResponse = ref(null);
const favoriteColor = ref('grey');
const snackbar = useSnackbar();

const items = computed(() => {
    if (!topicsDetail.value) {
        return [];
    }

    const { texts, positionPatterns, imageUrls, subtitles } = topicsDetail.value;
    return positionPatterns.map(({ key }, i) => ({
        text: texts?.[i],
        positionPatternKey: key,
        imageUrl: imageUrls?.[i]?.url ? `${imageUrls?.[i]?.url}?width=800` : null,
        subtitle: subtitles?.[i]
    }));
});

const onClickToggleFavorite = async () => {
    try {
        const request =
            favoriteColor.value === 'grey'
                ? await $fetch(`${apiDomain.baseURL}/rcms-api/1/favorite/register`, {
                      method: 'POST',
                      credentials: 'include',
                      server: false,
                      headers: {
                          'Content-Type': 'application/json'
                      },
                      body: JSON.stringify({
                          module_id: parseInt(route.params.slug),
                          module_type: 'topics'
                      })
                  })
                : await $fetch(`${apiDomain.baseURL}/rcms-api/1/favorite/delete`, {
                      method: 'POST',
                      credentials: 'include',
                      server: false,
                      headers: {
                          'Content-Type': 'application/json'
                      },
                      body: JSON.stringify({
                          module_id: parseInt(route.params.slug),
                          module_type: 'topics'
                      })
                  });

        await request;
        favoriteColor.value = favoriteColor.value === 'grey' ? 'red' : 'grey';
    } catch (error) {
        snackbar.add({
            type: 'error',
            text: error?.response?._data?.errors?.[0]?.message || t('common.error')
        });
    }
};

onMounted(async () => {
    try {
        const response = await $fetch(`${apiDomain.baseURL}/rcms-api/1/content/details/${route.params.slug}`, {
            credentials: 'include',
            server: false
        });
        const d = response.details;
        topicsDetail.value = {
            ...d,
            fileType: d?.ext_1?.key,
            fileUrl: d?.ext_2?.url,
            fileDownload: d?.ext_2?.dl_link,
            linkUrl: d?.ext_3?.url,
            linkTitle: d?.ext_3?.title,

            // for TopicsDetail
            positionPatterns: d?.ext_4,
            texts: d?.ext_7,
            imageUrls: d?.ext_5,
            subtitles: d?.ext_9
        };

        const fav = await $fetch(`${apiDomain.baseURL}/rcms-api/1/favorite/list`, {
            credentials: 'include',
            server: false,
            params: {
                member_id: parseInt(authUser.value.member_id),
                module_id: parseInt(route.params.slug),
                module_type: 'topics'
            }
        });
        favoriteResponse.value = fav;
        favoriteColor.value = favoriteResponse.value?.pageInfo?.totalCnt > 0 ? 'red' : 'grey';
    } catch (error) {
        snackbar.add({
            type: 'error',
            text: error?.response?._data?.errors?.[0]?.message || t('common.error')
        });
    } finally {
        loading.value = false;
    }
});
</script>
