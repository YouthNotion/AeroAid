<script setup lang="ts">
import { z } from "zod";

// First-time setup after signing in with Google: Google only shares name, email
// and photo, but a donor also needs a phone number, blood group and date of birth.
// OnboardingGuard keeps signed-in users here until these are filled in.
useHead({ title: "Complete your donor profile" });

const supabase = useSupabaseClient();
const user = useSupabaseUser();
const toast = useToast();
const redirectInfo = useSupabaseCookieRedirect();
const route = useRoute();

// Where the user was heading before OnboardingGuard sent them here.
// Only same-site paths ("/x", not "//evil.com") are followed.
function nextPath() {
  const n = route.query.next;
  return typeof n === "string" && /^\/(?!\/)/.test(n) && n !== "/welcome"
    ? n
    : "";
}
const { data: profile, refresh } = await useMyProfile();

const meta = computed(
  () => (user.value?.user_metadata ?? {}) as Record<string, unknown>,
);
const text = (v: unknown) => (typeof v === "string" ? v : "");

const form = reactive({
  fullName: "",
  phone: "",
  bloodGroup: "",
  dateOfBirth: "",
  areaName: "",
});

// Prefill once from the profile, falling back to what Google shared.
watch(
  // Re-run whenever the profile (re)loads; the id equals the user's id, so
  // keying on it alone would miss a profile that arrives after mount.
  () => [profile.value, user.value?.sub],
  () => {
    const p = profile.value;
    Object.assign(form, {
      fullName:
        p?.full_name || text(meta.value.full_name) || text(meta.value.name),
      phone: p?.contact ?? "",
      bloodGroup: p?.blood_group ?? "",
      dateOfBirth: p?.date_of_birth ?? "",
      areaName: p?.area_name ?? "",
    });
  },
  { immediate: true },
);

const schema = z.object({
  fullName: z.string().trim().min(2, "Enter your full name"),
  phone: z
    .string()
    .regex(/^01[3-9]\d{8}$/, "Enter your 11-digit mobile number"),
  bloodGroup: z.enum(BLOOD_GROUPS, "Select your blood group"),
  dateOfBirth: z.iso.date("Enter your date of birth"),
  areaName: z.string(),
});
const errors = ref<Record<string, string>>({});
const saving = ref(false);
const maxDobYear = new Date().getFullYear() - 16;

async function save() {
  if (!user.value) return;
  const parsed = schema.safeParse(form);
  if (!parsed.success) {
    errors.value = Object.fromEntries(
      parsed.error.issues.map((i) => [String(i.path[0]), i.message]),
    );
    return;
  }
  errors.value = {};
  saving.value = true;
  const d = parsed.data;
  // Upsert: works whether or not the sign-up trigger already created the row.
  const fields = {
    full_name: d.fullName,
    contact: d.phone,
    blood_group: d.bloodGroup,
    date_of_birth: d.dateOfBirth,
    area_name: d.areaName,
    // Use the Google photo until they upload their own.
    avatar_url:
      profile.value?.avatar_url ||
      text(meta.value.avatar_url) ||
      text(meta.value.picture) ||
      null,
    updated_at: new Date().toISOString(),
  };
  // Update the row the sign-up trigger created; insert only if it's missing.
  const { error } = profile.value
    ? await supabase.from("profiles").update(fields).eq("id", user.value.sub)
    : await supabase.from("profiles").insert({ id: user.value.sub, ...fields });
  saving.value = false;
  if (error) {
    toast.error(`Couldn't save: ${error.message}`);
    return;
  }
  await refresh();
  toast.success("You're all set. Welcome to AeroAid!");
  await navigateTo(nextPath() || redirectInfo.pluck() || "/search", {
    replace: true,
  });
}
</script>

<template>
  <AuthCard
    title="Complete your donor profile"
    subtitle="A few details so people who need blood can find and reach you."
  >
    <form class="space-y-4" novalidate @submit.prevent="save">
      <label class="block">
        <span class="label-caps">Full name</span>
        <input v-model="form.fullName" autocomplete="name" class="field mt-1" />
        <span v-if="errors.fullName" class="text-xs text-blood-text">{{
          errors.fullName
        }}</span>
      </label>

      <div>
        <span class="label-caps">Mobile number</span>
        <PhoneInput v-model="form.phone" class="mt-1" required />
        <span v-if="errors.phone" class="text-xs text-blood-text">{{
          errors.phone
        }}</span>
      </div>

      <div class="grid gap-4 lg:grid-cols-[6.5rem_1fr] lg:gap-3">
        <label class="block">
          <span class="label-caps">Blood group</span>
          <select v-model="form.bloodGroup" class="field mt-1">
            <option value="" disabled>Select</option>
            <option v-for="g in bloodGroups" :key="g.value" :value="g.value">
              {{ g.label }}
            </option>
          </select>
          <span v-if="errors.bloodGroup" class="text-xs text-blood-text">{{
            errors.bloodGroup
          }}</span>
        </label>
        <div>
          <span class="label-caps">Date of birth</span>
          <DateSelect
            v-model="form.dateOfBirth"
            label="Date of birth"
            :min-year="maxDobYear - 70"
            :max-year="maxDobYear"
            class="mt-1"
          />
          <span v-if="errors.dateOfBirth" class="text-xs text-blood-text">{{
            errors.dateOfBirth
          }}</span>
        </div>
      </div>

      <label class="block">
        <span class="label-caps">Area</span>
        <select v-model="form.areaName" class="field mt-1">
          <option value="">Choose later</option>
          <option v-for="a in areas" :key="a.value" :value="a.value">
            {{ a.label }}
          </option>
        </select>
      </label>

      <button class="btn-primary w-full" :disabled="saving">
        {{ saving ? "Saving…" : "Finish" }}
      </button>
    </form>
    <template #footer> Signed in as {{ user?.email }} </template>
  </AuthCard>
</template>
