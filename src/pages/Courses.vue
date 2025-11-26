<template>
  <div class="page">
    <div class="left">
      <ProgressFilter v-model="selectedFilter" />
    </div>

    <div class="right">
      <CourseCard v-for="c in filteredCourses" :key="c.courseId" :course="c" />
    </div>

  </div>
</template>

<script setup>
import { ref, computed } from "vue";
import ProgressFilter from "../components/ProgressFilter.vue";
import CourseCard from "../components/CourseCard.vue";
import { sampleData } from "../utils/data";

const selectedFilter = ref("all");
const courses = ref(sampleData);

const filteredCourses = computed(() => {
  switch (selectedFilter.value) {
    case "completed":
      return courses.value.filter(c => c.completionPercentage === 100);
    case "desc":
      const descData = courses.value.filter(c => c.completionPercentage > 0);
      return descData.sort((a, b) => (b.completionPercentage || 0) - (a.completionPercentage || 0));
    case "asc":
      const ascData = courses.value.filter(c => !c.completionPercentage);
      return ascData.sort((a, b) => (a.completionPercentage || 0) - (b.completionPercentage || 0));
    default:
      return courses.value;
  }
});
</script>

<style scoped>
.page {
  display: flex;
  gap: 20px;
}

.left {
  width: 250px;
}

.right {
  flex: 1;
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}
</style>
