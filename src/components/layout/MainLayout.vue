<template>
    <div class="max-w-[900px] m-auto" id="top">
        <PageHeader />
        <router-view class="flex-1" />
        <PageFooter />
  </div>
</template>

<script setup>
import PageFooter from './PageFooter.vue'
import PageHeader from './PageHeader.vue'
</script>

<style>
    
</style>