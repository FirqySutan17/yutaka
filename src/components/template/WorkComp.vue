<template>
  <div class="wrapper-work">
    <div class="container">
      <section class="product-section">
        <div class="product-header">
          <h2>OUR PRODUCTS</h2>
        </div>

        <!-- Swiper 1 (kiri ke kanan) -->
        <div class="swiper mySwiperTop">
          <div class="swiper-wrapper">
            <div
              class="swiper-slide"
              v-for="(item, index) in productsTop"
              :key="index"
            >
              <img :src="item.image" :alt="item.name" />
              <h3>{{ item.name }}</h3>
            </div>
          </div>
        </div>

        <!-- Swiper 2 (kanan ke kiri) -->
        <div class="swiper mySwiperBottom">
          <div class="swiper-wrapper">
            <div
              class="swiper-slide"
              v-for="(item, index) in productsBottom"
              :key="index"
            >
              <img :src="item.image" :alt="item.name" />
              <h3>{{ item.name }}</h3>
            </div>
          </div>
        </div>
      </section>
    </div>
  </div>
</template>

<script>
import Swiper, { Autoplay } from "swiper";
import "swiper/css";
import "swiper/css/autoplay";

import jeans1 from "@/assets/images/jeans-1.jpg";
import jeans2 from "@/assets/images/jeans-2.jpg";
import jeans3 from "@/assets/images/jeans-3.jpg";

export default {
  name: "WorkComp",
  data() {
    return {
      productsTop: [
        { name: "JEANS", image: jeans1 },
        { name: "DENIM", image: jeans2 },
        { name: "JACKET", image: jeans3 },
        { name: "TOTE BAG", image: jeans1 },
        { name: "HAT", image: jeans2 },
        { name: "T-SHIRT", image: jeans3 },
      ],
      productsBottom: [
        { name: "T-SHIRT", image: jeans3 },
        { name: "HAT", image: jeans2 },
        { name: "TOTE BAG", image: jeans1 },
        { name: "JACKET", image: jeans3 },
        { name: "DENIM", image: jeans2 },
        { name: "JEANS", image: jeans1 },
      ],
    };
  },
  mounted() {
    // aktifkan modul autoplay
    Swiper.use([Autoplay]);

    new Swiper(".mySwiperTop", {
      modules: [Autoplay],
      loop: true,
      slidesPerView: 3,
      spaceBetween: 24,
      allowTouchMove: true,
      autoplay: { delay: 0, disableOnInteraction: false },
      speed: 5000,
      breakpoints: {
        0: { slidesPerView: 2 },
        768: { slidesPerView: 3 },
        1024: { slidesPerView: 5 },
      },
    });

    new Swiper(".mySwiperBottom", {
      modules: [Autoplay],
      loop: true,
      slidesPerView: 3,
      spaceBetween: 24,
      allowTouchMove: true,
      autoplay: {
        delay: 0,
        reverseDirection: true,
        disableOnInteraction: false,
      },
      speed: 5000,
      breakpoints: {
        0: { slidesPerView: 2 },
        768: { slidesPerView: 3 },
        1024: { slidesPerView: 5 },
      },
    });
  },
};
</script>

<style scoped>
.wrapper-work {
  display: block;
  padding: 0 10px;
  align-content: space-around;
  align-items: center;
  overflow: hidden;
  margin-top: 15px;
}

.wrapper-work h2 {
  font-family: "BBH Sans Bogle", sans-serif;
  text-transform: uppercase;
  font-weight: 700;
  font-size: 60px;
  margin-bottom: 20px;
  letter-spacing: 4px;
  line-height: 70px;
}

.swiper {
  width: 100%;
  margin-bottom: 32px;
}

.swiper-slide {
  text-align: center;
  background: #fff;
  border-radius: 8px;
  overflow: hidden;
  transition: transform 0.3s ease;
}

.swiper-slide:hover {
  transform: scale(1.02);
}

.swiper-slide img {
  width: 100%;
  height: 250px;
  object-fit: cover;
  display: block;
}

.swiper-slide h3 {
  margin: 10px 0;
  font-size: 16px;
  font-weight: 600;
  color: #333;
  text-transform: uppercase;
}

@media (max-width: 768px) {
  .swiper-slide img {
    height: 180px;
  }
}
</style>
