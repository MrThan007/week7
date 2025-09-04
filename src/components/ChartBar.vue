<!-- src/components/ChartBar.vue -->
<template>
  <div class="chart-container">
    <div class="chart-header">
      <h3>{{ title }}</h3>
      <p class="subtitle">{{ subtitle }}</p>
    </div>
    <div class="chart-wrapper">
      <Chart 
        :type="'bar'" 
        :data="data" 
        :options="options" 
        style="height: 300px;"
      />
    </div>
  </div>
</template>

<script>
import Chart from 'primevue/chart';

export default {
  name: 'ChartBar',
  components: {
    Chart
  },
  props: {
    data: {
      type: Object,
      required: true
    },
    options: {
      type: Object,
      required: true
    },
    title: {
      type: String,
      required: true
    },
    subtitle: {
      type: String,
      required: true
    }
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
    width: 100%;
    height: 300px;
    position: relative;
    overflow: hidden;
    border-radius: 8px;
    background: #f9fafb;
    box-shadow: inset 0 1px 2px rgba(0, 0, 0, 0.05);
    display: flex;
    align-items: center;
    justify-content: center;
    transition: background-color 0.3s ease;
    margin-top: 15px;

}
</style>