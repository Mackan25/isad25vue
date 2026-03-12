<script setup>
import { computed, ref } from 'vue';
import Header from './components/Header.vue';
import Sidebar from './components/Sidebar.vue';
import HomePage from './components/HomePage.vue';
import MenuPage from './components/MenuPage.vue';
import CartPage from './components/CartPage.vue';
import CheckoutPage from './components/CheckoutPage.vue';
import ContactPage from './components/ContactPage.vue';
import OrderConfirmationPage from './components/OrderConfirmationPage.vue';
import LoginPage from './components/LoginPage.vue';

const sidebarOpen = ref(false);
const currentPage = ref('home');
const previousPage = ref(null);
const cartItems = ref([]);
const latestOrder = ref(null);

const cartItemCount = computed(() => {
  return cartItems.value.reduce((total, item) => total + (item.quantity || 0), 0);
});

const toggleSidebar = (isOpen) => {
  sidebarOpen.value = isOpen;
};

const closeSidebar = () => {
  sidebarOpen.value = false;
};

const navigateTo = (page) => {
  if (page !== currentPage.value) {
    previousPage.value = currentPage.value;
  }
  currentPage.value = page;
};

const addToCart = (item) => {
  const normalizedIngredients = [...(item.ingredients || [])].sort();
  const existingItem = cartItems.value.find((cartItem) => {
    const cartIngredients = [...(cartItem.ingredients || [])].sort();
    return cartItem.title === item.title && JSON.stringify(cartIngredients) === JSON.stringify(normalizedIngredients);
  });

  if (existingItem) {
    existingItem.quantity++;
  } else {
    cartItems.value.push({ ...item, ingredients: normalizedIngredients, quantity: 1 });
  }
};

const handleCartUpdate = ({ index, action }) => {
  if (action === 'increment') {
    cartItems.value[index].quantity++;
  } else if (action === 'decrement') {
    cartItems.value[index].quantity--;
  } else if (action === 'remove') {
    cartItems.value.splice(index, 1);
  }
};

const handleCartClick = () => {
  navigateTo('cart');
};

const handleHomeClick = () => {
  closeSidebar();
  navigateTo('home');
};

const handleOrderConfirm = (orderData) => {
  latestOrder.value = orderData;
  cartItems.value = [];
  navigateTo('confirmation');
};

const handleLoginClick = () => {
  closeSidebar();
  navigateTo('login');
};

const handleLoginBack = () => {
  closeSidebar();
  if (previousPage.value && previousPage.value !== 'login') {
    navigateTo(previousPage.value);
    return;
  }
  navigateTo('home');
};
</script>

<template>
  <div class="app">
    <Header title="Foodelicious" @toggle="toggleSidebar" @cart-click="handleCartClick" @home-click="handleHomeClick" @login-click="handleLoginClick" :cartCount="cartItemCount" :menuOpen="sidebarOpen" />
    <Sidebar :isOpen="sidebarOpen" @close="closeSidebar" @navigate="navigateTo" />
    <HomePage v-if="currentPage === 'home'" @navigate="navigateTo" />
    <MenuPage v-if="currentPage === 'menu'" :cartCount="cartItemCount" @add-to-cart="addToCart" @navigate="navigateTo" />
    <CartPage v-if="currentPage === 'cart'" :items="cartItems" @update="handleCartUpdate" @navigate="navigateTo" />
    <CheckoutPage v-if="currentPage === 'checkout'" :items="cartItems" @navigate="navigateTo" @confirm="handleOrderConfirm" />
    <LoginPage v-if="currentPage === 'login'" @go-back="handleLoginBack" />
    <ContactPage v-if="currentPage === 'contact'" />
    <OrderConfirmationPage v-if="currentPage === 'confirmation'" :order="latestOrder" @navigate="navigateTo" />
  </div>
</template>

<style scoped>
.app {
  padding: 104px 24px 24px;
  font-family: Avenir, Helvetica, Arial, sans-serif;
  background-image: url('./img/pizzabackground.jpg');
  background-size: cover;
  background-position: center;
  background-attachment: fixed;
  min-height: 100vh;
  position: relative;
}

.app::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0, 0, 0, 0.4);
  z-index: 1;
}
</style>

<style>
html,
body,
#app {
  margin: 0;
  padding: 0;
  width: 100%;
  min-height: 100%;
}

body {
  background-color: #000;
}
</style>
