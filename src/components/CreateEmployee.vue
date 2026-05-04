<template>
  <div class="container mt-5">
    <div class="card shadow-sm border-0 bg-light p-4">
      <h3 class="text-center mb-4 text-primary">Add Employee</h3>
      
      <form @submit.prevent="postData">
        <div class="row g-3">
          <div class="col-md-6">
            <label class="form-label fw-bold">Name</label>
            <input class="form-control" type="text" placeholder="Enter Name" v-model="employee.name" required>
          </div>
          <div class="col-md-6">
            <label class="form-label fw-bold">Designation</label>
            <input class="form-control" type="text" placeholder="Enter Designation" v-model="employee.designation" required>
          </div>
          <div class="col-md-6">
            <label class="form-label fw-bold">Department</label>
            <input class="form-control" type="text" placeholder="Enter Department" v-model="employee.department" required>
          </div>
          <div class="col-md-6">
            <label class="form-label fw-bold">Salary</label>
            <input class="form-control" type="number" placeholder="Enter Salary" v-model="employee.salary" required>
          </div>
        </div>
        
        <div class="text-center mt-4">
          <button type="submit" class="btn btn-primary px-5 fw-bold">Post Data</button>
        </div>
        
        <div v-if="successMessage" class="alert alert-success mt-3 text-center fw-bold">
          {{ successMessage }}
        </div>
      </form>
    </div>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  name: "CreateEmployee",
  data() {
    return {
      apiUrl: "https://69f6278da72f01a951b93501.mockapi.io/api/Employee",
      employee: {
        name: null,
        designation: null,
        department: null,
        salary: null
      },
      successMessage: ""
    };
  },
  methods: {
    async postData() {
      try {
        await axios.post(this.apiUrl, {
          Name: this.employee.name,
          Designation: this.employee.designation,
          Department: this.employee.department,
          Salary: this.employee.salary
        });
        
        this.successMessage = "Employee added successfully!";
        this.employee = { name: null, designation: null, department: null, salary: null };
        
        // Emits an event to tell the parent component that new data is ready
        this.$emit('data-added');
        
        setTimeout(() => { this.successMessage = ""; }, 3000);
      } catch (err) {
        console.error("Error posting data:", err);
      }
    }
  }
}
</script>