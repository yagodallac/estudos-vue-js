<template>
  <div>
    <h1>Olá, mundo!</h1>
    <Lifecycle />
    <Pessoa />
  </div>
</template>

<script>
  import Lifecycle from './components/LifeCycle.vue'
  import Pessoa from './components/Pessoa.vue'
  
  export default {
    name: 'App',
    components: {
      Lifecycle,
      Pessoa
    },
    data() {
      return {
        nome: 'App'
      }
    }
  }
</script>

