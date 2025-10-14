<template>
  <div class="flex flex-col gap-4">
    <div v-for="classroom in classrooms" :key="classroom.name" class="flex flex-col gap-4">
      <h1>{{ classroom.name }}</h1>
      <ul>
        <li
          v-for="item in classroom.items"
          :key="item.id"
          class="bg-gray-500 p-2 h-10 w-50 text-white flex items-center justify-center"
        >
          {{ item.title }}
        </li>
      </ul>
    </div>
  </div>
</template>

<script setup>
import { defineProps } from 'vue';

defineProps({
  classroom: Array, // 接收從 Laravel 傳來的 classrooms 資料
});
</script>