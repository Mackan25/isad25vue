<template>
  <div class="customize-page">
    <div class="customize-container" v-if="item">
      <button class="back-btn" @click="goBack">← Back to Menu</button>

      <div class="item-header">
        <img v-if="item.image" :src="item.image" :alt="item.title" class="item-image" />
        <div class="item-meta">
          <h2>{{ item.title }}</h2>
          <p>{{ item.description }}</p>
          <p class="base-price">Base price: {{ item.price }}</p>
        </div>
      </div>

      <div class="section" v-if="availableIngredients.length">
        <h3>Customize Ingredients</h3>
        <div class="options-grid">
          <label v-for="ingredient in availableIngredients" :key="ingredient" class="option-item">
            <input type="checkbox" :value="ingredient" v-model="selectedIngredients" />
            <span>{{ ingredient }}</span>
          </label>
        </div>
      </div>

      <div class="section" v-if="availableSpecials.length">
        <h3>Specials</h3>
        <div class="options-grid">
          <label v-for="special in availableSpecials" :key="special" class="option-item">
            <input type="checkbox" :value="special" v-model="selectedSpecials" />
            <span>{{ special }}</span>
          </label>
        </div>
      </div>

      <div class="section" v-if="availableExtras.length">
        <h3>Add Extras</h3>
        <div class="options-grid">
          <label v-for="extra in availableExtras" :key="extra.name" class="option-item">
            <input type="checkbox" :value="extra.name" v-model="selectedExtras" />
            <span>{{ extra.name }} (+{{ extra.price }} kr)</span>
          </label>
        </div>
      </div>

      <div class="quantity-row">
        <h3>Amount</h3>
        <div class="quantity-controls">
          <button @click="decrementQuantity" :disabled="quantity === 1">-</button>
          <span>{{ quantity }}</span>
          <button @click="incrementQuantity">+</button>
        </div>
      </div>

      <div class="summary-row">
        <p>Price per item: {{ formattedUnitPrice }}</p>
        <p class="total">Total: {{ formattedTotalPrice }}</p>
      </div>

      <button class="add-btn" @click="addConfiguredItem">Add to Cart</button>
    </div>

    <div class="customize-container" v-else>
      <h2>No item selected</h2>
      <button class="back-btn" @click="goBack">Back to Menu</button>
    </div>
  </div>
</template>

<script setup>
import { computed, ref, watch } from 'vue';

const props = defineProps({
  item: {
    type: Object,
    default: null
  },
  returnPage: {
    type: String,
    default: 'menu'
  }
});

const emit = defineEmits(['navigate', 'add-to-cart']);

const quantity = ref(1);
const selectedIngredients = ref([]);
const selectedSpecials = ref([]);
const selectedExtras = ref([]);

const parsePrice = (price) => {
  const parsedPrice = parseFloat(String(price || '').replace(',', '.'));
  return Number.isNaN(parsedPrice) ? 0 : parsedPrice;
};

const formatPrice = (value) => {
  if (Number.isInteger(value)) {
    return `${value} kr`;
  }

  return `${value.toFixed(2)} kr`;
};

const availableIngredients = computed(() => {
  if (props.item?.title?.includes('Dip')) return [];
  return props.item?.baseIngredients || props.item?.ingredients || [];
});

const availableExtras = computed(() => {
  if (!props.item?.title) return [];

  if (props.item.title.includes('Pizza')) {
    return [
      { name: 'Extra Cheese', price: 10 },
      { name: 'Extra Ham', price: 10 },
      { name: 'Extra Kebab', price: 10 },
      { name: 'Extra Shrimps', price: 10 },
      { name: 'Extra Mushrooms', price: 10 },
      { name: 'Extra Salami', price: 10 },
      { name: 'Extra Lettuce', price: 10 },
    ];
  }

  if (props.item.title.includes('Dip')) return [];

  return [
    { name: 'Extra Ice', price: 5 },
    { name: 'Lemon Slice', price: 5 }
  ];
});

const availableSpecials = computed(() => {
  if (!props.item?.title?.includes('Pizza')) return [];
  return ['Gluten free', 'Lactose free'];
});

const unitPrice = computed(() => {
  const basePrice = parsePrice(props.item?.price);
  const extrasTotal = availableExtras.value
    .filter((extra) => selectedExtras.value.includes(extra.name))
    .reduce((sum, extra) => sum + extra.price, 0);

  return basePrice + extrasTotal;
});

const totalPrice = computed(() => unitPrice.value * quantity.value);

const formattedUnitPrice = computed(() => formatPrice(unitPrice.value));
const formattedTotalPrice = computed(() => formatPrice(totalPrice.value));

const incrementQuantity = () => {
  quantity.value++;
};

const decrementQuantity = () => {
  if (quantity.value > 1) {
    quantity.value--;
  }
};

const addConfiguredItem = () => {
  if (!props.item) return;

  emit('add-to-cart', {
    title: props.item.title,
    description: props.item.description,
    image: props.item.image,
    price: formatPrice(unitPrice.value),
    baseIngredients: [...availableIngredients.value],
    ingredients: [...selectedIngredients.value],
    specials: [...selectedSpecials.value],
    extras: [...selectedExtras.value],
    quantity: quantity.value
  });
};

const goBack = () => {
  emit('navigate', props.returnPage);
};

watch(
  () => props.item,
  (nextItem) => {
    quantity.value = nextItem?.quantity || 1;
    selectedIngredients.value = [...(nextItem?.ingredients || [])];
    selectedSpecials.value = [...(nextItem?.specials || [])];
    selectedExtras.value = [...(nextItem?.extras || [])];
  },
  { immediate: true }
);
</script>

<style scoped>
.customize-page {
  min-height: 80vh;
  padding: 40px 20px;
  position: relative;
  z-index: 2;
}

.customize-container {
  max-width: 760px;
  margin: 0 auto;
  background-color: rgba(51, 51, 51, 0.9);
  border-radius: 12px;
  padding: 24px;
  color: white;
}

.back-btn {
  background-color: #2a2a2a;
  color: white;
  border: 1px solid #555;
  padding: 10px 14px;
  border-radius: 8px;
  cursor: pointer;
}

.item-header {
  display: grid;
  grid-template-columns: 220px 1fr;
  gap: 20px;
  margin-top: 16px;
  margin-bottom: 24px;
}

.item-image {
  width: 220px;
  height: 180px;
  object-fit: contain;
  object-position: center;
  background-color: #2a2a2a;
  padding: 8px;
  border-radius: 10px;
}

.item-meta h2 {
  margin: 0 0 8px;
}

.item-meta p {
  margin: 0 0 10px;
  color: #ddd;
}

.base-price {
  color: #ff6b6b;
  font-weight: bold;
}

.section {
  margin-bottom: 20px;
}

.section h3 {
  margin: 0 0 10px;
}

.options-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 8px;
}

.option-item {
  display: flex;
  align-items: center;
  gap: 8px;
  background-color: #2a2a2a;
  border: 1px solid #444;
  border-radius: 8px;
  padding: 10px;
}

.quantity-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 16px;
}

.quantity-row h3 {
  margin: 0;
}

.quantity-controls {
  display: flex;
  align-items: center;
  gap: 12px;
}

.quantity-controls button {
  width: 34px;
  height: 34px;
  border: 1px solid #555;
  border-radius: 6px;
  background-color: #2a2a2a;
  color: white;
  cursor: pointer;
}

.quantity-controls button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.quantity-controls span {
  min-width: 24px;
  text-align: center;
  font-weight: bold;
}

.summary-row {
  margin-bottom: 16px;
}

.summary-row p {
  margin: 6px 0;
}

.summary-row .total {
  font-size: 22px;
  color: #ff6b6b;
  font-weight: bold;
}

.add-btn {
  width: 100%;
  background-color: #52c41a;
  color: white;
  border: none;
  border-radius: 10px;
  padding: 14px;
  font-size: 17px;
  font-weight: bold;
  cursor: pointer;
}

.add-btn:hover {
  background-color: #45a017;
}

@media (max-width: 768px) {
  .item-header {
    grid-template-columns: 1fr;
  }

  .item-image {
    width: 100%;
    max-width: 320px;
    height: 220px;
  }
}
</style>
