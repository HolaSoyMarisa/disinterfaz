<!--  DashboardView.vue
  Vista principal del dashboard con tabs, tarjetas de profesores y modal para notas 
-->


<template>
  <div>
    <HeaderBase>
      <!-- Íconos arriba -->
      <template #top-right>
        <IconAtomo name="icon_user" :size="40" />
        <IconAtomo name="icon_message" :size="40" />
      </template>

      <!-- Tabs -->
      <template #menu>
        <div class="tabs">
          <span
            :class="{ active: tabActiva === 'horario' }"
            @click="tabActiva = 'horario'"
          >
            Horario
          </span>

          <span
            :class="{ active: tabActiva === 'historial' }"
            @click="tabActiva = 'historial'"
          >
            Historial
          </span>
        </div>
      </template>
    </HeaderBase>

    <div class="contenido">

      <div v-if="tabActiva === 'historial'">
        <TextoAtomo size="28" weight="bold"></TextoAtomo>

        <SearchBar />

        <!-- TARJETAS IMPORTANTE  -->
        <TeacherCard
          v-for="(item, index) in profesores"
          :key="index"
          :titulo="item.titulo"
          :profesor="item.profesor"
          :hora="item.hora"
          :fecha="item.fecha"
          :notas="item.notas"
          :evaluacion="item.evaluacion"
          :enabled="item.enabled"
          @open-details="abrirModal(index)"
        />
      </div>
    </div>

    <!-- MODAL (solo si está enabled el icono) -->
    <ModalNota
      v-if="modalAbierto"
      :modelo="notaTemporal"
      @cerrar="cerrarModal"
      @guardar="guardarNota"
    />
  </div>
</template>

<script>
/* Importación de componentes a usar*/
import HeaderBase from "@/components/layout/HeaderBase.vue";
import SearchBar from "@/components/molecules/SeachBar.vue";
import TeacherCard from "@/components/organism/TeacherCard.vue";
import ModalNota from "@/components/molecules/ModalNota.vue";
import IconAtomo from "@/components/atoms/IconAtomo.vue";
import TextoAtomo from "@/components/atoms/TextoAtomo.vue";

export default {
  name: "DashboardView",

  components: {
    HeaderBase,
    SearchBar,
    TeacherCard,
    ModalNota,
    IconAtomo,
    TextoAtomo
  },
  //uso de options API 
  data() {
    return {
      tabActiva: "historial",

      profesores: [
        {
          titulo: "Aplicaciones Web Escalables",
          profesor: "Francisco Javier Gómez Vázquez",
          hora: "10:30 AM",
          fecha: "16/11/2025",
          notas: "Sin notas.",
          evaluacion: "Muy buen profesor.",
          enabled: true
        },
        {
          titulo: "Bases de Datos",
          profesor: "Marcela Ortiz Ramírez",
          hora: "10:30 AM",
          fecha: "16/11/2025",
          notas: "Ejercicios de normalización.",
          evaluacion: "Muy buen profesor.",
          enabled: false
        },
        {
          titulo: "Complejidad y Algoritmos",
          profesor: "Francisco Javier Torres",
          hora: "10:30 PM",
          fecha: "16/11/2025",
          notas: "Sin notas.",
          evaluacion: "Muy Buen profesor.",
          enabled: true
        }

      ],

      modalAbierto: false,
      indiceSeleccionado: null,
      notaTemporal: ""
    };
  },

  methods: {
    abrirModal(index) {
      this.indiceSeleccionado = index;
      this.notaTemporal = this.profesores[index].notas;
      this.modalAbierto = true;
    },

    cerrarModal() {
      this.modalAbierto = false;
    },

    guardarNota(nuevaNota) {
      const i = this.indiceSeleccionado;

      // Guardar nueva nota
      this.profesores[i].notas = nuevaNota;

      // Deshabilitar el icono
      this.profesores[i].enabled = false;

      this.modalAbierto = false;
    }
  }
};
</script>

<style scoped>
/* Estilos scoped para  componente */

.icon {
  height: 40px;
  cursor: pointer;
}

.tabs {
  display: flex;
  gap: clamp(30px, 10vw, 120px);
  font-size: clamp(16px, 4vw, 26px);
  font-weight: bold;
  color: white;
}

.tabs span {
  cursor: pointer;
}

.tabs .active {
  border-bottom: 4px solid white;
  padding-bottom: 4px;
}

.contenido {
  padding: 40px;
  padding: clamp(16px, 4vw, 40px);
}
</style>
