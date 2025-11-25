
<!-- ModalNota.vue 
  Componente de modal para agregar o editar una nota con contador de palabras
 -->


<template>
  <div class="overlay" @click.self="cerrar">
    <div class="modal">

      <!-- Título -->
      <TextoAtomo size="28" weight="bold" class="titulo">
        Evalúa a tu profesor
      </TextoAtomo>

      <!-- Caja de texto -->
      <textarea
        class="textarea"
        v-model="texto"
        @input="contarPalabras"
      ></textarea>

      <!-- Contador -->
      <p class="contador">{{ palabras }}/30 palabras</p>

      <!-- Botones -->
      <div class="acciones">

        <!-- BOTÓN CANCELAR (blanco con borde azul) -->
        <BotonAtomo
          label="Cancelar"
          size="20"
          estado="default"
          class="btn-cancelar"
          @click="cerrar"
        />

        <!-- BOTÓN ACEPTAR (azul principal) -->
        <BotonAtomo
          label="Aceptar"
          size="20"
          :disabled="palabras > 30"
          estado="selected"
          class="btn-aceptar"
          @click="guardar"
        />

      </div>

    </div>
  </div>
</template>

<script>
import BotonAtomo from "@/components/atoms/BotonAtomo.vue";
import TextoAtomo from "@/components/atoms/TextoAtomo.vue";

export default {
  name: "ModalNota",

  components: { BotonAtomo, TextoAtomo },

  props: {
    modelo: {
      type: String,
      default: ""
    }
  },

  data() {
    return {
      texto: this.modelo,
      palabras: 0
    };
  },

  mounted() {
    this.contarPalabras();
  },

  methods: {
    contarPalabras() {
      this.palabras =
        this.texto.trim() === ""
          ? 0
          : this.texto.trim().split(/\s+/).length;
    },

    cerrar() {
      this.$emit("cerrar");
    },

    guardar() {
      this.$emit("guardar", this.texto);
    }
  }
};
</script>

<style scoped>
/* Fondo oscuro */
.overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.45);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 200;
}

/* MODAL PRINCIPAL */
.modal {
  width: min(650px, 90vw);
  background: white;
  border-radius: 25px;
  padding: clamp(20px, 5vw, 35px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.25);
}

/* TÍTULO */
.titulo {
  text-align: center;
  margin-bottom: 35px; /* Más separación */
}

/* TEXTAREA */
.textarea {
  width: 100%;
  height: clamp(120px, 25vh, 200px);
  border: 2px solid #144b7f;
  border-radius: 12px;
  font-size: clamp(15px, 2.5vw, 18px);
  padding: 14px;
  resize: none;
}
/* CONTADOR */
.contador {
  text-align: right;
  font-size: clamp(12px, 2.2vw, 16px);
  color: #555;
  margin-bottom: 25px;
}

/* BOTONES */
.acciones {
  display: flex;
  justify-content: flex-end; /* 📌 Los manda a la derecha */
  gap: 20px;
  margin-top: 20px;
}

/* Botón cancelar */
.btn-cancelar {
  background-color: white !important;
  color: #0a2e63 !important;
  border: 2px solid #0a2e63 !important;
  min-width: 160px;
}

/* Botón aceptar */
.btn-aceptar {
  min-width: 160px;
}

</style>
