<template>
  <div class="menu-page">
    <div class="menu-section">
      <h3 class="section-title">Pizzas</h3>
      <div class="cards-container">
        <FoodCard
          v-for="(food, index) in pizzaItems"
          :key="`pizza-${index}`"
          :title="food.title"
          :description="food.description"
          :image="food.image"
          :price="food.price"
          :ingredients="food.ingredients"
          @add-to-cart="addToCart"
        />
      </div>
    </div>

    <div class="section-divider"></div>

    <div class="menu-section">
      <h3 class="section-title">Drinks</h3>
      <div class="cards-container">
        <FoodCard
          v-for="(food, index) in drinkItems"
          :key="`drink-${index}`"
          :title="food.title"
          :description="food.description"
          :image="food.image"
          :price="food.price"
          :ingredients="food.ingredients"
          @add-to-cart="addToCart"
        />
      </div>
    </div>

    <div v-if="cartCount > 0" class="menu-actions">
      <button class="proceed-btn" @click="goToCheckout">Proceed to Checkout</button>
    </div>
  </div>
</template>

<script setup>
import { computed, ref } from 'vue';
import FoodCard from './FoodCard.vue';
import margheritaImg from '../img/margherita.png';
import vesuvioImg from '../img/vesuvio.png';
import hawaiiImg from '../img/hawaii.png';
import capricciosaImg from '../img/capricciosa.png';
import salamiImg from '../img/salami.png';
import kebabImg from '../img/kebab.png';
import salatiImg from '../img/salati.png';
import scampiImg from '../img/scampi.png';
import cocacolaImg from '../img/cocacola.png';
import fantaImg from '../img/fanta.png';
import waterImg from '../img/water.png';

defineProps({
  cartCount: {
    type: Number,
    default: 0
  }
});

const emit = defineEmits(['add-to-cart', 'navigate']);

const foods = ref([
  {
    title: 'Margherita Pizza',
    description: 'Classic pizza with tomato sauce, mozzarella, and basil.',
    image: margheritaImg,
    price: '100 kr',
    ingredients: ['Tomato sauce', 'Mozzarella', 'Basil', 'Olive oil']
  },
  {
    title: 'Vesuvio Pizza',
    description: 'Classic pizza with tomato sauce, mozzarella, and ham.',
    image: vesuvioImg,
    price: '110 kr',
    ingredients: ['Tomato sauce', 'Mozzarella', 'Ham', 'Olive oil']
  },
  {
    title: 'Hawaii Pizza',
    description: 'Classic pizza with tomato sauce, mozzarella, and pineapple.',
    image: hawaiiImg,
    price: '110 kr',
    ingredients: ['Tomato sauce', 'Mozzarella', 'Pineapple', 'Olive oil']
  },
  {
    title: 'Capricciosa Pizza',
    description: 'Classic pizza with tomato sauce, mozzarella, mushrooms, ham, and olives.',
    image: capricciosaImg,
    price: '110 kr',
    ingredients: ['Tomato sauce', 'Mozzarella', 'Mushrooms', 'Ham', 'Olives', 'Olive oil']
  },
  {
    title: 'Salami Pizza',
    description: 'Classic pizza with tomato sauce, mozzarella, and salami.',
    image: salamiImg,
    price: '110 kr',
    ingredients: ['Tomato sauce', 'Mozzarella', 'Salami', 'Olive oil']
  },
  {
    title: 'Kebab Pizza',
    description: 'Classic pizza with tomato sauce, mozzarella, and kebab.',
    image: kebabImg,
    price: '120 kr',
    ingredients: ['Tomato sauce', 'Mozzarella', 'Kebab', 'Red onion', 'Peperoni', 'Garlic sauce', 'Olive oil']
  },
  {
    title: 'Salati Pizza',
    description: 'Classic pizza with tomato sauce, mozzarella, and salad.',
    image: salatiImg,
    price: '120 kr',
    ingredients: ['Tomato sauce', 'Mozzarella', 'Salad', 'Olive oil']
  },
  {
    title: 'Scampi Pizza',
    description: 'Classic pizza with tomato sauce, mozzarella, and shrimps.',
    image: scampiImg,
    price: '120 kr',
    ingredients: ['Tomato sauce', 'Mozzarella', 'Shrimps', 'Olive oil']
  },
  {
    title: 'Coca-Cola',
    description: 'Cold and refreshing soft drink with ice.',
    image: cocacolaImg,
    price: '25 kr',
    ingredients: ['Ice']
  },
  {
    title: 'Fanta',
    description: 'Cold orange flavored soft drink with ice.',
    image: fantaImg,
    price: '25 kr',
    ingredients: ['Ice']
  },
  {
    title: 'Water',
    description: 'Still tap water with ice.',
    image: waterImg,
    price: '10 kr',
    ingredients: ['Ice']
  },
]);

const pizzaItems = computed(() => foods.value.filter((item) => item.title.includes('Pizza')));
const drinkItems = computed(() => foods.value.filter((item) => !item.title.includes('Pizza')));

const addToCart = (item) => {
  emit('add-to-cart', item);
};

const goToCheckout = () => {
  emit('navigate', 'cart');
};
</script>

<style scoped>
.menu-page {
  position: relative;
  z-index: 2;
}

.menu-section {
  margin-bottom: 28px;
}

.section-title {
  color: white;
  font-size: 28px;
  margin: 0 0 12px 0;
  text-align: center;
}

.section-divider {
  height: 1px;
  background-color: rgba(255, 255, 255, 0.8);
  margin: 8px auto 24px;
  max-width: 900px;
}

.cards-container {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
}

.menu-actions {
  position: fixed;
  right: 24px;
  bottom: 24px;
  z-index: 20;
}

.proceed-btn {
  background-color: #52c41a;
  color: white;
  border: none;
  padding: 16px 34px;
  border-radius: 10px;
  cursor: pointer;
  font-size: 18px;
  font-weight: bold;
  transition: background-color 0.3s ease;
}

.proceed-btn:hover {
  background-color: #45a017;
}

@media (max-width: 768px) {
  .menu-actions {
    right: 16px;
    bottom: 16px;
  }
}
</style>