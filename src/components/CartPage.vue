<template>
  <div class="cart-page">
    <div v-if="cart.length === 0" class="empty-cart">
      <h2>Your cart is empty</h2>
      <p>Add some delicious items to get started!</p>
      <button class="continue-btn" @click="goToMenu">Continue Shopping</button>
    </div>
    <div v-else class="cart-content">
      <h2>Shopping Cart</h2>
      <div class="cart-items">
        <div v-for="(item, index) in cart" :key="index" class="cart-item">
          <img :src="item.image" :alt="item.title" class="item-img" />
          <div class="item-info">
            <h3>{{ item.title }}</h3>
            <p>{{ item.price }}</p>
            <div v-if="item.ingredients && item.ingredients.length" class="ingredient-list">
              <small>Ingredients: {{ item.ingredients.join(', ') }}</small>
            </div>
            <div v-if="item.specials && item.specials.length" class="ingredient-list">
              <small>Specials: {{ item.specials.join(', ') }}</small>
            </div>
            <div v-if="item.extras && item.extras.length" class="ingredient-list">
              <small>Extras: {{ item.extras.join(', ') }}</small>
            </div>
          </div>
          <div class="item-quantity">
            <button @click="decrementItem(index)">-</button>
            <span>{{ item.quantity }}</span>
            <button @click="incrementItem(index)">+</button>
          </div>
          <div class="item-actions">
            <button class="edit-btn" @click="editItem(index)">Edit</button>
            <button class="remove-btn" @click="requestRemove(index)">Remove</button>
          </div>
        </div>
      </div>
      <div class="cart-summary">
        <h3>Total: {{ cartTotal }}kr</h3>
        <div class="cart-summary-actions">
          <button class="clear-cart-btn" @click="clearCart">Clear Cart</button>
          <div class="primary-actions">
            <button class="continue-shopping-btn" @click="goToMenu">Continue Shopping</button>
            <button class="checkout-btn" @click="handleCheckout">Checkout & Pay</button>
          </div>
        </div>
      </div>
    </div>

    <div v-if="pendingRemoveIndex !== null" class="confirm-backdrop" @click.self="cancelRemove">
      <div class="confirm-dialog">
        <h3>Are you sure?</h3>
        <p>This will remove all the items of this type from your cart.</p>
        <div class="confirm-actions">
          <button class="confirm-remove-btn" @click="confirmRemove">Yes, remove</button>
          <button class="cancel-remove-btn" @click="cancelRemove">No, keep item(s)</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed, ref } from 'vue';

const props = defineProps({
  items: {
    type: Array,
    default: () => []
  }
});

const emit = defineEmits(['update', 'navigate', 'edit-item']);

const cart = computed(() => props.items);
const pendingRemoveIndex = ref(null);

const cartTotal = computed(() => {
  return cart.value.reduce((total, item) => {
    const price = parseFloat(item.price.replace('$', ''));
    return total + (price * item.quantity);
  }, 0).toFixed(2);
});

const incrementItem = (index) => {
  emit('update', { index, action: 'increment' });
};

const decrementItem = (index) => {
  const quantity = cart.value[index].quantity;
  if (quantity > 1) {
    emit('update', { index, action: 'decrement' });
  }
};

const requestRemove = (index) => {
  pendingRemoveIndex.value = index;
};

const editItem = (index) => {
  emit('edit-item', index);
};

const confirmRemove = () => {
  if (pendingRemoveIndex.value !== null) {
    emit('update', { index: pendingRemoveIndex.value, action: 'remove' });
  }
  pendingRemoveIndex.value = null;
};

const cancelRemove = () => {
  pendingRemoveIndex.value = null;
};

const goToMenu = () => {
  emit('navigate', 'menu');
};

const handleCheckout = () => {
  emit('navigate', 'checkout');
};

const clearCart = () => {
  emit('update', { action: 'clear' });
};
</script>

<style scoped>
.cart-page {
  min-height: 80vh;
  padding: 40px 20px;
  position: relative;
  z-index: 2;
}

.empty-cart {
  text-align: center;
  background-color: rgba(51, 51, 51, 0.9);
  padding: 60px 40px;
  border-radius: 16px;
  max-width: 500px;
  margin: 0 auto;
  color: white;
}

.empty-cart h2 {
  font-size: 32px;
  margin: 0 0 16px 0;
}

.empty-cart p {
  font-size: 16px;
  margin: 0 0 24px 0;
  color: #ddd;
}

.continue-btn {
  background-color: #ff6b6b;
  color: white;
  border: none;
  padding: 12px 32px;
  font-size: 16px;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.continue-btn:hover {
  background-color: #ff5252;
}

.cart-content {
  max-width: 900px;
  margin: 0 auto;
}

.cart-content h2 {
  color: white;
  margin-bottom: 24px;
  font-size: 32px;
}

.cart-items {
  background-color: rgba(51, 51, 51, 0.9);
  border-radius: 12px;
  padding: 20px;
  margin-bottom: 24px;
}

.cart-item {
  display: grid;
  grid-template-columns: 80px 1fr auto auto;
  gap: 16px;
  padding: 16px;
  background-color: #222;
  border-radius: 8px;
  margin-bottom: 12px;
  color: white;
  align-items: start;
}

.cart-item > .item-actions {
  display: flex;
  gap: 8px;
  align-items: center;
}

.item-img {
  width: 80px;
  height: 80px;
  border-radius: 8px;
  object-fit: cover;
  flex-shrink: 0;
}

.item-info {
  flex: 1;
}

.item-info h3 {
  margin: 0 0 8px 0;
  font-size: 18px;
}

.item-info p {
  margin: 0 0 8px 0;
  color: #ff6b6b;
  font-weight: bold;
}

.ingredient-list {
  margin: 8px 0 0 0;
}

.ingredient-list small {
  color: #ccc;
  display: block;
  word-break: break-word;
}

.item-quantity {
  display: flex;
  align-items: center;
  gap: 12px;
}

.item-quantity button {
  background-color: #333;
  color: white;
  border: 1px solid #555;
  width: 32px;
  height: 32px;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.item-quantity button:hover {
  background-color: #444;
}

.item-quantity span {
  min-width: 30px;
  text-align: center;
}

.item-actions {
  display: flex;
  gap: 8px;
  margin-top: 12px;
}

.remove-btn {
  background-color: #ff6b6b;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.remove-btn:hover {
  background-color: #ff5252;
}

.edit-btn {
  background-color: #333;
  color: white;
  border: 1px solid #555;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.edit-btn:hover {
  background-color: #444;
}

.cart-summary {
  background-color: rgba(51, 51, 51, 0.9);
  padding: 24px;
  border-radius: 12px;
  text-align: right;
  color: white;
}

.cart-summary h3 {
  margin: 0 0 24px 0;
  font-size: 28px;
  color: #ff6b6b;
}

.cart-summary-actions {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.primary-actions {
  display: flex;
  align-items: center;
  gap: 12px;
}

.checkout-btn {
  background-color: #52c41a;
  color: white;
  border: none;
  padding: 12px 32px;
  font-size: 16px;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.3s ease;
  font-weight: bold;
}

.checkout-btn:hover {
  background-color: #45a017;
}

.continue-shopping-btn {
  background-color: #333;
  color: white;
  border: 1px solid #555;
  padding: 12px 32px;
  font-size: 16px;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.continue-shopping-btn:hover {
  background-color: #444;
}

.clear-cart-btn {
  background-color: transparent;
  color: #ddd;
  border: 1px solid #666;
  padding: 10px 20px;
  font-size: 14px;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.3s ease, color 0.3s ease;
}

.clear-cart-btn:hover {
  background-color: #3a3a3a;
  color: #fff;
}

.confirm-backdrop {
  position: fixed;
  inset: 0;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.confirm-dialog {
  width: 320px;
  background-color: #2a2a2a;
  border: 1px solid #555;
  border-radius: 10px;
  padding: 20px;
  color: white;
}

.confirm-dialog h3 {
  margin: 0 0 10px 0;
}

.confirm-dialog p {
  margin: 0 0 16px 0;
  color: #ddd;
}

.confirm-actions {
  display: flex;
  gap: 8px;
  justify-content: flex-end;
}

.confirm-remove-btn {
  background-color: #ff6b6b;
  color: white;
  border: none;
  padding: 8px 12px;
  border-radius: 6px;
  cursor: pointer;
}

.cancel-remove-btn {
  background-color: #333;
  color: white;
  border: 1px solid #555;
  padding: 8px 12px;
  border-radius: 6px;
  cursor: pointer;
}
</style>