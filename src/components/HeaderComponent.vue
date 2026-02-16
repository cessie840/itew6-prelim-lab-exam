<template>
  <nav class="navbar navbar-expand-lg navbar-dark bg-success">
    <div class="container">
      <a class="navbar-brand" href="#">
        <img class="card-img" src="/pnc-header-1.png" alt="pnc-logo-1.png" />
        UC Student Information Portal
      </a>

      <button
        class="navbar-toggler"
        type="button"
        data-bs-toggle="collapse"
        data-bs-target="#navbarNav"
      >
        <span class="navbar-toggler-icon"></span>
      </button>

      <div class="collapse navbar-collapse" id="navbarNav">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item">
            <router-link class="nav-link" to="/">
              <i class="bi bi-house-fill"></i> Home
            </router-link>
          </li>

          <li class="nav-item">
            <router-link class="nav-link" to="/students">
              <i class="bi bi-people-fill"></i> Students
            </router-link>
          </li>
        </ul>
      </div>
    </div>
  </nav>
</template>

<style scoped>
.card-img {
  width: 60px;
  height: 60px;
  padding: 1px;
}
</style>
