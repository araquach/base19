<template>
  <section id="home" class="base-home">
    <div class="base-home-hero">
      <div class="base-home-brand">
        <div class="is-hidden">
          <h1 class="title">Academy for the next generation of super-skilled stylists</h1>
          <h2 class="subtitle">An amazing creative space for upcoming hair stylists</h2>
          <p class="is-size-5">The Base Team comprises of Apprentices, Junior Stylists and Graduates all offering cutting edge services at a fraction of the cost, in an amazing creative space.</p>
        </div>
        <figure class="image"><img src="/dist/img/base_logo.svg" alt="Base Hairdressing"></figure>
        <h2 class="subtitle is-size-6 is-size-7-mobile has-text-white has-text-centered">A hair academy for the next generation of super skilled stylists</h2>
      </div>
      <HomeActions salon="base" />
    </div>
    <section class="home-reviews" aria-label="Client reviews"><ReviewFeed :staffMember="staffMember" /></section>
  </section>
</template>

<script>
import ReviewFeed from '../reviewFeed/ReviewFeed'
import HomeActions from '../HomeActions'
export default {
  components: { ReviewFeed, HomeActions },
  data() { return { staffMember: '' } }
}
</script>
