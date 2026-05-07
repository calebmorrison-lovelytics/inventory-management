<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking</h2>
      <p>Budget-aware restock recommendations based on inventory levels and demand trends</p>
    </div>

    <!-- Success Banner -->
    <div v-if="successMessage" class="success-banner">
      <span>{{ successMessage }}</span>
      <button class="dismiss-btn" @click="successMessage = null">Dismiss</button>
    </div>

    <!-- Error Banner -->
    <div v-if="orderError" class="error">
      {{ orderError }}
      <button class="dismiss-btn" @click="orderError = null">Dismiss</button>
    </div>

    <!-- Budget Card -->
    <div class="card budget-card">
      <div class="card-header">
        <h3 class="card-title">Budget</h3>
      </div>
      <div class="budget-body">
        <div class="budget-value">{{ formatCurrency(budget) }}</div>
        <p class="budget-subtitle">Drag to adjust available restocking budget</p>
        <input
          type="range"
          class="budget-slider"
          min="0"
          max="100000"
          step="1000"
          v-model.number="budget"
          @input="onBudgetInput"
        />
        <div class="budget-range-labels">
          <span>$0</span>
          <span>$50,000</span>
          <span>$100,000</span>
        </div>
      </div>
    </div>

    <!-- Recommendations Card -->
    <div class="card">
      <div class="card-header">
        <h3 class="card-title">
          Recommended Items
          <span class="item-count-badge">{{ selectedItems.length }} selected</span>
        </h3>
      </div>

      <div v-if="loading" class="loading">Loading recommendations...</div>
      <div v-else-if="error" class="error">{{ error }}</div>
      <div v-else>
        <div class="table-container">
          <table class="recommendations-table">
            <thead>
              <tr>
                <th>Item Name</th>
                <th>SKU</th>
                <th>Category</th>
                <th>Warehouse</th>
                <th>Stock</th>
                <th>Trend</th>
                <th class="col-num">Qty to Order</th>
                <th class="col-num">Unit Cost</th>
                <th class="col-num">Subtotal</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="item in recommendations"
                :key="item.sku"
                :class="['rec-row', item.selected ? 'row-selected' : 'row-dimmed']"
              >
                <td class="col-name">{{ item.name }}</td>
                <td class="col-sku">{{ item.sku }}</td>
                <td>{{ item.category }}</td>
                <td>{{ item.warehouse }}</td>
                <td class="col-stock">
                  <span class="stock-value">{{ item.quantity_on_hand }}</span>
                  <span class="stock-sep">/</span>
                  <span class="stock-reorder">{{ item.reorder_point }}</span>
                </td>
                <td>
                  <span :class="['badge', item.trend]">{{ item.trend }}</span>
                </td>
                <td class="col-num">{{ item.recommended_quantity }}</td>
                <td class="col-num">{{ formatCurrency(item.unit_cost) }}</td>
                <td class="col-num">
                  <strong>{{ formatCurrency(item.estimated_cost) }}</strong>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="summary-row">
          <span>
            Selected: <strong>{{ selectedItems.length }} items</strong>
            &nbsp;|&nbsp;
            Total: <strong>{{ formatCurrencyFull(selectedTotal) }}</strong>
            of <strong>{{ formatCurrencyFull(budget) }}</strong> budget
          </span>
        </div>

        <div class="place-order-bar">
          <button
            class="place-order-btn"
            :disabled="selectedItems.length === 0 || orderLoading"
            @click="placeOrder"
          >
            <span v-if="orderLoading">Placing Order...</span>
            <span v-else>Place Order ({{ selectedItems.length }} items)</span>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const budget = ref(50000)
    const recommendations = ref([])
    const loading = ref(false)
    const error = ref(null)
    const orderLoading = ref(false)
    const orderError = ref(null)
    const successMessage = ref(null)
    let debounceTimer = null

    const selectedItems = computed(() =>
      recommendations.value.filter(item => item.selected)
    )

    const selectedTotal = computed(() =>
      selectedItems.value.reduce((sum, item) => sum + item.estimated_cost, 0)
    )

    const formatCurrency = (value) =>
      value.toLocaleString('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 })

    const formatCurrencyFull = (value) =>
      value.toLocaleString('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 })

    const loadRecommendations = async () => {
      loading.value = true
      error.value = null
      try {
        recommendations.value = await api.getRestockingRecommendations(budget.value)
      } catch (err) {
        error.value = 'Failed to load recommendations'
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const onBudgetInput = () => {
      clearTimeout(debounceTimer)
      debounceTimer = setTimeout(() => {
        loadRecommendations()
      }, 300)
    }

    const placeOrder = async () => {
      if (selectedItems.value.length === 0 || orderLoading.value) return
      orderLoading.value = true
      orderError.value = null
      successMessage.value = null
      try {
        const orderData = {
          items: selectedItems.value.map(item => ({
            sku: item.sku,
            name: item.name,
            category: item.category,
            quantity: item.recommended_quantity,
            unit_cost: item.unit_cost
          })),
          budget: budget.value
        }
        const result = await api.createRestockingOrder(orderData)
        const deliveryDate = new Date(result.expected_delivery).toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' })
        successMessage.value = `Order ${result.order_number} placed — estimated delivery ${deliveryDate}`
        await loadRecommendations()
      } catch (err) {
        orderError.value = 'Failed to place order: ' + (err.message || 'Unknown error')
        console.error(err)
      } finally {
        orderLoading.value = false
      }
    }

    loadRecommendations()

    return {
      budget,
      recommendations,
      loading,
      error,
      orderLoading,
      orderError,
      successMessage,
      selectedItems,
      selectedTotal,
      formatCurrency,
      formatCurrencyFull,
      onBudgetInput,
      placeOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  padding: 0;
}

/* Success banner */
.success-banner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 0.875rem 1.25rem;
  border-radius: 8px;
  margin-bottom: 1.25rem;
  font-size: 0.938rem;
  font-weight: 500;
}

.dismiss-btn {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 0.813rem;
  font-weight: 600;
  color: inherit;
  opacity: 0.7;
  padding: 0.25rem 0.5rem;
  border-radius: 4px;
  transition: opacity 0.15s;
}

.dismiss-btn:hover {
  opacity: 1;
}

/* Budget card */
.budget-card {
  margin-bottom: 1.25rem;
}

.budget-body {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  max-width: 640px;
}

.budget-value {
  font-size: 2.25rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.budget-subtitle {
  font-size: 0.875rem;
  color: #64748b;
  margin-bottom: 0.5rem;
}

.budget-slider {
  -webkit-appearance: none;
  appearance: none;
  width: 100%;
  height: 6px;
  border-radius: 3px;
  background: #e2e8f0;
  outline: none;
  cursor: pointer;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
  transition: background 0.15s;
}

.budget-slider::-webkit-slider-thumb:hover {
  background: #1d4ed8;
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: none;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
}

.budget-range-labels {
  display: flex;
  justify-content: space-between;
  font-size: 0.75rem;
  color: #94a3b8;
  margin-top: 0.25rem;
}

/* Item count badge on card title */
.item-count-badge {
  display: inline-block;
  margin-left: 0.75rem;
  padding: 0.2rem 0.6rem;
  background: #dbeafe;
  color: #1e40af;
  border-radius: 20px;
  font-size: 0.813rem;
  font-weight: 600;
}

/* Recommendations table */
.recommendations-table {
  width: 100%;
  border-collapse: collapse;
}

.col-name {
  min-width: 180px;
}

.col-sku {
  min-width: 100px;
  font-family: monospace;
  font-size: 0.813rem;
  color: #64748b;
}

.col-num {
  text-align: right;
}

.col-stock {
  white-space: nowrap;
}

.stock-value {
  font-weight: 600;
  color: #0f172a;
}

.stock-sep {
  color: #cbd5e1;
  margin: 0 0.2rem;
}

.stock-reorder {
  color: #64748b;
  font-size: 0.813rem;
}

/* Row states */
.row-selected {
  background: #eff6ff;
}

.row-dimmed {
  opacity: 0.45;
}

.row-dimmed:hover {
  background: transparent !important;
}

/* Summary row */
.summary-row {
  padding: 0.875rem 0.75rem;
  border-top: 1px solid #e2e8f0;
  font-size: 0.875rem;
  color: #64748b;
  background: #f8fafc;
  border-radius: 0 0 6px 6px;
}

/* Place order bar */
.place-order-bar {
  display: flex;
  justify-content: flex-end;
  padding: 1rem 0 0.25rem;
}

.place-order-btn {
  padding: 0.75rem 2rem;
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.15s, opacity 0.15s;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}
</style>
