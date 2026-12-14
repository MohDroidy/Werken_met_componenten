<template>
  <div>

    <h3>Kindcomponent</h3>

    <input v-model="message" placeholder="Typ hier een bericht..."/>

  </div>
</template>


<script setup>

const message = defineModel('message')

</script>




