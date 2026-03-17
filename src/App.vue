<script setup>
  import { ref, computed } from 'vue'

  let filtro = ref('')
  let tarefas = ref([
    {id: 1, desc: 'Estudar VueJS', status: 'pendente'},
    {id: 2, desc: 'Fazer todo-list', status: 'pendente'},
    {id: 1, desc: 'Deploy contador Vue', status: 'concluida'}
  ])

  
  let tarefasFiltradas = computed(() => {
    if(filtro.value.trim().length > 0){
      return tarefas.value.filter(item => item.desc.includes(filtro.value));
    }
    else{
      return tarefas.value;
    }
  })

  const novaTarefa = ref('')

  function addTarefa(){
    tarefas.value.push(
      {
        id: Math.max(...tarefas.value.map(item => item.id)),
        desc: novaTarefa.value,
        status: 'pendente'
      }
    )
    novaTarefa.value = '';
  }

  function marcarConcluida(id){
    const posicao = tarefas.value.findIndex(item => item.id === id);
    tarefas.value[posicao].status = 'concluida'
  }
</script>

<template>
  <div class="container">
    <ul>
      <h1>Lista de tarefas</h1>
      <p>Insira uma nova tarefa: 
        <input type="text" v-model="novaTarefa" @keyup.enter="addTarefa" @input="novaTarefa.length < 5 ? aviso = true : aviso = false"> 
        <button @click="addTarefa">Add</button>
      </p>
      <li v-for="item in tarefasFiltradas" :key="item.id" @click="marcarConcluida(item.id)" :class="{ concluida: item.status === 'concluida'}">
        {{ item.desc }}
      </li>
      
    </ul>
    <input type="text" v-model="filtro">
  </div>
</template>

<style scoped>
  .concluida{
    text-decoration: line-through;
  }
</style>
