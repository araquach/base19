<template>
  <main class="gift-vouchers">
    <div class="voucher-layout">
      <h1 class="title-new voucher-title">Base Hairdressing Gift Vouchers</h1>
      <picture class="voucher-photo">
        <source media="(min-width: 769px)" srcset="/dist/gift_voucher/base_gift_wide.png" width="1536" height="1024">
        <img src="/dist/gift_voucher/base_gift_square.jpg" width="1080" height="1080" alt="Base Hairdressing gift card">
      </picture>
      <div class="voucher-options">
        <section>
          <h2 class="title-new-mid is-size-4">Pick up a gift card in the salon</h2>
          <p>Know someone who loves having their hair done? Pop into Base Hairdressing and we’ll load a gift card with whatever amount you’d like to give. You’ll have something to hand them in person, and they’ll have their next salon visit to look forward to.</p>
          <router-link :to="{ name: 'contact' }" class="button is-white">Find the salon</router-link>
        </section>
        <section class="voucher-email">
          <h2 class="title-new-mid is-size-4">Send a voucher by email</h2>
          <p>You can also send a little treat straight to their inbox. Choose an amount, add a personal message and we’ll email their gift voucher to them.</p>
          <a href="https://www.phorest.com/salon/basehairacademy/buy/voucher" class="digital-link">Buy a digital gift voucher</a>
        </section>
      </div>
    </div>
  </main>
</template>

<style scoped>
.gift-vouchers {
  background: #16181c;
  color: #fff;
  padding: 6rem clamp(1.25rem, 4vw, 3rem) 3rem;
}

.voucher-layout {
  display: grid;
  gap: 1.25rem;
  max-width: 72rem;
  margin: 0 auto;
}

.gift-vouchers h1,
.gift-vouchers h2 {
  color: inherit;
  margin: 0;
}

.voucher-title {
  font-size: clamp(1.75rem, 4vw, 3rem);
}

.voucher-photo,
.voucher-photo img {
  display: block;
  width: 100%;
}

.voucher-photo img {
  height: auto;
}

.voucher-options p {
  margin: 0.5rem 0 1rem;
  line-height: 1.55;
}

.voucher-options .button {
  width: 100%;
  min-height: 2.75rem;
  height: auto;
  white-space: normal;
}

.voucher-email {
  margin-top: 1.5rem;
  padding-top: 1.25rem;
  border-top: 1px solid #505665;
}

.digital-link {
  display: inline-block;
  padding: 0.5rem 0;
  color: inherit;
  text-decoration: underline;
  text-underline-offset: 0.2em;
}

@media (min-width: 769px) {
  .voucher-layout {
    grid-template-columns: minmax(0, 1.25fr) minmax(0, 1fr);
    grid-template-areas: "photo title" "photo options";
    column-gap: clamp(1.5rem, 3vw, 3rem);
    row-gap: 1rem;
  }

  .voucher-title {
    grid-area: title;
    align-self: end;
  }

  .voucher-photo {
    grid-area: photo;
    align-self: center;
  }

  .voucher-options {
    grid-area: options;
  }

  .voucher-options .button {
    width: auto;
  }
}
</style>
