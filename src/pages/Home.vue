<template>
  <div>
    <section class="bg-success text-white text-center p-5 rounded shadow">
      <img src="/pnc-header-1.png" alt="pnc-logo.png" />
      <h1 class="display-5 fw-bold">Welcome to S.I.P</h1>

      <p class="lead mt-3">University of Cabuyao Student Information Portal</p>

      <button @click="changeMessage" class="btn btn-light btn-lg mt-3">
        <i class="bi bi-arrow-right-circle-fill"></i>
        Explore More
      </button>

      <p class="mt-3 fw-semibold">
        {{ message }}
      </p>
    </section>

    <!-- ABOUT SECTION -->
    <section class="mt-5">
      <h2 class="text-success mb-3">
        <i class="bi bi-info-circle-fill"></i>
        About Our University
      </h2>

      <p class="text-muted">
        As a God-fearing institution respecting multi-faith of people, PnC
        adheres to the following core values: Personal Dignity, Nurturing
        Community, and Commitment to Excellence
      </p>
    </section>

    <section class="mt-5">
      <h2 class="text-success mb-4">
        <i class="bi bi-journal-bookmark-fill"></i>
        Academic Programs
      </h2>

      <div class="row">
        <div class="col-md-4 mb-3">
          <div class="card border-success h-100 shadow-sm">
            <div class="card-body text-center">
              <i class="bi bi-laptop fs-1 text-success"></i>

              <h5 class="mt-3">BS in Information Technology</h5>

              <p class="text-muted">
                Learn programming, networking, and system development.
              </p>
            </div>
          </div>
        </div>

        <div class="col-md-4 mb-3">
          <div class="card border-success h-100 shadow-sm">
            <div class="card-body text-center">
              <i class="bi bi-bar-chart-fill fs-1 text-success"></i>

              <h5 class="mt-3">BS in Business Administration</h5>

              <p class="text-muted">
                Develop leadership and management skills.
              </p>
            </div>
          </div>
        </div>

        <div class="col-md-4 mb-3">
          <div class="card border-success h-100 shadow-sm">
            <div class="card-body text-center">
              <i class="bi bi-heart-pulse-fill fs-1 text-success"></i>

              <h5 class="mt-3">BS in Nursing</h5>

              <p class="text-muted">
                Train for healthcare and medical services.
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="mt-5">
      <h2 class="text-success mb-3">
        <i class="bi bi-megaphone-fill"></i>
        Announcements
      </h2>

      <div class="list-group">
        <div class="list-group-item list-group-item-success">
          <i class="bi bi-calendar-event-fill"></i>
          Enrollment for AY 2026–2027 is now open.
        </div>

        <div class="list-group-item list-group-item-success">
          <i class="bi bi-award-fill"></i>
          Congratulations to our Dean’s Listers!
        </div>

        <div class="list-group-item list-group-item-success">
          <i class="bi bi-people-fill"></i>
          University Foundation Day – March 15
        </div>
      </div>
    </section>

    <!-- CALL TO ACTION -->
    <section
      class="mt-5 p-4 bg-light border border-success rounded text-center shadow-sm"
    >
      <h3 class="text-success">
        <i class="bi bi-person-plus-fill"></i>
        Join Our Community
      </h3>

      <p class="text-muted mt-2">
        Become part of a growing academic community that values excellence and
        innovation.
      </p>

      <button class="btn btn-success btn-lg">
        <i class="bi bi-pencil-square"></i>
        Apply Now
      </button>
    </section>

    <!-- FOOTER -->
    <footer class="mt-5 text-center text-muted">
      <hr />

      <p>© 2026 University of Cabuyao | All Rights Reserved</p>
    </footer>
  </div>
</template>

<script>
export default {
  data() {
    return {
      message: "Click Explore More to learn about our programs.",
    };
  },

  methods: {
    changeMessage() {
      this.message = "Thank you for exploring University of Cabuyao!";
    },
  },
};
</script>

<style scoped>
section {
  animation: fadeIn 0.8s ease-in;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
