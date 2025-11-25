
<!-- IconAtomo.vue 
  Componente de ícono reutilizable con tamaños responsivos y opción de botón
 -->

<template>
  <img
    :src="iconPath"
    :alt="name"
    class="icon-atomo"
    :class="{ clickable: isButton }"
    :style="iconStyles"
    @click="handleClick"
  />
</template>

<script>
export default {
  name: "IconAtomo",

  props: {
    name: { type: String, required: true },

    /* Tamaño base → convertido a diseño responsivo */
    size: {
      type: Number,
      default: 32
    },

    isButton: {
      type: Boolean,
      default: false
    }
  },

  computed: {
    /*  RUTA DE ÍCONO   */
    iconPath() {
      try {
        return require(`@/assets/${this.name}.png`);
      } catch (e) {
        console.error("❌ Icono no encontrado:", this.name);
        return "";
      }
    },

    /*  ESTILOS RESPONSIVOS   */
    iconStyles() {
      return {
        width: `clamp(${this.size * 0.6}px, ${this.size * 0.2}vw, ${this.size}px)`,
        height: `clamp(${this.size * 0.6}px, ${this.size * 0.2}vw, ${this.size}px)`
      };
    }
  },

  methods: {
    handleClick() {
      if (this.isButton) this.$emit("click");
    }
  }
};
</script>

<style scoped>
.icon-atomo {
  object-fit: contain;
  user-select: none;
  transition: transform 0.12s ease;
}

.clickable {
  cursor: pointer;
}

.clickable:hover {
  transform: scale(1.09);
}
</style>
