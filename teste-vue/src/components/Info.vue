<template>
    <div>
        <p v-if="estaTrabalhando">Estou trabalhando no momento</p>
        <p v-else>Não estou trabalhando, me chame mais tarde!</p>
        <p>Utilizo as seguinter tecnologias:</p>
        <ul>
            <li>HTML</li>
            <li>CSS</li>
            <li>JavaScript</li>
            <li>Vue.js</li>
        </ul>
        <p>email: <input type="email"></p>
    </div>
</template>

<script>
    export default {
     name:'Info',
     data() {
        return {
            estaTrabalhando: false,
            mostrarEmail: true
        }
    }
}
</script>