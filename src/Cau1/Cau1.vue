<template>
  <div>
    <div class="d-flex align-items-center" style="height: 4rem; background-color:#98AFC7;">
      <div class="mx-5">
        <h5>Energi Pilates</h5>
      </div>

      <div class="d-flex align-items-center">
        <p class="mx-3"><i class="bi bi-list me-2"></i>Bài viết</p>
        <p class="mx-3"><i class="bi bi-film me-2"></i>Video</p>
        <p class="mx-3"><i class="bi bi-info-circle me-2"></i>Giới thiệu</p>
        <p class="mx-3"><i class="bi bi-calendar-event me-2"></i>Sự kiện</p>
        <p class="mx-3"><i class="bi bi-person me-2"></i>Tài khoản</p>
      </div>

      <div class="d-flex align-items-center ms-auto">
        <p class="mx-3">Tiếng Việt</p>
        <p class="mx-3">Tiếng Anh</p>
      </div>
    </div>

    <div id="myCarousel" class="carousel slide" data-bs-ride="carousel" data-bs-interval="2000">
      <div class="carousel-inner">
        <div class="carousel-item active">
          <img class="img" src="https://gameart2d.digiart.academy/wp-content/uploads/2024/06/Nhan-Vat_11zon-scaled.webp" />
        </div>
        <div class="carousel-item">
          <img class="img" src="https://tse4.mm.bing.net/th/id/OIP.l7qh7eRNYSBloCPct_1wPwHaEJ?cb=ucfimg2ucfimg=1&w=2000&h=1121&rs=1&pid=ImgDetMain&o=7&rm=3" />
        </div>
        <div class="carousel-item">
          <img class="img" src="https://tse3.mm.bing.net/th/id/OIP.4B3JLj2l5ak1DGoxW6YG9gHaEJ?cb=ucfimg2ucfimg=1&w=1380&h=773&rs=1&pid=ImgDetMain&o=7&rm=3" />
        </div>
      </div>

      <button class="carousel-control-prev" type="button" data-bs-target="#myCarousel" data-bs-slide="prev">
        <span class="carousel-control-prev-icon"></span>
      </button>
      <button class="carousel-control-next" type="button" data-bs-target="#myCarousel" data-bs-slide="next">
        <span class="carousel-control-next-icon"></span>
      </button>
    </div>
  </div>
</template>

<style scoped>
.img {
  width: 100%;
  height: 500px;
}
</style>
