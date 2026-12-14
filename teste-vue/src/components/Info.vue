<template>
    <div>
        <p v-if="estaTrabalhando">Estou trabalhando no momento</p>
        <p v-else>Não estou trabalhando, me chame mais tarde!</p>
        <p>Utilizo as seguintes tecnologias:</p>
        <ul>
            <li>HTML</li>
            <li>CSS</li>
            <li>JavaScript</li>
            <li>Vue.js</li>
        </ul>
        <p>email: <input type="email"></p>
        <p>Acesse meu site <a v-bind:href="meuLink" target="_blank">Clicando aqui!</a></p>
        <Picture />
    </div>
</template>

<script>
    export default {
     name:'Info',
     data() {
        return {
            estaTrabalhando: false,
            mostrarEmail: true,
            meuLink:'https://github.com/yagodallac?tab=repositories'
        }
    }
}
</script>