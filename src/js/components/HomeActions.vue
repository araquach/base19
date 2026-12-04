<template>
  <nav class="home-actions" :class="['home-actions--' + salon, { 'home-actions--compact': compact, 'home-actions--fixed-mobile': fixedMobile, 'home-actions--icon-only': iconOnly }]" aria-label="Salon services">
    <router-link v-for="action in actions" :key="action.route" :to="{ name: action.route }" :aria-label="action.label" class="home-action">
      <span class="home-action__icon" :style="{ '--icon': 'url(/dist/img/home-actions/' + action.icon + '.svg)' }" aria-hidden="true"></span>
      <span class="home-action__copy">
        <span class="home-action__label">{{ action.label }}</span>
        <span v-if="salon === 'sloane'" class="home-action__detail">{{ action.detail }}</span>
      </span>
      <span v-if="salon === 'sloane'" class="home-action__arrow" aria-hidden="true">›</span>
    </router-link>
  </nav>
</template>

<script>
const actions = [
  { label: 'Get a Quote', route: 'prices', icon: 'get-a-quote', detail: 'Calculate your price' },
  { label: 'Book Now', route: 'bookings', icon: 'book-now', detail: 'Choose your appointment' },
  { label: 'Buy Gift Vouchers', route: 'gift-vouchers', icon: 'buy-gift-vouchers', detail: 'In salon or online' }
]

export default {
  name: 'HomeActions',
  props: {
    salon: { type: String, required: true, validator: value => ['sloane', 'jakata', 'base'].includes(value) },
    compact: Boolean,
    fixedMobile: Boolean,
    iconOnly: Boolean
  },
  data() { return { actions } }
}
</script>

<style scoped>
.home-actions {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  width: 100%;
  box-sizing: border-box;
  font-family: inherit;
}
.home-action {
  position: relative;
  box-sizing: border-box;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  min-width: 0;
  min-height: 50px;
  padding: 8px;
  line-height: 1.2;
  text-decoration: none;
  color: inherit;
}
.home-action:hover .home-action__label,
.home-action:focus-visible .home-action__label { text-decoration: underline; text-underline-offset: 3px; }
.home-action:focus-visible { z-index: 1; outline: 2px solid currentColor; outline-offset: -4px; }
.home-action__icon {
  display: block;
  flex: 0 0 auto;
  width: 24px;
  height: 24px;
  background: currentColor;
  -webkit-mask: var(--icon) center / contain no-repeat;
  mask: var(--icon) center / contain no-repeat;
}
.home-action__label { display: block; font-size: 1rem; font-weight: 600; }

.home-actions--sloane {
  grid-template-columns: 1fr;
  max-width: 360px;
  padding: 13px 19px;
  background: #f6f1e8;
  color: #2f2721;
  border-radius: 3px;
}
.home-actions--sloane .home-action { min-height: 74px; justify-content: flex-start; gap: 14px; padding: 8px 0; }
.home-actions--sloane .home-action + .home-action { border-top: 1px solid #d3c7b7; }
.home-actions--sloane .home-action__label { font: 400 clamp(1.3rem, 1.7vw, 1.625rem)/1.18 Georgia, serif; }
.home-actions--sloane .home-action__detail { display: block; margin-top: 4px; color: #584d42; font-size: .8rem; }
.home-actions--sloane .home-action__icon { width: 27px; height: 27px; color: #755735; }
.home-action__arrow { margin-left: auto; color: #786b5a; font: 19px/1 Arial, sans-serif; }

.home-actions--jakata { color: #192944; background: rgba(243,246,249,.53); border-radius: 6px; }
.home-actions--jakata .home-action + .home-action::before {
  position: absolute;
  content: '';
  left: 0;
  inset-block: 13px;
  border-left: 1px solid rgba(123,138,155,.5);
}

.home-actions--base {
  max-width: 744px;
  margin-inline: auto;
  color: #fffaf0;
  border-top: 1px solid rgba(231,240,227,.67);
}
.home-actions--base .home-action { min-height: 72px; text-align: center; }
.home-actions--base .home-action__label { font: 400 clamp(1.125rem, 1.65vw, 1.375rem)/1.2 Georgia, serif; }
.home-actions--base .home-action__icon { width: 28px; height: 28px; }

@media (max-width: 1100px) and (min-width: 769px) {
  .home-actions--jakata .home-action { flex-direction: column; text-align: center; }
}
@media (max-width: 768px) {
  .home-actions { grid-template-columns: repeat(3, minmax(0, 1fr)); }
  .home-actions .home-action {
    flex-direction: column;
    justify-content: center;
    gap: 5px;
    min-height: 69px;
    padding: 8px 3px;
    text-align: center;
  }
  .home-actions .home-action__icon { width: 28px; height: 28px; }
  .home-actions .home-action__label { font-size: .875rem; }
  .home-actions--sloane { max-width: none; padding: 0; border-radius: 0; background: #f7f3eb; }
  .home-actions--sloane .home-action + .home-action { border-top: 0; }
  .home-actions--sloane .home-action + .home-action::before {
    position: absolute;
    content: '';
    left: 0;
    inset-block: 13px;
    border-left: 1px solid #cdbda7;
  }
  .home-actions--sloane .home-action__detail, .home-action__arrow { display: none; }
  .home-actions--jakata { color: #fff; background: #4c5660; }
  .home-actions--jakata .home-action + .home-action::before { border-color: #85909a; }
  .home-actions--base .home-action { min-height: 73px; }
  .home-actions--base .home-action__label { font-size: .9375rem; }
  .home-actions--base.home-actions--fixed-mobile {
    max-width: none;
    padding: 0 6px env(safe-area-inset-bottom);
    background: rgba(10, 10, 10, .5);
    border-top-color: rgba(231, 240, 227, .55);
  }
  .home-actions--base.home-actions--fixed-mobile .home-action {
    min-height: 76px;
    transition: min-height .2s ease, gap .2s ease, padding .2s ease;
  }
  .home-actions--base.home-actions--fixed-mobile .home-action__icon { transition: width .2s ease, height .2s ease; }
  .home-actions--base.home-actions--fixed-mobile .home-action__label { transition: font-size .2s ease; }
  .home-actions--base.home-actions--fixed-mobile.home-actions--compact .home-action { min-height: 56px; gap: 2px; padding: 3px; }
  .home-actions--base.home-actions--fixed-mobile.home-actions--compact .home-action__icon { width: 19px; height: 19px; }
  .home-actions--base.home-actions--fixed-mobile.home-actions--compact .home-action__label { font-size: .8rem; }
  .home-actions--base.home-actions--fixed-mobile.home-actions--icon-only .home-action { min-height: 44px; gap: 0; padding: 8px 3px; }
  .home-actions--base.home-actions--fixed-mobile.home-actions--icon-only .home-action__icon { width: 22px; height: 22px; }
  .home-actions--base.home-actions--fixed-mobile.home-actions--icon-only .home-action__copy { display: none; }
}
@media (forced-colors: active) {
  .home-actions .home-action { border: 1px solid LinkText; }
  .home-action__icon { forced-color-adjust: none; background: LinkText; }
}
</style>
