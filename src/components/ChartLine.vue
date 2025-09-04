<!-- src/components/ChartLine.vue -->
<template>
  <div class="chart-container">
    <div class="chart-header">
      <h3>{{ title }}</h3>
      <p class="subtitle">{{ subtitle }}</p>
    </div>
    <div class="chart-wrapper">
      <Chart :type="'line'" :data="data" :options="options" />
    </div>
  </div>
</template>

<script>
import Chart from 'primevue/chart';

export default {
  name: 'ChartLine',
  components: { Chart },
  props: {
    data: Object,
    options: Object,
    title: String,
    subtitle: String
  }
};
</script>

<style scoped>
.chart-container {
  background: white;
  border-radius: 8px;
  padding: 20px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  
}

.chart-header h3 {
  margin: 0 0 5px 0;
  color: #1f2937;

}

.subtitle {
  margin: 0;
  font-size: 0.9rem;
  color: #6b7280;

}

.chart-wrapper {
    height: 300px;
    position: relative;
    width: 100%;

}
</style>