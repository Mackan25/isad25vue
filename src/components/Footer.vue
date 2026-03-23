<template>
  <footer class="footer">
    <div class="footer-content">
      <div class="contact-details">
        <h3>Contact Us</h3>
        <p>Foodelicious</p>
        <p>Phone: +46 8 123 45 67</p>
        <p>Email: hello@foodelicious.se</p>
      </div>

      <nav class="footer-nav" aria-label="Footer navigation">
        <a href="#" @click.prevent="navigate('home')">Home</a>
        <a href="#" @click.prevent="navigate('menu')">Menu</a>
        <a href="#" @click.prevent="navigate('cart')">Cart</a>
        <a href="#" @click.prevent="navigate('contact')">Contact</a>
      </nav>
    </div>
  </footer>
</template>

<script setup>
const emit = defineEmits(['navigate']);

const navigate = (page) => {
  emit('navigate', page);
};
</script>

<style scoped>
.footer {
  position: relative;
  z-index: 2;
  margin-top: 40px;
  background-color: rgba(34, 34, 34, 0.95);
  color: white;
  border-radius: 12px;
}

.footer-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 24px;
  display: flex;
  justify-content: space-between;
  gap: 24px;
  flex-wrap: wrap;
}

.contact-details h3 {
  margin: 0 0 10px 0;
  font-size: 20px;
}

.contact-details p {
  margin: 0 0 8px 0;
  color: #ddd;
}

.footer-nav {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.footer-nav a {
  color: white;
  text-decoration: none;
  font-size: 16px;
}

.footer-nav a:hover {
  text-decoration: underline;
}
</style>
