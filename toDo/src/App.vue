<script setup>
// ✅ Import necessary Vue functions
import { ref, watch, onMounted } from 'vue';

const inputTask = ref(''); // Task Input Field
const inputPriority = ref(false); // Task Priority Field
const tasks = ref([]); // List of Tasks
const editing = ref(false); //Editing State

// ✅ Add new task function
const addTask = () => {
  tasks.value.push({
    id: tasks.value.length + 1,
    inputTask: inputTask.value,
    inputPriority: inputPriority.value,
    completed: false,
  });
  inputTask.value = '';
  inputPriority.value = false;
};

// ✅ Toggle editing state
const doEdit = (e) => {
  editing.value = e;
  inputTask.value = '';
  inputPriority.value = false;
};

// ✅ Toggle task completed status
const toggleCompleted = (task) => {
  task.completed = !task.completed;
};

// ✅ Load saved tasks on mount
  onMounted(() => {
    const savedTasks = localStorage.getItem('tasks')
    if (savedTasks) {
      tasks.value = JSON.parse(savedTasks);
    }
  })

 // ✅ Auto-save tasks when they change
  watch(
    tasks,
    (newTasks) => {
      localStorage.setItem('tasks', JSON.stringify(newTasks))
    },
    { deep: true }
  )


// ✅ Delete task function
const deleteTask = (id) => {
  tasks.value = tasks.value.filter(task => task.id !== id);
};
</script>

<template>
  <div class="app">

  <h1>My To-Do List</h1>
 
  <!-- Form to add new task-->
  <form @submit.prevent="addTask()">
    <div v-if="editing" class="form-group">
    <!-- Task Input Field-->
    <input v-model="inputTask" type="text" placeholder="Add a new task" />
    <!-- Task Priority Field-->
    <label for="Priority">Priority</label>
    <input v-model="inputPriority" type="checkbox" name="Priority"/>
    <!-- Task Button-->
    <button type="submit">Add to list</button>
    </div>    
  </form>

   <!-- Add/Cancel Button-->
    <div>
      <button class="btncancel" v-if="editing" @click="doEdit(false)">Cancel</button> 
      <button class="addBtn"  v-else @click="doEdit(true)">Add New Task</button>
    </div>

<br/>
<br/>
  <!-- List-->
   <ul>
    <li v-for="task in tasks" 
    :key="task.id"
    class="cursor-pointer"
    :class="[{ strikethrough: task.completed }, { priority1: task.inputPriority }]"
    @click="toggleCompleted(task)"
    >
      {{ task.inputTask}} - Priority: {{ task.inputPriority ? 'High': 'Low' }}

      <span @click="deleteTask(task.id)" class="deleteBtn">X</span>
    </li>
   </ul>

  </div>
</template>

<style scoped>

* {
  font-family: Arial, sans-serif; 
  box-sizing: border-box;
}

h1 {
  margin-top: -8px;
  text-align: center;
  font-size: 50px;
  background-color: rgb(57, 90, 90);
  padding: 20px;
  color: #ffffff;
} 
form {
  position: absolute;
  left: 30rem;
  margin: 20px 0;
  text-align: center;
} 
input[type="text"] {
  padding: 10px;
  width: 200px;
  margin-right: 10px;
  background-color: rgb(206, 236, 255);
}

.btncancel{
  position: absolute;
  top: 154px;
  left: 900px;
  
}
button {
  padding: 10px 15px;
  background-color: #28a745;
  color: white;
  border: none;
  cursor: pointer;
  margin-left: 10px;
  border-radius: 5px;
}
.addBtn{
position: absolute;
left: 970px;
top: 34px;
}
button:hover {
  background-color: #218838;
}
ul {
  position: absolute;
  top: 190px;
  left: 465px;
  list-style-type: none;
  padding: 1rem;
  width: 500px
}
li {
  padding: 10px;
  margin-top: 5px;
  border-bottom: 1px solid #ffff;
  border-radius: 5px;
  background-color: rgb(60, 67, 99);
  color: #ffffff;
  font-weight: bold;
}

span {
  float: right;
  text-align: center;
  color: rgb(19, 27, 95);
  font-weight: bold;
  font-size: 20px;
  background-color: #f2f2f5;;
  border-radius: 2px;
  width: 20px;
  cursor: pointer;
  height: 20px;
  width: 20px
}

span:hover {
  background-color: #dba237;
  transform: scale(1.1); /* increases size by 10% */
}

.strikethrough {
  text-decoration: line-through red 2px;
  
} 
.cursor-pointer {
  cursor: pointer;
}
.priority1 {
  font-weight: bold;
  color: rgb(65, 138, 187);
  background-color: rgb(202, 234, 250);
}
</style>


<!--THE END, Thanks for reading-->
