<!-- src/components/StatCard.vue -->
<template>
  <div class="stat-card">
    <div class="card-header">
      <i :class="icon" class="card-icon"></i>
      <h3 class="card-title">{{ title }}</h3>
    </div>
    <div class="card-body">
      <div class="value">{{ value }}</div>
      <div class="change" :class="change.includes('↓') ? 'negative' : 'positive'">
        {{ change }}
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'StatCard',
  props: {
    title: String,
    value: String,
    change: String,
    icon: String
  }
};
</script>

<style scoped>
.stat-card {
  background: white;
  border-radius: 8px;
  padding: 20px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.card-header {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 15px;
}

.card-icon {
  font-size: 1.5rem;
  color: #3b82f6;
}

.card-title {
  font-size: 0.9rem;
  color: #6b7280;
  margin: 0;
}

.value {
  font-size: 1.8rem;
  font-weight: 700;
  color: #1f2937;
}

.change {
  font-size: 0.8rem;
  margin-top: 5px;
}

.positive {
  color: #10b981;
}

.negative {
  color: #ef4444;
}
</style>