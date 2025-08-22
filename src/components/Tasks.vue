<template>
  <div class="tasks-page p-6">
    <!-- Header Section -->
    <div class="header-container">
      <div>
        <h1 class="text-3xl font-bold text-gray-900">Tasks</h1>
        <p class="text-sm text-gray-500 mt-1">Keep track of your team's tasks all in one place.</p>
      </div>
      
    </div>

    <!-- Sub-navigation Tabs -->
<div class="tabs d-flex-pages p-3">
  <span class="tab">Overview   </span>
  <span class="tab active ">B͟o͟a͟r͟d͟    </span>
  <span class="tab">List    </span>
  <span class="tab">Table    </span>
  <span class="tab">timeline    </span>
</div>


  <!-- Filter, Group by, Sort -->
  <div class="">
    <button class="filter-button">
      <i class ="bi bi-filter me-2"></i>
      Filter
    </button>
    <button class="filter-button">
      <i class="bi bi-list-ul me-2"></i>
      Group by
    </button>
    <button class="filter-button">
      <i class="bi bi-sort-down me-2"></i>
      Sort
    </button>
  </div>



    <!-- Kanban Board -->
    <div class="kanban-board-container" v-if="activeTab === 'board'">
      <!-- To Do Column -->
      <div 
        class="kanban-column"
        @dragover.prevent
        @drop="onDrop($event, 'todo')"
      >
        <div class="column-header">
          <h2 class="text-lg font-semibold text-gray-800 flex items-center">
            <span class="status-dot todo mr-2"></span>
            To Do
          </h2>
          <span class="task-count">{{ getTasksByStatus('todo').length }}</span>
          <button class="add-card-button ml-auto">
            <i class="bi bi-three-dots"></i>
          </button>
          <button class="add-card-button" @click="openModal('todo')">+</button>
        </div>
        <div class="task-cards-container">
          <div 
            v-for="task in getTasksByStatus('todo')" 
            :key="task.id" 
            :draggable="true" 
            @dragstart="onDragStart($event, task.id)" 
            class="task-card"
          >
            <span :class="['status-tag', task.status.toLowerCase()]">
              <i class="bi bi-check-circle-fill mr-1"></i>
              {{ task.title === 'Writing an Article on AI Technology' ? 'Not Started' : 'On Track' }}
            </span>
            <h3 class="card-title">{{ task.title }}</h3>
            <p class="card-description">{{ task.description }}</p>
            <div class="card-footer">
              <div class="assignee-block">
                <span class="assignee-text">Assignees:</span>
              </div>
              <div class="priority-pill-wrapper ml-auto">
                <span :class="['priority-pill', task.priority.toLowerCase()]">
                  {{ task.priority }}
                </span>
              </div>
            </div>
            <div class="card-bottom-meta">
              <span class="meta-item">
                <i class="bi bi-calendar me-1"></i>
                {{ task.dueDate }}
              </span>
              <span class="meta-item">
                <i class="bi bi-chat me-1"></i>
                {{ task.comments }} Comments
              </span>
              <span class="meta-item">
                <i class="bi bi-link-45deg me-1"></i>
                {{ task.links }} Links
              </span>
              <span class="meta-item ml-auto">
                <i class="bi bi-files me-1"></i>
                {{ task.files }}
              </span>
            </div>
          </div>
        </div>
      </div>

      <!-- In Progress Column -->
      <div 
        class="kanban-column"
        @dragover.prevent
        @drop="onDrop($event, 'in-progress')"
      >
        <div class="column-header">
          <h2 class="text-lg font-semibold text-gray-800 flex items-center">
            <span class="status-dot in-progress mr-2"></span>
            In Progress
          </h2>
          <span class="task-count">{{ getTasksByStatus('in-progress').length }}</span>
          <button class="add-card-button ml-auto">
            <i class="bi bi-three-dots"></i>
          </button>
          <button class="add-card-button" @click="openModal('in-progress')">+</button>
        </div>
        <div class="task-cards-container">
          <div 
            v-for="task in getTasksByStatus('in-progress')" 
            :key="task.id" 
            :draggable="true" 
            @dragstart="onDragStart($event, task.id)"
            class="task-card"
          >
            <span :class="['status-tag', task.status.toLowerCase()]">
              <i class="bi bi-hourglass-split mr-1"></i>
              In Research
            </span>
            <h3 class="card-title">{{ task.title }}</h3>
            <p class="card-description">{{ task.description }}</p>
            <div class="card-footer">
              <div class="assignee-block">
                <span class="assignee-text">Assignees:</span>
              </div>
              <div class="priority-pill-wrapper ml-auto">
                <span :class="['priority-pill', task.priority.toLowerCase()]">
                  {{ task.priority }}
                </span>
              </div>
            </div>
            <div class="card-bottom-meta">
              <span class="meta-item">
                <i class="bi bi-calendar me-1"></i>
                {{ task.dueDate }}
              </span>
              <span class="meta-item">
                <i class="bi bi-chat me-1"></i>
                {{ task.comments }} Comments
              </span>
              <span class="meta-item">
                <i class="bi bi-link-45deg me-1"></i>
                {{ task.links }} Links
              </span>
              <span class="meta-item ml-auto">
                <i class="bi bi-files me-1"></i>
                {{ task.files }}
              </span>
            </div>
          </div>
        </div>
      </div>

      <!-- Done Column -->
      <div 
        class="kanban-column"
        @dragover.prevent
        @drop="onDrop($event, 'done')"
      >
        <div class="column-header">
          <h2 class="text-lg font-semibold text-gray-800 flex items-center">
            <span class="status-dot done mr-2"></span>
            Done
          </h2>
          <span class="task-count">{{ getTasksByStatus('done').length }}</span>
          <button class="add-card-button ml-auto">
            <i class="bi bi-three-dots"></i>
          </button>
          <button class="add-card-button" @click="openModal('done')">+</button>
        </div>
        <div class="task-cards-container">
          <div 
            v-for="task in getTasksByStatus('done')" 
            :key="task.id" 
            :draggable="true" 
            @dragstart="onDragStart($event, task.id)" 
            class="task-card"
          >
            <span :class="['status-tag', task.status.toLowerCase()]">
              <i class="bi bi-check-circle-fill mr-1"></i>
              Complete
            </span>
            <h3 class="card-title">{{ task.title }}</h3>
            <p class="card-description">{{ task.description }}</p>
            <div class="card-footer">
              <div class="assignee-block">
                <span class="assignee-text">Assignees:</span>
              </div>
              <div class="priority-pill-wrapper ml-auto">
                <span :class="['priority-pill', task.priority.toLowerCase()]">
                  {{ task.priority }}
                </span>
              </div>
            </div>
            <div class="card-bottom-meta">
              <span class="meta-item">
                <i class="bi bi-calendar me-1"></i>
                {{ task.dueDate }}
              </span>
              <span class="meta-item">
                <i class="bi bi-chat me-1"></i>
                {{ task.comments }} Comments
              </span>
              <span class="meta-item">
                <i class="bi bi-link-45deg me-1"></i>
                {{ task.links }} Links
              </span>
              <span class="meta-item ml-auto">
                <i class="bi bi-files me-1"></i>
                {{ task.files }}
              </span>
            </div>
          </div>
        </div>
      </div>
    </div>
    
    <!-- Add New Task Modal -->
    <div v-if="showAddTaskModal" class="modal-overlay">
      <div class="modal-container">
        <div class="modal-header">
          <h3 class="text-xl font-semibold">Add New Task</h3>
          <button @click="closeModal" class="close-button">
            &times;
          </button>
        </div>
        <form @submit.prevent="addTask">
          <div class="modal-body">
            <div class="mb-4">
              <label class="block text-sm font-medium text-gray-700">Title</label>
              <input type="text" v-model="newTask.title" required class="form-input">
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium text-gray-700">Description</label>
              <textarea v-model="newTask.description" required class="form-input"></textarea>
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium text-gray-700">Due Date</label>
              <input type="date" v-model="newTask.dueDate" class="form-input">
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium text-gray-700">Priority</label>
              <select v-model="newTask.priority" class="form-input">
                <option value="Low">Low</option>
                <option value="Medium">Medium</option>
                <option value="High">High</option>
              </select>
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium text-gray-700">Assignees</label>
              <input type="text" v-model="newTask.assignees" class="form-input">
            </div>
          </div>
          <div class="modal-footer">
            <button type="submit" class="add-task-button">Add New Task</button>
          </div>
        </form>
      </div>
    </div>

  </div>
</template>

<script>
export default {
  name: 'Tasks',
  data() {
    return {
      activeTab: 'board',
      showAddTaskModal: false,
      newTask: {
        title: '',
        description: '',
        dueDate: '',
        priority: 'Low',
        assignees: '',
      },
      currentColumn: '',
      tasks: [
        {
          id: 1,
          status: 'todo',
          title: 'Writing an Article on AI Technology',
          description: 'Write a 1000-word article discussing the latest advancements in AI and its impact on various industries.',
          priority: 'Low',
          dueDate: '25 Mar 2023',
          comments: 5,
          links: 2,
          files: '3/3'
        },
        {
          id: 2,
          status: 'todo',
          title: 'Website Design for E-commerce Platform',
          description: 'Design the layout for an e-commerce platform, ensuring a user-friendly interface and a modern aesthetic.',
          priority: 'Medium',
          dueDate: '28 Mar 2023',
          comments: 12,
          links: 1,
          files: '2/3'
        },
        {
          id: 3,
          status: 'in-progress',
          title: 'Social Media Campaign Planning',
          description: 'Develop a social media campaign for the new product launch, including content calendars and ad strategies.',
          priority: 'High',
          dueDate: '30 Mar 2023',
          comments: 8,
          links: 1,
          files: '2/3'
        },
        {
          id: 4,
          status: 'in-progress',
          title: 'Video Editing for Marketing Promo',
          description: 'Edit a 3-minute promotional video for a marketing campaign, including graphics, text, and music.',
          priority: 'Low',
          dueDate: '02 Apr 2023',
          comments: 3,
          links: 0,
          files: '0/3'
        },
        {
          id: 5,
          status: 'in-progress',
          title: 'Customer Survey Analysis',
          description: 'Analyze data from a recent customer survey and compile a report of key findings and recommendations.',
          priority: 'Medium',
          dueDate: '05 Apr 2023',
          comments: 0,
          links: 0,
          files: '0/0'
        },
        {
          id: 6,
          status: 'done',
          title: 'Mobile App Bug Fixing',
          description: 'Identify and fix bugs in the mobile app, ensuring a smooth and seamless user experience.',
          priority: 'High',
          dueDate: '07 Apr 2023',
          comments: 6,
          links: 0,
          files: '1/3'
        },
        {
          id: 7,
          status: 'done',
          title: 'Content Creation for Blog',
          description: 'Write three blog posts (500-600 words each) on the specified topics for the company blog.',
          priority: 'Low',
          dueDate: '10 Apr 2023',
          comments: 4,
          links: 2,
          files: '0/3'
        },
        {
          id: 8,
          status: 'done',
          title: 'Client Presentation Design',
          description: 'Design a PowerPoint presentation for a client pitch, including slides for data, strategy, and project plan.',
          priority: 'High',
          dueDate: '12 Apr 2023',
          comments: 0,
          links: 0,
          files: '0/0'
        },
      ],
      userAvatars: [
        'https://randomuser.me/api/portraits/men/32.jpg',
        'https://randomuser.me/api/portraits/women/45.jpg',
        'https://randomuser.me/api/portraits/men/12.jpg',
        'https://randomuser.me/api/portraits/women/1.jpg',
        'https://randomuser.me/api/portraits/men/2.jpg'
      ]
    };
  },
  methods: {
    getTasksByStatus(status) {
      return this.tasks.filter(task => task.status === status);
    },
    onDragStart(event, taskId) {
      event.dataTransfer.setData('taskId', taskId);
    },
    onDrop(event, newStatus) {
      const taskId = event.dataTransfer.getData('taskId');
      const task = this.tasks.find(task => task.id == taskId);
      if (task) {
        task.status = newStatus;
      }
    },
    openModal(column) {
      this.currentColumn = column;
      this.showAddTaskModal = true;
    },
    closeModal() {
      this.showAddTaskModal = false;
      this.resetNewTaskForm();
    },
    addTask() {
      if (!this.newTask.title || !this.newTask.description) {
        console.error("Title and Description are required.");
        return;
      }
      const task = {
        id: this.tasks.length + 1,
        status: this.currentColumn,
        title: this.newTask.title,
        description: this.newTask.description,
        dueDate: this.newTask.dueDate || 'No due date',
        priority: this.newTask.priority,
        comments: 0,
        links: 0,
        files: '0/0',
        assignees: this.newTask.assignees,
      };
      this.tasks.push(task);
      this.closeModal();
    },
    resetNewTaskForm() {
      this.newTask = {
        title: '',
        description: '',
        dueDate: '',
        priority: 'Low',
        assignees: '',
      };
    },
  },
};
</script>

<style scoped>
@import url('https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.0/font/bootstrap-icons.css');
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');

.tasks-page {
  font-family: 'Inter', sans-serif;
  background-color: #f5f6fa;
  min-height: 100vh;
}

.header-container {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.kanban-board-container {
  display: flex;
  gap: 1.5rem; /* 24px */
  overflow-x: auto;
  min-height: calc(100vh - 12rem);
  padding-bottom: 1rem;
}

.kanban-column {
  flex: 1 0 350px;
  background-color: #f5f6fa;
  padding: 1rem;
  border-radius: 0.5rem;
  display: flex;
  flex-direction: column;
}

.column-header {
  display: flex;
  align-items: center;
  margin-bottom: 1rem;
}

.status-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  display: inline-block;
}

.status-dot.todo {
  background-color: #8B5CF6;
}

.status-dot.in-progress {
  background-color: #F97316;
}

.status-dot.done {
  background-color: #10B981;
}

.task-count {
  background-color: #e2e8f0;
  color: #718096;
  font-size: 0.875rem;
  font-weight: 500;
  padding: 0.25rem 0.5rem;
  border-radius: 9999px;
  margin-left: 0.5rem;
}

.add-card-button {
  font-size: 1.5rem;
  color: #a0aec0;
  background-color: transparent;
  border: none;
  cursor: pointer;
}

.task-card {
  background-color: white;
  padding: 1rem;
  border-radius: 0.5rem;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
  margin-bottom: 1rem;
  position: relative;
  overflow: hidden;
  cursor: grab;
}

.task-card:active {
  cursor: grabbing;
}

.status-tag {
  font-size: 0.75rem;
  font-weight: 500;
  padding: 0.25rem 0.75rem;
  border-radius: 9999px;
  display: inline-flex;
  align-items: center;
  margin-bottom: 0.5rem;
}

.status-tag.todo {
  background-color: #F3E8FF;
  color: #8B5CF6;
}

.status-tag.in-progress {
  background-color: #FFEDD5;
  color: #F97316;
}

.status-tag.done {
  background-color: #D1FAE5;
  color: #10B981;
}

.priority-pill {
  font-size: 0.75rem;
  font-weight: 500;
  padding: 0.25rem 0.75rem;
  border-radius: 9999px;
  color: white;
}

.priority-pill.low {
  background-color: #63b3ed;
}

.priority-pill.medium {
  background-color: #f6ad55;
}

.priority-pill.high {
  background-color: #f56565;
}

.card-title {
  font-size: 1rem;
  font-weight: 600;
  color: #2d3748;
  margin-bottom: 0.25rem;
}

.card-description {
  font-size: 0.875rem;
  color: #718096;
  line-height: 1.5;
  margin-bottom: 0.75rem;
}

.card-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.75rem;
}

.assignee-block {
  display: flex;
  align-items: center;
}

.assignee-text {
  font-size: 0.75rem;
  color: #718096;
  margin-right: 0.5rem;
}

.priority-pill-wrapper {
  margin-left: auto;
}

.card-bottom-meta {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  font-size: 0.75rem;
  color: #718096;
  gap: 0.75rem;
}

.meta-item {
  display: flex;
  align-items: center;
}

.meta-item i {
  color: #a0aec0;
}

/* Updated styles for horizontal tabs */
.tab-inactive, .tab-active {
  display: flex;
  flex-direction: row; /* Aligns children horizontally */
  align-items: center;
  justify-content: center;
  padding: 0.75rem 0.75rem;
  transition: all 0.2s ease-in-out;
  border-bottom: 2px solid transparent; /* default state */
}

/* Specific styling for active and inactive states */
.tab-inactive {
  font-weight: 500;
  color: #718096;
}

.tab-inactive:hover {
  color: #2d3748;
}

.tab-active {
  font-weight: 600;
  color: #4a5568;
  border-bottom: 2px solid #8B5CF6;
}

/* Spacing between the icon and the text */
.tab-active i, .tab-inactive i {
  margin-right: 0.5rem; /* Space to the right of the icon */
  margin-bottom: 0;
}

.filter-button {
  font-weight: 500;
  color: #718096;
  padding: 0.75rem 0.75rem;
  border-radius: 0.5rem;
  transition: all 0.2s ease-in-out;
  border: 1px solid transparent;
  background-color: #e2e8f0;
  display: flex;
  align-items: center;
}

.filter-button:hover {
  background-color: #cbd5e1;
}

/* Modal styles */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-container {
  background-color: white;
  padding: 2rem;
  border-radius: 1rem;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
  width: 90%;
  max-width: 500px;
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.close-button {
  font-size: 1.5rem;
  color: #a0aec0;
  background-color: transparent;
  border: none;
  cursor: pointer;
}

.form-input {
  display: block;
  width: 100%;
  padding: 0.5rem 0.75rem;
  margin-top: 0.25rem;
  border-radius: 0.5rem;
  border: 1px solid #e2e8f0;
  background-color: #f7fafc;
  font-size: 0.875rem;
}

.add-task-button {
  width: 100%;
  background-color: #4c51bf;
  color: white;
  font-weight: 500;
  padding: 0.75rem;
  border-radius: 0.5rem;
  text-align: center;
  margin-top: 1rem;
}

@media (max-width: 768px) {
  .kanban-board-container {
    flex-direction: column;
    gap: 1rem;
}
}
</style>
