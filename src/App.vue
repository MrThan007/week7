<template>
  <div class="dashboard-container">
    <!-- Sidebar -->
    <Sidebar :collapsed="sidebarCollapsed" @toggle-sidebar="sidebarCollapsed = !sidebarCollapsed" />

    <!-- Main Content -->
    <div class="main-content">
      <!-- Header -->
      <Header 
        :user="currentUser"
        @search="onSearch"
        @toggle-sidebar="sidebarCollapsed = !sidebarCollapsed"
      />

      <!-- Dashboard Content -->
      <main class="dashboard-content">
        <!-- Stats Cards -->
        <div class="stats-grid">
          <StatCard 
            v-for="(stat, index) in stats" 
            :key="index"
            :title="stat.title"
            :value="stat.value"
            :change="stat.change"
            :icon="stat.icon"
            :color="stat.color"
          />
        </div>

        <!-- Charts Section -->
        <div class="charts-section">
          <div class="chart-card">
            <ChartLine 
              :data="lineChartData"
              :options="lineChartOptions"
              title="Total Revenue & Sales"
              subtitle="12.04.2022 - 12.05.2022"
            />
          </div>
          <div class="chart-card">
            <ChartBar 
              :data="barChartData"
              :options="barChartOptions"
              title="Profit this week"
              subtitle="This Week"
            />
          </div>
        </div>

        <!-- Data Tables Section -->
        <div class="tables-section">
          <div class="table-card">
            <h3>Recent Orders</h3>
            <DataTable 
              :value="orders" 
              :paginator="true" 
              :rows="10"
              :responsive="true"
              :scrollable="true"
              scrollHeight="400px"
            >
              <Column field="id" header="ID"></Column>
              <Column field="customer" header="Customer"></Column>
              <Column field="date" header="Date"></Column>
              <Column field="amount" header="Amount"></Column>
              <Column field="status" header="Status">
                <template #body="slotProps">
                  <Tag 
                    :value="slotProps.data.status" 
                    :severity="getStatusSeverity(slotProps.data.status)"
                  />
                </template>
              </Column>
              <Column field="actions" header="Actions">
                <template #body="slotProps">
                  <Button 
                    icon="pi pi-eye" 
                    severity="info" 
                    size="small" 
                    @click="viewOrder(slotProps.data)"
                  />
                  <Button 
                    icon="pi pi-pencil" 
                    severity="warning" 
                    size="small" 
                    @click="editOrder(slotProps.data)"
                  />
                </template>
              </Column>
            </DataTable>
          </div>

          <div class="table-card">
            <h3>Latest Users</h3>
            <DataTable 
              :value="users" 
              :paginator="true" 
              :rows="8"
              :responsive="true"
              :scrollable="true"
              scrollHeight="400px"
            >
              <Column field="name" header="Name"></Column>
              <Column field="email" header="Email"></Column>
              <Column field="role" header="Role"></Column>
              <Column field="lastLogin" header="Last Login"></Column>
              <Column field="status" header="Status">
                <template #body="slotProps">
                  <Tag 
                    :value="slotProps.data.status" 
                    :severity="getUserStatusSeverity(slotProps.data.status)"
                  />
                </template>
              </Column>
            </DataTable>
          </div>
        </div>

        <!-- Form Section -->
        <div class="form-section">
          <div class="form-card">
            <h3>Add New Product</h3>
            
              <div class="p-fluid p-formgrid p-grid">
                <div class="p-field p-col-12 p-md-6">
                  <label for="productName">Product Name</label>
                  <InputText id="productName" v-model="product.name" placeholder="Enter product name" />
                </div>
                <div class="p-field p-col-12 p-md-6">
                  <label for="category">Category</label>
                  <Dropdown 
                    id="category" 
                    v-model="product.category" 
                    :options="categories" 
                    optionLabel="name" 
                    placeholder="Select category"
                  />
                </div>
                <div class="p-field p-col-12 p-md-6">
                  <label for="price">Price</label>
                  <InputNumber 
                    id="price" 
                    v-model="product.price" 
                    :minFractionDigits="2" 
                    :maxFractionDigits="2" 
                    placeholder="Enter price"
                  />
                </div>
                <div class="p-field p-col-12 p-md-6">
                  <label for="stock">Stock Quantity</label>
                  <InputNumber 
                    id="stock" 
                    v-model="product.stock" 
                    placeholder="Enter stock quantity"
                  />
                </div>
                <div class="p-field p-col-12">
                  <label for="description">Description</label>
                  <Textarea 
                    id="description" 
                    v-model="product.description" 
                    rows="3" 
                    placeholder="Enter product description"
                  />
                </div>
                <div class="p-field p-col-12">
                  <Button 
                    label="Add Product" 
                    icon="pi pi-plus" 
                    severity="success" 
                    @click="addProduct"
                  />
                </div>
              </div>
          </div>
        </div>
      </main>
    </div>
  </div>
</template>

<script>
import Sidebar from './components/Sidebar.vue';
import Header from './components/Header.vue';
import StatCard from './components/StatCard.vue';
import ChartLine from './components/ChartLine.vue';
import DataTable from 'primevue/datatable';
import Column from 'primevue/column';
import Button from 'primevue/button';
import InputText from 'primevue/inputtext';
import Dropdown from 'primevue/dropdown';
import InputNumber from 'primevue/inputnumber';
import Textarea from 'primevue/textarea';
import Calendar from './components/Calendar.vue';
 
export default {
  name: 'AdminDashboard',
  components: {
    Sidebar,
    Header,
    StatCard,
    ChartLine,
    DataTable,
    Column,
    Button,
    InputText,
    Dropdown,
    InputNumber,
    Textarea,
    Calendar,
  },
  data() {
    return {
      sidebarCollapsed: false,
      currentUser: {
        name: 'Thomas Annee',
        role: 'UX Designer',
        avatar: 'https://primefaces.org/cdn/primereact/images/avatar/alan.png'
      },
      stats: [
        {
          title: 'Total Views',
          value: '$3.456K',
          change: '0.43% ↑',
          icon: 'pi pi-eye',
          color: 'blue'
        },
        {
          title: 'Total Profit',
          value: '$45.2K',
          change: '4.35% ↑',
          icon: 'pi pi-shopping-cart',
          color: 'green'
        },
        {
          title: 'Total Products',
          value: '2.450',
          change: '2.59% ↑',
          icon: 'pi pi-file',
          color: 'purple'
        },
        {
          title: 'Total Users',
          value: '3.456',
          change: '-0.95% ↓',
          icon: 'pi pi-users',
          color: 'orange'
        }
      ],
      lineChartData: {
        labels: ['Sep', 'Oct', 'Nov', 'Dec', 'Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug'],
        datasets: [
          {
            label: 'Total Revenue',
            data: [25, 15, 35, 20, 10, 45, 60, 50, 30, 40, 25, 45],
            borderColor: '#42A5F5',
            backgroundColor: 'rgba(66, 165, 245, 0.2)',
            fill: true,
            tension: 0.4
          },
          {
            label: 'Total Sales',
            data: [30, 20, 40, 25, 15, 50, 65, 55, 35, 45, 30, 50],
            borderColor: '#E91E63',
            backgroundColor: 'rgba(233, 30, 99, 0.2)',
            fill: true,
            tension: 0.4
          }
        ]
      },
      lineChartOptions: {
        responsive: true,
        maintainAspectRatio: false,
        plugins: {
          legend: {
            position: 'top'
          }
        },
        scales: {
          y: {
            beginAtZero: true
          }
        }
      },
      barChartData: {
        labels: ['M', 'T', 'W', 'T', 'F', 'S', 'S'],
        datasets: [
          {
            label: 'Sales',
            data: [40, 70, 60, 50, 20, 55, 75],
            backgroundColor: '#3B82F6',
            borderColor: '#3B82F6',
            borderWidth: 1
          },
          {
            label: 'Revenue',
            data: [20, 10, 30, 25, 15, 25, 15],
            backgroundColor: '#10B981',
            borderColor: '#10B981',
            borderWidth: 1
          }
        ]
      },
      barChartOptions: {
        responsive: true,
        maintainAspectRatio: false,
        plugins: {
          legend: {
            position: 'top'
          }
        },
        scales: {
          y: {
            beginAtZero: true
          }
        }
      },
      orders: [
        { id: 'ORD-001', customer: 'John Doe', date: '2023-05-15', amount: '$125.00', status: 'Completed' },
        { id: 'ORD-002', customer: 'Jane Smith', date: '2023-05-14', amount: '$250.00', status: 'Processing' },
        { id: 'ORD-003', customer: 'Mike Johnson', date: '2023-05-13', amount: '$89.50', status: 'Shipped' },
        { id: 'ORD-004', customer: 'Sarah Wilson', date: '2023-05-12', amount: '$320.00', status: 'Delivered' },
        { id: 'ORD-005', customer: 'David Brown', date: '2023-05-11', amount: '$150.75', status: 'Pending' },
        { id: 'ORD-006', customer: 'Lisa Davis', date: '2023-05-10', amount: '$190.25', status: 'Cancelled' },
        { id: 'ORD-007', customer: 'Robert Miller', date: '2023-05-09', amount: '$210.50', status: 'Processing' },
        { id: 'ORD-008', customer: 'Emily Garcia', date: '2023-05-08', amount: '$175.00', status: 'Completed' }
      ],
      users: [
        { name: 'John Doe', email: 'john@example.com', role: 'Admin', lastLogin: '2023-05-15', status: 'Active' },
        { name: 'Jane Smith', email: 'jane@example.com', role: 'User', lastLogin: '2023-05-14', status: 'Active' },
        { name: 'Mike Johnson', email: 'mike@example.com', role: 'Editor', lastLogin: '2023-05-13', status: 'Inactive' },
        { name: 'Sarah Wilson', email: 'sarah@example.com', role: 'User', lastLogin: '2023-05-12', status: 'Active' },
        { name: 'David Brown', email: 'david@example.com', role: 'Admin', lastLogin: '2023-05-11', status: 'Active' },
        { name: 'Lisa Davis', email: 'lisa@example.com', role: 'User', lastLogin: '2023-05-10', status: 'Active' },
        { name: 'Robert Miller', email: 'robert@example.com', role: 'Editor', lastLogin: '2023-05-09', status: 'Inactive' },
        { name: 'Emily Garcia', email: 'emily@example.com', role: 'User', lastLogin: '2023-05-08', status: 'Active' }
      ],
      categories: [
        { name: 'Electronics', code: 'ELECTRONICS' },
        { name: 'Clothing', code: 'CLOTHING' },
        { name: 'Books', code: 'BOOKS' },
        { name: 'Home & Garden', code: 'HOME_GARDEN' },
        { name: 'Sports', code: 'SPORTS' }
      ],
      product: {
        name: '',
        category: null,
        price: null,
        stock: null,
        description: ''
      }
    };
  },
  methods: {
    onSearch(query) {
      console.log('Searching:', query);
    },
    viewOrder(order) {
      alert(`Viewing order ${order.id}`);
    },
    editOrder(order) {
      alert(`Editing order ${order.id}`);
    },
    addProduct() {
      if (this.product.name && this.product.category && this.product.price && this.product.stock) {
        alert('Product added successfully!');
        // Reset form
        this.product = {
          name: '',
          category: null,
          price: null,
          stock: null,
          description: ''
        };
      } else {
        alert('Please fill in all required fields');
      }
    },
    getStatusSeverity(status) {
      switch (status) {
        case 'Completed': return 'success';
        case 'Processing': return 'info';
        case 'Shipped': return 'warning';
        case 'Delivered': return 'success';
        case 'Pending': return 'secondary';
        case 'Cancelled': return 'danger';
        default: return 'secondary';
      }
    },
    getUserStatusSeverity(status) {
      return status === 'Active' ? 'success' : 'danger';
    }
  }
};
</script>

<style scoped>
/* === LAYOUT === */
.dashboard-container {
  display: flex;
  min-height: 100vh;
  position: relative;
}

/* === SIDEBAR: Fixed in place === */
/* This must match Sidebar.vue width */
.sidebar {
  position: fixed;
  top: 0;
  left: 0;
  width: 250px;
  height: 100vh;
  background: #1e293b;
  color: white;
  z-index: 1000;
  transition: width 0.3s ease;
  overflow-y: auto;
}

.sidebar-collapsed {
  width: 70px;
}

/* === MAIN CONTENT: Never under sidebar === */
.main-content {
  flex: 1;
  margin-left: 250px; /* Must match sidebar width */
  transition: margin-left 0.3s ease;
  min-height: 100vh;
  background-color: #f8f9fa;
}

/* When sidebar collapses, shift content */
.main-content.sidebar-collapsed {
  margin-left: 70px;
}

/* === HEADER & CONTENT === */
.dashboard-content {
  padding: 20px;
  min-height: calc(100vh - 60px);
  box-sizing: border-box;
}

/* === STATS === */
.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  margin-bottom: 30px;
}

/* === CHARTS === */
.charts-section {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 20px;
  margin-bottom: 30px;
}

.chart-card {
  background: white;
  border-radius: 8px;
  padding: 20px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

/* === TABLES === */
.tables-section {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  margin-bottom: 30px;
}

.table-card {
  background: white;
  border-radius: 8px;
  padding: 20px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.table-card h3 {
  margin: 0 0 15px 0;
  font-size: 1.1rem;
  color: #1f2937;
  border-bottom: 1px solid #e5e7eb;
  padding-bottom: 8px;
}

/* === FORM === */
.form-section {
  margin-bottom: 30px;
}

.form-card {
  background: white;
  border-radius: 8px;
  padding: 25px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.form-card h3 {
  margin: 0 0 20px 0;
  font-size: 1.2rem;
  color: #1f2937;
  font-weight: 600;
}

/* === RESPONSIVE === */
@media (max-width: 1200px) {
  .charts-section,
  .tables-section {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 768px) {
  .stats-grid {
    grid-template-columns: 1fr;
  }

  .dashboard-content {
    padding: 15px;
  }

  .chart-card,
  .table-card,
  .form-card {
    padding: 15px;
  }

  /* On mobile, collapse sidebar by default */
  .main-content {
    margin-left: 70px;
  }

  .main-content.sidebar-expanded {
    margin-left: 250px;
  }
}

/* === OPTIONAL: Smooth hover effect === */
.card {
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}
</style>