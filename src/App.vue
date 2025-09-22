<template>
  <div class="p-1 relative min-h-screen bg-gray-50">
    <!-- Logo top-right -->
    <div class="flex justify-center">
      <img
        src="./assets/logo.png"
        alt="Logo"
        class="h-24 w-auto"
      />
    </div>

    <div class="mt-6 text-center">
      <button
        @click="showUpload = true"
        class="px-6 py-3 bg-green-600 text-white rounded-lg hover:bg-green-700 shadow"
      >
        📤 Upload File
      </button>
    </div>

    <!-- Calendar -->
    <CalendarDashboard @upload-success="refreshCalendar" />

    <!-- Upload Button -->
    

    <!-- Offcanvas Upload -->
    <transition name="slide">
      <div
        v-if="showUpload"
        class="fixed inset-0 bg-black bg-opacity-50 z-40 flex justify-start"
      >
        <div class="bg-white w-96 h-full shadow-lg relative p-6 z-50">
          <!-- Close button -->
          <button
            @click="showUpload = false"
            class="absolute top-4 right-4 text-gray-500 hover:text-gray-700"
          >
            ✖
          </button>
          <FileUpload @uploaded="handleUploadSuccess" />
        </div>
      </div>
    </transition>
  </div>
</template>

<script setup>
import { ref } from "vue";
import CalendarDashboard from "./components/CalendarDashboard.vue";
import FileUpload from "./components/FileUpload.vue";

const showUpload = ref(false);
const refreshTrigger = ref(0);

const handleUploadSuccess = () => {
  showUpload.value = false; // close panel
  refreshTrigger.value++;   // trigger calendar refresh
};

const refreshCalendar = () => {
  refreshTrigger.value++;
};
</script>

<style>
.slide-enter-active,
.slide-leave-active {
  transition: transform 0.3s ease, opacity 0.3s ease;
}
.slide-enter-from,
.slide-leave-to {
  transform: translateX(100%);
  opacity: 0;
}
</style>
