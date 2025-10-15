<template>
  <div class="wrapper-main-home">
    <div class="container">
      <div class="box-ban">
        <div class="ban">
          <img src="@/assets/images/jeans-1.jpg" alt="" />
        </div>
        <div class="ban">
          <img src="@/assets/images/jeans-2.jpg" alt="" />
        </div>
      </div>
    </div>
  </div>

  <div class="container">
    <div class="wrapper-headline">
      <div class="box-headline" style="margin-bottom: 30px">
        <div class="headline">
          <h2 style="letter-spacing: 2px">
            Crafted with purpose. Built to last. <br />
            <span
              style="font-size: 24px; font-family: 'BBH Sans Bogle', sans-serif"
              >Made By</span
            >
            YUTAKA Co.
          </h2>
          <h4>
            Delivering high-quality denim pieces crafted with precision and a
            passion for <i><b>craftsmanship.</b></i> <br />
            <i>DENIM GOODS & GOOD WORKS</i> — because every product we create is
            the result of good work, made for people who appreciate detail and
            sincerity.
          </h4>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import $ from "jquery";

export default {
  name: "MainHomeComp",
  props: {
    msg: String,
  },
};
</script>

<style>
.wrapper-main-home {
  display: flex;
  padding: 0px 10px;
  align-content: space-around;
  align-items: center;
  margin-top: 50px;
}
.box-ban {
  display: grid;
  grid-template-columns: repeat(6, 1fr);
  width: 100%;
  column-gap: 10px;
}
.box-ban .ban {
  grid-column: span 3;
  width: 100%;
}

.box-ban .ban img {
  width: 100%;
  object-fit: cover;
}

.wrapper-headline {
  text-align: left;
  padding: 20px 20px 0px 20px;
}
.wrapper-headline h2 {
  font-family: "BBH Sans Bogle", sans-serif;
  text-transform: uppercase;
  font-weight: 700;
  font-size: 60px;
  margin-bottom: 10px;
  letter-spacing: 4px;
  line-height: 70px;
}

.wrapper-headline h4 {
  font-weight: 400;
  font-size: 28px;
  letter-spacing: -2px;
  line-height: 40px;
  font-family: "Titillium Web", sans-serif;
}
.p-relative {
  position: relative;
}

.box-headline {
  display: grid;
  grid-template-columns: repeat(8, 1fr);
  width: 100%;
  column-gap: 100px;
}
.box-headline .headline:nth-child(1) {
  grid-column: span 8;
  width: 100%;
}
.box-headline .headline:nth-child(2) {
  grid-column: span 4;
  width: 100%;
}

.headline p {
  font-weight: 500;
  font-size: 16px;
}
.headline a {
  text-decoration: none;
  color: #161615;
}
.headline a:hover {
  color: #ff008c;
}

@media (max-width: 992px) {
  .box-headline .headline:nth-child(1) {
    grid-column: span 8;
    margin-bottom: 30px;
  }
  .box-headline .headline:nth-child(2) {
    grid-column: span 4;
  }
  .box-headline .headline:nth-child(3) {
    grid-column: span 4;
  }
  .wrapper-main-home {
    padding: 0px 10px;
  }
  .wrapper-headline {
    text-align: left;
    padding: 20px 10px;
  }
}

@media (max-width: 710px) {
  .box-headline {
    column-gap: 20px;
  }
  .box-headline .headline:nth-child(2) {
    grid-column: span 8;
    margin-bottom: 30px;
  }
  .wrapper-headline h2 {
    font-size: 50px;
  }
  .box-headline .headline:nth-child(3) {
    grid-column: span 8;
  }
  .wrapper-content {
    margin-top: 0px;
  }
  .box-headline .headline:nth-child(3) {
    line-height: 35px;
  }
  .wrapper-headline h4 {
    font-size: 24px;
  }
}

@media (max-width: 400px) {
  .wrapper-headline h2 {
    font-size: 47px;
  }
  .wrapper-headline h4 {
    font-size: 20px;
  }
}

@media (max-width: 370px) {
  .wrapper-headline h2 {
    font-size: 44px;
  }
  .wrapper-headline h4 {
    font-size: 20px;
  }
}

@media (max-width: 360px) {
  .wrapper-headline h2 {
    text-transform: uppercase;
    font-weight: 700;
    font-size: 29px;
    margin-bottom: 10px;
    letter-spacing: 0px;
    line-height: 35px;
  }
  .wrapper-headline h4 {
    font-weight: 400;
    font-size: 20px;
    letter-spacing: 0px;
    line-height: 30px;
  }
  .wrapper-main-home {
    padding: 0px 5px;
  }
  .wrapper-headline {
    text-align: left;
    padding: 20px 5px;
  }
}

@media (max-width: 250px) {
  .wrapper-headline h2 {
    font-size: 26px;
  }
  .wrapper-headline h4 {
    font-size: 20px;
    font-weight: 500;
  }
}
</style>
