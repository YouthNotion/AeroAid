<script setup lang="ts">
/**
 * Sends signed-in users with an incomplete donor profile (no phone number,
 * blood group or date of birth: typical right after "Continue with Google")
 * to /welcome. Renders nothing; placed once in each layout.
 */
const user = useSupabaseUser();
const route = useRoute();
const { data: profile, status } = await useMyProfile();

// Pages that must stay reachable while the profile is incomplete.
const EXEMPT = [
  "/welcome",
  "/confirm",
  "/verify",
  "/login",
  "/signup",
  "/reset-password",
  "/update-password",
  "/account",
];

const incomplete = computed(() => {
  const p = profile.value;
  return !p || !p.contact || !p.blood_group || !p.date_of_birth;
});

watch(
  [() => user.value?.sub, status, incomplete, () => route.path],
  () => {
    if (!user.value || status.value !== "success") return;
    if (incomplete.value && !EXEMPT.includes(route.path)) {
      navigateTo("/welcome", { replace: true });
    }
  },
  { immediate: true },
);
</script>

<template>
  <slot />
</template>
