<template>
  <div class="product-app">
    <h2>Product Management (Sub-App)</h2>
    <el-row :gutter="20">
      <el-col :span="8" v-for="o in 3" :key="o">
        <el-card :body-style="{ padding: '0px' }" style="margin-bottom: 20px">
          <div style="padding: 20px; background: #f5f7fa; text-align: center; color: #909399">
             Product Image Placeholder
          </div>
          <div style="padding: 14px">
            <span>Product Item {{ o }}</span>
            <div class="bottom">
              <time class="time">{{ currentDate }}</time>
              <el-button text class="button">View Details</el-button>
            </div>
          </div>
        </el-card>
      </el-col>
    </el-row>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const currentDate = ref(new Date().toDateString())
</script>

<style scoped>
.product-app {
  padding: 20px;
}
.time {
  font-size: 12px;
  color: #999;
}

.bottom {
  margin-top: 13px;
  line-height: 12px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.button {
  padding: 0;
  min-height: auto;
}
</style>
