<!-- TeacherCard.vue 
  Componente de tarjeta de profesor con detalles y estado interactivo 
-->

<template>
  <div class="card">

    <!-- TÍTULO -->
    <TextoAtomo size="32" weight="bold">
      {{ titulo }}
    </TextoAtomo>

    <!-- PROFESOR -->
    <TextoAtomo size="20" class="profesor">
      {{ profesor }}
    </TextoAtomo>

    <!-- HORA + FECHA -->
    <div class="fila">
      <TextoAtomo size="20" weight="bold">Hora:</TextoAtomo>
      <TextoAtomo size="20">{{ hora }}</TextoAtomo>

      <div class="separador"></div>

      <TextoAtomo size="20" weight="bold">Fecha:</TextoAtomo>
      <TextoAtomo size="20">{{ fecha }}</TextoAtomo>
    </div>

    <!-- NOTAS -->
    <div class="fila">
      <TextoAtomo size="20" weight="bold">Notas:</TextoAtomo>
      <TextoAtomo size="20">{{ notas }}</TextoAtomo>
    </div>

    <!-- EVALUACIÓN -->
    <div class="fila">
      <TextoAtomo size="20" weight="bold">Evaluación:</TextoAtomo>
      <TextoAtomo size="20">{{ evaluacion }}</TextoAtomo>
    </div>

    <!-- ICONO -->
    <IconAtomo
      :name="enabled ? 'icon_note_enabled' : 'icon_note_disabled'"
      :size="40"
      :isButton="enabled"
      class="icon-note"
      @click="emitirClick"
    />
  </div>
</template>

<script>
// Importación de componentes a usar
import IconAtomo from "@/components/atoms/IconAtomo.vue";
import TextoAtomo from "@/components/atoms/TextoAtomo.vue";

export default {
  name: "TeacherCard",

  components: { IconAtomo, TextoAtomo },

  props: {
    titulo: String,
    profesor: String,
    hora: String,
    fecha: String,
    notas: String,
    evaluacion: String,
    enabled: { type: Boolean, default: true }
  },

  methods: {
    emitirClick() {
      if (!this.enabled) return;
      this.$emit("open-details");
    }
  }
};
</script>

<style scoped>
/* Estilos scoped para TeacherCard.vue */
.card {
  border: 2px solid #cfcfcf;
  border-radius: 12px;
  margin-top: 25px;
  width: 100%;
  position: relative;
  padding: clamp(14px, 4vw, 20px);
  box-sizing: border-box;
}

/* Profesor */
.profesor {
  margin-top: -5px;
  margin-bottom: 15px;
}

/* Fila de datos */
.fila {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-wrap: wrap;
  margin: 6px 0;
}

.separador {
  width: 30px;
}

/* Icono */
.icon-note {
  position: absolute;
  right: clamp(10px, 4vw, 20px);
  top: 50%;
  transform: translateY(-50%); /* Centar verticalmente */
}

/* RESPONSIVIDAD MÓVIL */
@media (max-width: 600px) {

  .icon-note {
    right: 10px;
    top: 10px;
    transform: scale(0.85);
  }

  .fila {
    gap: 4px;
  }
}
</style>
