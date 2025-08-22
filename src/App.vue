<template>
  <div id="app">
    <div class="d-flex">
      <!-- Sidebar Component (using the TurHRSidebar logic to handle events) -->
      <TurHRSidebar :active-item="currentPage" @item-changed="changePage" />

      <!-- Main Content Area with Header and Conditional Page -->
      <div class="flex-grow-1 main-content">
        <Header />
        
        <!-- Use v-if to conditionally render the correct page component -->
        <div v-if="currentPage === 'dashboard'">
          <Dashboard />
        </div>
        <div v-else-if="currentPage === 'Tasks'">
          <Tasks />
        </div>
        <div v-else class="p-4">
          <!-- Placeholder for other pages -->
          <h1 class="text-3xl font-bold mb-4">Content for {{ currentPage }}</h1>
          <p class="mt-2 text-gray-500">
            Click on 'Tasks' in the sidebar to see the Tasks page.
          </p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
// Import all necessary components
import TurHRSidebar from './components/TurHRSidebar.vue';
import Header from './components/Header.vue';
import Dashboard from './components/Dashboard.vue';
import Tasks from './components/Tasks.vue';

export default {
  name: 'App',
  components: {
    TurHRSidebar,
    Header,
    Dashboard,
    Tasks
  },
  data() {
    return {
      // The initial active page is 'dashboard'
      currentPage: 'dashboard',
    };
  },
  methods: {
    // This method is called by the sidebar to change the page
    changePage(newPage) {
      this.currentPage = newPage;
    },
  },
};
</script>

<style>
/* Global styles */
body {
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background-color: #f8f9fa;
}

#app {
  height: 100vh;
}

.main-content {
  /* Using Tailwind-like utility classes for layout from your previous code */
  flex: 1;
  overflow-x: hidden;
  display: flex;
  flex-direction: column;
}
</style>
