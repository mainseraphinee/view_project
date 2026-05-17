<script setup lang="ts">
import { ref, watch, onMounted, computed } from "vue";
import TodoItem from "./components/TodoItem.vue";
import Card from "./components/Card.vue";

let id = ref(0);
let product = ref("");
const groceryList = ref<Product[]>([]);
const sleep = (ms: number) => new Promise((resolve) => setTimeout(resolve, ms));
let current_header = ref("");
const errorMessage = ref("");

let headers = ["Добавить продукт🍰", "Добавить задачу 💡", "Удачи😊"];

interface Product {
  id: number;
  text: string;
  date?: string;
}

async function animatedheaders() {
  while (true) {
    for (let header of headers) {
      for (let char of header) {
        current_header.value += char;

        current_header.value += "|";

        await sleep(200);
        current_header.value = current_header.value.slice(0, -1);
      }
      await sleep(320);

      while (current_header.value.length > 1) {
        current_header.value = current_header.value.slice(0, -2);
        current_header.value += "|";
        await sleep(55);
      }
      current_header.value = current_header.value.slice(0, -1);
    }
  }
}

onMounted(() => {
  animatedheaders();
  const savedList = localStorage.getItem("groceryList");

  if (savedList) {
    groceryList.value = JSON.parse(savedList);
    id.value =
      groceryList.value.length > 0
        ? Math.max(...groceryList.value.map((item: Product) => item.id)) + 1
        : 0;
  }
});

function addProd() {
  if (product.value.trim()) {
    errorMessage.value = "";
    let date = new Date().toUTCString();
    groceryList.value.push({
      id: id.value++,
      text: product.value,
      date: date,
    });
  } else {
    errorMessage.value = "Нельзя добавить пустую строку!";

    //alert("Нельзя пустую строку добавить!");
  }

  product.value = "";
}

const deleteItem = (curId: number) => {
  groceryList.value = groceryList.value.filter((item) => item.id != curId);
};

watch(
  groceryList,
  (newGrocery) => {
    localStorage.setItem("groceryList", JSON.stringify(newGrocery));
  },
  {
    deep: true,
  },
);

const errorShow = computed(() => ({
  error: errorMessage,
}));
</script>

<template>
  <Card>
    <div class="content">
      <h3 class="header">{{ current_header }}</h3>

      <div class="input-wrapper">
        <input
          @keyup.enter="addProd"
          v-model="product"
          placeholder="Что-то"
          class="input"
        />
        <button @click="addProd" class="btn">Добавить</button>
      </div>
      <div :class="errorShow">{{ errorMessage }}</div>

      <ol>
        <TodoItem
          v-for="item in groceryList"
          :prod="item"
          :key="item.id"
          :deleteItem="deleteItem"
        >
        </TodoItem>
      </ol>
    </div>
  </Card>
</template>
<style>
.btn {
  display: flex;
  border-radius: 20px;
  padding: 5px;
  border: none;
}

.header {
  height: 2rem;
  color: rgba(255, 255, 255, 0.8);
  text-shadow: 0 0 20px rgba(197, 136, 255, 0.8);
}

.input-wrapper {
  display: flex;
  flex-direction: row;
  gap: 10px;
}

.content {
  display: flex;
  flex-direction: column;
  flex-wrap: wrap;
  align-content: center;
}

.input {
  background-color: rgb(79, 79, 79);
  border: none;
  border-radius: 40px;
  transition: background-color 0.3s ease-in-out;
  outline: none;
}
.input:hover {
  background-color: rgb(173, 173, 173);
}
.input:focus {
  border: none;
}
.error {
  color: red;
}
</style>
