<template>
  <div>
    <h2>Oudercomponent</h2>
   
    <p>Live bericht in ouder: {{ message }}</p>

    <ChildComponent v-model:message="message" />
  </div>
</template>


<script setup>
import { ref } from 'vue'
import ChildComponent from './ChildComponent.vue'

const message = ref('Startbericht vanuit de ouder')
</script>


