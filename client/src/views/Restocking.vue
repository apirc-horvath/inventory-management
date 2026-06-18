<template>
  <div class="restocking">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
    </div>

    <div v-if="loading" class="loading">{{ t('common.loading') }}</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <!-- Success banner shown after placing an order -->
      <div v-if="successMessage" class="success-banner">{{ successMessage }}</div>

      <!-- Budget + summary control panel -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.budget') }}</h3>
        </div>

        <div class="budget-control">
          <div class="budget-amount">{{ formatCurrency(budget, currentCurrency) }}</div>
          <input
            type="range"
            class="budget-slider"
            min="0"
            :max="maxBudget"
            :step="budgetStep"
            v-model.number="budget"
          />
          <p class="budget-hint">{{ t('restocking.budgetHint') }}</p>
        </div>

        <div class="stats-grid">
          <div class="stat-card info">
            <div class="stat-label">{{ t('restocking.estimatedCost') }}</div>
            <div class="stat-value">{{ formatCurrency(selectedTotal, currentCurrency) }}</div>
          </div>
          <div :class="['stat-card', remaining < 0 ? 'danger' : 'success']">
            <div class="stat-label">{{ t('restocking.remainingBudget') }}</div>
            <div class="stat-value">{{ formatCurrency(remaining, currentCurrency) }}</div>
          </div>
          <div class="stat-card">
            <div class="stat-label">{{ t('restocking.itemsSelected', { count: selectedCount }) }}</div>
            <div class="stat-value">{{ selectedCount }}</div>
          </div>
        </div>

        <div class="order-actions">
          <span v-if="isOverBudget" class="over-budget">
            {{ t('restocking.overBudget', { amount: formatCurrency(selectedTotal - budget, currentCurrency) }) }}
          </span>
          <button
            class="place-order-btn"
            :disabled="!canPlaceOrder"
            @click="placeOrder"
          >
            {{ submitting ? t('restocking.placing') : t('restocking.placeOrder') }}
          </button>
        </div>
      </div>

      <!-- Recommendations table -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.recommendations') }}</h3>
          <span class="card-hint">{{ t('restocking.recommendationsHint') }}</span>
        </div>

        <div v-if="lines.length === 0" class="empty-state">
          {{ t('restocking.noRecommendations') }}
        </div>
        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th class="col-select"></th>
                <th>{{ t('restocking.table.sku') }}</th>
                <th>{{ t('restocking.table.itemName') }}</th>
                <th>{{ t('restocking.table.trend') }}</th>
                <th>{{ t('restocking.table.currentDemand') }}</th>
                <th>{{ t('restocking.table.forecastedDemand') }}</th>
                <th>{{ t('restocking.table.quantity') }}</th>
                <th>{{ t('restocking.table.unitCost') }}</th>
                <th>{{ t('restocking.table.lineCost') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="line in lines" :key="line.item_sku">
                <td class="col-select">
                  <input type="checkbox" v-model="line.selected" />
                </td>
                <td><strong>{{ line.item_sku }}</strong></td>
                <td>{{ translateProductName(line.item_name) }}</td>
                <td>
                  <span :class="['badge', line.trend]">
                    {{ t(`trends.${line.trend}`) }}
                  </span>
                </td>
                <td>{{ line.current_demand }}</td>
                <td><strong>{{ line.forecasted_demand }}</strong></td>
                <td>
                  <input
                    type="number"
                    class="qty-input"
                    min="1"
                    v-model.number="line.quantity"
                  />
                </td>
                <td>{{ formatCurrency(line.unit_cost, currentCurrency) }}</td>
                <td>
                  <strong>{{ formatCurrency(line.quantity * line.unit_cost, currentCurrency) }}</strong>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'
import { formatCurrency } from '../utils/currency'

export default {
  name: 'Restocking',
  setup() {
    const { t, currentCurrency, translateProductName } = useI18n()

    const loading = ref(true)
    const error = ref(null)
    const submitting = ref(false)
    const successMessage = ref(null)

    const recommendations = ref([])
    // Editable working copy: each rec gets an editable quantity + selected flag
    const lines = ref([])
    const budget = ref(0)

    // Max budget = sum of all line costs, rounded up to nearest 500
    const maxBudget = computed(() => {
      const total = recommendations.value.reduce((sum, rec) => sum + rec.line_cost, 0)
      return Math.ceil(total / 500) * 500
    })

    // Slider step ~ 1/100 of the range, but at least 1
    const budgetStep = computed(() => {
      return Math.max(1, Math.round(maxBudget.value / 100))
    })

    // Sum of selected lines (quantity * unit_cost)
    const selectedTotal = computed(() => {
      return lines.value
        .filter(line => line.selected)
        .reduce((sum, line) => sum + line.quantity * line.unit_cost, 0)
    })

    const selectedCount = computed(() => {
      return lines.value.filter(line => line.selected).length
    })

    const remaining = computed(() => budget.value - selectedTotal.value)
    const isOverBudget = computed(() => selectedTotal.value > budget.value)

    const canPlaceOrder = computed(() => {
      return selectedCount.value > 0 && !isOverBudget.value && !submitting.value
    })

    // Reset quantities to recommended values, then greedily select items in
    // priority order while they fit the budget. Cheaper later items may still
    // fit even after a pricier earlier one is skipped, so keep scanning.
    const autoSelectWithinBudget = () => {
      let runningTotal = 0
      for (const line of lines.value) {
        line.quantity = line.recommended_quantity
        const lineCost = line.quantity * line.unit_cost
        if (runningTotal + lineCost <= budget.value) {
          line.selected = true
          runningTotal += lineCost
        } else {
          line.selected = false
        }
      }
    }

    const buildLines = () => {
      lines.value = recommendations.value.map(rec => ({
        ...rec,
        quantity: rec.recommended_quantity,
        selected: false
      }))
    }

    const loadRecommendations = async () => {
      try {
        loading.value = true
        error.value = null
        recommendations.value = await api.getRestockRecommendations()
        buildLines()
        // Initialise budget at ~50% of max, snapped to the slider step
        const half = maxBudget.value / 2
        budget.value = Math.round(half / budgetStep.value) * budgetStep.value
        autoSelectWithinBudget()
      } catch (err) {
        error.value = 'Failed to load restock recommendations: ' + err.message
        console.error('Load restock recommendations error:', err)
      } finally {
        loading.value = false
      }
    }

    // Dragging the slider re-runs the recommendation; manual edits persist
    // until the slider moves again.
    watch(budget, () => {
      autoSelectWithinBudget()
    })

    const placeOrder = async () => {
      if (!canPlaceOrder.value) return
      try {
        submitting.value = true
        successMessage.value = null
        const items = lines.value
          .filter(line => line.selected)
          .map(line => ({
            item_sku: line.item_sku,
            item_name: line.item_name,
            quantity: line.quantity,
            unit_cost: line.unit_cost
          }))
        const result = await api.createRestockOrder({
          budget: budget.value,
          items
        })
        successMessage.value = t('restocking.orderPlaced', { orderNumber: result.order_number })
        // Reload recommendations (resets selection/quantities)
        await loadRecommendations()
      } catch (err) {
        error.value = t('restocking.orderFailed')
        console.error('Place restock order error:', err)
      } finally {
        submitting.value = false
      }
    }

    onMounted(loadRecommendations)

    return {
      t,
      currentCurrency,
      translateProductName,
      formatCurrency,
      loading,
      error,
      submitting,
      successMessage,
      lines,
      budget,
      maxBudget,
      budgetStep,
      selectedTotal,
      selectedCount,
      remaining,
      isOverBudget,
      canPlaceOrder,
      placeOrder
    }
  }
}
</script>

<style scoped>
.success-banner {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 1rem;
  border-radius: 8px;
  margin-bottom: 1.25rem;
  font-size: 0.938rem;
}

.card-hint {
  color: #64748b;
  font-size: 0.875rem;
}

.budget-control {
  margin-bottom: 1.5rem;
}

.budget-amount {
  font-size: 2.25rem;
  font-weight: 700;
  color: #2563eb;
  letter-spacing: -0.025em;
  margin-bottom: 0.75rem;
}

.budget-slider {
  width: 100%;
  height: 6px;
  border-radius: 3px;
  background: #e2e8f0;
  outline: none;
  -webkit-appearance: none;
  appearance: none;
  cursor: pointer;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  border: 2px solid #ffffff;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
  cursor: pointer;
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  border: 2px solid #ffffff;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
  cursor: pointer;
}

.budget-hint {
  margin-top: 0.625rem;
  color: #64748b;
  font-size: 0.875rem;
}

.order-actions {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 1rem;
}

.over-budget {
  color: #dc2626;
  font-weight: 600;
  font-size: 0.875rem;
}

.place-order-btn {
  padding: 0.625rem 1.5rem;
  background: #2563eb;
  color: #ffffff;
  border: none;
  border-radius: 6px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn:disabled {
  background: #cbd5e1;
  cursor: not-allowed;
}

.empty-state {
  text-align: center;
  padding: 2rem;
  color: #64748b;
  font-size: 0.938rem;
}

.col-select {
  width: 40px;
}

.qty-input {
  width: 80px;
  padding: 0.375rem 0.5rem;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  font-size: 0.875rem;
  color: #334155;
}

.qty-input:focus {
  outline: 2px solid #2563eb;
  outline-offset: 0;
  border-color: #2563eb;
}
</style>
