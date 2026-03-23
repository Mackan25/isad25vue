<template>
  <div class="contact-page">
    <div class="contact-content">
      <h2>Contact Us</h2>
      <p>Have a question about your order? Reach out and we will help you.</p>
      <div class="contact-details">
        <p><strong>Email:</strong> contact@foodelicious.com</p>
        <p><strong>Phone:</strong> +46 8 123 45 67</p>
        <p><strong>Address:</strong> Storgatan 12, Karlstad</p>
      </div>
      <button class="back-btn" @click="goBack">Go Back</button>
    </div>
  </div>
</template>

<script setup>
const emit = defineEmits(['go-back']);

const goBack = () => {
  emit('go-back');
};
</script>

<style scoped>
.contact-page {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 80vh;
  position: relative;
  z-index: 2;
}

.contact-content {
  background-color: rgba(51, 51, 51, 0.9);
  color: white;
  padding: 40px;
  border-radius: 12px;
  max-width: 520px;
  width: 100%;
}

.contact-content h2 {
  margin: 0 0 12px 0;
  font-size: 32px;
}

.contact-content > p {
  margin: 0 0 24px 0;
  color: #ddd;
}

.contact-details p {
  margin: 0 0 10px 0;
  font-size: 16px;
}

.back-btn {
  margin-top: 16px;
  background-color: #333;
  color: white;
  border: 1px solid #555;
  padding: 12px 24px;
  border-radius: 8px;
  cursor: pointer;
  font-size: 16px;
  transition: background-color 0.3s ease;
}

.back-btn:hover {
  background-color: #444;
}
</style>
