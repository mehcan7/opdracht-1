<template>
  <section class="container py-5">
    <div class="row align-items-center">
      <div class="col-12 col-md-6 mb-4">
        <h2 class="h1">Meet the Animals in Our Garden</h2>
        <p>Hedgehogs, foxes and many more visitors show up in the garden every day.</p>
        <a href="#animals" class="btn btn-primary">See the Animals</a>
      </div>

      <div class="col-12 col-md-6">
        <div id="animal-slider" class="carousel slide" data-bs-ride="carousel">
          <div class="carousel-inner">
            <div class="carousel-item active">
              <img src="/images/animal-1.jpg" class="animal-photo d-block w-100" loading="lazy" alt="Hedgehog" />
              <div class="carousel-caption">
                <p class="h5">Hedgehog</p>
              </div>
            </div>
            <div class="carousel-item">
              <img src="/images/animal-2.jpg" class="animal-photo d-block w-100" loading="lazy" alt="Red fox" />
              <div class="carousel-caption">
                <p class="h5">Red Fox</p>
              </div>
            </div>
            <div class="carousel-item">
              <img src="/images/animal-3.jpg" class="animal-photo d-block w-100" loading="lazy" alt="Squirrel" />
              <div class="carousel-caption">
                <p class="h5">Squirrel</p>
              </div>
            </div>
          </div>

          <button class="carousel-control-prev" data-bs-target="#animal-slider" data-bs-slide="prev" aria-label="Previous photo">
            <span class="carousel-control-prev-icon"></span>
          </button>
          <button class="carousel-control-next" data-bs-target="#animal-slider" data-bs-slide="next" aria-label="Next photo">
            <span class="carousel-control-next-icon"></span>
          </button>
        </div>
      </div>
    </div>
  </section>
</template>
