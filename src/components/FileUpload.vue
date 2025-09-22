<template>
  <div>
    <h2 class="text-xl font-bold mb-4">📤 Upload CSV File</h2>

    <form @submit.prevent="uploadFile" class="space-y-4">
      <!-- File input -->
      <div>
        <label class="block mb-1 font-medium text-slate-900">Select CSV File</label>
        <input
          type="file"
          accept=".csv"
          @change="handleFileChange"
          class="block w-full text-sm text-gray-700 file:mr-4 file:py-2 file:px-4
                 file:rounded file:border-0 file:text-sm file:font-semibold
                 file:bg-green-100 file:text-green-700 hover:file:bg-green-200"
        />
      </div>

      <!-- Date input -->
      <div>
        <label class="block mb-1 font-medium text-slate-900">Select Date</label>
        <input
          type="date"
          v-model="selectedDate"
          class="border rounded px-3 py-2 w-full text-slate-900"
        />
      </div>

      <!-- Submit button -->
      <button
        type="submit"
        class="w-full py-2 px-4 bg-green-600 text-white rounded hover:bg-green-700"
        :disabled="!file"
      >
        Upload
      </button>
    </form>

    <!-- Status message -->
    <div v-if="message" class="mt-4">
      <p
        :class="{
          'text-green-600 font-semibold': success,
          'text-red-600 font-semibold': !success,
        }"
      >
        {{ message }}
      </p>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
import axios from "axios";

const API_URL = "http://localhost:8000";

const file = ref(null);
const selectedDate = ref(new Date().toISOString().substring(0, 10));
const message = ref("");
const success = ref(false);

const emit = defineEmits(["uploaded"]);

const handleFileChange = (event) => {
  file.value = event.target.files[0];
};

const uploadFile = async () => {
  if (!file.value) {
    message.value = "Please select a CSV file.";
    success.value = false;
    return;
  }

  const formData = new FormData();
  formData.append("file", file.value);
  formData.append("file_date", selectedDate.value);

  try {
    const { data } = await axios.post(`${API_URL}/upload`, formData, {
      headers: {
        "Content-Type": "multipart/form-data",
      },
    });
    message.value = data.data.message;
    success.value = true;
    file.value = null;

    // notify parent
    emit("uploaded");
  } catch (err) {
    console.error(err);
    message.value = err.response?.data?.detail || "Upload failed.";
    success.value = false;
  }
};
</script>
