<script setup lang="ts"></script>

<template>
  <div class="card">
    <h1>Добро пожаловать в Таск Трекер!</h1>
    <slot> </slot>
  </div>
</template>
<style>
.card {
  display: flex;
  flex: 0 1 auto;

  flex-direction: column;
  max-width: 700px;
  max-height: 900px;
  margin: auto;
  gap: 15px;
  background-color: rgb(64, 57, 74);
  border-radius: 40px;
  min-width: 500px;
  min-height: 300px;
  flex-wrap: wrap;
  align-content: center;
  box-shadow: 3px 3px 29px 6px rgba(197, 136, 255, 0.2);
  transition:
    transform 0.3s ease-in-out,
    box-shadow 0.3s ease-in-out;
  will-change: transform;
}

.card:hover {
  transform: scale(1.1);
  box-shadow: 3px 3px 29px 13px rgba(133, 210, 255, 0.22);
}
</style>
