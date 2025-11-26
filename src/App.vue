<script setup>
import { ref } from 'vue'

const tasks = ref([])
const newTask = ref('')

function addTask() {
  if (newTask.value.trim() !== '') {
    tasks.value.push(newTask.value)
    newTask.value = ''
  }
}

function deleteTask(index) {
  tasks.value.splice(index, 1)
}
</script>

<template>
  <div class="min-h-screen bg-gray-100 p-6">
    <h1 class="text-2xl font-bold mb-4">To-Do List</h1>

    <!-- Form Input -->
    <form @submit.prevent="addTask" class="flex gap-2 mb-4">
      <input
        v-model="newTask"
        type="text"
        placeholder="Tulis tugas..."
        class="border p-2 rounded w-full"
      >
      <button
        type="submit"
        class="bg-blue-500 text-white px-4 py-2 rounded"
      >
        Tambah
      </button>
    </form>

    <!-- Jika kosong -->
    <p v-if="tasks.length === 0" class="text-gray-500 italic">
      Tidak ada tugas
    </p>

    <!-- List Tugas -->
    <ul v-else class="space-y-2">
      <li
        v-for="(task, index) in tasks"
        :key="index"
        class="bg-white p-3 rounded shadow flex justify-between"
      >
        <span>{{ task }}</span>
        <button
          @click="deleteTask(index)"
          class="text-red-500 font-semibold"
        >
          Hapus
        </button>
      </li>
    </ul>
  </div>
</template>

<style>
/* Optional */
</style>
