<template>
  <div class="login-page">
    <div class="login-content">
      <h2>Login</h2>
      <h4>
        Currently there is no login feature available because this is a startup company,
        but user accounts will be added in the future!
      </h4>
      <h4>
        You will be able to:
      </h4>
      <ul class="feature-list">
        <li>Save your favorite orders</li>
        <li>Get user specific discounts</li>
        <li>Speed up the checkout by saving your details</li>
      </ul>
      <h4>
        Thank you for your understanding!
      </h4>
      <button class="home-btn" @click="goBack">Go Back</button>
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
.login-page {
  min-height: 80vh;
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  z-index: 2;
}

.login-content {
  background-color: rgba(51, 51, 51, 0.9);
  color: white;
  padding: 40px;
  border-radius: 12px;
  max-width: 560px;
  width: 100%;
  text-align: center;
}

.login-content h2 {
  margin: 0 0 12px 0;
  font-size: 34px;
}

.login-content p {
  margin: 0 0 24px 0;
  color: #ddd;
  line-height: 1.5;
  font-size: 16px;
}

.feature-list {
  margin: 0 0 24px 0;
  padding-left: 22px;
  color: #ddd;
  text-align: left;
}

.feature-list li {
  margin-bottom: 8px;
}

.home-btn {
  background-color: #ff6b6b;
  color: white;
  border: none;
  padding: 12px 28px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: bold;
  font-size: 16px;
  transition: background-color 0.3s ease;
}

.home-btn:hover {
  background-color: #ff5252;
}
</style>
