<template>
  <div class="calendar-card">
    <h3>Event Calendar</h3>
    <FullCalendar :options="calendarOptions" />

    <!-- Add/Edit Event Modal -->
    <div v-if="showModal" class="modal-backdrop" @click.self="closeModal">
      <div class="modal">
        <h3>{{ isEditing ? 'Edit Event' : 'Add Event' }}</h3>
        <input
          v-model="form.title"
          type="text"
          placeholder="Event Title"
          class="modal-input"
        />
        <input
          v-model="form.date"
          type="date"
          class="modal-input"
        />
        <div class="modal-actions">
          <button @click="saveEvent" class="btn primary">
            {{ isEditing ? 'Update' : 'Add' }}
          </button>
          <button v-if="isEditing" @click="deleteEvent" class="btn danger">Delete</button>
          <button @click="closeModal" class="btn">Cancel</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import FullCalendar from '@fullcalendar/vue3'
import dayGridPlugin from '@fullcalendar/daygrid'
import timeGridPlugin from '@fullcalendar/timegrid'
import interactionPlugin from '@fullcalendar/interaction'

export default {
  name: 'Calendar',
  components: { FullCalendar },
  data() {
    return {
      showModal: false,
      isEditing: false,
      selectedEvent: null,
      form: { title: '', date: '' },
      calendarOptions: {
        plugins: [dayGridPlugin, timeGridPlugin, interactionPlugin],
        initialView: 'dayGridMonth',
        headerToolbar: {
          left: 'prev,next today',
          center: 'title',
          right: 'dayGridMonth,timeGridWeek,timeGridDay'
        },
        editable: true,
        selectable: true,
        events: [
          { id: '1', title: 'Team Meeting', start: '2025-09-03', color: '#3b82f6' },
          { id: '2', title: 'Lunch with Client', start: '2025-09-05', color: '#10b981' },
          { id: '3', title: 'Deadline', start: '2025-09-10', color: '#ef4444' }
        ],
        dateClick: (info) => {
          this.isEditing = false
          this.form = { title: '', date: info.dateStr }
          this.showModal = true
        },
        eventClick: (info) => {
          this.isEditing = true
          this.selectedEvent = info.event
          this.form = { title: info.event.title, date: info.event.startStr }
          this.showModal = true
        }
      }
    }
  },
  methods: {
    saveEvent() {
      if (!this.form.title || !this.form.date) {
        alert('Please fill in all fields')
        return
      }

      if (this.isEditing && this.selectedEvent) {
        // Update existing event
        this.selectedEvent.setProp('title', this.form.title)
        this.selectedEvent.setStart(this.form.date)
      } else {
        // Add new event
        this.calendarOptions.events.push({
          id: Date.now().toString(),
          title: this.form.title,
          start: this.form.date,
          color: '#6366f1'
        })
      }
      this.closeModal()
    },
    deleteEvent() {
      if (this.selectedEvent) {
        this.selectedEvent.remove()
      }
      this.closeModal()
    },
    closeModal() {
      this.showModal = false
      this.form = { title: '', date: '' }
      this.selectedEvent = null
    }
  }
}
</script>

<style scoped>
.calendar-card {
  background: white;
  border-radius: 8px;
  padding: 20px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  margin-top: 20px;
}

/* Modal Styles */
.modal-backdrop {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 50;
}
.modal {
  background: white;
  padding: 20px;
  border-radius: 10px;
  width: 300px;
}
.modal h3 {
  margin-bottom: 10px;
  color: #111827;
}
.modal-input {
  width: 100%;
  margin-bottom: 10px;
  padding: 8px;
  border: 1px solid #d1d5db;
  border-radius: 6px;
}
.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
}
.btn {
  padding: 6px 12px;
  border-radius: 6px;
  border: none;
  cursor: pointer;
}
.btn.primary {
  background: #3b82f6;
  color: white;
}
.btn.danger {
  background: #ef4444;
  color: white;
}
</style>
