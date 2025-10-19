<template>
  <div class="bg-dark my-5 d-flex justify-content-between align-items-center">
    <h2>{{ item.name }}</h2>
    <button @click="emit('deleteTask', item.id)" class="btn btn-danger">delete</button>
    <button @click="emit('editTask', item.id)" class="btn btn-secondary">edit</button>
  </div>
</template>

<script setup>
defineProps(['item']);
let emit = defineEmits(['deleteTask', 'editTask'])
</script>

<style lang="scss" scoped>

</style>