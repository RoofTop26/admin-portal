<script setup>
defineProps({
  currentPage: {
    type: Number,
    required: true
  },
  totalPages: {
    type: Number,
    required: true
  }
})

const emit = defineEmits(['page-change'])

const goToPage = (page) => {
  emit('page-change', page)
}
</script>

<template>
  <div style="display: flex; justify-content: center; align-items: center; gap: 6px; margin-top: 20px;">
    <button :disabled="currentPage === 0" @click="goToPage(currentPage - 1)"
      style="padding: 5px 10px; cursor: pointer;">Trang trước</button>
    <button v-for="page in totalPages" :key="page" @click="goToPage(page - 1)"
      :style="{ padding: '5px 10px', cursor: 'pointer', border: '1px solid #ddd', backgroundColor: page - 1 === currentPage ? '#42b883' : 'white', color: page - 1 === currentPage ? 'white' : 'black' }">
      {{ page }}
    </button>
    <button :disabled="currentPage >= totalPages - 1" @click="goToPage(currentPage + 1)"
      style="padding: 5px 10px; cursor: pointer;">Trang sau</button>
  </div>
</template>
