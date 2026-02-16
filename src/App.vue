<template>
  <HeaderComponent />

  <main class="container mt-4">
    <router-view />
  </main>
</template>

<script>
import HeaderComponent from "./components/HeaderComponent.vue";

export default {
  components: {
    HeaderComponent,
  },
};
</script>

<style>
body {
  background-color: #f0fff4;
}

/* Green Theme */
:root {
  --green-main: #198754;
  --green-light: #d1e7dd;
}
</style>
