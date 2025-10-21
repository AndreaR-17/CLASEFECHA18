<script setup> 
import { ref, onMounted, watch, computed } from 'vue' 
const nuevaTarea = ref('') 
const tareas = ref([]) 
const filtro = ref('all') 
onMounted(() => { 
const stored = localStorage.getItem('tareas') 
if (stored) { 
tareas.value = JSON.parse(stored) 
} else { 
tareas.value = [ 
{ id: 1, texto: 'Aprender Vue.js', completed: false }, 
{ id: 2, texto: 'Construir una app', completed: false }, 
{ id: 3, texto: 'Desplegar con Nginx', completed: false } 
] 
} 
}) 
watch(tareas, (newTareas) => { 
localStorage.setItem('tareas', JSON.stringify(newTareas)) 
}, { deep: true }) 
const filteredTareas = computed(() => { 
if (filtro.value === 'pending') return tareas.value.filter(t => !t.completed) 
if (filtro.value === 'completed') return tareas.value.filter(t => t.completed) 
return tareas.value 
}) 
const pendientes = computed(() => tareas.value.filter(t => !t.completed).length) 
function agregarTarea() { 
if (nuevaTarea.value.trim() === '') return 
tareas.value.push({ id: Date.now(), texto: nuevaTarea.value, completed: false }) 
nuevaTarea.value = '' 
} 
function eliminarTarea(id) { 
tareas.value = tareas.value.filter(tarea => tarea.id !== id) 
} 
</script>

<template> 
<div class="app-container">
<h1>Mi Lista de Tareas</h1> 
<p class="pending-count">Tareas pendientes: {{ pendientes }}</p> 
<div class="filter-container"> 
<label>Filtrar: </label> 
<select v-model="filtro" class="filter-select"> 
<option value="all">Todas</option> 
<option value="pending">Pendientes</option> 
<option value="completed">Completadas</option> 
</select> 
</div> 
<div class="add-task"> 
<input v-model="nuevaTarea" @keyup.enter="agregarTarea" 
placeholder="Añadir nueva tarea" class="task-input"> 
<button @click="agregarTarea" class="add-btn">Agregar</button> 
</div> 
<ul class="task-list"> 
<li v-for="tarea in filteredTareas" :key="tarea.id" :class="{ completed: tarea.completed }" class="task-item"> 
<input type="checkbox" v-model="tarea.completed" class="task-checkbox"> 
<span class="task-text">{{ tarea.texto }}</span> 
<button @click="eliminarTarea(tarea.id)" class="delete-btn">Eliminar</button> 
</li> 
</ul> 
</div>
</template>

<style scoped> 
.app-container {
max-width: 600px;
margin: 0 auto;
padding: 20px;
background-color: #f9f9f9;
border-radius: 10px;
box-shadow: 0 0 10px rgba(0,0,0,0.1);
}
h1 {
color: #4a90e2;
text-align: center;
margin-bottom: 20px;
}
.pending-count {
font-weight: bold;
color: #e94b3c;
text-align: center;
margin-bottom: 15px;
}
.filter-container {
text-align: center;
margin-bottom: 15px;
}
.filter-select {
padding: 5px;
border-radius: 5px;
border: 1px solid #ccc;
}
.add-task {
display: flex;
justify-content: center;
margin-bottom: 20px;
}
.task-input {
padding: 8px;
border: 1px solid #ccc;
border-radius: 5px;
margin-right: 10px;
flex: 1;
}
.add-btn {
padding: 8px 15px;
background-color: #5cb85c;
color: white;
border: none;
border-radius: 5px;
cursor: pointer;
}
.add-btn:hover {
background-color: #4cae4c;
}
.task-list {
list-style: none;
padding: 0;
}
.task-item {
display: flex;
align-items: center;
padding: 10px;
background-color: white;
border: 1px solid #ddd;
border-radius: 5px;
margin-bottom: 10px;
}
.task-checkbox {
margin-right: 10px;
}
.task-text {
flex: 1;
}
.completed .task-text {
text-decoration: line-through;
color: gray;
}
.delete-btn {
padding: 5px 10px;
background-color: #d9534f;
color: white;
border: none;
border-radius: 5px;
cursor: pointer;
}
.delete-btn:hover {
background-color: #c9302c;
}
</style>