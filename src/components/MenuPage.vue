<template>
  <div class="menu-page">
    <div class="floating-category-sidebar">
      <button
        v-for="tab in tabs"
        :key="`sidebar-${tab.value}`"
        class="category-btn"
        :class="{ active: activeTab === tab.value }"
        @click="setTab(tab.value)"
      >
        {{ tab.label }}
      </button>
    </div>

    <div class="menu-content">
      <div class="menu-section">
        <h3 class="section-title">{{ activeTabLabel }}</h3>
        <div class="cards-container">
          <FoodCard
            v-for="(food, index) in activeItems"
            :key="`${activeTab}-${index}`"
            :title="food.title"
            :description="food.description"
            :image="food.image"
            :price="food.price"
            :ingredients="food.ingredients"
            @select-item="openItemCustomization"
          />
        </div>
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
import garlicDipImg from '../img/garlicdip.png';
import bearnaiseDipImg from '../img/bearnaisedip.png';
import hotSauceDipImg from '../img/hotsaucedip.png';

const tabs = [
  { value: 'pizza', label: 'Pizzas' },
  { value: 'drinks', label: 'Drinks' },
  { value: 'dip', label: 'Dip' }
];

defineProps({
  cartCount: {
    type: Number,
    default: 0
  }
});

const emit = defineEmits(['select-item', 'navigate']);
const activeTab = ref('pizza');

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
    description: 'Classic pizza with tomato sauce, mozzarella, lettuce, tomato, and cucumber.',
    image: salatiImg,
    price: '120 kr',
    ingredients: ['Tomato sauce', 'Mozzarella', 'Lettuce', 'Tomato', 'Cucumber', 'Olive oil']
  },
  {
    title: 'Scampi Pizza',
    description: 'Classic pizza with tomato sauce, mozzarella, parsley, and shrimps.',
    image: scampiImg,
    price: '120 kr',
    ingredients: ['Tomato sauce', 'Mozzarella', 'Parsley', 'Shrimps', 'Olive oil']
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
    description: 'Tap water with ice.',
    image: waterImg,
    price: 'Free',
    ingredients: ['Ice']
  },
  {
    title: 'Garlic Dip',
    description: 'Creamy garlic dip.',
    image: garlicDipImg,
    price: '15 kr',
    ingredients: ['Garlic', 'Yogurt', 'Herbs']
  },
  {
    title: 'Bearnaise Dip',
    description: 'Classic rich bearnaise dip.',
    image: bearnaiseDipImg,
    price: '15 kr',
    ingredients: ['Butter', 'Tarragon', 'Egg yolk']
  },
  {
    title: 'Hot Sauce Dip',
    description: 'Spicy chili dip.',
    image: hotSauceDipImg,
    price: '15 kr',
    ingredients: ['Chili', 'Vinegar', 'Spices']
  },
]);

const pizzaItems = computed(() => foods.value.filter((item) => item.title.includes('Pizza')));
const drinkItems = computed(() => foods.value.filter((item) => ['Coca-Cola', 'Fanta', 'Water'].includes(item.title)));
const dipItems = computed(() => foods.value.filter((item) => item.title.includes('Dip')));

const activeItems = computed(() => {
  if (activeTab.value === 'drinks') return drinkItems.value;
  if (activeTab.value === 'dip') return dipItems.value;
  return pizzaItems.value;
});

const activeTabLabel = computed(() => {
  const tab = tabs.find((item) => item.value === activeTab.value);
  return tab ? tab.label : 'Pizzas';
});

const setTab = (tab) => {
  activeTab.value = tab;
};

const openItemCustomization = (item) => {
  emit('select-item', item);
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

.menu-content {
  margin-left: 210px;
}

.floating-category-sidebar {
  position: fixed;
  left: 24px;
  top: 50vh;
  transform: translateY(-50%);
  width: 170px;
  background-color: rgba(51, 51, 51, 0.9);
  border: 1px solid #444;
  border-radius: 10px;
  padding: 12px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.category-btn {
  background-color: #2a2a2a;
  color: #fff;
  border: 1px solid #555;
  border-radius: 8px;
  padding: 10px 14px;
  cursor: pointer;
  font-weight: bold;
  transition: background-color 0.3s ease, border-color 0.3s ease;
}

.category-btn:hover {
  background-color: #383838;
}

.category-btn.active {
  border-color: #ff6b6b;
  background-color: rgba(255, 107, 107, 0.2);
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
  .menu-page {
    display: block;
  }

  .floating-category-sidebar {
    position: static;
    left: auto;
    transform: none;
    width: 100%;
    flex-direction: row;
    margin-bottom: 16px;
  }

  .menu-content {
    margin-left: 0;
  }

  .category-btn {
    flex: 1;
  }

  .menu-actions {
    right: 16px;
    bottom: 16px;
  }
}
</style>