<script setup>
import { useFlash } from '@/composables/useFlash'
let { flash } = useFlash()
</script>
<template>
  <div>
    <p>
      <button @click="flash('It works on the about page!')">Click mE!</button>
    </p>
  </div>
</template>
