<template>
  <div class="cart-page">
    <h1>Корзина</h1>

    <div v-if="!token" class="auth-warning">
      <p>Чтобы просмотреть корзину, войдите в аккаунт.</p>
      <router-link to="/login">Войти</router-link>
    </div>

    <div v-else-if="items.length === 0" class="empty">
      <p>Корзина пуста</p>
      <router-link to="/">Перейти в каталог</router-link>
    </div>

    <div v-else>
      <table class="cart-table">
        <thead>
          <tr>
            <th>Фото</th>
            <th>Название</th>
            <th>Цена</th>
            <th>Кол-во</th>
            <th>Сумма</th>
            <th></th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="item in items" :key="item.id">
            <td>
              <img
                v-if="item.image_url"
                :src="`http://localhost:5000/api/uploads/${item.image_url}`"
                width="60"
                height="60"
                style="object-fit: cover"
              />
              <span v-else>—</span>
            </td>
            <td>{{ item.name }}</td>
            <td>{{ item.price }} ₽</td>
            <td>
              <input
                type="number"
                min="1"
                v-model.number="item.quantity"
                @change="updateQuantity(item)"
                style="width: 60px"
              />
            </td>
            <td>{{ item.total }} ₽</td>
            <td>
              <button class="btn-remove" @click="removeItem(item.product_id)">Удалить</button>
            </td>
          </tr>
        </tbody>
      </table>

      <h3 class="total">Итого: {{ total }} ₽</h3>

      <div class="order-form">
        <h3>Оформление заказа</h3>

        <label>
          ФИО
          <input v-model="orderForm.full_name" placeholder="Иванов Иван Иванович" />
        </label>

        <label>
          Email
          <input v-model="orderForm.email" type="email" placeholder="you@example.com" />
        </label>

        <label>
          Телефон
          <input v-model="orderForm.phone" placeholder="+7 (999) 123-45-67" />
        </label>

        <label>
          Расстояние доставки (км)
          <input
            v-model.number="orderForm.distance_km"
            type="number"
            min="0"
            step="0.5"
            @change="calculateDelivery"
          />
        </label>

        <p v-if="deliveryCost !== null">
          Доставка: {{ deliveryCost }} ₽ ({{ deliveryZone }})
        </p>
        <p v-if="deliveryCost !== null" class="grand-total">
          К оплате: {{ total + deliveryCost }} ₽
        </p>

        <button class="btn-order" @click="submitOrder" :disabled="submitting">
          {{ submitting ? 'Оформляем...' : 'Оформить заказ' }}
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const items = ref([])
const total = ref(0)
const token = ref(localStorage.getItem('token'))
const deliveryCost = ref(null)
const deliveryZone = ref('')
const submitting = ref(false)

const orderForm = ref({
  full_name: '',
  email: '',
  phone: '',
  distance_km: 0,
})

function authHeaders() {
  return { Authorization: `Bearer ${token.value}` }
}

async function loadCart() {
  if (!token.value) return
  try {
    const res = await axios.get('http://localhost:5000/api/cart', {
      headers: authHeaders(),
    })
    items.value = res.data.items
    total.value = res.data.total
  } catch (e) {
    console.error(e)
  }
}

async function updateQuantity(item) {
  try {
    await axios.put(
      `http://localhost:5000/api/cart/update/${item.product_id}`,
      { quantity: item.quantity },
      { headers: authHeaders() },
    )
    await loadCart()
  } catch (e) {
    console.error(e)
  }
}

async function removeItem(productId) {
  try {
    await axios.delete(
      `http://localhost:5000/api/cart/remove/${productId}`,
      { headers: authHeaders() },
    )
    await loadCart()
  } catch (e) {
    console.error(e)
  }
}

async function calculateDelivery() {
  try {
    const res = await axios.post(
      'http://localhost:5000/api/delivery/calculate',
      { distance_km: orderForm.value.distance_km },
    )
    deliveryCost.value = res.data.cost
    deliveryZone.value = res.data.zone
  } catch (e) {
    console.error(e)
  }
}

async function submitOrder() {
  if (submitting.value) return

  if (!orderForm.value.full_name || !orderForm.value.email || !orderForm.value.phone) {
    alert('Заполните ФИО, email и телефон')
    return
  }

  submitting.value = true
  try {
    const res = await axios.post(
      'http://localhost:5000/api/orders',
      orderForm.value,
      { headers: authHeaders() },
    )
    alert(
      `Заказ №${res.data.order_id} оформлен!\n` +
      `Товары: ${res.data.items_total} ₽\n` +
      `Доставка: ${res.data.delivery_cost} ₽\n` +
      `Итого: ${res.data.total} ₽`,
    )
    deliveryCost.value = null
    await loadCart()
  } catch (e) {
    alert(e.response?.data?.message || 'Ошибка оформления заказа')
  } finally {
    submitting.value = false
  }
}

onMounted(loadCart)
</script>

<style scoped>
.cart-page {
  max-width: 1000px;
  margin: 0 auto;
  padding: 24px;
}
.cart-table {
  width: 100%;
  border-collapse: collapse;
  margin-bottom: 16px;
}
.cart-table th,
.cart-table td {
  border: 1px solid #ddd;
  padding: 8px;
  text-align: center;
}
.total {
  text-align: right;
  font-size: 1.2em;
  margin-bottom: 24px;
}
.order-form {
  border: 1px solid #ddd;
  padding: 16px;
  border-radius: 8px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  max-width: 500px;
}
.order-form label {
  display: flex;
  flex-direction: column;
  font-weight: 600;
}
.order-form input {
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1em;
}
.btn-order {
  background: #2c7a4b;
  color: white;
  padding: 12px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 1.1em;
}
.btn-order:disabled {
  background: #999;
  cursor: not-allowed;
}
.btn-remove {
  background: #c0392b;
  color: white;
  border: none;
  padding: 6px 10px;
  border-radius: 4px;
  cursor: pointer;
}
.grand-total {
  font-size: 1.2em;
  font-weight: bold;
  color: #2c7a4b;
}
</style>