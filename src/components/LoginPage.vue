<template>
  <div class="login-page">
    <div class="login-card">
      <h2>Welcome Back</h2>
      <p class="subtitle">Sign in to access your account</p>

      <form class="login-form" @submit.prevent="submitLogin">
        <div class="form-group">
          <label for="email">Email</label>
          <input
            id="email"
            v-model="email"
            type="email"
            placeholder="name@email.com"
            :class="{ 'input-error': errors.email }"
          />
          <span v-if="errors.email" class="error-msg">{{ errors.email }}</span>
        </div>

        <div class="form-group">
          <label for="password">Password</label>
          <input
            id="password"
            v-model="password"
            type="password"
            placeholder="Enter your password"
            :class="{ 'input-error': errors.password }"
          />
          <span v-if="errors.password" class="error-msg">{{ errors.password }}</span>
        </div>

        <button type="submit" class="login-btn">Sign In</button>
        <button type="button" class="secondary-btn" @click="goBack">Back</button>

        <p v-if="statusMessage" class="status-msg">{{ statusMessage }}</p>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const emit = defineEmits(['go-back', 'login-success']);

const email = ref('');
const password = ref('');
const errors = ref({});
const statusMessage = ref('');

const validate = () => {
  const nextErrors = {};

  if (!email.value.trim()) {
    nextErrors.email = 'Email is required.';
  }

  if (!password.value.trim()) {
    nextErrors.password = 'Password is required.';
  }

  errors.value = nextErrors;
  return Object.keys(nextErrors).length === 0;
};

const submitLogin = () => {
  if (!validate()) return;

  emit('login-success', email.value.trim());
  emit('go-back');
};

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

.login-card {
  background-color: rgba(51, 51, 51, 0.9);
  color: white;
  padding: 40px;
  border-radius: 12px;
  max-width: 440px;
  width: 100%;
}

.login-card h2 {
  margin: 0;
  font-size: 32px;
}

.subtitle {
  margin: 8px 0 24px;
  color: #ddd;
}

.login-form {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.form-group label {
  font-weight: bold;
}

.form-group input {
  width: 100%;
  box-sizing: border-box;
  padding: 12px;
  border: 1px solid #555;
  border-radius: 8px;
  background-color: #333;
  color: white;
  font-size: 14px;
}

.form-group input:focus {
  outline: none;
  border-color: #52c41a;
}

.input-error {
  border-color: #ff6b6b !important;
}

.error-msg {
  color: #ff6b6b;
  font-size: 12px;
}

.login-btn {
  background-color: #52c41a;
  color: white;
  border: none;
  padding: 12px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: bold;
  font-size: 16px;
  transition: background-color 0.3s ease;
}

.login-btn:hover {
  background-color: #45a017;
}

.secondary-btn {
  background-color: #333;
  color: white;
  border: 1px solid #555;
  padding: 12px;
  border-radius: 8px;
  cursor: pointer;
  font-size: 16px;
}

.secondary-btn:hover {
  background-color: #444;
}

.status-msg {
  margin: 2px 0 0;
  color: #ddd;
  font-size: 13px;
}
</style>
