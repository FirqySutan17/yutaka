<template>
  <div class="container">
    <div class="wrapper-footer">
      <div class="footer">
        <p>— YUTAKA Co.</p>
        <p>DENIM GOODS & GOOD WORKS</p>
        <p>JAKARTA, INDONESIA</p>
      </div>
      <div class="footer">
        <p>CONTACT</p>
        <p>+62 851-5864-4998</p>
        <p>
          <a href="mailto:yutakacompany@gmail.com">yutakacompany@gmail.com</a>
        </p>
      </div>
      <div class="footer">
        <p>MARKETPLACE</p>
        <p><a href="#">Tokopedia</a></p>
        <p><a href="#">Shopee</a></p>
      </div>
      <div class="footer">
        <p>SOCIAL MEDIA</p>
        <p><a href="#">Instagram</a></p>
        <p><a href="#"></a></p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "FooterComp",
  props: {
    msg: String,
  },
};
</script>

<style>
.wrapper-footer {
  display: grid;
  grid-template-columns: repeat(8, 1fr);
  width: 100%;
  column-gap: 20px;
  padding: 20px;
}
.wrapper-footer .footer {
  grid-column: span 2;
  text-align: left;
}
.wrapper-footer .footer p {
  font-weight: 500;
  color: #161615;
  line-height: 22.5px;
  font-size: 14px;
}
.wrapper-footer .footer a {
  text-decoration: none;
  color: #161615;
  font-size: 14px;
}
.wrapper-footer .footer a:hover {
  text-decoration: none;
  color: #ff008c;
}
/* .wrapper-footer .footer:nth-child(4) {
  position: relative;
  vertical-align: middle;
  margin: auto;
  font-weight: 700;
}
.wrapper-footer .footer:nth-child(4) p {
  font-weight: 700;
} */
@media (max-width: 1200px) {
  .wrapper-footer .footer p {
    font-size: 16px;
  }
  .wrapper-footer .footer a {
    font-size: 16px;
  }
  .wrapper-footer .footer:nth-child(4) p {
    font-weight: 700;
    text-align: right;
  }
}

@media (max-width: 992px) {
  .wrapper-footer .footer p {
    font-size: 18px;
  }
  .wrapper-footer .footer a {
    font-size: 18px;
  }
  .wrapper-footer .footer {
    grid-column: span 4;
    margin-bottom: 20px;
    text-align: center;
  }
  .wrapper-footer .footer:nth-child(4) p {
    font-weight: 700;
    text-align: center;
  }
  ._box-work .hiring-box {
    margin-top: 30px;
    position: relative;
    bottom: 0;
    text-align: left;
  }
}

@media (max-width: 600px) {
  .wrapper-footer .footer {
    grid-column: span 4;
  }
  .wrapper-footer .footer:nth-child(1),
  .wrapper-footer .footer:nth-child(2) {
    margin-bottom: 20px;
  }
  .wrapper-footer .footer:nth-child(4) p {
    text-align: left;
  }
  .wrapper-footer .footer p {
    font-size: 18px;
  }
  .wrapper-footer .footer a {
    font-size: 18px;
  }
  .wrapper-footer .footer:nth-child(4) p {
    text-align: left;
  }
}

@media (max-width: 400px) {
  .wrapper-footer .footer {
    grid-column: span 8;
  }
  .wrapper-footer .footer p {
    text-align: center;
  }
  .wrapper-footer .footer:nth-child(4) p {
    text-align: center;
  }
  .wrapper-footer .footer:nth-child(3) {
    margin-bottom: 20px;
  }
}

@media (max-width: 300px) {
  .wrapper-footer .footer {
    grid-column: span 8;
    text-align: center;
  }
  .wrapper-footer .footer:nth-child(3) {
    margin-bottom: 20px;
  }
  .wrapper-footer .footer:nth-child(4) p {
    text-align: center;
  }
}
</style>
