<script setup>
import { computed, onMounted, ref, watch } from 'vue';
import ListItem from './components/ListItem.vue';


const newTask = ref('');
const searchTask = ref('')
const editTaskId = ref(null);
const isEditing = ref(false);
let items = ref([]);


onMounted(() => {
  let storeItems = localStorage.getItem('items');
  if(storeItems){
    items.value = JSON.parse(storeItems);
  }
});

function addTask(e) {
if (newTask.value !== "") {
    let item = {
    id: Date.now(),
    name : newTask.value,
  }
  items.value.push(item);
  newTask.value = "";
  
}
}

function deleteTask(id) {
items.value = items.value.filter(ele => ele.id !== id);

  
}

function editTask(id) {
  let task = items.value.find(ele => ele.id === id);
  newTask.value = task.name;
  editTaskId.value = task.id;
  isEditing.value = true;
}

function updateTask() {
let task = items.value.find(ele => ele.id === editTaskId.value);
task.name = newTask.value;
isEditing.value = false;
newTask.value ="";
}

let addAndUpdate = computed(()=>{
  return isEditing.value? "edit" : "submit";
})

let filteredItems = computed(()=>{
  return items.value.filter(ele => {
    return ele.name.toLowerCase().includes(searchTask.value.toLowerCase());
  })
})

// محتاجه ارجع لشرح ال localstorage
watch(items, () => {
  localStorage.setItem('items', JSON.stringify(items.value));
},{deep:true})

</script>
<template>
<div class="container my-5">
  <h2>📋 To-do List</h2>
  <form @submit.prevent="isEditing? updateTask() : addTask()">
    <div class="input-group my-4">
      <input type="text"
      v-model="newTask"
      class="form-control" 
      />
      <button class="btn btn-primary">{{ addAndUpdate }}</button>
    </div>
    <input type="search"
    v-model="searchTask"
    class="form-control" 
    placeholder="search">
  </form>
<ListItem 
v-for="item in filteredItems" 
:key="item.id"  :item="item" 
@deleteTask="deleteTask" 
@editTask="editTask"
/>
  <p v-if="!filteredItems.length" class="text-center my-4 fs-3">no-found-items</p>
  <P v-else class="fs-3">items: {{ filteredItems.length }}</P>
</div>
</template>

<style scoped></style>
