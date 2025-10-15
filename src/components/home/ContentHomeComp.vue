<template>
  <div class="wrapper-content">
    <div class="container">
      <div class="moving-text">
        <div class="ticker-wrap">
          <div class="ticker">
            <div class="ticker__content">
              <div class="ticker__item"><span class="dot">•</span> JEANS</div>
              <div class="ticker__item"><span class="dot">•</span> DENIM</div>
              <div class="ticker__item"><span class="dot">•</span> JACKET</div>
              <div class="ticker__item">
                <span class="dot">•</span> TOTE BAG
              </div>
              <div class="ticker__item"><span class="dot">•</span> HAT</div>
              <div class="ticker__item"><span class="dot">•</span> T-SHIRT</div>
            </div>

            <!-- duplikat agar seamless -->
            <div class="ticker__content">
              <div class="ticker__item"><span class="dot">•</span> JEANS</div>
              <div class="ticker__item"><span class="dot">•</span> DENIM</div>
              <div class="ticker__item"><span class="dot">•</span> JACKET</div>
              <div class="ticker__item">
                <span class="dot">•</span> TOTE BAG
              </div>
              <div class="ticker__item"><span class="dot">•</span> HAT</div>
              <div class="ticker__item"><span class="dot">•</span> T-SHIRT</div>
            </div>
          </div>
        </div>
      </div>

      <div class="showcase-box">
        <div class="showcase">
          <img src="@/assets/images/jeans-3.jpg" alt="" />
        </div>
        <div class="showcase">
          <img src="@/assets/images/jeans-3.jpg" alt="" />
        </div>
        <div class="showcase">
          <img src="@/assets/images/jeans-3.jpg" alt="" />
        </div>
        <div class="showcase">
          <img src="@/assets/images/jeans-3.jpg" alt="" />
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import $ from "jquery";

export default {
  name: "ContentHomeComp",
  props: {
    msg: String,
  },
};
</script>

<style>
.wrapper-content {
  display: block;
  padding: 0px 10px;
  align-content: space-around;
  align-items: center;
  margin-top: -20px;
  overflow: hidden;
}
.ticker-wrap {
  position: relative;
  width: 100%;
  overflow: hidden;
  height: 3rem;
  background: transparent;
  margin-bottom: 20px;
}

.ticker {
  display: flex;
  width: max-content;
  animation: ticker-scroll 30s linear infinite;
}

.ticker__content {
  display: flex;
  white-space: nowrap;
}

.ticker__item {
  display: inline-block;
  padding: 0 1.5rem;
  font-size: 1rem;
  line-height: 3rem;
  color: #161615;
  font-weight: 600;
  text-transform: uppercase;
}

.dot {
  font-size: 20px;
  margin-right: 4px;
  color: #161615;
  margin-top: -3px;
}

/* Animasi bergerak dari kiri ke kanan (ubah arah sesuai kebutuhan) */
@keyframes ticker-scroll {
  0% {
    transform: translateX(0);
  }
  100% {
    transform: translateX(-50%);
  }
}
.showcase-box {
  display: grid;
  grid-template-columns: repeat(8, 1fr);
  width: 100%;
  column-gap: 5px;
}
.showcase-box .showcase {
  grid-column: span 4;
}
.showcase img {
  object-fit: cover;
  width: 100%;
  text-align: left;
}

@media (max-width: 992px) {
  .wrapper-content {
    padding: 0px 10px;
    margin-top: 0px;
  }
  .showcase:nth-child(2) img {
    -o-object-fit: scale-down;
    object-fit: scale-down;
    width: 100%;
  }
  .showcase:nth-child(3) img {
    -o-object-fit: scale-down;
    object-fit: scale-down;
    width: 100%;
  }
}

@media (max-width: 800px) {
  .ticker-wrap .ticker__item {
    font-size: 18px;
  }
  .showcase-box .showcase {
    grid-column: span 8;
    margin-bottom: 10px;
  }
}

@media (max-width: 300px) {
  .wrapper-content {
    padding: 0px 5px;
  }
  .showcase-box {
    column-gap: 5px;
  }
}
</style>
