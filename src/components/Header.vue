<template>
  <header class="header">
    <div class="header-content">
      <button 
        class="menu-toggle" 
        @click="$emit('toggle-sidebar')"
        v-if="!isMobile"
      >
        <i class="pi pi-bars"></i>
      </button>
      
      <div class="search-container">
        <i class="pi pi-search search-icon"></i>
        <input 
          type="text" 
          placeholder="Type to search..." 
          v-model="searchQuery"
          @input="$emit('search', searchQuery)"
        />
      </div>
      
      <div class="header-actions">
        <button class="action-button">
          <i class="pi pi-bell"></i>
          <span class="notification-count">3</span>
        </button>
        <button class="action-button">
          <i class="pi pi-comment"></i>
          <span class="notification-count">2</span>
        </button>
        <div class="user-profile">
          <img :src="user.avatar" alt="User profile" class="profile-image" />
          <div class="user-info">
            <div class="user-name">{{ user.name }}</div>
            <div class="user-role">{{ user.role }}</div>
          </div>
        </div>
      </div>
    </div>
  </header>
</template>

<script>
export default {
  name: 'Header',
  props: {
    user: {
      type: Object,
      required: true
    },
    isMobile: {
      type: Boolean,
      default: false
    }
  },
  emits: ['toggle-sidebar', 'search'],
  data() {
    return {
      searchQuery: ''
    };
  }
};
</script>

<style scoped>
.header {
  background: white;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  padding: 10px 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 60px;
  z-index: 100;
  position: sticky;
  top: 0;
}

.header-content {
  display: flex;
  align-items: center;
  width: 100%;
}

.menu-toggle {
  background: none;
  border: none;
  color: #4b5563;
  font-size: 1.2rem;
  cursor: pointer;
  padding: 10px;
  border-radius: 50%;
  transition: all 0.3s ease;
}

.menu-toggle:hover {
  background-color: #f3f4f6;
}

.search-container {
  flex: 1;
  margin: 0 20px;
  position: relative;
}

.search-icon {
  position: absolute;
  left: 10px;
  top: 50%;
  transform: translateY(-50%);
  color: #9ca3af;
}

.search-container input {
  width: 100%;
  padding: 10px 10px 10px 30px;
  border: 1px solid #d1d5db;
  border-radius: 8px;
  outline: none;
  font-size: 0.9rem;
  transition: all 0.3s ease;
}

.search-container input:focus {
  border-color: #3b82f6;
  box-shadow: 0 0 0 2px rgba(59, 130, 246, 0.2);
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 20px;
}

.action-button {
  background: none;
  border: none;
  color: #4b5563;
  font-size: 1.2rem;
  cursor: pointer;
  padding: 10px;
  border-radius: 50%;
  transition: all 0.3s ease;
  position: relative;
}

.action-button:hover {
  background-color: #f3f4f6;
  color: #3b82f6;
}

.notification-count {
  position: absolute;
  top: -8px;
  right: -8px;
  background-color: #ef4444;
  color: white;
  font-size: 0.6rem;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.user-profile {
  display: flex;
  align-items: center;
  gap: 10px;
}

.profile-image {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  object-fit: cover;
}

.user-info {
  display: flex;
  flex-direction: column;
}

.user-name {
  font-weight: 500;
  font-size: 0.9rem;
  color: #1f2937;
}

.user-role {
  font-size: 0.75rem;
  color: #6b7280;
}

/* Mobile styles */
@media (max-width: 768px) {
  .header {
    padding: 10px 10px;
  }
  
  .header-content {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .search-container {
    width: 100%;
    margin: 10px 0 0 0;
  }
  
  .header-actions {
    width: 100%;
    justify-content: flex-end;
    margin-top: 10px;
  }
  
  .action-button {
    margin: 0 5px;
  }
  
  .user-profile {
    margin-top: 5px;
  }
}
</style>