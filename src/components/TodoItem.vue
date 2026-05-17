<script setup lang="ts">
import { computed } from "vue";
interface Product {
  id: number;
  text: string;
  date?: string;
}
const props = defineProps<{
  prod: Product;
  deleteItem: (id: number) => void;
}>();

const formatDate = (str: string) => {
  let arr: string[] = str.split(" ");

  return arr.slice(1, 4).join(" ");
};

const checkDates = computed<string | null>(() => {
  if (props.prod.date) {
    return formatDate(props.prod.date);
  } else {
    return null;
  }
});
</script>

<template>
  <div class="prod-wrapper">
    <li class="product">{{ prod.text }}</li>
    <p class="product">
      {{ checkDates }}
    </p>

    <button @click="deleteItem(prod.id)" class="delete-btn">X</button>
  </div>
</template>

<style>
.prod-wrapper {
  display: flex;
  gap: 20px;
  margin-top: 10px;
  align-items: center;
  height: 20px;
}

.delete-btn {
  box-sizing: border-box;
  display: flex;
  height: 20px;
  width: 20px;
  justify-content: center;
  padding: 5px;
  border-radius: 5px;
  border: none;
  align-items: center;
}
.product {
  height: 20px;
}
</style>
