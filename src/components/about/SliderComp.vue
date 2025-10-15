<template>
  <section id="work-of-collective">
    <div class="container">
      <div class="wrapper-last">
        <div class="p-relative">
          <h2 style="letter-spacing: 2px">
            — YUTAKA Co. <br />
            DENIM GOODS & GOOD WORKS
          </h2>
          <h4>
            We believe that the finest denim is born from honest work and
            dedicated hands. Every stitch we make is not just a product — it’s a
            piece created with heart.
          </h4>
        </div>
      </div>

      <!-- Slider -->
      <div class="slider-image">
        <Flicking
          ref="flickingRef"
          :plugins="[autoPlay]"
          :options="flickingOptions"
        >
          <div class="slide" v-for="(img, index) in images" :key="index">
            <img class="img-slide" :src="img" alt="Slide Image" />
          </div>
        </Flicking>
      </div>
    </div>
  </section>
</template>

<script>
import { ref } from "vue";
import Flicking from "@egjs/vue3-flicking";
import { AutoPlay } from "@egjs/flicking-plugins";
import "@egjs/vue3-flicking/dist/flicking.css";
import "@egjs/flicking-plugins/dist/flicking-plugins.css";

import model1 from "@/assets/images/model-1.jpg";
import model2 from "@/assets/images/model-2.jpg";
import model3 from "@/assets/images/model-3.jpg";
import model4 from "@/assets/images/model-4.jpg";
import model5 from "@/assets/images/model-5.jpeg";

export default {
  name: "MainComp",
  components: { Flicking },
  setup() {
    const flickingRef = ref(null);

    const images = [
      model1,
      model2,
      model3,
      model4,
      model5,
      model1,
      model2,
      model3,
    ];

    // buat plugin AutoPlay di sini
    const autoPlay = new AutoPlay({
      duration: 2000,
      direction: "NEXT",
      stopOnHover: false,
    });

    const flickingOptions = {
      circular: true,
      bound: false,
      align: "prev",
      gap: 24,
      autoResize: true, // wajib agar panel dihitung benar
    };

    return { images, flickingRef, autoPlay, flickingOptions };
  },
};
</script>

<style>
.wrapper-last {
  display: block;
  text-align: left;
  padding: 0px 10px;
  line-height: 35px;
  margin-top: 30px;
  margin-bottom: 40px;
}

.wrapper-last h2 {
  font-family: "BBH Sans Bogle", sans-serif;
  text-transform: uppercase;
  font-weight: 700;
  font-size: 60px;
  margin-bottom: 10px;
  letter-spacing: 4px;
  line-height: 70px;
}

.wrapper-last h4 {
  font-weight: 400;
  font-size: 28px;
  letter-spacing: -2px;
  line-height: 40px;
  font-family: "Titillium Web", sans-serif;
}

.slide-img {
  width: auto;
}

.img-slide {
  width: 100%;
  height: 400px;
  object-fit: cover;
}

@media (max-width: 992px) {
  .img-slide {
    height: auto;
  }
}

@media (max-width: 600px) {
  .wrapper-last {
    padding: 10px;
  }
  .wrapper-last h4 {
    font-size: 20px;
  }
}

@media (max-width: 300px) {
  .wrapper-last h2 {
    font-size: 26px;
  }
  .wrapper-last h4 {
    font-size: 22px;
  }
}
</style>
