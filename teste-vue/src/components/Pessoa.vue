<template>
    <div>
        <h2>Essa é a idade da pessoa: {{ idade }}</h2>
        <Info />
    </div>
</template> 

<script>
import Info from './Info'

    export default {
        name: 'Pessoa',
        components: {
            Info
        },
        data() {
            return {
                idade: '24' 
            }
        }
    }
</script>