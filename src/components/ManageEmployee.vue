<template>
  <div class="container mt-5 mb-5">
    <h2 class="text-center mb-4 text-secondary">Employee Directory</h2>

    <!-- Data Table Section -->
    <div class="card shadow-sm border-0">
      <div class="card-body p-0">
        <div class="table-responsive">
          <table class="table table-hover table-striped align-middle text-center mb-0">
            <thead class="table-dark">
              <tr>
                <th>ID</th>
                <th>Name</th>
                <th>Designation</th>
                <th>Department</th>
                <th>Salary</th>
                <th>Action 1</th>
                <th>Action 2</th>
              </tr>
            </thead>
            <tbody>
              <tr v-if="employees.length === 0">
                <td colspan="7" class="text-muted p-4">Loading data or no records found...</td>
              </tr>
              <tr v-for="emp in employees" :key="emp.id">
                <td>{{ emp.id }}</td>
                <td class="fw-bold">{{ emp.Name }}</td>
                <td>{{ emp.Designation }}</td>
                <td>{{ emp.Department }}</td>
                <td class="text-success fw-bold">₹{{ emp.Salary }}</td>
                <td>
                  <!-- Update Button (Blue) -->
                  <button class="btn btn-outline-primary btn-sm px-3" @click="startEdit(emp)">
                    Update
                  </button>
                </td>
                <td>
                  <!-- Delete Button (Red) -->
                  <button class="btn btn-outline-danger btn-sm px-3" @click="promptDelete(emp)">
                    Delete
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>

    <!-- Update Form Section -->
    <div id="update-section" v-if="isEditing" class="card mt-5 shadow-lg border-0 bg-light">
      <div class="card-header bg-primary text-white">
        <h5 class="mb-0">✏️ Update Employee Record</h5>
      </div>
      <div class="card-body p-4">
        <form @submit.prevent="updateData" class="row g-3">
          <div class="col-md-6">
            <label class="form-label fw-bold text-muted">Name</label>
            <input class="form-control form-control-lg" type="text" v-model="editForm.name" required>
          </div>
          <div class="col-md-6">
            <label class="form-label fw-bold text-muted">Designation</label>
            <input class="form-control form-control-lg" type="text" v-model="editForm.designation" required>
          </div>
          <div class="col-md-6">
            <label class="form-label fw-bold text-muted">Department</label>
            <input class="form-control form-control-lg" type="text" v-model="editForm.department" required>
          </div>
          <div class="col-md-6">
            <label class="form-label fw-bold text-muted">Salary</label>
            <input class="form-control form-control-lg" type="number" v-model="editForm.salary" required>
          </div>
          <div class="col-12 mt-4 d-flex justify-content-end gap-3">
            <button type="button" class="btn btn-secondary px-4 py-2" @click="cancelEdit">Cancel</button>
            <button type="submit" class="btn btn-success px-5 py-2 fw-bold">Save Changes</button>
          </div>
        </form>
      </div>
    </div>

    <!-- Delete Confirmation Section -->
    <div id="delete-section" v-if="isDeleting" class="card mt-5 shadow-lg border-0 bg-light border-danger">
      <div class="card-header bg-danger text-white">
        <h5 class="mb-0">⚠️ Confirm Deletion</h5>
      </div>
      <div class="card-body p-5 text-center">
        <h4 class="mb-4">Are you sure you want to delete <span class="text-danger fw-bold">"{{ employeeToDelete.Name }}"</span>?</h4>
        <p class="text-muted mb-4">This action cannot be undone.</p>
        <div class="d-flex justify-content-center gap-3">
          <button class="btn btn-secondary px-4 py-2 fw-bold" @click="cancelDelete">Cancel</button>
          <button class="btn btn-danger px-5 py-2 fw-bold" @click="executeDelete">Yes, Delete</button>
        </div>
      </div>
    </div>

  </div>
</template>

<script>
import axios from 'axios';

export default {
  name: "ManageEmployees",
  data() {
    return {
      apiUrl: "https://69f6278da72f01a951b93501.mockapi.io/api/Employee",
      employees: [],
      
      // Update State
      isEditing: false,
      editId: null,
      editForm: { name: "", designation: "", department: "", salary: "" },

      // Delete State
      isDeleting: false,
      employeeToDelete: null
    };
  },
  mounted() {
    this.fetchData();
  },
  methods: {
    // GET: Fetch all data
    async fetchData() {
      try {
        const resp = await axios.get(this.apiUrl);
        this.employees = resp.data;
      } catch (err) {
        console.error("Error fetching data:", err);
      }
    },

    // --- DELETE LOGIC ---
    promptDelete(emp) {
      // Close edit mode if it's open
      this.isEditing = false; 
      
      // Open delete mode
      this.isDeleting = true;
      this.employeeToDelete = emp;

      // Scroll to the delete confirmation card smoothly
      this.$nextTick(() => {
        const deleteSection = document.getElementById('delete-section');
        if (deleteSection) {
          deleteSection.scrollIntoView({ behavior: 'smooth', block: 'center' });
        }
      });
    },
    cancelDelete() {
      this.isDeleting = false;
      this.employeeToDelete = null;
      window.scrollTo({ top: 0, behavior: 'smooth' });
    },
    async executeDelete() {
      try {
        await axios.delete(`${this.apiUrl}/${this.employeeToDelete.id}`);
        this.isDeleting = false;
        this.employeeToDelete = null;
        this.fetchData(); // Refresh the table
        
        // Scroll back up to the table
        window.scrollTo({ top: 0, behavior: 'smooth' });
      } catch (err) {
        console.error("Error deleting data:", err);
      }
    },

    // --- UPDATE LOGIC ---
    startEdit(emp) {
      // Close delete mode if it's open
      this.isDeleting = false;

      // Open edit mode
      this.isEditing = true;
      this.editId = emp.id;
      this.editForm = {
        name: emp.Name,
        designation: emp.Designation,
        department: emp.Department,
        salary: emp.Salary
      };
      
      // Scroll to the update card smoothly
      this.$nextTick(() => {
        const updateSection = document.getElementById('update-section');
        if (updateSection) {
          updateSection.scrollIntoView({ behavior: 'smooth', block: 'center' });
        }
      });
    },
    cancelEdit() {
      this.isEditing = false;
      this.editId = null;
      window.scrollTo({ top: 0, behavior: 'smooth' });
    },
    async updateData() {
      try {
        await axios.put(`${this.apiUrl}/${this.editId}`, {
          Name: this.editForm.name,
          Designation: this.editForm.designation,
          Department: this.editForm.department,
          Salary: this.editForm.salary
        });
        
        this.isEditing = false;
        this.editId = null;
        this.fetchData(); 
        
        window.scrollTo({ top: 0, behavior: 'smooth' });
      } catch (err) {
        console.error("Error updating data:", err);
      }
    }
  }
}
</script>