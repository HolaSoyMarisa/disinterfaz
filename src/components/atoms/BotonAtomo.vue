<!--BotonAtomo.vue
  Componente de botón reutilizable con tamaños y estados responsivos
-->

<template>
  <button
    :class="[
      'boton-base',
      `size-${size}`,
      estado === 'selected' ? 'selected' : '',
      estado === 'hover' ? 'hover' : '',
      disabled ? 'disabled' : ''
    ]"
    :disabled="disabled"
  >
    {{ label }}
  </button>
</template>

<script>
export default {
  name: "BotonAtomo",

  props: {
    label: { type: String, required: true },

    size: {
      type: String,
      default: "20",
      validator: val => ["16", "20", "22", "24"].includes(val)
    },

    estado: {
      type: String,
      default: "default",
      validator: val => ["default", "hover", "selected"].includes(val)
    },

    disabled: { type: Boolean, default: false }
  }
};
</script>

<style scoped>
.boton-base {
  font-family: 'Roboto', sans-serif;
  border-radius: clamp(10px, 3vw, 16px);
  border: 1px solid #0a2e63;
  background-color: #0a2e63;
  color: white;
  cursor: pointer;
  transition: 0.2s;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: clamp(90px, 25vw, 180px);
}

/* RESPONSIVE TEXT-SIZES */
.size-16 {
  font-size: clamp(12px, 2.5vw, 16px);
  padding: clamp(4px, 1vw, 6px) clamp(10px, 3vw, 16px);
}

.size-20 {
  font-size: clamp(14px, 2.8vw, 20px);
  padding: clamp(6px, 1.3vw, 8px) clamp(14px, 3.5vw, 20px);
}

.size-22 {
  font-size: clamp(15px, 3vw, 22px);
  padding: clamp(8px, 1.5vw, 10px) clamp(16px, 4vw, 24px);
}

.size-24 {
  font-size: clamp(16px, 3.5vw, 24px);
  padding: clamp(10px, 2vw, 12px) clamp(18px, 4.5vw, 26px);
}

/* HOVER */
.boton-base:hover:not(.disabled) {
  background-color: #144c9c;
}

/* SELECTED */
.selected {
  background-color: #144c9c;
  border-color: #144c9c;
}

/* DISABLED */
.disabled {
  background-color: #BFC8D9;
  border-color: #BFC8D9;
  cursor: not-allowed;
}
</style>
