<script setup lang="ts">
import { onUnmounted, ref } from 'vue'

const input = ref<string>('')
const message = ref<unknown>()
const bc = new BroadcastChannel('my_channel')

bc.addEventListener('message', (event) => {
  console.log(event.data)

  message.value = event.data
})

onUnmounted(() => {
  bc.close()
})

function handleSubmit() {
  bc.postMessage({
    date: new Date(),
    value: input.value,
  })
  input.value = ''
}
</script>

<template>
  <div class="space-y-2">
    <div class="grid grid-cols-[1fr_auto] gap-2 items-center">
      <UInput v-model="input" type="text" placeholder="Type a message" />
      <UButton @click="handleSubmit">Send</UButton>
    </div>

    <UFormField label="Received Message">
      <UTextarea
        :value="JSON.stringify(message, null, 2)"
        readonly
        :ui="{ base: 'bg-gray-50 w-64 min-h-40', root: 'w-full' }"
      />
    </UFormField>
  </div>
</template>

<style scoped></style>
