<template>
  <div class="card mb-3 shadow-sm border-success">
    <div class="card-body">
      <h5 class="card-title text-success">
        <i class="bi bi-person-circle"></i>
        {{ name }}
      </h5>

      <p class="card-text">
        <i class="bi bi-book-fill"></i>
        Course: {{ course }}
      </p>

      <p class="card-text">
        <i class="bi bi-bar-chart-fill"></i>
        Year: {{ year }}
      </p>
    </div>
  </div>
</template>

<script>
export default {
  props: {
    name: String,
    course: String,
    year: String,
  },
};
</script>
