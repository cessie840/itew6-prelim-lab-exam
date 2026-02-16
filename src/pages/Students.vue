<template>
  <div>
    <h1 class="text-success mb-4">
      <i class="bi bi-people-fill"></i>
      Students
    </h1>

    <div v-if="loading" class="alert alert-success">
      <i class="bi bi-arrow-repeat"></i>
      Loading students...
    </div>

    <div v-if="error" class="alert alert-danger">
      <i class="bi bi-exclamation-triangle-fill"></i>
      {{ error }}
    </div>

    <StudentComponent
      v-for="student in students"
      :key="student.id"
      :name="student.name"
      course="BSIT"
      year="3rd Year"
    />
  </div>
</template>

<script>
import StudentComponent from "../components/StudentComponent.vue";
import { getStudents } from "../services/api";

export default {
  components: {
    StudentComponent,
  },

  data() {
    return {
      students: [],
      loading: true,
      error: "",
    };
  },

  async mounted() {
    try {
      const data = await getStudents();
      this.students = data;
    } catch (err) {
      this.error = "Failed to load student data.";
    } finally {
      this.loading = false;
    }
  },
};
</script>
