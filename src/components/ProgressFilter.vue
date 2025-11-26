<template>
  <div class="filter-box">
    <label>Progress Filter</label>
    <select :value="modelValue" @change="update">
      <option value="all">All</option>
      <option value="desc">100% to 0%</option>
      <option value="asc">0% to 100%</option>
      <option value="completed">Completed</option>
    </select>
  </div>
</template>

<script setup>
const props = defineProps({
  modelValue: { type: String, default: "all" }
});

const emit = defineEmits(["update:modelValue"]);

const update = (e) => {
  emit("update:modelValue", e.target.value);
};
</script>

<style scoped>
.filter-box {
  padding: 16px;
  border-radius: 8px;
  background: #f9f9f9;
  border: 1px solid #ddd;
}

select {
  margin-top: 8px;
  width: 100%;
  padding: 8px;
}
</style>
