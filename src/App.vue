<script setup lang="ts">
import {ElCard, ElButton} from "element-plus";
import {items} from "@/shared/constants";
</script>

<template>
  <div class="page">
    <div class="cards">
      <el-card
          v-for="card of items"
          :key="card.title"
          class="box-card">
        <template #header>
          <h2>{{card.title}}</h2>
        </template>

        <img
            :src="card.image"
            style="width: 100%"
        />
      </el-card>
    </div>
  </div>
</template>

<style scoped>
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(25rem, 1fr));
  gap: 2rem;
  width: 100%;
}
</style>
