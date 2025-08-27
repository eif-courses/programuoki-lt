<template>
  <div class="flex flex-col items-center justify-center gap-4 h-screen">
    <h1 class="font-bold text-2xl text-(--ui-primary)">
      Nuxt UI - Starter
    </h1>

    <div class="flex items-center gap-2">
      <UButton
          label="Documentation"
          icon="i-lucide-square-play"
          to="https://ui.nuxt.com/getting-started/installation/nuxt"
          target="_blank"
      />

      <UButton
          label="GitHub"
          color="neutral"
          variant="outline"
          icon="i-simple-icons-github"
          to="https://github.com/nuxt/ui"
          target="_blank"
      />

      <UPricingPlan
          title="Solo"
          description="For bootstrappers and indie hackers."
          price="$249"
          :features="[
      'One developer',
      'Unlimited projects',
      'Access to GitHub repository',
      'Unlimited patch & minor updates',
      'Lifetime access'
    ]"
      />
    </div>

    <!-- Chat example -->
    <div class="w-full max-w-2xl space-y-4">
      <!-- User message -->
      <UChatMessage
          id="message-1"
          role="user"
          side="right"
          variant="soft"
          :avatar="{ icon: 'i-lucide-user' }"
          :parts="[
          {
            type: 'text',
            text: 'Hello! Tell me more about building AI chatbots with Nuxt UI.'
          }
        ]"
      />

      <!-- Assistant message -->
      <UChatMessage
          id="message-2"
          role="assistant"
          side="left"
          variant="naked"
          :avatar="{ icon: 'i-lucide-bot' }"
          :parts="[
          {
            type: 'text',
            text: 'Nuxt UI offers several features for building AI chatbots including the ChatMessage, ChatMessages, and ChatPrompt components.'
          }
        ]"
      />

      <UChatPrompt variant="soft" />
    </div>
  </div>
</template>

<script setup lang="ts">
// No imports needed
</script>