<template>
  <main class="december-page">
    <header class="december-title">
      <h1>December at Base</h1>
    </header>

    <article class="december-copy">
      <p class="december-intro">Christmas is here and the salon is buzzing. December is our busiest month of the year and every chair is in use, so we're asking for a little help to keep things merry for everyone.</p>

      <section>
        <h2>Coming in on your own</h2>
        <p>If you can, please come to your appointment on your own this month. With every chair taken, our seating is really limited and we can't promise there'll be room for anyone who comes along with you.</p>
        <p>If someone's bringing you, they might fancy waiting nearby instead. Two Brothers is just inside Warrington Market, has great coffee and is a good spot to grab a drink whilst you're with us.</p>
      </section>

      <section>
        <h2>Be with us on time</h2>
        <p>December appointments run back to back, so even a few minutes makes a big difference. If you're running late, ring us on <a href="tel:+441925444449">01925 444449</a> as soon as you can and we'll see what we can do. Please don't DM or text, because our stylists won't see it while they're busy with clients.</p>
        <p>For longer services, if you're 15 minutes late we won't be able to go ahead. For shorter services, even 5–10 minutes late may be too late. If we can only fit in a smaller service, you'll still be charged for the one you booked. If we can't fit you in at all, it counts as a no show.</p>
      </section>

      <section>
        <h2>Need to cancel or move?</h2>
        <p>Life gets hectic at Christmas, we totally get it. If you need to cancel or move your appointment, just give us at least 48 hours' notice so someone else can grab the space.</p>
        <p>Cancel or move your appointment within 48 hours and you'll be charged at least 50% of the appointment price. If you don't turn up, you'll be charged the full price. Cancel with at least 48 hours' notice and any deposit you've paid stays with us as credit, ready to use at Base or either of our sister salons.</p>
        <p>You can read our full salon policies <router-link :to="{ name: 'policies' }">here</router-link>.</p>
      </section>

      <section class="december-thanks">
        <h2>Thank you</h2>
        <p>Thanks so much for helping us out this Christmas. It means our team can give every client the time and care they deserve. See you in the salon soon!</p>
        <p>Need to make a change?</p>
        <a href="https://www.phorest.com/salon/basehairacademy/appointments" class="december-book">View or change your appointment</a>
      </section>
    </article>
  </main>
</template>

<style scoped>
.december-page { min-height: 100vh; padding-top: 5rem; background: #16181c; color: #f4f4f1; }
.december-title { max-width: 48rem; margin: 0 auto; padding: clamp(2.5rem, 6vw, 5rem) clamp(1.25rem, 5vw, 3rem) 0; }
.december-title h1 { color: #fff; font: 500 clamp(2.35rem, 6vw, 4rem)/1.12 itc-american-typewriter, serif; margin: 0; }
.december-copy { max-width: 48rem; margin: 0 auto; padding: 1.5rem clamp(1.25rem, 5vw, 3rem) 4rem; }
.december-intro { font-size: clamp(1.2rem, 2.4vw, 1.5rem); line-height: 1.55; }
.december-copy section { padding-top: 1.5rem; margin-top: 1.5rem; border-top: 1px solid #5d6264; }
.december-copy h2 { color: #fff; font-size: clamp(1.5rem, 3vw, 2rem); line-height: 1.2; margin: 0 0 1rem; }
.december-copy p { line-height: 1.68; }
.december-copy a:not(.december-book) { color: #dce9e7; text-decoration: underline; text-underline-offset: .18em; }
.december-book { display: inline-block; margin-top: .35rem; padding: .85rem 1.4rem; background: #dce9e7; color: #172d2e; text-decoration: none; }
.december-book:hover, .december-book:focus-visible { background: #fff; color: #172d2e; }
@media (max-width: 768px) { .december-page { padding-top: 3.25rem; } .december-copy { padding-bottom: 3rem; } }
</style>
