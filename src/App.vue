<script setup>
import { computed, ref, watch } from 'vue';
import Header from './components/Header.vue';
import Sidebar from './components/Sidebar.vue';
import HomePage from './components/HomePage.vue';
import MenuPage from './components/MenuPage.vue';
import CartPage from './components/CartPage.vue';
import CheckoutPage from './components/CheckoutPage.vue';
import ContactPage from './components/ContactPage.vue';
import OrderConfirmationPage from './components/OrderConfirmationPage.vue';
import LoginPage from './components/LoginPage.vue';
import ItemCustomizationPage from './components/ItemCustomizationPage.vue';
import Footer from './components/Footer.vue';

const sidebarOpen = ref(false);
const currentPage = ref('home');
const previousPage = ref(null);
const cartItems = ref([]);
const latestOrder = ref(null);
const selectedItem = ref(null);
const loggedInEmail = ref('');
const editingCartIndex = ref(null);
const customizationReturnPage = ref('menu');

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
  const itemBaseIngredients = [...(item.baseIngredients || item.ingredients || [])];
  const normalizedIngredients = [...(item.ingredients || [])].sort();
  const normalizedSpecials = [...(item.specials || [])].sort();
  const normalizedExtras = [...(item.extras || [])].sort();
  const existingItem = cartItems.value.find((cartItem) => {
    const cartIngredients = [...(cartItem.ingredients || [])].sort();
    const cartSpecials = [...(cartItem.specials || [])].sort();
    const cartExtras = [...(cartItem.extras || [])].sort();
    return cartItem.title === item.title
      && cartItem.price === item.price
      && JSON.stringify(cartIngredients) === JSON.stringify(normalizedIngredients)
      && JSON.stringify(cartSpecials) === JSON.stringify(normalizedSpecials)
      && JSON.stringify(cartExtras) === JSON.stringify(normalizedExtras);
  });

  const itemQuantity = item.quantity && item.quantity > 0 ? item.quantity : 1;

  if (existingItem) {
    existingItem.quantity += itemQuantity;
  } else {
    cartItems.value.push({
      ...item,
      baseIngredients: itemBaseIngredients,
      ingredients: normalizedIngredients,
      specials: normalizedSpecials,
      extras: normalizedExtras,
      quantity: itemQuantity
    });
  }
};

const handleItemSelect = (item) => {
  selectedItem.value = {
    ...item,
    baseIngredients: [...(item.baseIngredients || item.ingredients || [])]
  };
  editingCartIndex.value = null;
  customizationReturnPage.value = 'menu';
  navigateTo('customize-item');
};

const handleCartItemEdit = (index) => {
  const currentItem = cartItems.value[index];
  if (!currentItem) return;

  selectedItem.value = {
    ...currentItem,
    baseIngredients: [...(currentItem.baseIngredients || currentItem.ingredients || [])]
  };
  editingCartIndex.value = index;
  customizationReturnPage.value = 'cart';
  navigateTo('customize-item');
};

const handleConfiguredAddToCart = (item) => {
  if (editingCartIndex.value !== null) {
    cartItems.value.splice(editingCartIndex.value, 1);
    editingCartIndex.value = null;
  }

  addToCart(item);
  navigateTo(customizationReturnPage.value);
};

const handleCartUpdate = ({ index, action }) => {
  if (action === 'increment') {
    cartItems.value[index].quantity++;
  } else if (action === 'decrement') {
    cartItems.value[index].quantity--;
  } else if (action === 'remove') {
    cartItems.value.splice(index, 1);
  } else if (action === 'clear') {
    cartItems.value = [];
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

const handleGoBack = () => {
  closeSidebar();
  if (previousPage.value) {
    navigateTo(previousPage.value);
    return;
  }
  navigateTo('home');
};

const handleLoginSuccess = (email) => {
  loggedInEmail.value = email;
};

watch(currentPage, () => {
  window.scrollTo({ top: 0, behavior: 'auto' });
});
</script>

<template>
  <div class="app">
    <Header
      title="Foodelicious"
      :userEmail="loggedInEmail"
      @toggle="toggleSidebar"
      @cart-click="handleCartClick"
      @home-click="handleHomeClick"
      @login-click="handleLoginClick"
      :cartCount="cartItemCount"
      :menuOpen="sidebarOpen"
    />
    <Sidebar :isOpen="sidebarOpen" @close="closeSidebar" @navigate="navigateTo" />
    <HomePage v-if="currentPage === 'home'" @navigate="navigateTo" />
    <MenuPage v-if="currentPage === 'menu'" :cartCount="cartItemCount" @select-item="handleItemSelect" @navigate="navigateTo" />
    <ItemCustomizationPage
      v-if="currentPage === 'customize-item'"
      :item="selectedItem"
      :returnPage="customizationReturnPage"
      @add-to-cart="handleConfiguredAddToCart"
      @navigate="navigateTo"
    />
    <CartPage
      v-if="currentPage === 'cart'"
      :items="cartItems"
      @edit-item="handleCartItemEdit"
      @update="handleCartUpdate"
      @navigate="navigateTo"
    />
    <CheckoutPage v-if="currentPage === 'checkout'" :items="cartItems" @navigate="navigateTo" @confirm="handleOrderConfirm" />
    <LoginPage v-if="currentPage === 'login'" @go-back="handleLoginBack" @login-success="handleLoginSuccess" />
    <ContactPage v-if="currentPage === 'contact'" @go-back="handleGoBack" />
    <OrderConfirmationPage v-if="currentPage === 'confirmation'" :order="latestOrder" @navigate="navigateTo" />
    <Footer @navigate="navigateTo" />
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
