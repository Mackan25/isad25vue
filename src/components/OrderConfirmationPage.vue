<template>
  <div class="confirmation-page">
    <div class="confirmation-content">
      <h2>Order Confirmed</h2>
      <p>Thank you for your order! We have received it.</p>

      <div class="summary" v-if="order">
        <p><strong>Delivery type:</strong> {{ deliveryTypeLabel }}</p>
        <p><strong>Items:</strong> {{ itemCount }}</p>
        <p><strong>Total:</strong> {{ order.total }}kr</p>
        <p v-if="order.instructions"><strong>Special request:</strong> "{{ order.instructions }}"</p>
      </div>

      <button class="home-btn" @click="goHome">Back to Home</button>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue';

const props = defineProps({
  order: {
    type: Object,
    default: null
  }
});

const emit = defineEmits(['navigate']);

const itemCount = computed(() => {
  if (!props.order?.items) return 0;
  return props.order.items.reduce((total, item) => total + (item.quantity || 0), 0);
});

const deliveryTypeLabel = computed(() => {
  if (!props.order?.deliveryMethod) return '';
  return props.order.deliveryMethod === 'delivery' ? 'Home delivery' : props.order.deliveryMethod;
});

const goHome = () => {
  emit('navigate', 'home');
};
</script>

<style scoped>
.confirmation-page {
  min-height: 80vh;
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  z-index: 2;
}

.confirmation-content {
  background-color: rgba(51, 51, 51, 0.9);
  color: white;
  padding: 40px;
  border-radius: 12px;
  max-width: 560px;
  width: 100%;
  text-align: center;
}

.confirmation-content h2 {
  margin: 0 0 12px 0;
  font-size: 34px;
}

.confirmation-content > p {
  margin: 0 0 24px 0;
  color: #ddd;
}

.summary {
  background-color: #2a2a2a;
  border-radius: 8px;
  padding: 16px;
  margin-bottom: 24px;
  text-align: left;
}

.summary p {
  margin: 0 0 8px 0;
}

.summary p:last-child {
  margin-bottom: 0;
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
