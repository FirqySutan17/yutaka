<template>
  <div class="home">
    <!-- <BannerHomeComp /> -->
    <HeaderComp />
    <MainHomeComp />
    <ContentHomeComp />
    <WorkComp />
    <SliderComp />
    <FooterComp />
  </div>
</template>

<script>
// @ is an alias to /src
import "../assets/styles/style.css";
import HeaderComp from "@/components/template/HeaderComp.vue";
import BannerHomeComp from "@/components/home/BannerHomeComp.vue";
import MainHomeComp from "@/components/home/MainHomeComp.vue";
import ContentHomeComp from "@/components/home/ContentHomeComp.vue";
import WorkComp from "@/components/template/WorkComp.vue";
import SliderComp from "@/components/about/SliderComp.vue";
import FooterComp from "@/components/template/FooterComp.vue";

// import { useMeta } from "vue-meta";
// import { getMetaPage } from "@/api/koontjie";

export default {
  name: "HomeView",
  components: {
    HeaderComp,
    BannerHomeComp,
    MainHomeComp,
    ContentHomeComp,
    WorkComp,
    SliderComp,
    FooterComp,
  },
  data() {},
};
</script>
