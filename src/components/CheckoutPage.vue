<template>
  <div class="checkout-page">
    <div class="checkout-container">
      <h2>Delivery Options</h2>
      <p>How would you like to receive your order?</p>
      
      <div class="options">
        <label class="option-card" :class="{ selected: deliveryMethod === 'pickup' }">
          <input type="radio" v-model="deliveryMethod" value="pickup" />
          <div class="option-content">
            <h3>Pickup</h3>
            <p>Pick up your order at Storgatan 12, Karlstad</p>
            <p class="time">Ready in 30 minutes</p>
          </div>
        </label>

        <label class="option-card" :class="{ selected: deliveryMethod === 'delivery' }">
          <input type="radio" v-model="deliveryMethod" value="delivery" />
          <div class="option-content">
            <h3>Home Delivery</h3>
            <p>Get your order delivered to your home</p>
            <p class="time">Delivery in 45 minutes</p>
          </div>
        </label>
      </div>

      <div v-if="deliveryMethod === 'delivery'" class="delivery-form">
        <h3>Delivery Address</h3>
        <div class="form-group">
          <label>Street Address</label>
          <input v-model="address" type="text" placeholder="Enter your street address" :class="{ 'input-error': errors.address }" />
          <span v-if="errors.address" class="error-msg">{{ errors.address }}</span>
        </div>
        <div class="form-group">
          <label>Phone Number</label>
          <input v-model="phone" type="tel" placeholder="Enter your phone number" :class="{ 'input-error': errors.phone }" />
          <span v-if="errors.phone" class="error-msg">{{ errors.phone }}</span>
        </div>
      </div>

      <div class="form-group">
        <label>Special Instructions (Optional)</label>
        <textarea v-model="instructions" placeholder="Add any special requests..." rows="3"></textarea>
      </div>

      <div class="payment-section">
        <h3>Payment Method</h3>
        <div class="options">
          <label class="option-card" :class="{ selected: paymentMethod === 'card' }">
            <input type="radio" v-model="paymentMethod" value="card" />
            <div class="option-content">
              <h3>Card</h3>
              <p>Pay with debit or credit card</p>
            </div>
          </label>
          <label class="option-card" :class="{ selected: paymentMethod === 'swish' }">
            <input type="radio" v-model="paymentMethod" value="swish" />
            <div class="option-content">
              <h3>Swish</h3>
              <p>Pay instantly with Swish</p>
            </div>
          </label>
        </div>
      </div>

      <div v-if="paymentMethod === 'card'" class="delivery-form">
        <h3>Card Details</h3>
        <div class="form-group">
          <label>Cardholder Name</label>
          <input v-model="cardholderName" type="text" placeholder="Name on card" :class="{ 'input-error': errors.cardholderName }" />
          <span v-if="errors.cardholderName" class="error-msg">{{ errors.cardholderName }}</span>
        </div>
        <div class="form-group">
          <label>Card Number</label>
          <input v-model="cardNumber" type="text" inputmode="numeric" placeholder="1234 5678 9012 3456" :class="{ 'input-error': errors.cardNumber }" />
          <span v-if="errors.cardNumber" class="error-msg">{{ errors.cardNumber }}</span>
        </div>
        <div class="card-row">
          <div class="form-group">
            <label>Expiry Date</label>
            <input v-model="expiryDate" type="text" placeholder="MM/YY" :class="{ 'input-error': errors.expiryDate }" />
            <span v-if="errors.expiryDate" class="error-msg">{{ errors.expiryDate }}</span>
          </div>
          <div class="form-group">
            <label>CVC</label>
            <input v-model="cvc" type="text" inputmode="numeric" placeholder="123" :class="{ 'input-error': errors.cvc }" />
            <span v-if="errors.cvc" class="error-msg">{{ errors.cvc }}</span>
          </div>
        </div>
      </div>

      <div v-if="paymentMethod === 'swish'" class="delivery-form">
        <h3>Swish Details</h3>
        <div class="form-group">
          <label>Swish Phone Number</label>
          <input v-model="swishPhone" type="tel" inputmode="numeric" placeholder="07X XXX XX XX" :class="{ 'input-error': errors.swishPhone }" />
          <span v-if="errors.swishPhone" class="error-msg">{{ errors.swishPhone }}</span>
        </div>
      </div>

      <div class="order-summary">
        <h3>Order Summary</h3>
        <ul v-if="cartItems.length > 0" class="summary-list">
          <li v-for="(item, index) in cartItems" :key="`${item.title}-${index}`">
            {{ item.quantity || 1 }}x {{ item.title }}
          </li>
        </ul>
        <p v-else>No items in cart.</p>
        <p><strong>Total: {{ cartTotal }}kr</strong></p>
      </div>

      <div class="actions">
        <button type="button" class="confirm-btn" @click="confirmOrder">Confirm Order</button>
        <button type="button" class="back-btn" @click="goBack">Go Back</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

const props = defineProps({
  items: {
    type: Array,
    default: () => []
  }
});

const emit = defineEmits(['navigate', 'confirm']);

const deliveryMethod = ref('pickup');
const address = ref('');
const phone = ref('');
const instructions = ref('');
const paymentMethod = ref('card');
const cardholderName = ref('');
const cardNumber = ref('');
const expiryDate = ref('');
const cvc = ref('');
const swishPhone = ref('');
const errors = ref({});

const validate = () => {
  const e = {};

  if (deliveryMethod.value === 'delivery') {
    if (!address.value.trim()) e.address = 'Street address is required.';
    if (!phone.value.trim()) e.phone = 'Phone number is required.';
  }

  if (paymentMethod.value === 'card') {
    if (!cardholderName.value.trim()) e.cardholderName = 'Cardholder name is required.';
    if (!cardNumber.value.trim()) e.cardNumber = 'Card number is required.';
    if (!expiryDate.value.trim()) e.expiryDate = 'Expiry date is required.';
    if (!cvc.value.trim()) e.cvc = 'CVC is required.';
  }

  if (paymentMethod.value === 'swish') {
    if (!swishPhone.value.trim()) e.swishPhone = 'Swish phone number is required.';
  }

  errors.value = e;
  return Object.keys(e).length === 0;
};

const cartItems = computed(() => props.items);

const cartTotal = computed(() => {
  return cartItems.value.reduce((total, item) => {
    const price = parseFloat(item.price.replace('$', ''));
    return total + (price * item.quantity);
  }, 0).toFixed(2);
});

const confirmOrder = () => {
  if (!validate()) return;

  const trimmedInstructions = instructions.value.trim();

  const orderData = {
    deliveryMethod: deliveryMethod.value,
    address: deliveryMethod.value === 'delivery' ? address.value : null,
    phone: deliveryMethod.value === 'delivery' ? phone.value : null,
    paymentMethod: paymentMethod.value,
    items: cartItems.value,
    total: cartTotal.value
  };

  if (trimmedInstructions) {
    orderData.instructions = trimmedInstructions;
  }
  
  emit('confirm', orderData);
  emit('navigate', 'confirmation');
};

const goBack = () => {
  emit('navigate', 'cart');
};
</script>

<style scoped>
.checkout-page {
  min-height: 80vh;
  padding: 40px 20px;
  position: relative;
  z-index: 2;
}

.checkout-container {
  max-width: 600px;
  margin: 0 auto;
  background-color: rgba(51, 51, 51, 0.9);
  padding: 40px;
  border-radius: 12px;
  color: white;
}

.checkout-container h2 {
  font-size: 32px;
  margin: 0 0 8px 0;
}

.checkout-container > p {
  margin: 0 0 32px 0;
  color: #ddd;
}

.options {
  display: flex;
  flex-direction: column;
  gap: 16px;
  margin-bottom: 32px;
}

.option-card {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 16px;
  background-color: #222;
  border-radius: 8px;
  border: 2px solid #444;
  cursor: pointer;
  transition: all 0.3s ease;
}

.option-card:hover {
  border-color: #52c41a;
  background-color: #2a2a2a;
}

.option-card.selected {
  border-color: #52c41a;
  background-color: rgba(82, 196, 26, 0.1);
}

.option-card input[type="radio"] {
  width: 20px;
  height: 20px;
  cursor: pointer;
  flex-shrink: 0;
}

.option-content {
  flex: 1;
}

.option-content h3 {
  margin: 0 0 4px 0;
  font-size: 18px;
}

.option-content p {
  margin: 0 0 4px 0;
  color: #ccc;
  font-size: 14px;
}

.option-content p.time {
  color: #96b7ff;
  font-weight: bold;
  font-size: 12px;
}

.payment-section {
  margin-bottom: 24px;
}

.payment-section h3 {
  margin: 0 0 12px 0;
  font-size: 18px;
}

.delivery-form {
  background-color: #2a2a2a;
  padding: 20px;
  border-radius: 8px;
  margin-bottom: 24px;
}

.delivery-form h3 {
  margin: 0 0 16px 0;
  font-size: 18px;
}

.card-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}

.form-group {
  margin-bottom: 16px;
}

.form-group label {
  display: block;
  margin-bottom: 8px;
  color: #fff;
  font-weight: bold;
}

.form-group input,
.form-group textarea {
  width: 100%;
  box-sizing: border-box;
  padding: 12px;
  background-color: #333;
  color: white;
  border: 1px solid #555;
  border-radius: 4px;
  font-family: inherit;
  font-size: 14px;
}

.form-group textarea {
  height: 96px;
  resize: none;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #ff6b6b;
  background-color: #3a3a3a;
}

.form-group input::placeholder,
.form-group textarea::placeholder {
  color: #999;
}

.input-error {
  border-color: #ff6b6b !important;
  background-color: rgba(255, 107, 107, 0.08) !important;
}

.error-msg {
  display: block;
  margin-top: 4px;
  color: #ff6b6b;
  font-size: 12px;
}

.order-summary {
  background-color: #2a2a2a;
  padding: 16px;
  border-radius: 8px;
  margin-bottom: 24px;
}

.order-summary h3 {
  margin: 0 0 12px 0;
  font-size: 16px;
}

.order-summary p {
  margin: 0;
  color: #ff6b6b;
  font-weight: bold;
}

.summary-list {
  margin: 0 0 12px 0;
  padding-left: 18px;
  color: #ddd;
}

.summary-list li {
  margin-bottom: 6px;
}

.actions {
  display: flex;
  gap: 12px;
  flex-direction: column;
}

.confirm-btn {
  background-color: #52c41a;
  color: white;
  border: none;
  padding: 14px 30px;
  font-size: 16px;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.3s ease;
  font-weight: bold;
}

.confirm-btn:hover {
  background-color: #45a017;
}

.back-btn {
  background-color: #333;
  color: white;
  border: 1px solid #555;
  padding: 14px 30px;
  font-size: 16px;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.back-btn:hover {
  background-color: #444;
}
</style>