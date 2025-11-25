<!-- LoginView.vue 
Pantalla principal, vista de login del sistema (figma:"Login")
-->

<template>
  <div>
    <!--Encabezado principal-->
    <HeaderBase>
      <template #menu> <!--Menú se deja vacio-->
        <div style="color:white; font-weight:bold; margin:auto;"></div>
      </template>
    </HeaderBase>

    <!-- Contenedor principal que organiza el login y la imagen de agenda citas-->
    <div class="contenedor-principal">
      <LoginCard />

      <div class="imagen-wrapper">
        <img 
          :src="agendaCitas"
          alt="Imagen de agenda de citas"
          class="imagen-agenda"
        />
      </div>
    </div>
  </div>
</template>

<script>
/* Importación de componentes a usar*/
import HeaderBase from "@/components/layout/HeaderBase.vue";
import LoginCard from "@/components/organism/LoginCard.vue";
import agendaCitas from "@/assets/agenda_citas.png";

export default {
  name: "LoginView",
  components: { HeaderBase, LoginCard },
  /*como es imagen debe de importanrse asi*/
  data() {
    return {
      agendaCitas
    };
  }
};
</script>


<style scoped>
/* Estilos scoped para  componente */

.contenedor-principal {
  display: flex;
  justify-content: center;
  align-items: flex-start;
  gap: 60px;
  margin-top: 50px;
}

.imagen-agenda {
  width: 400px;
  height: auto;
  border-radius: 12px;
  box-shadow: 0 4px 8px rgba(0,0,0,0.1);
}

</style>
