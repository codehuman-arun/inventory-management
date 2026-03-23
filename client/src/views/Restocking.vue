<script>
import { ref, computed, watch } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const { currentCurrency, translateProductName } = useI18n()

    const budget = ref(25000)
    const recommendations = ref([])
    const loading = ref(false)
    const submitting = ref(false)
    const successMessage = ref('')
    const errorMessage = ref('')

    const currencySymbol = computed(() => currentCurrency.value === 'JPY' ? '¥' : '$')

    const formatCurrency = (amount) => {
      return `${currencySymbol.value}${amount.toLocaleString('en-US', { maximumFractionDigits: 0 })}`
    }

    const totalEstimatedCost = computed(() => {
      return recommendations.value.reduce((sum, item) => sum + item.estimated_cost, 0)
    })

    const remainingBudget = computed(() => {
      return budget.value - totalEstimatedCost.value
    })

    const priorityBadgeClass = (priority) => {
      if (priority === 'critical') return 'badge danger'
      if (priority === 'high') return 'badge warning'
      return 'badge info'
    }

    let debounceTimer = null

    const loadRecommendations = async (budgetValue) => {
      loading.value = true
      errorMessage.value = ''
      try {
        recommendations.value = await api.getRestockRecommendations(budgetValue)
      } catch (err) {
        errorMessage.value = 'Failed to load recommendations.'
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    watch(budget, (newBudget) => {
      successMessage.value = ''
      clearTimeout(debounceTimer)
      debounceTimer = setTimeout(() => {
        loadRecommendations(newBudget)
      }, 300)
    }, { immediate: true })

    const placeOrder = async () => {
      if (!recommendations.value.length || submitting.value || loading.value) return

      submitting.value = true
      successMessage.value = ''
      errorMessage.value = ''

      const items = recommendations.value.map((item) => ({
        sku: item.sku,
        name: item.name,
        quantity: item.recommended_quantity,
        unit_cost: item.unit_cost
      }))

      try {
        const result = await api.createRestockOrder(items)
        const deliveryDate = new Date(result.expected_delivery)
        const formattedDelivery = !isNaN(deliveryDate.getTime())
          ? deliveryDate.toLocaleDateString('en-US', { year: 'numeric', month: 'long', day: 'numeric' })
          : result.expected_delivery
        successMessage.value = `Order ${result.order_number} placed successfully. Expected delivery: ${formattedDelivery}. Lead time: ${result.lead_time_days} days.`
        await loadRecommendations(budget.value)
      } catch (err) {
        errorMessage.value = 'Failed to place order. Please try again.'
        console.error(err)
      } finally {
        submitting.value = false
      }
    }

    return {
      budget,
      recommendations,
      loading,
      submitting,
      successMessage,
      errorMessage,
      totalEstimatedCost,
      remainingBudget,
      formatCurrency,
      priorityBadgeClass,
      translateProductName,
      placeOrder
    }
  }
}
</script>

<template>
  <div class="restocking-page">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Set your budget and get recommendations based on inventory levels and demand forecasts.</p>
    </div>

    <!-- Budget Card -->
    <div class="card">
      <div class="card-header">
        <span class="card-title">Available Budget</span>
      </div>
      <div class="budget-controls">
        <div class="slider-row">
          <input
            type="range"
            class="budget-slider"
            min="0"
            max="50000"
            step="500"
            v-model.number="budget"
          />
          <span class="budget-amount">{{ formatCurrency(budget) }}</span>
        </div>
        <div
          class="remaining-budget"
          :class="{ 'over-budget': remainingBudget < 0 }"
        >
          Remaining after selection:
          <strong>{{ formatCurrency(remainingBudget) }}</strong>
        </div>
      </div>
    </div>

    <!-- Success Message -->
    <div v-if="successMessage" class="success-block">
      {{ successMessage }}
    </div>

    <!-- Error Message -->
    <div v-if="errorMessage" class="error">
      {{ errorMessage }}
    </div>

    <!-- Recommendations Card -->
    <div class="card">
      <div class="card-header">
        <span class="card-title">Recommended Items ({{ recommendations.length }})</span>
      </div>

      <div v-if="loading" class="loading">Loading recommendations...</div>

      <div v-else-if="!recommendations.length" class="empty-state">
        All items are well-stocked within your budget.
      </div>

      <div v-else>
        <div class="table-container">
          <table>
            <thead>
              <tr>
                <th>SKU</th>
                <th>Item Name</th>
                <th>Warehouse</th>
                <th>On Hand / Reorder Point</th>
                <th>Priority</th>
                <th>Reason</th>
                <th>Qty to Order</th>
                <th>Unit Cost</th>
                <th>Subtotal</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendations" :key="item.sku">
                <td>{{ item.sku }}</td>
                <td>{{ translateProductName(item.name) }}</td>
                <td>{{ item.warehouse }}</td>
                <td>{{ item.quantity_on_hand }} / {{ item.reorder_point }}</td>
                <td>
                  <span :class="priorityBadgeClass(item.priority)">{{ item.priority }}</span>
                </td>
                <td class="reason-cell">{{ item.reason }}</td>
                <td>{{ item.recommended_quantity }}</td>
                <td>{{ formatCurrency(item.unit_cost) }}</td>
                <td class="subtotal-cell">{{ formatCurrency(item.estimated_cost) }}</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="total-row">
          <span class="total-label">Total Estimated Cost:</span>
          <span class="total-value">{{ formatCurrency(totalEstimatedCost) }}</span>
        </div>
      </div>

      <div class="actions-row">
        <button
          class="place-order-btn"
          :disabled="!recommendations.length || loading || submitting"
          @click="placeOrder"
        >
          {{ submitting ? 'Placing Order...' : 'Place Order' }}
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.restocking-page {
  padding: 0;
}

/* Budget Controls */
.budget-controls {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.slider-row {
  display: flex;
  align-items: center;
  gap: 1.5rem;
}

.budget-slider {
  flex: 1;
  height: 6px;
  appearance: none;
  -webkit-appearance: none;
  background: #e2e8f0;
  border-radius: 3px;
  outline: none;
  cursor: pointer;
  accent-color: #2563eb;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
  transition: box-shadow 0.2s ease;
}

.budget-slider::-webkit-slider-thumb:hover {
  box-shadow: 0 2px 8px rgba(37, 99, 235, 0.5);
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: none;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
}

.budget-amount {
  font-size: 1.75rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
  min-width: 8rem;
  text-align: right;
}

.remaining-budget {
  font-size: 0.875rem;
  color: #059669;
}

.remaining-budget.over-budget {
  color: #dc2626;
}

/* Success Block */
.success-block {
  background: #d1fae5;
  color: #065f46;
  border: 1px solid #a7f3d0;
  border-radius: 8px;
  padding: 1rem 1.25rem;
  font-size: 0.938rem;
  font-weight: 500;
  margin-bottom: 1.25rem;
}

/* Empty State */
.empty-state {
  text-align: center;
  padding: 3rem;
  color: #64748b;
  font-size: 0.938rem;
}

/* Table cells */
.reason-cell {
  max-width: 200px;
  white-space: normal;
  color: #64748b;
}

.subtotal-cell {
  font-weight: 600;
  color: #0f172a;
  text-align: right;
}

/* Total Row */
.total-row {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  gap: 1rem;
  padding: 0.875rem 0.75rem;
  border-top: 2px solid #e2e8f0;
  margin-top: 0.25rem;
}

.total-label {
  font-size: 0.875rem;
  font-weight: 600;
  color: #475569;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.total-value {
  font-size: 1.125rem;
  font-weight: 700;
  color: #0f172a;
}

/* Actions */
.actions-row {
  display: flex;
  justify-content: flex-end;
  padding-top: 1rem;
  margin-top: 0.5rem;
  border-top: 1px solid #f1f5f9;
}

.place-order-btn {
  background: #2563eb;
  color: #ffffff;
  border: none;
  padding: 0.75rem 2rem;
  border-radius: 8px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease, box-shadow 0.2s ease;
  letter-spacing: 0.01em;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
  box-shadow: 0 4px 12px rgba(37, 99, 235, 0.3);
}

.place-order-btn:disabled {
  background: #94a3b8;
  cursor: not-allowed;
  box-shadow: none;
}
</style>
