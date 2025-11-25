<!-- LoginCard.vue 
  Componente de tarjeta de login con campos de usuario y contraseña
-->

<template>
  <div class="login-card">

    <!-- Barra azul superior -->
    <LoginHeaderBar />

    <!-- Contenido blanco -->
    <div class="card-body">

      <!-- Campos -->
      <LoginField
      
        label="Usuario"
        placeholder="A* + Clave única / RPE…"
      />

      <LoginField
        label="Contraseña"
        placeholder="Contraseña…"
        type="password"
      />

      <div class="boton-container">
        <BotonAtomo label="Entrar" size="20" @click="irAlDashboard"/>
      </div>

    </div>

  </div>
</template>

<script>
/* Importación de componentes a usar*/
import LoginHeaderBar from "@/components/molecules/LoginHeaderBar.vue";
import LoginField from "@/components/molecules/LoginField.vue";
import BotonAtomo from "@/components/atoms/BotonAtomo.vue";

export default {
  name: "LoginCard",

  components: {
    LoginHeaderBar,
    LoginField,
    BotonAtomo,
  },

  methods: {
    irAlDashboard() {
      this.$router.push("/dashboard");
    },
  },
};
</script>

<style scoped>
/* Estilos scoped para  componente */

.login-card {
  width: clamp(280px, 70vw, 380px); /* Clamp hace responsivo */
  border: 2px solid #082b54;
  border-radius: 12px;
  background-color: white;
  overflow: hidden;
}

/* Contenedor interno */
.card-body {
  display: flex;
  flex-direction: column;
  gap: clamp(12px, 3vw, 18px);
  padding: clamp(16px, 4vw, 24px);
}

/* Contenedor del botón */
.boton-container {
  display: flex;
  justify-content: center;
  margin-top: 10px;
}


</style>
