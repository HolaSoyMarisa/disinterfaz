<!-- LoginHeaderBar.vue 
  Componente simple de barra de encabezado para la pantalla de login 
-->

<template>
  <div class="login-header-bar"></div>
</template>

<script>

export default {
  name: "LoginHeaderBar"
};
</script>

<style scoped>
/* Estilos scoped para componente */

.login-header-bar {
  background-color: #082b54;
  width: 100%;
  height: clamp(40px, 8vw, 60px); /* 🔥 Altura responsiva */
  border-radius: 12px 12px 0 0;
}
</style>
