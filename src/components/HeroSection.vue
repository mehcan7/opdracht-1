<template>
  <section class="container py-5">
    <div class="row align-items-center">
      <div class="col-12 col-md-6 mb-4">
        <h1>Fresh Flowers, Arranged With Care</h1>
        <p>Seasonal flowers for every day and for the big moments in life.</p>
        <a href="#" class="btn btn-primary">Shop Flowers</a>
      </div>

      <div class="col-12 col-md-6">
        <div id="slider" class="carousel slide" data-bs-ride="carousel">
          <div class="carousel-inner">
            <div class="carousel-item active">
              <img src="/images/hero-1.jpg" class="d-block w-100" alt="Indoor plants" />
              <div class="carousel-caption">
                <h5>Indoor Plants</h5>
              </div>
            </div>
            <div class="carousel-item">
              <img src="/images/hero-2.jpg" class="d-block w-100" alt="Roses" />
              <div class="carousel-caption">
                <h5>Roses</h5>
              </div>
            </div>
            <div class="carousel-item">
              <img src="/images/hero-3.jpg" class="d-block w-100" alt="Flower bouquets" />
              <div class="carousel-caption">
                <h5>Bouquets</h5>
              </div>
            </div>
          </div>

          <button class="carousel-control-prev" data-bs-target="#slider" data-bs-slide="prev">
            <span class="carousel-control-prev-icon"></span>
          </button>
          <button class="carousel-control-next" data-bs-target="#slider" data-bs-slide="next">
            <span class="carousel-control-next-icon"></span>
          </button>
        </div>
      </div>
    </div>
  </section>
</template>
