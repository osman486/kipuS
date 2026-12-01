<template>
  <div class="admin-page">
    <h1>Админ-панель</h1>

    <nav class="tabs">
      <button :class="{ active: tab === 'products' }" @click="tab = 'products'">
        Товары
      </button>
      <button :class="{ active: tab === 'clients' }" @click="tab = 'clients'">
        Клиенты
      </button>
      <button :class="{ active: tab === 'orders' }" @click="tab = 'orders'">
        Заказы
      </button>
    </nav>

    <!-- ===== ТОВАРЫ ===== -->
    <section v-if="tab === 'products'">
      <h2>Товары</h2>
      <table class="admin-table">
        <thead>
          <tr>
            <th>ID</th><th>Название</th><th>Категория</th>
            <th>Цена</th><th>Остаток</th><th></th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="p in products" :key="p.id">
            <td>{{ p.id }}</td>
            <td>{{ p.name }}</td>
            <td>{{ p.category }}</td>
            <td>{{ p.price }} ₽</td>
            <td>{{ p.stock }}</td>
            <td>
              <button class="btn-del" @click="deleteProduct(p.id)">Удалить</button>
            </td>
          </tr>
        </tbody>
      </table>
    </section>

    <!-- ===== КЛИЕНТЫ ===== -->
    <section v-if="tab === 'clients'">
      <h2>Клиенты</h2>
      <table class="admin-table">
        <thead>
          <tr>
            <th>ID</th><th>ФИО</th><th>Email</th><th>Телефон</th>
            <th>Заказов</th><th>Сумма</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="c in clients" :key="c.id">
            <td>{{ c.id }}</td>
            <td>{{ c.full_name }}</td>
            <td>{{ c.email }}</td>
            <td>{{ c.phone }}</td>
            <td>{{ c.orders_count }}</td>
            <td>{{ c.total_spent }} ₽</td>
          </tr>
        </tbody>
      </table>
    </section>

    <!-- ===== ЗАКАЗЫ ===== -->
    <section v-if="tab === 'orders'">
      <h2>Заказы</h2>
      <table class="admin-table">
        <thead>
          <tr>
            <th>№</th><th>Клиент</th><th>Email</th>
            <th>Дата</th><th>Сумма</th><th>Состав</th><th></th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="o in orders" :key="o.id">
            <td>{{ o.id }}</td>
            <td>{{ o.client_name }}</td>
            <td>{{ o.client_email }}</td>
            <td>{{ formatDate(o.created_at) }}</td>
            <td>{{ o.total }} ₽</td>
            <td>
              <ul class="items-list">
                <li v-for="(it, idx) in o.items" :key="idx">
                  {{ it.product_name }} × {{ it.quantity }}
                </li>
              </ul>
            </td>
            <td>
              <button class="btn-del" @click="deleteOrder(o.id)">Удалить</button>
            </td>
          </tr>
        </tbody>
      </table>
    </section>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue'
import axios from 'axios'

const tab = ref('products')
const products = ref([])
const clients = ref([])
const orders = ref([])

const token = localStorage.getItem('token')
const headers = { Authorization: `Bearer ${token}` }

function formatDate(iso) {
  if (!iso) return '—'
  return new Date(iso).toLocaleString('ru-RU')
}

async function loadProducts() {
  const res = await axios.get('http://localhost:5000/api/products')
  products.value = res.data
}

async function loadClients() {
  const res = await axios.get('http://localhost:5000/api/clients', { headers })
  clients.value = res.data
}

async function loadOrders() {
  const res = await axios.get('http://localhost:5000/api/admin/orders', { headers })
  orders.value = res.data
}

async function deleteProduct(id) {
  if (!confirm('Удалить товар?')) return
  await axios.delete(`http://localhost:5000/api/admin/products/${id}`, { headers })
  await loadProducts()
}

async function deleteOrder(id) {
  if (!confirm('Удалить заказ?')) return
  await axios.delete(`http://localhost:5000/api/admin/orders/${id}`, { headers })
  await loadOrders()
}

watch(tab, (val) => {
  if (val === 'products') loadProducts()
  if (val === 'clients') loadClients()
  if (val === 'orders') loadOrders()
})

onMounted(loadProducts)
</script>

<style scoped>
.admin-page {
  max-width: 1100px;
  margin: 0 auto;
  padding: 24px;
}
.tabs {
  display: flex;
  gap: 8px;
  margin-bottom: 16px;
}
.tabs button {
  padding: 8px 16px;
  border: 1px solid #ccc;
  background: #f5f5f5;
  border-radius: 6px;
  cursor: pointer;
}
.tabs button.active {
  background: #2c7a4b;
  color: white;
  border-color: #2c7a4b;
}
.admin-table {
  width: 100%;
  border-collapse: collapse;
}
.admin-table th,
.admin-table td {
  border: 1px solid #ddd;
  padding: 8px;
  text-align: left;
}
.items-list {
  margin: 0;
  padding-left: 16px;
  font-size: 0.9em;
}
.btn-del {
  background: #c0392b;
  color: white;
  border: none;
  padding: 6px 10px;
  border-radius: 4px;
  cursor: pointer;
}
</style>