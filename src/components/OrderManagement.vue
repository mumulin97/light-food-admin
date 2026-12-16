<script setup>
import { computed, onMounted, reactive, ref, watch } from 'vue'
import { ElMessage } from 'element-plus'
import AppIcon from './AppIcon.vue'
import { useOrders } from '../composables/useOrders'
import { useDashboard } from '../composables/useDashboard'
import { supabase } from '../lib/supabase'
import { syncInventoryStore, updateIngredientStock } from '../services/inventoryApi'
import { syncMemberStore, updateMember } from '../services/membersApi'
import { inventoryStore } from '../stores/inventory'
import { orderStore, setOrderStatus, STATUS_META, ALL_STATUSES, formatOrderItems } from '../stores/orders'
import { findMember } from '../stores/members'

const props = defineProps({
  query: { type: String, default: '' },
})

const TOTAL_ORDERS = 248
const pageSize = 5
const FILTER_STATUSES = ['全部', ...ALL_STATUSES]

const { enabled: useBackend, orders, loading, error: ordersLoadError, loadOrders, saveOrderState, listRange, setListRange } = useOrders()
const { storeIdByName, selectedStore } = useDashboard()

const draftFrom = ref('')
const draftTo = ref('')

const draftDateRange = computed({
  get() {
    if (!draftFrom.value || !draftTo.value) return null
    return [draftFrom.value, draftTo.value]
  },
  set(val) {
    if (Array.isArray(val) && val.length === 2) {
      draftFrom.value = val[0]
      draftTo.value = val[1]
    }
  },
})

function syncDraftRangeFromList() {
  const { from, to } = listRange.value
  draftFrom.value = from
  draftTo.value = to
}

const orderPage = ref(1)
const refreshing = ref(false)
const filtersVisible = ref(false)

const draftOrderId = ref('')
const draftStatus = ref('全部')
const appliedOrderId = ref('')
const appliedStatus = ref('全部')

const detailVisible = ref(false)
const detailOrder = ref(null)

// 订单列表演示数据：仅前端展示与本地状态流转，不写入 Supabase
const demoOrders = reactive([
  { id: '#QS-8806', customer: '沈亦舟', amount: 112.00, status: '待处理', time: '2026-12-16 12:38', method: '堂食', note: '不要洋葱', items: [['轻盈双人套餐', 1], ['浆果排毒思慕雪', 2]], avatarColor: '#dcefe5', memberId: null, ingredientsDeducted: false, pointsAccrued: false },
  { id: '#QS-8805', customer: '许薇', amount: 73.00, status: '制作中', time: '2026-12-16 12:26', method: '外卖', note: '', items: [['抹茶能量碗', 1], ['冷萃燕麦杯', 1]], avatarColor: '#e2edf8', memberId: null, ingredientsDeducted: true, pointsAccrued: false },
  { id: '#QS-8804', customer: '高子涵', amount: 72.00, status: '待取餐', time: '2026-12-16 12:12', method: '外带', note: '酱料分装', items: [['牛油果高纤卷', 2]], avatarColor: '#f4e6d5', memberId: null, ingredientsDeducted: true, pointsAccrued: false },
  { id: '#QS-8803', customer: '罗嘉', amount: 46.00, status: '已完成', time: '2026-12-16 11:58', method: '堂食', note: '', items: [['藜麦田园沙拉', 1], ['蔬菜沙拉', 1]], avatarColor: '#efe1f4', memberId: null, ingredientsDeducted: true, pointsAccrued: true },
  { id: '#QS-8802', customer: '唐芷晴', amount: 90.00, status: '待处理', time: '2026-12-16 11:44', method: '外卖', note: '少冰', items: [['抹茶能量碗', 2]], avatarColor: '#d9eeee', memberId: null, ingredientsDeducted: false, pointsAccrued: false },
  { id: '#QS-8801', customer: '施远', amount: 68.00, status: '已取消', time: '2026-12-16 11:30', method: '外带', note: '客户取消', items: [['轻盈双人套餐', 1]], avatarColor: '#f7e4df', memberId: null, ingredientsDeducted: false, pointsAccrued: false },
])
const isDemoOrder = order => demoOrders.includes(order)

const allOrders = computed(() => [...(useBackend ? orders.value : orderStore.orders), ...demoOrders])
const pendingOrderCount = computed(() => allOrders.value.filter(order => order.status === '待处理').length)
const orderTotalAmount = computed(() => allOrders.value.reduce((sum, order) => sum + Number(order.amount || 0), 0))
const inventoryWarningCount = computed(() => inventoryStore.ingredients.filter(item => Number(item.stock) <= Number(item.threshold)).length)

const filteredOrders = computed(() => {
  const keyword = props.query.trim().toLowerCase()
  const idKeyword = appliedOrderId.value.trim().toLowerCase()
  return allOrders.value.filter(order => {
    const queryMatched = !keyword || order.id.toLowerCase().includes(keyword) || order.customer.toLowerCase().includes(keyword) || order.items.some(([name]) => name.toLowerCase().includes(keyword))
    const idMatched = !idKeyword || order.id.toLowerCase().includes(idKeyword)
    const statusMatched = appliedStatus.value === '全部' || order.status === appliedStatus.value
    return queryMatched && idMatched && statusMatched
  })
})

const hasFilter = computed(() => Boolean(props.query.trim() || appliedOrderId.value.trim() || appliedStatus.value !== '全部'))
const pageOrders = computed(() => filteredOrders.value.slice((orderPage.value - 1) * pageSize, orderPage.value * pageSize))
const totalLabel = computed(() => (useBackend || hasFilter.value ? filteredOrders.value.length : TOTAL_ORDERS).toLocaleString('en-US'))
const orderRange = computed(() => {
  const total = filteredOrders.value.length
  if (!total) return '没有符合条件的订单'
  const start = (orderPage.value - 1) * pageSize + 1
  const end = Math.min(orderPage.value * pageSize, total)
  return `显示第 ${start}-${end} 条，共 ${totalLabel.value} 条订单`
})

watch([() => props.query, appliedOrderId, appliedStatus], () => { orderPage.value = 1 })
watch(selectedStore, () => {
  if (useBackend) {
    const storeId = storeIdByName.value[selectedStore.value]
    loadOrders({ storeId }).catch(() => {})
  }
})

onMounted(() => {
  syncDraftRangeFromList()
  if (useBackend) {
    appliedStatus.value = '全部'
    draftStatus.value = '全部'
    const storeId = storeIdByName.value[selectedStore.value]
    Promise.all([
      loadOrders({ storeId }).catch(() => {}),
      supabase ? syncInventoryStore(supabase) : Promise.resolve(),
      supabase ? syncMemberStore(supabase) : Promise.resolve(),
    ])
  }
})

function formatMoney(value) {
  return `¥${Number(value).toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`
}

function isTerminal(status) {
  return status === '已完成' || status === '已取消'
}

function rowClassName({ row }) {
  return isTerminal(row.status) ? 'is-terminal' : ''
}

async function applyFilters() {
  if (!draftFrom.value || !draftTo.value) {
    ElMessage({ message: '请选择完整的日期范围', type: 'warning', customClass: 'light-bites-message', duration: 2400 })
    return
  }
  if (draftFrom.value > draftTo.value) {
    ElMessage({ message: '开始日期不能晚于结束日期', type: 'warning', customClass: 'light-bites-message', duration: 2400 })
    return
  }
  appliedOrderId.value = draftOrderId.value
  appliedStatus.value = draftStatus.value
  orderPage.value = 1
  if (useBackend) {
    try {
      await setListRange(draftFrom.value, draftTo.value)
      const storeId = storeIdByName.value[selectedStore.value]
      await loadOrders({ storeId })
    } catch (e) {
      ElMessage({ message: e.message || '按日期加载订单失败', type: 'error', customClass: 'light-bites-message', duration: 3200 })
      return
    }
  }
  filtersVisible.value = false
  ElMessage({ message: '筛选条件已应用', type: 'success', customClass: 'light-bites-message', duration: 2400 })
}

async function changeStatus(order, status) {
  try {
    const { consumed, accrued } = setOrderStatus(order, status)
    if (useBackend && supabase && !isDemoOrder(order)) {
      await saveOrderState(order)
      for (const item of consumed) {
        const ing = inventoryStore.ingredients.find(row => row.name === item.name)
        if (ing) await updateIngredientStock(supabase, ing.id, ing.stock)
      }
      if (accrued?.member) {
        await updateMember(supabase, accrued.member.id, {
          points: accrued.member.points,
          balance: accrued.member.balance,
          spent: accrued.member.spent,
          tier: accrued.member.tier,
        })
      }
    }
    const parts = [`订单 ${order.id} 已更新为「${status}」`]
    if (consumed.length) parts.push(`已扣减原料：${consumed.map(item => `${item.name} ${item.amount}${item.unit}`).join('、')}`)
    if (accrued) {
      parts.push(`${accrued.member.name} +${accrued.gainedPoints} 积分`)
      if (accrued.upgraded) parts.push(`已升级为${accrued.tier}`)
    }
    ElMessage({ message: parts.join('，'), type: 'success', customClass: 'light-bites-message', duration: 2400 })
  } catch (e) {
    ElMessage({ message: e.message || '更新订单状态失败', type: 'error', customClass: 'light-bites-message', duration: 3200 })
  }
}

function memberName(order) {
  if (!order.memberId) return '散客'
  const member = findMember(order.memberId) || findMember(Number(order.memberId))
  return member ? `${member.name} · ${member.tier}` : '散客'
}

function openDetail(order) {
  detailOrder.value = order
  detailVisible.value = true
}

async function refreshOrders() {
  if (!useBackend) {
    refreshing.value = true
    window.setTimeout(() => {
      refreshing.value = false
      ElMessage({ message: '订单列表已刷新', type: 'success', customClass: 'light-bites-message', duration: 2400 })
    }, 700)
    return
  }
  refreshing.value = true
  try {
    const storeId = storeIdByName.value[selectedStore.value]
    await loadOrders({ storeId })
    ElMessage({ message: '订单列表已刷新', type: 'success', customClass: 'light-bites-message', duration: 2400 })
  } catch (e) {
    ElMessage({ message: e.message || '刷新失败', type: 'error', customClass: 'light-bites-message', duration: 3200 })
  } finally {
    refreshing.value = false
  }
}

function exportOrders() {
  const rows = [['订单号', '客户', '金额', '状态', '下单时间', '就餐方式', '备注', '商品'], ...filteredOrders.value.map(order => [order.id, order.customer, order.amount.toFixed(2), order.status, order.time, order.method, order.note || '', order.items.map(([name, qty]) => `${name}×${qty}`).join(' ')])]
  const csv = `﻿${rows.map(row => row.map(value => `"${String(value).replaceAll('"', '""')}"`).join(',')).join('\n')}`
  const url = URL.createObjectURL(new Blob([csv], { type: 'text/csv;charset=utf-8' }))
  const link = document.createElement('a')
  link.href = url
  link.download = '订单列表.csv'
  link.click()
  URL.revokeObjectURL(url)
  ElMessage({ message: '订单列表已导出', type: 'success', customClass: 'light-bites-message', duration: 2400 })
}
</script>

<template>
  <div class="order-content" v-loading="loading || refreshing" element-loading-text="正在同步订单数据">
    <p v-if="useBackend && ordersLoadError" class="dashboard-error" role="alert">{{ ordersLoadError }}（若提示缺少列，请在 Supabase 执行 supabase/migrations/003_order_flags.sql）</p>
    <section class="order-page-heading">
      <div><h1>订单管理</h1><p>实时监控并更新当前活跃订单状态。</p></div>
      <div class="order-heading-actions">
        <el-button class="order-filter-toggle" aria-label="订单筛选" @click="filtersVisible = !filtersVisible"><AppIcon name="filter" /></el-button>
        <el-button class="member-ghost-button" @click="exportOrders"><AppIcon name="download" />导出 CSV</el-button>
        <el-button class="member-primary-button" :loading="refreshing" @click="refreshOrders"><AppIcon v-if="!refreshing" name="refresh" />刷新</el-button>
      </div>
    </section>

    <section class="order-metrics" aria-label="订单经营指标">
      <article class="order-metric-card order-metric-card--pending">
        <span>待处理订单</span><strong>{{ pendingOrderCount }}</strong><small>等待门店接单处理</small>
        <span class="order-metric-badge">待处理</span>
        <img src="/dashboard-assets/console1-transparent.png" alt="" aria-hidden="true"/>
      </article>
      <article class="order-metric-card order-metric-card--amount">
        <span>今日订单总金额</span><strong>{{ formatMoney(orderTotalAmount) }}</strong><small>{{ allOrders.length }} 笔订单已计入</small>
        <img src="/dashboard-assets/console2-transparent-final.png" alt="" aria-hidden="true"/>
      </article>
      <article class="order-metric-card order-metric-card--warning">
        <span><AppIcon name="warning"/>库存预警</span><strong>{{ inventoryWarningCount }}</strong><small>项原料需要及时补货</small>
        <img src="/dashboard-assets/inventory-alert-siren.png" alt="" aria-hidden="true"/>
      </article>
    </section>

    <section v-if="filtersVisible" class="order-filters">
      <label class="order-filter-field order-filter-field--id"><span>订单编号</span><el-input v-model="draftOrderId" placeholder="如 #QS-90210" clearable @keyup.enter="applyFilters" /></label>
      <label class="order-filter-field order-filter-field--range">
        <span>日期范围</span>
        <el-date-picker
          v-model="draftDateRange"
          class="order-date-range-picker"
          popper-class="order-date-popper"
          type="daterange"
          size="large"
          range-separator="至"
          start-placeholder="开始日期"
          end-placeholder="结束日期"
          format="YYYY年MM月DD日"
          value-format="YYYY-MM-DD"
          :editable="true"
          :clearable="false"
          :teleported="true"
        />
      </label>
      <label class="order-filter-field order-filter-field--status"><span>状态</span><el-select v-model="draftStatus" popper-class="store-region-dropdown"><el-option v-for="item in FILTER_STATUSES" :key="item" :label="item" :value="item" /></el-select></label>
      <el-button class="order-apply-button" @click="applyFilters">应用筛选</el-button>
    </section>

    <div class="member-table-card">
      <el-table :data="pageOrders" class="member-table order-table" table-layout="fixed" :row-class-name="rowClassName" empty-text="没有符合条件的订单">
        <el-table-column prop="id" label="订单号" min-width="105"><template #default="{ row }"><span class="order-id">{{ row.id }}</span></template></el-table-column>
        <el-table-column label="客户" min-width="130"><template #default="{ row }"><div class="order-customer"><span class="order-avatar" :style="{ background: row.avatarColor }">{{ row.customer.charAt(0) }}</span><span>{{ row.customer }}</span></div></template></el-table-column>
        <el-table-column label="菜品" min-width="145" show-overflow-tooltip><template #default="{ row }"><span class="order-items-text">{{ formatOrderItems(row.items || []) }}</span></template></el-table-column>
        <el-table-column prop="note" label="备注" min-width="70"><template #default="{ row }"><span class="order-note">{{ row.note || '—' }}</span></template></el-table-column>
        <el-table-column label="金额" min-width="82"><template #default="{ row }"><strong class="order-amount">{{ formatMoney(row.amount) }}</strong></template></el-table-column>
        <el-table-column label="状态" min-width="105"><template #default="{ row }"><span class="order-status" :class="STATUS_META[row.status].class"><i v-if="STATUS_META[row.status].dot" />{{ row.status }}</span></template></el-table-column>
        <el-table-column prop="time" label="下单时间" min-width="125"><template #default="{ row }"><span class="order-time">{{ row.time }}</span></template></el-table-column>
        <el-table-column label="操作" width="135" align="left" class-name="table-op-column" label-class-name="table-op-column"><template #default="{ row }"><div class="table-row-actions"><button type="button" class="table-action-link" @click="openDetail(row)">详情</button><el-dropdown v-if="!isTerminal(row.status)" class="table-op-dropdown" trigger="click" popper-class="table-action-menu" @command="changeStatus(row, $event)"><button type="button" class="table-action-link">修改状态</button><template #dropdown><el-dropdown-menu><el-dropdown-item v-for="s in ALL_STATUSES.filter(item => item !== row.status)" :key="s" :command="s">{{ s }}</el-dropdown-item></el-dropdown-menu></template></el-dropdown><button v-else type="button" class="table-action-link" disabled>修改状态</button></div></template></el-table-column>
      </el-table>
      <footer class="member-table-footer"><span>{{ orderRange }}</span><el-pagination v-model:current-page="orderPage" background layout="prev, pager, next" :page-size="pageSize" :total="filteredOrders.length" :pager-count="5" /></footer>
    </div>
  </div>

  <el-drawer v-model="detailVisible" class="order-detail-drawer" size="540px" :with-header="false">
    <div class="modal-header"><div><h2>订单详情</h2></div><el-button class="icon-button" circle aria-label="关闭" @click="detailVisible = false"><AppIcon name="close" /></el-button></div>
    <div v-if="detailOrder" class="order-detail">
      <div class="order-detail-top"><div><small>订单编号</small><strong>{{ detailOrder.id }}</strong><span class="order-detail-time">{{ detailOrder.time }}</span></div><span class="order-status" :class="STATUS_META[detailOrder.status].class"><i v-if="STATUS_META[detailOrder.status].dot" />{{ detailOrder.status }}</span></div>
      <dl class="order-detail-meta">
        <div><dt>客户</dt><dd>{{ detailOrder.customer }}</dd></div>
        <div><dt>就餐方式</dt><dd>{{ detailOrder.method }}</dd></div>
        <div><dt>关联会员</dt><dd>{{ memberName(detailOrder) }}</dd></div>
        <div v-if="detailOrder.note"><dt>备注</dt><dd>{{ detailOrder.note }}</dd></div>
      </dl>
      <div class="order-detail-items">
        <span class="order-detail-label">商品明细</span>
        <div v-for="[name, qty] in detailOrder.items" :key="name" class="order-detail-item"><span>{{ name }}</span><span>× {{ qty }}</span></div>
      </div>
      <div class="order-detail-total"><span>合计</span><strong>{{ formatMoney(detailOrder.amount) }}</strong></div>
    </div>
  </el-drawer>
</template>
