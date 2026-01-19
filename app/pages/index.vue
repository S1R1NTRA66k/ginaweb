<template>
  <Swiper
    :modules="[Navigation, Pagination, Autoplay]"
    navigation
    pagination
    autoplay
    class="mySwiper"
  >
    <SwiperSlide>
      <img src="/slides/1.jpg" class="slide-img" />
    </SwiperSlide>

    <SwiperSlide>
      <img src="/slides/2.jpg" class="slide-img" />
    </SwiperSlide>
  </Swiper>
</template>

<script setup>
import { Swiper, SwiperSlide } from 'swiper/vue';
import { Navigation, Pagination, Autoplay } from 'swiper/modules';

import 'swiper/css';
import 'swiper/css/navigation';
import 'swiper/css/pagination';
</script>

<style scoped>
/* ให้สไลด์ปรับสูงตามรูปจริง */
.mySwiper {
  width: 100%;
  height: auto !important;
  display: flex;
  justify-content: center;
  align-items: center;
  background: transparent;
}

.swiper-slide {
  display: flex;
  justify-content: center;
  align-items: center;
  background: transparent !important;
}

/* รูปพอดี 100% ไม่มีขอบดำ */
.slide-img {
  width: auto;        /* ไม่ยืดออกด้านข้าง */
  height: auto;       /* ไม่โดนบีบ */
  max-height: 85vh;   /* ไม่ให้เกินจอ */
  max-width: 100%;    /* ป้องกันล้น */
  object-fit: contain; /* แสดงเต็มรูป */
  display: block;
}
</style>
