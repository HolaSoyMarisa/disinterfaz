<!-- Componente SearchBar.vue 
  Barra de búsqueda con íconos y campo de entrada reutilizable 
-->

<template>
  <div class="search-bar">

    <!-- Ícono de búsqueda -->
    <IconAtomo
      name="icon_search"
      :size="20"
    />

    <!-- Input reutilizable -->
    <InputAtomo
      class="input-busqueda"
      :placeholder="placeholder"
      :error="''"
    />

    <!-- Ícono de filtro -->
    <IconAtomo
      name="icon_filter"
      :size="20"
    />

  </div>
</template>

<script>
/* Importación de componentes a usar*/
import InputAtomo from "@/components/atoms/InputAtomo.vue";
import IconAtomo from "@/components/atoms/IconAtomo.vue";

export default {
  name: "SearchBar",

  components: {
    InputAtomo,
    IconAtomo
  },

  props: {
    placeholder: {
      type: String,
      default: "Buscar..."
    }
  }
};
</script>

<style scoped>
/* Estilos scoped para  componente */

.search-bar {
  display: flex;
  align-items: center;
  width: 100%;
  border: 2px solid #bfbfbf;
  border-radius: 12px;
  background-color: white;

  /* Responsividad */
  padding: clamp(6px, 2vw, 12px);
  gap: clamp(8px, 2vw, 12px);
}

/* Input se expande */
.input-busqueda {
  flex: 1;
}

</style>
