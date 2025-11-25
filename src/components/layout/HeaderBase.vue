<!-- HeaderBase.vue 
  Componente de encabezado base con logo y slots para menú e íconos 
-->

<template>
  <header class="header-container">

    <!-- Sección superior azul fuerte -->
    <div class="header-top">
      <img
        src="@/assets/header_uaslp_fi.png"
        alt="Logo UASLP"
        class="logo"
      />

      <!-- Slot para iconos -->
      <div class="top-right">
        <slot name="top-right"></slot>
      </div>
    </div>

    <!-- Sección inferior azul claro -->
    <div class="header-bottom">
      <slot name="menu"></slot>
    </div>

  </header>
</template>

<script>
export default {
  name: "HeaderBase"
}
</script>

<style scoped>
.header-container {
  width: 100%;
  display: flex;
  flex-direction: column;
}

/* PARTE SUPERIOR MAS LOS ICONOS */
.header-top {
  background-color: #082b54;
  padding: clamp(10px, 3vw, 20px);
  display: flex;
  align-items: center;
  justify-content: space-between;
}

/* LOGO RESPONSIVO */
.logo {
  height: clamp(60px, 15vw, 120px);
  width: auto;
}

/* Íconos a la derecha */
.top-right {
  display: flex;
  gap: clamp(10px, 3vw, 20px);
  align-items: center;
}

/* PARTE INFERIOR*/
.header-bottom {
  background-color: #144b7f;
  height: clamp(40px, 5vw, 50px);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0 clamp(10px, 4vw, 20px);
}
</style>
