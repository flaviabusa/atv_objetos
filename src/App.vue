<script setup>
import { ref, computed } from 'vue'
import ListaChild from './components/ListaChild.vue'

let filtro = ref('')
let editar = ref(-1)
let tarefas = ref([
  { id: 1, desc: 'Estudar VueJS', status: 'pendente' },
  { id: 2, desc: 'Fazer todo-list', status: 'pendente' },
  { id: 3, desc: 'Deploy contador Vue', status: 'concluida' }
])

/* filtrar tarefas */

let tarefasFiltradas = computed(() => {
  if (filtro.value.trim().length > 0) {
    return tarefas.value.filter(item => item.desc.includes(filtro.value));
  }
  else {
    return tarefas.value;
  }
})

/* adicionar tarefa */

const novaTarefa = ref('')

function addTarefa() {
  if (editar.value === -1){
    tarefas.value.push(
    {
      id: Math.max(...tarefas.value.map(item => item.id)) +1,
      desc: novaTarefa.value,
      status: 'pendente'
    }
  )
  novaTarefa.value = '';
  }
  else{
    tarefas.value[editar.value].desc = novaTarefa.value;
    editar.value = -1;
  }
  
}

let pendentes = computed(() => {
  return tarefas.value.filter(item => item.status.includes('pendente')).length;
})
let concluidas = computed(() => {
  return tarefas.value.filter(item => item.status.includes('concluida')).length;
})

/* marcar tarefa como concluída */

function marcarConcluida(id) {
  const posicao = tarefas.value.findIndex(item => item.id === id);
  
  if (tarefas.value[posicao].status === 'concluida'){
    tarefas.value[posicao].status = 'pendente'
  }
  else {
    tarefas.value[posicao].status = 'concluida'
  }
}

/* deletar tarefa */

function deletarTarefa(id){
  const posicao = tarefas.value.findIndex(item => item.id === id);
  tarefas.value.splice(posicao, 1);
}

/* editar tarefa */

function editarTarefa(id){
  const posicao = tarefas.value.findIndex(item => item.id === id);
  editar.value  = posicao;
  novaTarefa.value = tarefas.value[posicao].desc;
}


</script>

<template>
  <div class="container">
    <ul>
      <h1>Lista de tarefas</h1>
      <p>Insira uma nova tarefa:
        <input type="text" v-model="novaTarefa" @keyup.enter="addTarefa"
          @input="novaTarefa.length < 5 ? aviso = true : aviso = false">
        <button @click="addTarefa">Add</button>
      </p>
      <ListaChild v-for="tarefa in tarefas" :desc="tarefa.desc" :status="tarefa.status">

      </ListaChild>
      <li v-for="item in tarefasFiltradas" :key="item.id" >
        
        <span @click="marcarConcluida(item.id)"
        :class="{ concluida: item.status === 'concluida' }">
          {{ item.desc }}
        </span>
        <button @click="deletarTarefa(item.id)" >Deletar</button>
        <button @click="editarTarefa(item.id)" >Editar</button>
      </li>
    </ul>
    <p class="filtrar">
      Filtrar Tarefa:<input type="text" v-model="filtro">
    </p>
    <button v-on:click="tarefas.sort((a, b) => a.desc.localeCompare(b.desc, 'pt-BR'))" >Ordenar</button>
    <div class="contagem">
      <p>Pendentes: {{ pendentes }}</p>
      <p>Concluidas: {{ concluidas }}</p>
    </div>
  </div>
</template>

<style scoped>
.concluida {
  text-decoration: line-through;
}
div.container{
  background-color: rgb(243, 214, 219);
  padding: 30px;
  border-radius: 20px;
}
div.container ul h1{
  font-size: 2rem;
  color: rgb(233, 147, 161);
  font-weight: bolder;
  text-align: center;
  padding-bottom: 30px;
}

div.container p.filtrar{
  text-align: center;
  padding-top: 20px;
}
</style>
