<template>
  <h1>{{ name }}</h1>
  <QuizHeader />

  <QuizQuestion />

  <QuizFooter />
</template>

<script setup>
import QuizFooter from '@/components/QUiz/QuizFooter.vue';
import QuizHeader from './QuizHeader.vue';
import { state } from '@/stores/quizStore';
</script>
