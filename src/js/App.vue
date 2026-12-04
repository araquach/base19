<template>
    <div class="app-shell">
      <div v-if="!isLinkTree">
        <Navbar/>
      </div>
        <RouterView/>
        <div class="mobile-actions-bar">
          <HomeActions salon="base" :compact="!isHomeTop" :icon-only="showIconOnly" fixed-mobile />
        </div>
    </div>
</template>

<script>
import Navbar from './components/layout/Navbar'
import Main from './components/layout/Main'
import HomeActions from './components/HomeActions'

export default {
    components: {Navbar, Main, HomeActions},

    data() {
      return { scrolledPastIntro: false, hideActionLabels: false, lastScrollY: 0 }
    },

    computed: {
      isHomePage() {
        return this.$route.name === 'main' || this.$route.name === 'home'
      },
      isHomeTop() {
        return this.isHomePage && !this.scrolledPastIntro
      },
      showIconOnly() {
        return !this.isHomePage && this.hideActionLabels
      },
      isLinkTree() {
        if (this.$route.name === 'link-tree') {
          return true
        }
      }
    },

    created() {
      this.$store.dispatch('loadNewsItems')
      this.$store.commit('UPDATE_SALON', {
        id: 3,
        name: 'Base Hairdressing',
        logo: 'https://9dd4398ac4d52ba12cab-f1aee8fa44b57276f7c290953cbe1cf5.ssl.cf5.rackcdn.com/logos/base.png',
        image: '/dist/img/logos/base.png'
      })
    },

    watch: {
      $route() {
        this.hideActionLabels = false
        this.lastScrollY = window.scrollY
        this.$nextTick(this.updateScrollState)
      }
    },

    mounted() {
      this.updateScrollState()
      window.addEventListener('scroll', this.updateScrollState, { passive: true })
    },

    beforeDestroy() {
      window.removeEventListener('scroll', this.updateScrollState)
    },

    methods: {
      updateScrollState() {
        const scrollY = Math.max(0, window.scrollY)
        this.scrolledPastIntro = scrollY > 48

        if (this.isHomePage || scrollY <= 16) {
          this.hideActionLabels = false
          this.lastScrollY = scrollY
          return
        }

        const movement = scrollY - this.lastScrollY
        if (Math.abs(movement) >= 8) {
          this.hideActionLabels = movement > 0
          this.lastScrollY = scrollY
        }
      }
    }
}
</script>
