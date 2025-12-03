<template>
  <div class="app-container">
    <header class="app-header">
      <h1>💪 FlexZone Fitness</h1>
      <p class="subtitle">Class Scheduler</p>
    </header>

    <main class="app-main">
      <div class="container">
        <!-- Add Class Form Section -->
        <section class="form-section">
          <h2>Add New Class</h2>
          <form @submit.prevent="addClass" class="form">
            <div class="form-group">
              <label for="className">Class Name</label>
              <input
                id="className"
                v-model="newClass.name"
                type="text"
                placeholder="e.g., Yoga, Pilates, Spinning"
                class="form-input"
              />
              <span v-if="submitted && !newClass.name" class="error">Class name is required</span>
            </div>

            <div class="form-group">
              <label for="coach">Coach Name</label>
              <input
                id="coach"
                v-model="newClass.coach"
                type="text"
                placeholder="e.g., John Smith"
                class="form-input"
              />
              <span v-if="submitted && !newClass.coach" class="error">Coach name is required</span>
            </div>

            <div class="form-row">
              <div class="form-group">
                <label for="date">Date</label>
                <input
                  id="date"
                  v-model="newClass.date"
                  type="date"
                  class="form-input"
                />
                <span v-if="submitted && !newClass.date" class="error">Date is required</span>
              </div>

              <div class="form-group">
                <label for="time">Time</label>
                <input
                  id="time"
                  v-model="newClass.time"
                  type="time"
                  class="form-input"
                />
                <span v-if="submitted && !newClass.time" class="error">Time is required</span>
              </div>
            </div>

            <div class="form-group">
              <label for="capacity">Capacity</label>
              <input
                id="capacity"
                v-model.number="newClass.capacity"
                type="number"
                placeholder="Maximum participants"
                min="1"
                class="form-input"
              />
              <span v-if="submitted && (!newClass.capacity || newClass.capacity < 1)" class="error">
                Capacity must be at least 1
              </span>
            </div>

            <button type="submit" class="btn btn-primary">Add Class</button>
          </form>
        </section>

        <!-- Schedule List Section -->
        <section class="schedule-section">
          <h2>
            Scheduled Classes
            <span class="badge">{{ totalClasses }}</span>
          </h2>

          <!-- Empty State -->
          <div v-if="classes.length === 0" class="empty-state">
            <p>📅 No sessions scheduled yet.</p>
            <p>Use the form above to add your first class!</p>
          </div>

          <!-- Classes List -->
          <div v-else class="classes-list">
            <div
              v-for="fitnessClass in classes"
              :key="fitnessClass.id"
              class="class-card"
            >
              <div class="class-header">
                <h3>{{ fitnessClass.name }}</h3>
                <button
                  @click="deleteClass(fitnessClass.id)"
                  class="btn btn-delete"
                  title="Delete class"
                >
                  ✕
                </button>
              </div>

              <div class="class-details">
                <div class="detail-item">
                  <span class="label">Coach:</span>
                  <span class="value">{{ fitnessClass.coach }}</span>
                </div>
                <div class="detail-item">
                  <span class="label">Date:</span>
                  <span class="value">{{ formatDate(fitnessClass.date) }}</span>
                </div>
                <div class="detail-item">
                  <span class="label">Time:</span>
                  <span class="value">{{ fitnessClass.time }}</span>
                </div>
                <div class="detail-item">
                  <span class="label">Capacity:</span>
                  <span class="value">{{ fitnessClass.capacity }} participants</span>
                </div>
              </div>
            </div>
          </div>
        </section>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

// Data
const classes = ref([])
const submitted = ref(false)
const nextId = ref(1)

const newClass = ref({
  name: '',
  coach: '',
  date: '',
  time: '',
  capacity: null
})

// Computed property for total class count
const totalClasses = computed(() => classes.value.length)

// Method to validate form
const isFormValid = () => {
  return (
    newClass.value.name.trim() !== '' &&
    newClass.value.coach.trim() !== '' &&
    newClass.value.date !== '' &&
    newClass.value.time !== '' &&
    newClass.value.capacity && newClass.value.capacity > 0
  )
}

// Method to add a new class
const addClass = () => {
  submitted.value = true

  if (!isFormValid()) {
    return
  }

  classes.value.push({
    id: nextId.value++,
    ...newClass.value
  })

  // Reset form
  newClass.value = {
    name: '',
    coach: '',
    date: '',
    time: '',
    capacity: null
  }
  submitted.value = false
}

// Method to delete a class
const deleteClass = (id) => {
  classes.value = classes.value.filter(fitnessClass => fitnessClass.id !== id)
}

// Method to format date for display
const formatDate = (dateString) => {
  const options = { weekday: 'short', month: 'short', day: 'numeric', year: 'numeric' }
  return new Date(dateString).toLocaleDateString('en-US', options)
}
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.app-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.app-header {
  background: rgba(0, 0, 0, 0.2);
  color: white;
  padding: 2rem 1rem;
  text-align: center;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.app-header h1 {
  font-size: 2.5rem;
  margin-bottom: 0.5rem;
  font-weight: 700;
}

.subtitle {
  font-size: 1rem;
  opacity: 0.9;
  font-weight: 300;
}

.app-main {
  padding: 2rem 1rem;
}

.container {
  max-width: 1000px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
}

/* Form Section */
.form-section {
  background: white;
  border-radius: 12px;
  padding: 2rem;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
}

.form-section h2 {
  color: #333;
  margin-bottom: 1.5rem;
  font-size: 1.5rem;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.form-group label {
  font-weight: 600;
  color: #333;
  font-size: 0.95rem;
}

.form-input {
  padding: 0.75rem;
  border: 2px solid #e0e0e0;
  border-radius: 6px;
  font-size: 1rem;
  transition: all 0.3s ease;
  font-family: inherit;
}

.form-input:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.form-input:hover {
  border-color: #667eea;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.error {
  color: #e74c3c;
  font-size: 0.85rem;
  font-weight: 500;
}

.btn {
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 6px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: inherit;
}

.btn-primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  width: 100%;
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 16px rgba(102, 126, 234, 0.4);
}

.btn-primary:active {
  transform: translateY(0);
}

/* Schedule Section */
.schedule-section {
  background: white;
  border-radius: 12px;
  padding: 2rem;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.schedule-section h2 {
  color: #333;
  font-size: 1.5rem;
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.badge {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 0.25rem 0.75rem;
  border-radius: 20px;
  font-size: 0.9rem;
  font-weight: 700;
}

.empty-state {
  text-align: center;
  padding: 2rem;
  color: #999;
}

.empty-state p {
  font-size: 1.1rem;
  margin: 0.5rem 0;
}

.empty-state p:first-child {
  font-size: 1.5rem;
}

.classes-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.class-card {
  border: 2px solid #f0f0f0;
  border-radius: 8px;
  padding: 1.5rem;
  transition: all 0.3s ease;
}

.class-card:hover {
  border-color: #667eea;
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.15);
  transform: translateY(-2px);
}

.class-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  gap: 1rem;
}

.class-header h3 {
  color: #333;
  font-size: 1.25rem;
  margin: 0;
}

.btn-delete {
  background: #e74c3c;
  color: white;
  width: 36px;
  height: 36px;
  padding: 0;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.2rem;
  flex-shrink: 0;
}

.btn-delete:hover {
  background: #c0392b;
  transform: scale(1.1);
}

.class-details {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.detail-item {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.detail-item .label {
  font-weight: 600;
  color: #667eea;
  font-size: 0.85rem;
  text-transform: uppercase;
}

.detail-item .value {
  color: #333;
  font-size: 1rem;
}

/* Responsive Design */
@media (max-width: 768px) {
  .app-header h1 {
    font-size: 2rem;
  }

  .container {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }

  .form-row {
    grid-template-columns: 1fr;
  }

  .form-section,
  .schedule-section {
    padding: 1.5rem;
  }

  .class-details {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 480px) {
  .app-header h1 {
    font-size: 1.5rem;
  }

  .subtitle {
    font-size: 0.9rem;
  }

  .app-main {
    padding: 1rem 0.5rem;
  }

  .form-section,
  .schedule-section {
    padding: 1rem;
  }

  .form-section h2,
  .schedule-section h2 {
    font-size: 1.25rem;
  }
}
</style>
