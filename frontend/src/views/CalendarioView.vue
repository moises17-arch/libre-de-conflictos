<script setup lang="ts">
/*
 * views/CalendarioView.vue — Vista de calendario mensual con FullCalendar
 *
 * Muestra todos los eventos del usuario en una cuadrícula de calendario mensual.
 * El usuario puede:
 *   - Ver eventos en su día correspondiente.
 *   - Hacer clic en un evento para ver su detalle en un panel lateral derecho.
 *   - Hacer clic en un día vacío para abrir un formulario de creación pre-rellenado
 *     con la fecha clicada en el mismo panel lateral.
 *
 * Dependencias externas:
 *   - @fullcalendar/vue3:          componente Vue de FullCalendar
 *   - @fullcalendar/daygrid:       plugin para la vista de mes (cuadrícula de días)
 *   - @fullcalendar/interaction:   plugin que habilita eventClick y dateClick
 *
 * Conexiones:
 *   → store/eventStore.ts       (lee events, llama a createEvent)
 *   → store/authStore.ts        (lee user.id para cargar eventos)
 *   → components/SkeletonCard.vue (placeholder mientras carga)
 */
import { ref, computed, onMounted } from 'vue';
import FullCalendar from '@fullcalendar/vue3';
import dayGridPlugin from '@fullcalendar/daygrid';
import interactionPlugin from '@fullcalendar/interaction';
import { useEventStore } from '../store/eventStore';
import { useAuthStore } from '../store/authStore';
import { useToastStore } from '../store/toastStore';
import type { EventModel } from '../types/event';
import SkeletonCard from '../components/SkeletonCard.vue';

const eventStore = useEventStore();
const authStore = useAuthStore();
const toastStore = useToastStore();

// Evento seleccionado al hacer clic en el calendario; null si ninguno está seleccionado
const selectedEvent = ref<EventModel | null>(null);

// Controla la visibilidad del panel lateral de detalle de evento
const showPanel = ref(false);

// Fecha del día clicado (formato YYYY-MM-DD), usado como título del formulario de nuevo evento
const newEventDate = ref('');
// Controla la visibilidad del formulario de creación en el panel lateral
const showNewForm = ref(false);
const newTitle = ref('');
const newDescription = ref('');
const newStartTime = ref('');
const newEndTime = ref('');
const newTimezone = ref('America/Bogota');
// Feedback del formulario de creación dentro del panel lateral
const createFeedback = ref('');
const createIsError = ref(false);

/*
 * calendarEvents — Transforma los eventos del store al formato que espera FullCalendar.
 *
 * El store guarda eventos como EventModel (con startTime, endTime, etc.).
 * FullCalendar espera objetos con la forma: { id, title, start, end, extendedProps }.
 * extendedProps permite guardar el objeto EventModel completo para recuperarlo
 * en el handler eventClick (info.event.extendedProps.event).
 */
const calendarEvents = computed(() =>
  eventStore.events.map(ev => ({
    id: String(ev.id),
    title: ev.title,
    // Compatibilidad entre camelCase (frontend) y snake_case (backend)
    start: ev.startTime || (ev as any).start_time,
    end: ev.endTime || (ev as any).end_time,
    extendedProps: { event: ev }, // Guardamos el objeto completo para accederlo en eventClick
  }))
);

/*
 * calendarOptions — Objeto de configuración completo de FullCalendar.
 *
 * Es un computed para que se recalcule cuando cambia calendarEvents
 * y el calendario se actualice reactivamente al crear/editar/eliminar eventos.
 *
 * Plugins:
 *   - dayGridPlugin:     habilita la vista 'dayGridMonth' (cuadrícula de mes)
 *   - interactionPlugin: habilita eventClick y dateClick (sin él, los clics no funcionan)
 *
 * Locale: 'es' muestra los nombres de días y meses en español.
 *
 * Handlers:
 *   - eventClick: se dispara al hacer clic en un evento del calendario.
 *                 Extrae el EventModel de extendedProps y lo muestra en el panel lateral.
 *   - dateClick:  se dispara al hacer clic en un día vacío del calendario.
 *                 Pre-rellena el formulario con la fecha clicada (hora de inicio 09:00, fin 10:00)
 *                 y muestra el panel de creación.
 */
const calendarOptions = computed(() => ({
  plugins: [dayGridPlugin, interactionPlugin],
  locale: 'es',              // Interfaz del calendario en español
  initialView: 'dayGridMonth', // Vista inicial: cuadrícula mensual
  headerToolbar: {
    left: 'prev,next today',
    center: 'title',
    right: '',
  },
  events: calendarEvents.value,

  // Muestra el detalle del evento clicado en el panel lateral derecho
  eventClick: (info: any) => {
    selectedEvent.value = info.event.extendedProps.event as EventModel;
    showPanel.value = true;
    showNewForm.value = false; // Cierra el formulario de nuevo evento si estaba abierto
  },

  // Abre el formulario de nuevo evento pre-rellenado con la fecha del día clicado
  dateClick: (info: any) => {
    newEventDate.value = info.dateStr;
    // Pre-rellena con horario por defecto (09:00 - 10:00) como punto de partida
    newStartTime.value = `${info.dateStr}T09:00`;
    newEndTime.value = `${info.dateStr}T10:00`;
    newTitle.value = '';
    newDescription.value = '';
    createFeedback.value = '';
    showNewForm.value = true;
    showPanel.value = false;    // Cierra el panel de detalle si estaba abierto
    selectedEvent.value = null;
  },
}));

/** Cierra el panel lateral de detalle de evento. */
function closePanel() {
  showPanel.value = false;
  selectedEvent.value = null;
}

/** Cierra el panel lateral del formulario de nuevo evento. */
function closeNewForm() {
  showNewForm.value = false;
}

/**
 * Envía el formulario de creación de evento desde el calendario.
 *
 * Flujo:
 *   1. Llama a eventStore.createEvent() con los datos del formulario lateral.
 *   2. Muestra feedback dentro del panel (éxito o error).
 *   3. Si tuvo éxito, cierra el panel lateral (el nuevo evento aparecerá en el calendario
 *      automáticamente porque calendarEvents es un computed que depende de eventStore.events).
 */
async function handleCreateEvent() {
  createFeedback.value = '';
  const result = await eventStore.createEvent({
    title: newTitle.value,
    description: newDescription.value,
    startTime: newStartTime.value,
    endTime: newEndTime.value,
    timezone: newTimezone.value,
  });
  createIsError.value = !result.success;
  createFeedback.value = result.message;
  if (result.success) {
    // El evento ya fue agregado al store por createEvent(); el computed lo refleja automáticamente
    showNewForm.value = false;
  }
}

/**
 * Formatea una fecha ISO a formato legible corto en español.
 * @param iso - Fecha ISO 8601 (puede ser undefined)
 * @returns   - Cadena formateada o '—' si iso es falsy
 */
function formatDate(iso: string | undefined) {
  if (!iso) return '—';
  return new Date(iso).toLocaleString('es', { dateStyle: 'medium', timeStyle: 'short' });
}

/**
 * Dispara la descarga del archivo .ics con todos los eventos del usuario.
 */
async function handleExport() {
  const result = await eventStore.exportIcs();
  if (!result.success) {
    toastStore.toastError('Error al exportar el calendario');
  }
}

/*
 * onMounted: rehidrata el store y carga los eventos del usuario.
 * initAuth() se llama aquí como medida de seguridad para el caso en que
 * el usuario navegue directamente a /calendario tras una recarga.
 */
onMounted(() => {
  authStore.initAuth();
  if (authStore.user) {
    eventStore.fetchEvents(authStore.user.id);
  }
});
</script>

<template>
  <div class="calendario-page">
    <div class="page-header" style="display:flex; flex-wrap:wrap; align-items:flex-start; justify-content:space-between; gap:0.75rem;">
      <div>
        <h1 class="page-title">Calendario</h1>
        <p class="page-subtitle">Visualiza y gestiona tus eventos en el calendario mensual.</p>
      </div>
      <button class="export-btn" @click="handleExport">
        📅 Exportar .ics
      </button>
    </div>

    <div class="calendario-layout">
      <!-- Componente principal del calendario -->
      <div class="calendar-card">
        <!-- Skeleton mientras los eventos se están cargando desde el backend -->
        <template v-if="eventStore.loading">
          <SkeletonCard :lines="5" :showTitle="true" />
        </template>
        <template v-else>
          <!-- FullCalendar recibe toda su configuración en un solo objeto options -->
          <FullCalendar :options="calendarOptions" />
        </template>
      </div>

      <!-- Panel lateral de detalle: aparece al hacer clic en un evento del calendario -->
      <div v-if="showPanel && selectedEvent" class="side-panel">
        <div class="panel-header">
          <h3 class="panel-title">Detalle del evento</h3>
          <button class="close-btn" @click="closePanel">✕</button>
        </div>
        <div class="panel-body">
          <p class="detail-title">{{ selectedEvent.title }}</p>
          <p class="detail-row">
            <span class="detail-label">Inicio:</span>
            <span>{{ formatDate(selectedEvent.startTime || (selectedEvent as any).start_time) }}</span>
          </p>
          <p class="detail-row">
            <span class="detail-label">Fin:</span>
            <span>{{ formatDate(selectedEvent.endTime || (selectedEvent as any).end_time) }}</span>
          </p>
          <p v-if="selectedEvent.description" class="detail-desc">
            {{ selectedEvent.description }}
          </p>
        </div>
      </div>

      <!-- Panel lateral de creación: aparece al hacer clic en un día vacío del calendario -->
      <div v-if="showNewForm" class="side-panel">
        <div class="panel-header">
          <!-- El título muestra la fecha del día clicado para contexto -->
          <h3 class="panel-title">Nuevo Evento — {{ newEventDate }}</h3>
          <button class="close-btn" @click="closeNewForm">✕</button>
        </div>
        <div class="panel-body">
          <form @submit.prevent="handleCreateEvent">
            <div class="form-group">
              <label>Título</label>
              <input v-model="newTitle" type="text" required placeholder="Nombre del evento" />
            </div>
            <div class="form-group">
              <label>Descripción</label>
              <textarea v-model="newDescription" rows="2" placeholder="Descripción opcional"></textarea>
            </div>
            <div class="form-group">
              <label>Inicio</label>
              <!-- Pre-rellenado por dateClick con la hora por defecto 09:00 -->
              <input v-model="newStartTime" type="datetime-local" required />
            </div>
            <div class="form-group">
              <label>Fin</label>
              <input v-model="newEndTime" type="datetime-local" required />
            </div>
            <button type="submit" class="submit-btn">Guardar Evento</button>
            <!-- Feedback de creación dentro del panel lateral -->
            <div
              v-if="createFeedback"
              class="feedback-message"
              :class="createIsError ? 'feedback-error' : 'feedback-success'"
            >
              <span>{{ createIsError ? '❌' : '✅' }}</span>
              <span>{{ createFeedback }}</span>
            </div>
          </form>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.calendario-page {
  max-width: 1200px;
  margin: 0 auto;
}

.page-header {
  margin-bottom: 1.5rem;
}

.page-title {
  font-size: 1.5rem;
  font-weight: 700;
  color: #111827;
  margin-bottom: 0.25rem;
}

.page-subtitle {
  color: #6b7280;
  font-size: 0.9rem;
}

.calendario-layout {
  display: grid;
  grid-template-columns: 1fr 320px;
  gap: 1.5rem;
  align-items: start;
}

@media (max-width: 900px) {
  .calendario-layout {
    grid-template-columns: 1fr;
  }
}

.calendar-card {
  background: white;
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  padding: 1.5rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.06);
  min-height: 500px;
}

.side-panel {
  background: white;
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.06);
  overflow: hidden;
}

.panel-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.875rem 1.25rem;
  border-bottom: 1px solid #e5e7eb;
  background: #f9fafb;
}

.panel-title {
  font-size: 0.9375rem;
  font-weight: 600;
  color: #111827;
  margin: 0;
}

.close-btn {
  background: none;
  border: none;
  font-size: 1rem;
  cursor: pointer;
  color: #6b7280;
  padding: 0.25rem 0.5rem;
  border-radius: 4px;
  transition: background 0.2s;
  font-family: inherit;
}

.close-btn:hover {
  background: #e5e7eb;
}

.panel-body {
  padding: 1.25rem;
}

.detail-title {
  font-size: 1.0625rem;
  font-weight: 600;
  color: #111827;
  margin-bottom: 0.75rem;
}

.detail-row {
  display: flex;
  gap: 0.5rem;
  font-size: 0.875rem;
  color: #374151;
  margin-bottom: 0.5rem;
}

.detail-label {
  font-weight: 600;
  color: #111827;
}

.detail-desc {
  font-size: 0.875rem;
  color: #6b7280;
  margin-top: 0.75rem;
  line-height: 1.5;
}

/* Form inside side panel */
.form-group {
  margin-bottom: 1rem;
  display: flex;
  flex-direction: column;
}

.form-group label {
  font-size: 0.8125rem;
  font-weight: 500;
  color: #374151;
  margin-bottom: 0.4rem;
}

.form-group input,
.form-group textarea {
  width: 100%;
  padding: 0.6rem 0.875rem;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  font-size: 0.875rem;
  outline: none;
  box-sizing: border-box;
  font-family: inherit;
  transition: border-color 0.2s, box-shadow 0.2s;
  color: #111827;
  background: white;
}

.form-group input:focus,
.form-group textarea:focus {
  border-color: #374151;
  box-shadow: 0 0 0 3px rgba(55, 65, 81, 0.1);
}

.submit-btn {
  width: 100%;
  padding: 0.75rem;
  background: #111827;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 0.9rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
  font-family: inherit;
}

.submit-btn:hover {
  background: #1f2937;
}

.feedback-message {
  margin-top: 0.75rem;
  padding: 0.75rem;
  border-radius: 8px;
  font-size: 0.875rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.feedback-error {
  background: #fef2f2;
  color: #dc2626;
  border: 1px solid #fecaca;
}

.feedback-success {
  background: #f0fdf4;
  color: #059669;
  border: 1px solid #a7f3d0;
}

.export-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.5rem 1rem;
  background: white;
  color: #374151;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  font-size: 0.875rem;
  font-weight: 500;
  cursor: pointer;
  transition: background 0.2s;
  font-family: inherit;
  white-space: nowrap;
}

.export-btn:hover {
  background: #f4f5f7;
}
</style>

<style>
/* Sobrescrituras globales de FullCalendar — no scoped para que afecten al DOM del plugin */
.fc-button-primary {
  background-color: #374151 !important;
  border-color: #374151 !important;
}
.fc-button-primary:hover {
  background-color: #1f2937 !important;
  border-color: #1f2937 !important;
}
.fc-button-primary:not(:disabled):active,
.fc-button-primary:not(:disabled).fc-button-active {
  background-color: #1f2937 !important;
  border-color: #1f2937 !important;
}
.fc-event {
  background-color: #374151 !important;
  border-color: #374151 !important;
}
.fc-col-header {
  background: #f9fafb;
}
.fc-daygrid-day-number {
  color: #374151 !important;
}
.fc-toolbar-title {
  font-size: 1rem !important;
  font-weight: 600 !important;
  color: #111827 !important;
}
</style>
