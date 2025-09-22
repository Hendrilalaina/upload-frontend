<template>
  <div class="px-6">
    <h1 class="text-2xl font-bold mb-4 text-slate-900">📅 Calendar Dashboard</h1>

    <!-- Month navigation -->
    <div class="flex items-center justify-between mb-4">
      <button
        class="px-4 py-2 bg-gray-200 rounded hover:bg-gray-300 text-slate-900"
        @click="prevMonth"
      >
        ← Prev
      </button>
      <h2 class="text-xl font-semibold text-slate-900">
        {{ monthName }} {{ currentYear }}
      </h2>
      <button
        class="px-4 py-2 bg-gray-200 text-slate-900 rounded hover:bg-gray-300"
        @click="nextMonth"
      >
        Next →
      </button>
    </div>

    <!-- Calendar grid -->
    <div class="grid grid-cols-7 gap-2 text-center">
      <div v-for="day in weekDays" :key="day" class="font-semibold">
        {{ day }}
      </div>

      <div
        v-for="n in firstDayOffset"
        :key="'empty-' + n"
        class="p-4 border border-transparent"
      ></div>

      <div
        v-for="day in daysInMonth"
        :key="day"
        class="p-4 border rounded cursor-pointer"
        :class="{
          'bg-green-500 text-white': monthData[day],
          'bg-gray-300 text-gray-800': !monthData[day]
        }"
      >
        {{ day }}
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from "vue";
import axios from "axios";

// Backend base URL
const API_URL = "http://localhost:8000";

const today = new Date();
const currentYear = ref(today.getFullYear());
const currentMonth = ref(today.getMonth() + 1); // JS months are 0-based
const monthData = ref({});
const daysInMonth = ref(0);
const firstDayOffset = ref(0);

const weekDays = ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"];

const fetchMonth = async () => {
  try {
    const { data } = await axios.get(`${API_URL}/calendar/month`, {
      params: { year: currentYear.value, month: currentMonth.value },
    });

    monthData.value = data.data;

    // Compute number of days
    daysInMonth.value = Object.keys(data.data).length;

    // First day offset (adjust so Monday=0, Sunday=6)
    const firstDay = new Date(currentYear.value, currentMonth.value - 1, 1);
    firstDayOffset.value = (firstDay.getDay() + 6) % 7;
  } catch (err) {
    console.error("Error fetching month:", err);
  }
};

onMounted(fetchMonth);

const monthName = computed(() =>
  new Date(currentYear.value, currentMonth.value - 1).toLocaleString("default", {
    month: "long",
  })
);

const prevMonth = () => {
  if (currentMonth.value === 1) {
    currentMonth.value = 12;
    currentYear.value -= 1;
  } else {
    currentMonth.value -= 1;
  }
  fetchMonth();
};

const nextMonth = () => {
  if (currentMonth.value === 12) {
    currentMonth.value = 1;
    currentYear.value += 1;
  } else {
    currentMonth.value += 1;
  }
  fetchMonth();
};
</script>
