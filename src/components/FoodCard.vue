<template>
  <div class="food-card" @click="selectItem">
    <img v-if="image" :src="image" :alt="title" class="food-img" />
    <h2>{{ title }}</h2>
    <p>{{ description }}</p>
    <p class="price" v-if="price">Price: {{ price }}</p>
  </div>
</template>

<script setup>
const props = defineProps({
  title: String,
  description: String,
  image: String,
  price: String,
  ingredients: Array
});

const emit = defineEmits(['select-item']);

const selectItem = () => {
  emit('select-item', {
    title: props.title,
    description: props.description,
    image: props.image,
    price: props.price,
    ingredients: props.ingredients || []
  });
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
  cursor: pointer;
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


</style>