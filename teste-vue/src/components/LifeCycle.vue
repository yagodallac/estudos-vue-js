<template>
    <div>
        Meu nome é: {{ nome }}
    </div>
</template>

<script>
export default {
    name: 'LifeCycle',
    data() {
        return {
            nome: 'Yago' 
        }
    },
    created() {
        setTimeout(() => {
            this.nome = 'Pereira'
        }, 1000);
    },
    mounted() {
      setTimeout(() => {
            this.nome = 'Dalla Costa'
        }, 2000);
    }
}
</script>