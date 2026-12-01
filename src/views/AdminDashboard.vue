<script setup>
import { ref, onMounted } from 'vue'
import apiClient from '../api.js'
import { formatPrice } from '../utils/format.js'

const username = localStorage.getItem('username')
const statistics = ref(null)
const loading = ref(true)
const errorMessage = ref('')

const fetchStatistics = async () => {
  loading.value = true
  errorMessage.value = ''
  try {
    const response = await apiClient.get('/admin/statistics')
    statistics.value = response.data
  } catch (error) {
    errorMessage.value = error.response?.data?.error || 'Không tải được thống kê'
  } finally {
    loading.value = false
  }
}

onMounted(fetchStatistics)
</script>

<template>
  <div>
    <h1>Xin chào, {{ username }}</h1>

    <div v-if="errorMessage" style="color: red; margin-bottom: 15px; font-weight: 500;">
      {{ errorMessage }}
    </div>

    <div v-if="loading">Đang tải...</div>

    <div v-else-if="statistics">
      <div style="display: flex; gap: 20px; margin-top: 30px;">
        <div style="flex: 1; padding: 20px; border: 1px solid #ccc; border-radius: 8px;">
          <div style="color: #666;">Doanh thu</div>
          <div style="font-size: 28px; margin-top: 10px;">{{ formatPrice(statistics.totalRevenue) }}</div>
        </div>
        <div style="flex: 1; padding: 20px; border: 1px solid #ccc; border-radius: 8px;">
          <div style="color: #666;">Đơn chờ</div>
          <div style="font-size: 28px; margin-top: 10px;">{{ statistics.pendingOrders }}</div>
        </div>
        <div style="flex: 1; padding: 20px; border: 1px solid #ccc; border-radius: 8px;">
          <div style="color: #666;">Tổng user</div>
          <div style="font-size: 28px; margin-top: 10px;">{{ statistics.totalUsers }}</div>
        </div>
        <div style="flex: 1; padding: 20px; border: 1px solid #ccc; border-radius: 8px;">
          <div style="color: #666;">Tổng sản phẩm</div>
          <div style="font-size: 28px; margin-top: 10px;">{{ statistics.totalProducts }}</div>
        </div>
      </div>

      <h2 style="margin-top: 30px;">Top 5 sản phẩm bán chạy</h2>
      <table style="width: 100%; border-collapse: collapse;">
        <thead>
          <tr style="background-color: #f0f0f0; text-align: left;">
            <th style="padding: 10px; border: 1px solid #ddd;">Sản phẩm</th>
            <th style="padding: 10px; border: 1px solid #ddd;">Số lượng đã bán</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="product in statistics.topProducts" :key="product.productName">
            <td style="padding: 10px; border: 1px solid #ddd;">{{ product.productName }}</td>
            <td style="padding: 10px; border: 1px solid #ddd;">{{ product.totalQuantity }}</td>
          </tr>
        </tbody>
      </table>

      <h2 style="margin-top: 30px;">Đơn hàng theo trạng thái</h2>
      <div style="display: flex; gap: 20px;">
        <div style="flex: 1; padding: 20px; border: 1px solid #ccc; border-radius: 8px;">
          <span
            style="background-color: #fff3cd; color: #856404; padding: 4px 10px; border-radius: 12px; font-size: 13px;">PENDING</span>
          <div style="font-size: 28px; margin-top: 10px;">{{ statistics.pendingOrders }}</div>
        </div>
        <div style="flex: 1; padding: 20px; border: 1px solid #ccc; border-radius: 8px;">
          <span
            style="background-color: #d4f7dc; color: #1a7a34; padding: 4px 10px; border-radius: 12px; font-size: 13px;">CONFIRMED</span>
          <div style="font-size: 28px; margin-top: 10px;">{{ statistics.confirmedOrders }}</div>
        </div>
        <div style="flex: 1; padding: 20px; border: 1px solid #ccc; border-radius: 8px;">
          <span
            style="background-color: #fbd4d4; color: #a11a1a; padding: 4px 10px; border-radius: 12px; font-size: 13px;">CANCELLED</span>
          <div style="font-size: 28px; margin-top: 10px;">{{ statistics.cancelledOrders }}</div>
        </div>
      </div>
    </div>
  </div>
</template>
