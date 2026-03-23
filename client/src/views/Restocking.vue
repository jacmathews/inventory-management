<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Allocate your budget to recommended restock items based on demand forecasts</p>
    </div>

    <div v-if="loading" class="loading">Loading demand forecasts...</div>
    <div v-else-if="fetchError" class="error">{{ fetchError }}</div>
    <div v-else>
      <!-- Budget Card -->
      <div class="card budget-card">
        <div class="budget-label">Available Budget</div>
        <div class="budget-value">{{ formatCurrency(budget) }}</div>
        <input
          type="range"
          class="budget-slider"
          v-model.number="budget"
          min="0"
          max="200000"
          step="5000"
        />
        <div class="budget-range-labels">
          <span>$0</span>
          <span>$200,000</span>
        </div>
        <div class="budget-remaining">
          Budget remaining after recommendations:
          <strong>{{ formatCurrency(budgetRemaining) }}</strong>
        </div>
      </div>

      <!-- Recommendations Section -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">
            Recommended Items
            <span class="count-badge">{{ recommendations.length }}</span>
          </h3>
        </div>

        <div v-if="budget === 0 || recommendations.length === 0" class="empty-state">
          Set a budget above to see restocking recommendations
        </div>

        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>SKU</th>
                <th>Item Name</th>
                <th>Trend</th>
                <th>Forecasted Demand</th>
                <th>Recommended Qty</th>
                <th>Unit Cost</th>
                <th>Subtotal</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendations" :key="item.item_sku">
                <td><strong>{{ item.item_sku }}</strong></td>
                <td>{{ item.item_name }}</td>
                <td>
                  <span :class="['trend-badge', item.trend]">{{ item.trend }}</span>
                </td>
                <td>{{ item.forecasted_demand.toLocaleString() }}</td>
                <td>{{ item.recommended_qty.toLocaleString() }}</td>
                <td>{{ formatCurrency(item.unit_cost) }}</td>
                <td><strong>{{ formatCurrency(item.subtotal) }}</strong></td>
              </tr>
            </tbody>
            <tfoot>
              <tr class="total-row">
                <td colspan="6"><strong>Total</strong></td>
                <td><strong>{{ formatCurrency(totalCost) }}</strong></td>
              </tr>
            </tfoot>
          </table>
        </div>
      </div>

      <!-- Action Bar -->
      <div class="action-bar">
        <div v-if="successOrder" class="success-box">
          Order <strong>{{ successOrder.order_number }}</strong> placed successfully!
          Expected delivery: {{ successOrder.expected_delivery }}
        </div>
        <div v-if="submitError" class="error-box">{{ submitError }}</div>
        <button
          class="place-order-btn"
          :disabled="recommendations.length === 0 || budget === 0 || submitting"
          :class="{ disabled: recommendations.length === 0 || budget === 0 || submitting }"
          @click="placeOrder"
        >
          {{ submitting ? 'Placing Order...' : 'Place Order' }}
        </button>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const allForecasts = ref([])
    const loading = ref(false)
    const fetchError = ref(null)

    const budget = ref(0)
    const submitting = ref(false)
    const successOrder = ref(null)
    const submitError = ref(null)

    // Format helpers
    const formatCurrency = (value) =>
      value.toLocaleString('en-US', { style: 'currency', currency: 'USD' })

    // Budget recommendation algorithm:
    // 1. Filter out decreasing trend items
    // 2. Sort increasing first (by demand gap desc), then stable
    // 3. Greedy fill within budget
    const recommendations = computed(() => {
      const sorted = [...allForecasts.value]
        .filter(f => f.trend !== 'decreasing')
        .sort((a, b) => {
          if (a.trend === b.trend) {
            return (b.forecasted_demand - b.current_demand) - (a.forecasted_demand - a.current_demand)
          }
          return a.trend === 'increasing' ? -1 : 1
        })

      let remaining = budget.value
      return sorted.reduce((acc, item) => {
        if (remaining <= 0) return acc
        const qty = Math.min(item.forecasted_demand, Math.floor(remaining / item.unit_cost))
        if (qty > 0) {
          acc.push({ ...item, recommended_qty: qty, subtotal: qty * item.unit_cost })
          remaining -= qty * item.unit_cost
        }
        return acc
      }, [])
    })

    const totalCost = computed(() =>
      recommendations.value.reduce((sum, r) => sum + r.subtotal, 0)
    )

    const budgetRemaining = computed(() => budget.value - totalCost.value)

    // Clear success message when slider changes
    watch(budget, () => {
      successOrder.value = null
    })

    const loadForecasts = async () => {
      loading.value = true
      fetchError.value = null
      try {
        allForecasts.value = await api.getDemandForecasts()
      } catch (err) {
        fetchError.value = 'Failed to load demand forecasts. Please try again.'
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      submitting.value = true
      successOrder.value = null
      submitError.value = null
      try {
        const items = recommendations.value.map(r => ({
          sku: r.item_sku,
          name: r.item_name,
          quantity: r.recommended_qty,
          unit_cost: r.unit_cost
        }))
        const result = await api.submitRestockingOrder(items)
        successOrder.value = result
        // Auto-clear after 5 seconds
        setTimeout(() => { successOrder.value = null }, 5000)
      } catch (err) {
        submitError.value = 'Failed to place order. Please try again.'
        console.error(err)
      } finally {
        submitting.value = false
      }
    }

    onMounted(() => loadForecasts())

    return {
      allForecasts,
      loading,
      fetchError,
      budget,
      submitting,
      successOrder,
      submitError,
      recommendations,
      totalCost,
      budgetRemaining,
      formatCurrency,
      placeOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  /* Uses global .main-content padding */
}

/* Budget Card */
.budget-card {
  max-width: 640px;
}

.budget-label {
  font-size: 0.875rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: 0.5rem;
}

.budget-value {
  font-size: 2.5rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
  margin-bottom: 1rem;
}

.budget-slider {
  width: 100%;
  height: 6px;
  accent-color: #3b82f6;
  cursor: pointer;
  margin-bottom: 0.375rem;
}

.budget-range-labels {
  display: flex;
  justify-content: space-between;
  font-size: 0.75rem;
  color: #94a3b8;
  margin-bottom: 0.875rem;
}

.budget-remaining {
  font-size: 0.875rem;
  color: #64748b;
  padding-top: 0.75rem;
  border-top: 1px solid #e2e8f0;
}

.budget-remaining strong {
  color: #0f172a;
}

/* Count badge on section header */
.count-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 1.5rem;
  height: 1.5rem;
  padding: 0 0.375rem;
  background: #e2e8f0;
  color: #475569;
  font-size: 0.75rem;
  font-weight: 700;
  border-radius: 9999px;
  margin-left: 0.5rem;
  vertical-align: middle;
}

/* Empty state */
.empty-state {
  padding: 3rem;
  text-align: center;
  color: #64748b;
  font-size: 0.938rem;
}

/* Trend badges */
.trend-badge {
  display: inline-block;
  padding: 0.2rem 0.5rem;
  border-radius: 9999px;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: capitalize;
}

.trend-badge.increasing {
  background: #dcfce7;
  color: #166534;
}

.trend-badge.stable {
  background: #dbeafe;
  color: #1e40af;
}

/* Table footer total row */
.total-row td {
  border-top: 2px solid #e2e8f0;
  background: #f8fafc;
  font-size: 0.875rem;
  color: #0f172a;
}

/* Action bar */
.action-bar {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.75rem;
  margin-top: 0.5rem;
}

.place-order-btn {
  background: #3b82f6;
  color: #ffffff;
  border: none;
  padding: 0.625rem 1.5rem;
  border-radius: 0.375rem;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease;
  min-width: 160px;
}

.place-order-btn:hover:not(.disabled) {
  background: #2563eb;
}

.place-order-btn.disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

/* Success / error feedback */
.success-box {
  width: 100%;
  background: #dcfce7;
  border: 1px solid #86efac;
  color: #166534;
  border-radius: 0.375rem;
  padding: 1rem;
  font-size: 0.875rem;
}

.error-box {
  width: 100%;
  background: #fee2e2;
  border: 1px solid #fca5a5;
  color: #991b1b;
  border-radius: 0.375rem;
  padding: 1rem;
  font-size: 0.875rem;
}
</style>
