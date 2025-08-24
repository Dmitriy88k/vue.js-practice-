<script>
  export default {
    data() {
      return {
        name: "John Doe",
        status: 'pending',
        tasks: ["Task 1", "Task 2", "Task 3"],
        link: "https://amazon.com"
      };
    },
    methods: {
      toggleStatus() {
        if (this.status === "active") {
          this.status = "pending";
        }
        else if (this.status === "pending") {
          this.status = "inactive";
        }
        else {
          this.status = "active";
        }
      }  
    },
  };
</script>

<template>
  <h1>{{name}}</h1>
  <p v-if="status === 'active'">Active</p>
  <p v-else-if="status ==='pending'">Pending</p>
  <p v-else>Inactive</p>
  
  <h3>Tasks:</h3>
  <ul>
    <li v-for="task in tasks" :key="task">{{ task }}</li>
  </ul>

  <a v-bind:href="link">Click on me</a>
  <br>

  <button @click="toggleStatus">Change Status</button>


</template>

<style scoped>

</style>

/* Directions: 
  v-if
  v-else-if
  v-else

  v-for="item in items"
  v-bind:href="link"
*/

/* Events
  v-on:click or @click
*/