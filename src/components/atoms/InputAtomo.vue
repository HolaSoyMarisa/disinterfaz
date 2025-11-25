<!-- InputAtomo.vue 
  Componente de entrada reutilizable con estados y estilos responsivos
 -->

<template>
  <div class="input-wrapper">
    
    <!-- Label opcional -->
    <label v-if="label" class="input-label">
      {{ label }}
    </label>

    <input
      :type="type"
      :placeholder="placeholder"
      :disabled="disabled"
      :class="[
        'input-base',
        estadoClass,
        disabled ? 'input-disabled' : ''
      ]"
      v-model="valorLocal"
      @input="$emit('update:modelValue', valorLocal)"
      @focus="enFoco = true"
      @blur="enFoco = false"
    />

  </div>
</template>

<script>
export default {
  name: "InputAtomo",

  props: {
    label: { type: String, default: "" },
    modelValue: { type: String, default: "" },
    placeholder: { type: String, default: "" },
    error: { type: String, default: "" },
    type: { type: String, default: "text" },
    disabled: { type: Boolean, default: false }
  },

  data() {
    return {
      valorLocal: this.modelValue,
      enFoco: false
    };
  },

  computed: {
    estadoClass() {
      if (this.disabled) return "input-disabled";
      if (this.error) return "input-error-border";
      if (this.enFoco) return "input-focus";
      return "input-default";
    }
  }
};
</script>

<style scoped>

.input-wrapper {
  display: flex;
  flex-direction: column;
  width: 100%;
  box-sizing: border-box;
}


.input-label {
  font-size: clamp(16px, 3vw, 24px);
  font-weight: 400;
  margin-bottom: 4px;
  color: #1a1a1a;
}


.input-base {
  width: 100%;
  box-sizing: border-box;
  font-size: clamp(14px, 3.5vw, 22px);
  padding: clamp(8px, 2vw, 14px) clamp(10px, 3vw, 14px);
  border-radius: clamp(6px, 1.5vw, 8px);
  outline: none;
  transition: all 0.2s ease;
  font-family: inherit;
}


.input-default {
  border: 2px solid #cccccc;
}

.input-focus {
  border: 2px solid #0a2e63;
  box-shadow: 0 0 3px rgba(0, 40, 100, 0.4);
}

.input-error-border {
  border: 2px solid #c62828 !important;
}

.input-disabled {
  background: #e9e9e9;
  border: 2px solid #cccccc;
  color: #777;
  cursor: not-allowed;
}

</style>
