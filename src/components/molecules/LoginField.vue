
<!-- LoginField.vue 
  Componente que combina un label y un campo de entrada reutilizable 
-->

<template>
  <div class="login-field">

    <!-- LABEL -->
    <TextoAtomo
      :size="labelSize"
      weight="regular"
      class="label"
    >
      {{ label }}
    </TextoAtomo>

    <!-- INPUT -->
    <InputAtomo
      :placeholder="placeholder"
      v-model="inputValue"
      :type="type"
      :disabled="disabled"
    />

  </div>
</template>

<script>
import TextoAtomo from "@/components/atoms/TextoAtomo.vue";
import InputAtomo from "@/components/atoms/InputAtomo.vue";

export default {
  name: "LoginField",

  components: { TextoAtomo, InputAtomo },

  props: {
    label: String,
    placeholder: String,
    type: {
      type: String,
      default: "text"
    },
    disabled: {
      type: Boolean,
      default: false
    }
  },

  data() {
    return {
      inputValue: ""
    };
  },

  computed: {
    /** Tamaño del texto adaptado para móvil */
    labelSize() {
      return window.innerWidth < 600 ? 18 : 24;
    }
  }
};
</script>

<style scoped>
/* Estilos scoped para  componente */

.login-field {
  display: flex;
  flex-direction: column;
  width: 100%;
  gap: clamp(4px, 1.5vw, 8px); /* spacing adaptativo */
  padding: clamp(2px, 1vw, 6px) 0; /* espacio vertical */
}

.label {
  line-height: 1.2;
}
</style>
