<script setup>
const users = [
  { id: 1, name: "Alice" },
  { id: 2, name: "Brian" },
  { id: 3, name: "Cathy" },
  { id: 4, name: "David" }
]
</script>

<template>
  <div>
    <h1>Users List</h1>

    <ul>
      <li v-for="user in users" :key="user.id">
        {{ user.name }}
        <RouterLink :to="`/user/${user.id}`">
          View Profile
        </RouterLink>
      </li>
    </ul>
  </div>
</template>