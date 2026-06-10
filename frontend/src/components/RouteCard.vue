<template>
  <article class="route-card">
    <div class="route-head">
      <div>
        <p class="eyebrow">{{ route.city }} · {{ route.days }} 天</p>
        <h3>{{ route.title }}</h3>
      </div>
      <span v-if="route.is_full" class="tag tag-full">名额已满</span>
      <span v-else class="tag">{{ route.status_label }}</span>
    </div>
    <p class="description">{{ route.description }}</p>
    <div class="budget-grid">
      <span>基础费用 <b>¥{{ route.base_cost }}</b></span>
      <span>门票合计 <b>¥{{ route.ticket_total }}</b></span>
      <span>预计总价 <b>¥{{ route.estimated_cost }}</b></span>
    </div>
    <div class="progress-row">
      <div class="progress-label">
        <span>已报名 {{ route.enrolled_count }}/{{ route.min_group_size }}</span>
        <span v-if="route.is_full" class="status-full">名额已满</span>
        <span v-else-if="route.remaining_to_form > 0" class="status-forming">
          距离成团还差 <b>{{ route.remaining_to_form }}</b> 人
        </span>
        <span v-else class="status-formed">已成团</span>
      </div>
      <div class="progress-track" :class="{ 'track-full': route.is_full }">
        <i :style="{ width: `${route.group_progress}%` }"></i>
      </div>
    </div>
    <ol class="stop-list">
      <li v-for="stop in route.stops" :key="stop.id">
        <span>D{{ stop.day }}-{{ stop.order }}</span>
        <div>
          <b>{{ stop.attraction.name }}</b>
          <p>{{ stop.note }}</p>
        </div>
      </li>
    </ol>
  </article>
</template>

<script setup>
defineProps({
  route: { type: Object, required: true },
});
</script>

<style scoped>
.progress-label {
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-size: 14px;
  color: #4b5563;
}

.status-forming {
  color: #b45309;
  font-weight: 600;
  font-size: 13px;
}

.status-forming b {
  color: #d97706;
  font-size: 15px;
}

.status-formed {
  color: #0f766e;
  font-weight: 700;
  font-size: 13px;
}

.status-full {
  color: #b42318;
  font-weight: 700;
  font-size: 13px;
}

.tag-full {
  background: #fde8e8;
  color: #b42318;
}

.track-full i {
  background: #dc2626 !important;
}
</style>
