<script setup>
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import { useStudentsStore } from '../stores/students'
import { PASS_GRADE } from '../constants'

const route = useRoute()
const store = useStudentsStore()

const studentId = computed(() => Number(route.params.id))

const student = computed(() =>
  store.students.find(s => s.id === studentId.value) || null
)
</script>

<template>
  <q-page padding>
    <q-btn
      flat
      icon="arrow_back"
      label="Назад к списку"
      :to="{ name: 'students' }"
      class="q-mb-md"
    />

    <q-card v-if="student" flat bordered>
      <q-card-section>
        <div class="text-h5">{{ student.name }}</div>

        <p>ID: {{ student.id }}</p>
        <p>Оценка: {{ student.grade }}</p>

        <q-badge
          :color="student.grade >= PASS_GRADE ? 'positive' : 'negative'"
        >
          {{ student.grade >= PASS_GRADE ? 'Сдал' : 'Не сдал' }}
        </q-badge>

        <div class="q-mt-md">
  <q-btn
    color="primary"
    label="Повысить оценку на 5"
    @click="store.increaseGrade(student.id)"
  />
</div>
      </q-card-section>
    </q-card>

    <q-banner v-else class="bg-negative text-white">
      Студент с ID {{ route.params.id }} не найден.
    </q-banner>
  </q-page>
</template>
