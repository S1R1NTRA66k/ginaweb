<template>
  <div>

    <!-- ปุ่มเพิ่ม -->
    <button
      @click="openAdd"
      class="px-4 py-2 rounded-xl bg-pink-600 text-white hover:bg-pink-700 transition mb-4 shadow-md flex items-center space-x-2"
    >
      <span>➕</span>
      <span>เพิ่มนักเรียน</span>
    </button>

    <!-- ตาราง -->
    <div class="overflow-x-auto">
      <table class="w-full rounded-2xl shadow-xl border-2 border-pink-500 bg-pink-100">

        <!-- หัวตาราง -->
        <thead class="bg-pink-400 text-white font-bold">
          <tr>
            <th class="p-3">ลำดับ</th>
            <th class="p-3">ชื่อ–สกุล</th>
            <th class="p-3">รหัสนักเรียน</th>
            <th class="p-3">ระดับชั้น</th>
            <th class="p-3">จัดการ</th>
          </tr>
        </thead>

        <tbody>

          <tr
            v-for="(st, i) in students"
            :key="i"
            class="bg-white border-b border-pink-200 hover:bg-pink-200/40 transition"
          >
            <td class="p-3 text-center font-semibold text-pink-800">{{ i + 1 }}</td>
            <td class="p-3 text-pink-900">{{ st.name }}</td>
            <td class="p-3 text-pink-900">{{ st.code }}</td>
            <td class="p-3 text-pink-800">{{ st.level }}</td>

            <td class="p-3 flex gap-2 justify-center">
              <button
                @click="openEdit(i)"
                class="px-3 py-1 rounded-lg bg-yellow-500 text-white hover:bg-yellow-600 shadow"
              >แก้ไข</button>

              <button
                @click="removeStudent(i)"
                class="px-3 py-1 rounded-lg bg-red-500 text-white hover:bg-red-600 shadow"
              >ลบ</button>
            </td>
          </tr>

        </tbody>

      </table>
    </div>

  </div>
</template>

<script setup>
import { ref } from "vue";

const modal = ref(false);
const isEdit = ref(false);
const editIndex = ref(null);

const form = ref({
  name: "",
  code: "",
  level: ""
});

function openAdd() {
  isEdit.value = false;
  form.value = { name: "", code: "", level: "" };
  modal.value = true;
}

function openEdit(i) {
  isEdit.value = true;
  editIndex.value = i;
  form.value = { ...students.value[i] };
  modal.value = true;
}

function save() {
  if (isEdit.value) {
    students.value[editIndex.value] = { ...form.value };
  } else {
    students.value.push({ ...form.value });
  }
  modal.value = false;
}

function removeStudent(i) {
  students.value.splice(i, 1);
}

function closeModal() {
  modal.value = false;
}
</script>

<style scoped>
.input {
  width: 100%;
  border: 2px solid #ffc3d8;
  padding: 10px 14px;
  border-radius: 12px;
  outline: none;
  transition: 0.2s;
}

.input:focus {
  border-color: #ff6fa5;
  box-shadow: 0 0 6px rgba(255, 112, 158, 0.3);
}
</style>
