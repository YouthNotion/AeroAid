<template>
  <div class="flex min-h-dvh flex-col bg-bg text-fg">
    <OnboardingGuard />
    <AppNavbar />
    <slot />
    <AppFooter />
    <ToastHost />
  </div>
</template>
