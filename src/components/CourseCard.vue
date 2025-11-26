<template>
  <div class="card">
    <div v-if="course.isFreePreview" class="preview">
      FREE PREVIEW
    </div>

    <h3>{{ course.courseName }}</h3>

    <div v-if="course.completionPercentage !== undefined">
      <div class="progress">
        <div class="bar" :style="{ width: course.completionPercentage + '%' }"></div>
      </div>

      <p>{{ course.completionPercentage }}% completed</p>

      <p v-if="course.remainingTime">{{ course.remainingTime }} remaining</p>
    </div>

  </div>
</template>

<script setup>
const props = defineProps({
  course: Object
});
</script>

<style scoped>
.card {
  width: 250px;
  padding: 16px;
  border-radius: 10px;
  border: 1px solid #eee;
  background: white;
}

.preview {
  background: black;
  color: white;
  padding: 4px 8px;
  display: inline-block;
  border-radius: 4px;
  margin-bottom: 8px;
}

.progress {
  height: 6px;
  background: #eee;
  border-radius: 4px;
  margin-bottom: 6px;
}

.bar {
  height: 100%;
  background: #4caf50;
  border-radius: 4px;
}
</style>
