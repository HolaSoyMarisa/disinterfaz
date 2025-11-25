<!-- TextoAtomo.vue 
  Componente de texto reutilizable con tamaño, peso y color configurables 
-->

<template>
  <p :class="[weightClass]" :style="styleObject">
    <slot />
  </p>
</template>

<script>
export default {
  name: "TextoAtomo",

  props: {
    size: {
      type: Number,
      default: 16, // Tamaño base del sistema tipográfico
    },
    weight: {
      type: String,
      default: "regular",
      validator: (v) => ["regular", "bold"].includes(v),
    },
    color: {
      type: String,
      default: "#000000",
    },
  },

  computed: {
    /* Bold o regular */
    weightClass() {
      return this.weight === "bold" ? "text-bold" : "text-regular";
    },

    /* Estilos responsivos */
    styleObject() {
      return {
        color: this.color,

        /* Conversión responsiva */
        fontSize: `clamp(${this.size * 0.65}px, ${this.size * 0.22}vw, ${this.size}px)`
      };
    },
  },
};
</script>

<style scoped>
/* Estilos para peso de texto */
.text-regular {
  font-weight: 400;
}

.text-bold {
  font-weight: 700;
}
</style>
