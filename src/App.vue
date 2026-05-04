<template>
  <nav class="navbar navbar-expand-lg navbar-dark bg-dark shadow-sm mb-4">
    <div class="container">
      <a class="navbar-brand fw-bold" href="#">Employee Management System</a>
    </div>
  </nav>
  <div>
    <CreateEmployee @data-added="refreshEmployeeList" />
    <ManageEmployees ref="employeeTable" />
  </div>
</template>

<script>
import CreateEmployee from './components/CreateEmployee.vue';
import ManageEmployees from './components/ManageEmployee.vue';

export default {
  name: 'App',
  components: {
    CreateEmployee,
    ManageEmployees
  },
  methods: {
    refreshEmployeeList() {
      // Calls the fetchData() method directly inside the ManageEmployees component
      this.$refs.employeeTable.fetchData();
    }
  }
}
</script>