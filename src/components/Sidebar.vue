<template>
  <div class="sidebar d-flex flex-column p-3">
    <!-- Logo and Profile Icon -->
    <div class="d-flex align-items-center justify-content-between mb-4">
      <div class="d-flex align-items-center">
        <div class="logo-circle rounded me-2">
          <i class="bi bi-t-square text-white fs-5"></i>
        </div>
        <h5 class="mb-0 fw-bold">TurHR</h5>
      </div>
      <div class="profile-icon">
        <img src="https://randomuser.me/api/portraits/men/32.jpg" alt="Profile" class="profile-avatar">
      </div>
    </div>

    <!-- Navigation -->
    <nav class="flex-grow-1">
      <ul class="nav nav-pills flex-column">
        <li class="nav-item mb-2">
          <a href="#" class="nav-link d-flex align-items-center"
            :class="{ 'active': activeItem === 'dashboard' }"
            @click.prevent="setActive('dashboard')">
            <i class="bi bi-house me-2"></i>
            Dashboard
          </a>
        </li>
        <li class="nav-item mb-2">
          <a href="#" class="nav-link d-flex align-items-center"
            :class="{ 'active': activeItem === 'projects' }"
            @click.prevent="setActive('projects')">
            <i class="bi bi-folder me-2"></i>
            Projects
          </a>
        </li>
        <!-- Existing KanbanBoard Tab with a new icon -->
        <li class="nav-item mb-2">
          <a href="#" class="nav-link d-flex align-items-center"
            :class="{ 'active': activeItem === 'Tasks' }"
            @click.prevent="setActive('Tasks')">
            <i class="bi bi-check2-square me-2"></i>
            Tasks
          </a>
        </li>
        <li class="nav-item mb-2">
          <a href="#" class="nav-link d-flex align-items-center"
            :class="{ 'active': activeItem === 'calendar' }"
            @click.prevent="setActive('calendar')">
            <i class="bi bi-calendar3 me-2"></i>
            Calendar
          </a>
        </li>
        <li class="nav-item mb-2">
          <a href="#" class="nav-link d-flex align-items-center"
            :class="{ 'active': activeItem === 'leave' }"
            @click.prevent="setActive('leave')">
            <i class="bi bi-calendar-check me-2"></i>
            Leave Management
          </a>
        </li>
        <li class="nav-item mb-2">
          <a href="#" class="nav-link d-flex align-items-center"
            :class="{ 'active': activeItem === 'settings' }"
            @click.prevent="setActive('settings')">
            <i class="bi bi-gear me-2"></i>
            Settings
          </a>
        </li>
        <li class="nav-item mb-2">
          <a href="#" class="nav-link d-flex align-items-center"
            :class="{ 'active': activeItem === 'notification' }"
            @click.prevent="setActive('notification')">
            <i class="bi bi-bell me-2"></i>
            Notification
          </a>
        </li>
        <li class="nav-item mb-2">
          <a href="#" class="nav-link d-flex align-items-center"
            :class="{ 'active': activeItem === 'help' }"
            @click.prevent="setActive('help')">
            <i class="bi bi-question-circle me-2"></i>
            Help & Center
          </a>
        </li>
      </ul>

      <div class="mt-4">
        <p class="text-muted small mb-3 text-uppercase fw-semibold">Team Management</p>
        <ul class="nav nav-pills flex-column">
          <li class="nav-item mb-2">
            <a href="#" class="nav-link d-flex align-items-center"
              :class="{ 'active': activeItem === 'performance' }"
              @click.prevent="setActive('performance')">
              <i class="bi bi-graph-up me-2"></i>
              Performance
            </a>
          </li>
          <li class="nav-item mb-2">
            <a href="#" class="nav-link d-flex align-items-center"
              :class="{ 'active': activeItem === 'payrolls' }"
              @click.prevent="setActive('payrolls')">
              <i class="bi bi-wallet2 me-2"></i>
              Payrolls
            </a>
          </li>
          <li class="nav-item mb-2">
            <a href="#" class="nav-link d-flex align-items-center"
              :class="{ 'active': activeItem === 'invoices' }"
              @click.prevent="setActive('invoices')">
              <i class="bi bi-receipt me-2"></i>
              Invoices
            </a>
          </li>
          <li class="nav-item mb-2">
            <a href="#" class="nav-link d-flex align-items-center"
              :class="{ 'active': activeItem === 'employees' }"
              @click.prevent="setActive('employees')">
              <i class="bi bi-people me-2"></i>
              Employees
            </a>
          </li>
          <li class="nav-item mb-2">
            <a href="#" class="nav-link d-flex align-items-center"
              :class="{ 'active': activeItem === 'recruitment' }"
              @click.prevent="setActive('recruitment')">
              <i class="bi bi-person-plus me-2"></i>
              Recruitment & Hiring
            </a>
          </li>
        </ul>
      </div>

      <div class="mt-4">
        <p class="text-muted small mb-3 text-uppercase fw-semibold">List</p>
        <ul class="nav nav-pills flex-column">
          <li class="nav-item mb-2">
            <a href="#" class="nav-link d-flex align-items-center"
              :class="{ 'active': activeItem === 'salary' }"
              @click.prevent="setActive('salary')">
              <i class="bi bi-currency-dollar me-2"></i>
              Salary Information
            </a>
          </li>
          <li class="nav-item mb-2">
            <a href="#" class="nav-link d-flex align-items-center"
              :class="{ 'active': activeItem === 'compensation' }"
              @click.prevent="setActive('compensation')">
              <i class="bi bi-pie-chart me-2"></i>
              Compensation Breakdown
            </a>
          </li>
          <li class="nav-item mb-2">
            <a href="#" class="nav-link d-flex align-items-center"
              :class="{ 'active': activeItem === 'project-data' }"
              @click.prevent="setActive('project-data')">
              <i class="bi bi-bar-chart me-2"></i>
              Project-specific Data
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <div class="mt-auto announcements-wrapper">
      <div class="card border-0 announcement-card">
        <div class="card-body text-white p-3">
          <div class="d-flex align-items-center mb-2">
            <div class="bg-white bg-opacity-25 rounded p-1 me-2">
              <i class="bi bi-megaphone"></i>
            </div>
            <small class="fw-bold">Announcements</small>
          </div>
          <p class="small mb-3 opacity-90">Stay updated with TurHR</p>
          <a href="#" class="announcement-link">Create Now</a>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'TurHRSidebar',
  props: {
    activeItem: {
      type: String,
      default: 'dashboard'
    }
  },
  emits: ['item-changed'],
  methods: {
    setActive(item) {
      this.$emit('item-changed', item);
    }
  }
}
</script>

<style scoped>
/* Import Bootstrap Icons and Bootstrap CSS */
@import url('https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.0/font/bootstrap-icons.css');
@import url('https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css');

.sidebar {
  min-height: 100vh;
  width: 260px;
  background-color: #ffffff;
  border-right: 1px solid #e9ecef;
}

.logo-circle {
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #bf9aac;
}

.nav-link {
  border-radius: 8px;
  padding: 12px 16px;
  color: #727476;
  font-weight: 500;
  transition: all 0.2s ease;
  text-decoration: none;
}

.nav-link:hover {
  background-color: #f8f9fa;
  color: #b8c5d1;
}

.nav-link.active {
  background-color: #e3f2fd;
  color: #737980 !important;
}

.nav-link.active .bi {
  color: #a6b5c4 !important;
}

.text-uppercase {
  letter-spacing: 0.5px;
}

.announcements-wrapper {
  margin-top: 1rem;
}

.announcement-card {
  background-color: #c2c1cf;
  border-radius: 12px;
}

.announcement-link {
  color: rgb(150, 145, 175);
  text-decoration: underline;
  font-weight: 500;
  font-size: 0.875rem;
}

.profile-avatar {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  object-fit: cover;
}

/* Custom scrollbar for sidebar */
.sidebar::-webkit-scrollbar {
  width: 4px;
}

.sidebar::-webkit-scrollbar-track {
  background: #f1f1f1;
}

.sidebar::-webkit-scrollbar-thumb {
  background: #c1c1c1;
  border-radius: 2px;
}

.sidebar::-webkit-scrollbar-thumb:hover {
  background: #a8a8a8;
}
</style>
