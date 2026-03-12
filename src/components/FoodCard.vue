<template>
  <div class="food-card">
    <img v-if="image" :src="image" :alt="title" class="food-img" />
    <h2>{{ title }}</h2>
    <p>{{ description }}</p>
    <p class="price" v-if="price">Price: {{ price }}</p>

    <div class="card-actions">
      <button class="add-cart-btn" @click="addToCart">Add to Cart</button>
      <button class="customize-btn" @click="openCustomize">Add Customized</button>
    </div>

    <div v-if="showCustomize" class="customize-backdrop" @click.self="closeCustomize">
      <div class="customize-modal">
        <h3>Customize {{ title }}</h3>
        <div class="ingredients" v-if="availableIngredients.length">
          <label v-for="ingredient in availableIngredients" :key="ingredient" class="ingredient-checkbox">
            <input type="checkbox" :value="ingredient" v-model="selectedIngredients" />
            <span>{{ ingredient }}</span>
          </label>
        </div>
        <p v-else>No ingredients available.</p>
        <div class="modal-actions">
          <button class="save-btn" @click="addCustomizedToCart">Add Customized</button>
          <button class="cancel-btn" @click="closeCustomize">Cancel</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed, ref } from 'vue';

const props = defineProps({
  title: String,
  description: String,
  image: String,
  price: String,
  ingredients: Array
});

const emit = defineEmits(['add-to-cart']);

const showCustomize = ref(false);
const availableIngredients = computed(() => props.ingredients || []);
const selectedIngredients = ref([]);

const addToCart = () => {
  emit('add-to-cart', {
    title: props.title,
    description: props.description,
    image: props.image,
    price: props.price,
    ingredients: props.ingredients || []
  });
};

const openCustomize = () => {
  selectedIngredients.value = [...availableIngredients.value];
  showCustomize.value = true;
};

const closeCustomize = () => {
  showCustomize.value = false;
};

const addCustomizedToCart = () => {
  emit('add-to-cart', {
    title: props.title,
    description: props.description,
    image: props.image,
    price: props.price,
    ingredients: [...selectedIngredients.value]
  });
  closeCustomize();
};
</script>

<style scoped>
.food-card {
  background-color: #333;
  color: white;
  border: 1px solid #444;
  border-radius: 8px;
  padding: 16px;
  max-width: 300px;
  text-align: center;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  margin: 8px;
  display: flex;
  flex-direction: column;
}

.food-img {
  max-width: 100%;
  border-radius: 4px;
  margin-bottom: 12px;
}

.price {
  font-weight: bold;
  color: #fff;
  margin: 8px 0;
}

.add-cart-btn {
  background-color: #ff6b6b;
  color: white;
  border: none;
  padding: 10px 16px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  font-weight: bold;
  transition: background-color 0.3s ease;
}

.add-cart-btn:hover {
  background-color: #ff5252;
}

.card-actions {
  margin-top: auto;
  display: flex;
  gap: 8px;
}

.card-actions button {
  flex: 1;
}

.customize-btn {
  background-color: #333;
  color: white;
  border: 1px solid #555;
  padding: 10px 16px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  font-weight: bold;
  transition: background-color 0.3s ease;
}

.customize-btn:hover {
  background-color: #444;
}

.customize-backdrop {
  position: fixed;
  inset: 0;
  background-color: rgba(0, 0, 0, 0.45);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.customize-modal {
  background-color: #2a2a2a;
  color: white;
  border-radius: 10px;
  padding: 16px;
  width: 280px;
  border: 1px solid #555;
}

.customize-modal h3 {
  margin: 0 0 12px 0;
  font-size: 18px;
}

.ingredients {
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin-bottom: 12px;
}

.ingredient-checkbox {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  color: #ddd;
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
}

.save-btn {
  background-color: #52c41a;
  color: white;
  border: none;
  padding: 8px 12px;
  border-radius: 6px;
  cursor: pointer;
}

.cancel-btn {
  background-color: #ff6b6b;
  color: white;
  border: none;
  padding: 8px 12px;
  border-radius: 6px;
  cursor: pointer;
}
</style>