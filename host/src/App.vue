<template>
  <div>
    <h1>Vue Host</h1>
    <p>This is the host application</p>

    <HelloWorld />
  </div>
</template>

<script setup>
import { defineAsyncComponent } from 'vue';
const HelloWorld = defineAsyncComponent(() => import('vueRemote/HelloWorld'));
</script>