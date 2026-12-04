<template>
  <main id="prices" class="price-calc prices-intro">
    <div class="prices-intro__inner">
      <p class="prices-intro__eyebrow">Base Hairdressing prices</p>
      <h1 class="prices-intro__title">Find your price</h1>
      <p class="prices-intro__lead">Choose a service and see an estimated price by stylist or stylist level. Compare your options to find the right fit.</p>

      <section class="prices-intro__services" aria-labelledby="service-heading">
        <h2 id="service-heading" class="prices-intro__heading">Start with a service</h2>
        <div class="prices-intro__grid">
          <button v-for="service in services" :key="service.calculator" type="button" class="price-service" @click="selectService(service.calculator)">
            <span class="price-service__icon-wrap" aria-hidden="true">
              <span class="price-service__icon" :style="{ '--service-icon': 'url(/dist/img/prices/icons/' + service.icon + '.svg)' }"></span>
            </span>
            <span class="price-service__text">
              <span class="price-service__label">{{ service.label }}</span>
              <span class="price-service__detail">{{ service.detail }}</span>
            </span>
          </button>
        </div>
      </section>
    </div>
  </main>
</template>

<script>
import { mapMutations } from 'vuex'

const services = [
  { calculator: 'Colour', icon: 'colour', label: 'Colour, cut & style', detail: 'Colour with a cut or finish' },
  { calculator: 'CuttingStyling', icon: 'cutting', label: 'Cutting & styling', detail: 'A cut, style or blow-dry' },
  { calculator: 'Men', icon: 'mens', label: "Men's hair", detail: "Men's cuts and colour" }
]

export default {
  name: 'PricesIntro',
  data() { return { services } },
  created() {
    this.$store.dispatch('loadSalons')
    this.$store.dispatch('loadStylists')
    this.$store.dispatch('loadServices')
    this.$store.dispatch('loadLevels')
  },
  methods: {
    ...mapMutations(['UPDATE_CALCULATOR', 'RESET_STATE']),
    selectService(calculator) {
      this.UPDATE_CALCULATOR(calculator)
      this.RESET_STATE()
      this.$router.push({ name: 'selector' })
    }
  }
}
</script>

<style scoped>
#prices.prices-intro {
  min-height: 100vh;
  padding: clamp(6rem, 9vw, 8rem) clamp(1.25rem, 4vw, 4rem) clamp(4rem, 7vw, 7rem);
  background: radial-gradient(circle at 85% 5%, rgba(102, 126, 126, .19), transparent 35%), linear-gradient(145deg, #161a1c, #283233);
  color: #f5f6f3;
}
.prices-intro__inner { max-width: 68rem; margin: 0 auto; }
.prices-intro__eyebrow { margin: 0 0 1rem; color: #bccbc7; font-size: .875rem; font-weight: 700; letter-spacing: .17em; text-transform: uppercase; }
.prices-intro__title { margin: 0 0 1.25rem; color: inherit; font-size: clamp(2.3rem, 4.5vw, 4rem); line-height: 1.12; }
.prices-intro__lead { max-width: 44rem; margin: 0; font-size: clamp(1.05rem, 1.5vw, 1.2rem); line-height: 1.6; }
.prices-intro__services { margin-top: clamp(2.5rem, 5vw, 4rem); }
.prices-intro__heading { margin: 0 0 1.15rem; color: inherit; font-size: 1.2rem; font-weight: 500; }
.prices-intro__grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 1rem; }
.price-service {
  appearance: none;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  min-width: 0;
  min-height: 14rem;
  padding: 1.5rem;
  border: 1px solid #bfcac7;
  border-radius: 3px;
  background: #f1f3f0;
  color: #25302f;
  font: inherit;
  text-align: left;
  cursor: pointer;
  transition: border-color .2s ease, box-shadow .2s ease, transform .2s ease;
}
.price-service:hover { border-color: #a8c1bb; box-shadow: 0 14px 30px rgba(0,0,0,.23); transform: translateY(-3px); }
.price-service:focus-visible { outline: 3px solid #c6dbd4; outline-offset: 3px; }
.price-service__icon-wrap { display: grid; place-items: center; width: 4rem; height: 4rem; margin-bottom: 1.45rem; border-radius: 50%; background: #dbe5e0; }
.price-service__icon { display: block; width: 2.85rem; height: 2.85rem; background: #354e4a; -webkit-mask: var(--service-icon) center / contain no-repeat; mask: var(--service-icon) center / contain no-repeat; }
.price-service__label { display: block; margin-bottom: .45rem; font-size: 1.3rem; line-height: 1.2; font-weight: 700; }
.price-service__detail { display: block; color: #52615d; font-size: .95rem; line-height: 1.4; }
@media (max-width: 768px) {
  #prices.prices-intro { padding-top: 5.75rem; padding-bottom: 4rem; }
  .prices-intro__grid { grid-template-columns: 1fr; gap: .75rem; }
  .price-service { flex-direction: row; align-items: center; gap: 1rem; min-height: 6.5rem; padding: 1rem; }
  .price-service__icon-wrap { flex: 0 0 auto; width: 3.25rem; height: 3.25rem; margin: 0; }
  .price-service__icon { width: 2.35rem; height: 2.35rem; }
  .price-service__label { font-size: 1.1rem; }
  .price-service__detail { font-size: .875rem; }
}
@media (prefers-reduced-motion: reduce) { .price-service { transition: none; } }
</style>
