<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Allocate your budget across demand-driven restock recommendations.</p>
    </div>

    <div class="card">
      <div class="budget-row">
        <span class="budget-label">Available Budget</span>
        <span class="budget-value">{{ formatCurrency(budget) }}</span>
      </div>
      <input
        type="range"
        min="1000"
        max="100000"
        step="1000"
        v-model.number="budget"
        class="budget-slider"
      />
      <div class="budget-stats">
        <div class="budget-stat">
          <strong>{{ recommendations.length }} items</strong> recommended
        </div>
        <div class="budget-stat">
          Total cost: <strong>{{ formatCurrency(totalCost) }}</strong>
        </div>
        <div class="budget-stat remaining">
          Remaining: <strong>{{ formatCurrency(remaining) }}</strong>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-header">
        <h3 class="card-title">Recommended Restocking</h3>
        <span class="badge info">{{ recommendations.length }} items</span>
      </div>

      <div v-if="loading" class="loading">Loading...</div>
      <div v-else-if="error" class="error">{{ error }}</div>
      <div v-else>
        <div v-if="recommendations.length === 0" class="empty-state">
          No items fit within the current budget.
        </div>
        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>Item Name</th>
                <th>SKU</th>
                <th>Trend</th>
                <th>Current Demand</th>
                <th>Forecasted</th>
                <th>Order Qty</th>
                <th>Unit Cost</th>
                <th>Total Cost</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendations" :key="item.id">
                <td>{{ item.item_name }}</td>
                <td><strong>{{ item.item_sku }}</strong></td>
                <td>
                  <span :class="['badge', item.trend]">{{ item.trend }}</span>
                </td>
                <td>{{ item.current_demand }}</td>
                <td>{{ item.forecasted_demand }}</td>
                <td>{{ item.orderQty }}</td>
                <td>${{ item.unit_cost.toFixed(2) }}</td>
                <td>${{ item.lineCost.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>

    <div v-if="successOrder" class="success-banner">
      Restocking order {{ successOrder.order_number }} placed successfully.
      Expected delivery: {{ formatDate(successOrder.expected_delivery) }}.
      View the order in the Orders tab.
    </div>

    <div v-if="submitError" class="error">{{ submitError }}</div>

    <button
      class="btn-primary"
      :disabled="recommendations.length === 0 || submitting"
      @click="placeOrder"
    >
      {{ submitting ? 'Placing Order...' : 'Place Order' }}
    </button>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'

const TREND_RANK = { increasing: 0, stable: 1, decreasing: 2 }

export default {
  name: 'Restocking',
  setup() {
    const loading = ref(true)
    const error = ref(null)
    const submitting = ref(false)
    const submitError = ref(null)
    const successOrder = ref(null)
    const budget = ref(50000)
    const allForecasts = ref([])

    const recommendations = computed(() => {
      const sorted = [...allForecasts.value]
        .filter(f => f.forecasted_demand > f.current_demand)
        .map(f => ({
          ...f,
          orderQty: f.forecasted_demand - f.current_demand,
          lineCost: (f.forecasted_demand - f.current_demand) * f.unit_cost
        }))
        .sort((a, b) => {
          const trendDiff = TREND_RANK[a.trend] - TREND_RANK[b.trend]
          if (trendDiff !== 0) return trendDiff
          return b.orderQty - a.orderQty
        })

      let cumulative = 0
      return sorted.filter(item => {
        if (cumulative + item.lineCost <= budget.value) {
          cumulative += item.lineCost
          return true
        }
        return false
      })
    })

    const totalCost = computed(() =>
      recommendations.value.reduce((sum, item) => sum + item.lineCost, 0)
    )

    const remaining = computed(() => budget.value - totalCost.value)

    const loadForecasts = async () => {
      try {
        loading.value = true
        error.value = null
        allForecasts.value = await api.getDemandForecasts()
      } catch (err) {
        error.value = 'Failed to load demand forecasts: ' + err.message
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      submitting.value = true
      submitError.value = null
      successOrder.value = null
      try {
        const items = recommendations.value.map(item => ({
          name: item.item_name,
          sku: item.item_sku,
          quantity: item.orderQty,
          unit_price: item.unit_cost
        }))
        const result = await api.submitRestockingOrder({
          items,
          total_value: totalCost.value
        })
        successOrder.value = result
      } catch (err) {
        submitError.value = 'Failed to place order: ' + err.message
      } finally {
        submitting.value = false
      }
    }

    const formatDate = (dateString) => {
      return new Date(dateString).toLocaleDateString('en-US', {
        year: 'numeric',
        month: 'short',
        day: 'numeric'
      })
    }

    const formatCurrency = (value) =>
      '$' + value.toLocaleString(undefined, { minimumFractionDigits: 0, maximumFractionDigits: 0 })

    onMounted(loadForecasts)

    return {
      loading,
      error,
      submitting,
      submitError,
      successOrder,
      budget,
      recommendations,
      totalCost,
      remaining,
      placeOrder,
      formatDate,
      formatCurrency
    }
  }
}
</script>

<style scoped>
.budget-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.budget-label {
  font-weight: 600;
  color: #475569;
  font-size: 0.938rem;
}

.budget-value {
  font-size: 1.5rem;
  font-weight: 700;
  color: #0f172a;
}

.budget-slider {
  width: 100%;
  accent-color: #2563eb;
  margin-bottom: 1.25rem;
  cursor: pointer;
}

.budget-stats {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.budget-stat {
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  padding: 0.5rem 1rem;
  font-size: 0.875rem;
  color: #475569;
}

.budget-stat strong {
  color: #0f172a;
}

.budget-stat.remaining strong {
  color: #059669;
}

.btn-primary {
  background: #2563eb;
  color: white;
  border: none;
  padding: 0.75rem 2rem;
  border-radius: 8px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-primary:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-primary:disabled {
  background: #94a3b8;
  cursor: not-allowed;
}

.success-banner {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 1rem 1.25rem;
  border-radius: 8px;
  margin-bottom: 1rem;
  font-size: 0.938rem;
  line-height: 1.6;
}

.empty-state {
  text-align: center;
  padding: 2rem;
  color: #94a3b8;
  font-size: 0.938rem;
}
</style>
