<template>
  <header class="bg-white border-bottom px-4 py-3">
    <div class="d-flex justify-content-between align-items-center">
      <div>
        <nav aria-label="breadcrumb">
          <ol class="breadcrumb mb-0">
            <li class="breadcrumb-item active fw-medium">Dashboard</li>
          </ol>
        </nav>
      </div>

      <div class="d-flex align-items-center gap-3">
        <!-- Search -->
        <div class="position-relative d-none d-md-block">
          <input 
            type="text" 
            class="form-control rounded-pill search-input" 
            placeholder="Quick Search..." 
          >
          <i class="bi bi-search position-absolute top-50 start-0 translate-middle-y ms-3 text-muted"></i>
        </div>

        <!-- Notifications & Export -->
        <div class="d-flex gap-2">
            <button class="btn btn-outline-light text-muted border-0">
                <i class="bi bi-envelope fs-5"></i>
            </button>
            <button class="btn btn-outline-light text-muted border-0">
                <i class="bi bi-box-arrow-up-right fs-5"></i>
            </button>
        </div>

        <!-- User Avatars with real-looking faces -->
        <div class="d-flex avatar-group align-items-center">
            <!-- These URLs provide random, realistic-looking user portraits -->
            <img src="https://randomuser.me/api/portraits/men/32.jpg" class="user-avatar" alt="User 1">
            <img src="https://randomuser.me/api/portraits/women/45.jpg" class="user-avatar" alt="User 2">
            <img src="https://randomuser.me/api/portraits/men/12.jpg" class="user-avatar" alt="User 3">
            <div class="rounded-circle bg-secondary d-flex align-items-center justify-content-center text-white small ms-2" 
                 style="width: 32px; height: 32px; background-color: #4a5568 !important; font-weight: 500;">+10</div>
        </div>
        
        <!-- Invite button with person-plus-fill icon -->
        <button class="btn btn-primary invite-btn d-flex align-items-center gap-2">
          <i class="bi bi-person-plus-fill me-1"></i>
          <span>Invite</span>
        </button>
      </div>
    </div>
  </header>
</template>

<script>
export default {
  name: 'Header',
};
</script>

<style scoped>
@import url('https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.0/font/bootstrap-icons.css');
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');

header {
  font-family: 'Inter', sans-serif;
  box-shadow: 0 1px 3px rgba(0,0,0,0.1);
}

.user-avatar {
    width: 32px;
    height: 32px;
    border-radius: 50%;
    border: 2px solid white;
    box-shadow: 0 0 5px rgba(0,0,0,0.1);
}

.avatar-group .user-avatar:not(:first-child) {
    margin-left: -10px;
}

.invite-btn {
    background-color: #6d28d9;
    color: white;
    border: none;
    box-shadow: 0 2px 5px rgba(0,0,0,0.2);
    font-weight: 500;
}

.search-input {
  padding-left: 35px;
}
</style>
