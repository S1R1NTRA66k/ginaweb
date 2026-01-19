<template>
  <div>
    <h1 class="text-3xl font-bold text-pink-800 mb-6 flex items-center space-x-2">
      <span>🎀</span>
      <span>กิจกรรมล่าสุด</span>
    </h1>

    <!-- Loading -->
    <div v-if="pending" class="text-center text-pink-700 text-lg">
      กำลังโหลดข้อมูลกิจกรรม... ⏳
    </div>

    <!-- Error -->
    <div v-if="error" class="text-center text-red-500 font-medium">
      ดึงข้อมูลไม่สำเร็จ กรุณาลองใหม่อีกครั้ง 💔
    </div>

    <!-- Activities list -->
    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
      <div
        v-for="(item, i) in data.data"
        :key="i"
        class="activity-card"
      >
        <div class="img-wrap">
          <img :src="item.cover_image" alt="" />
        </div>

        <div class="p-4">
          <h2 class="text-lg font-bold text-pink-900 mb-1">
            {{ item.activity_name }}
          </h2>
          <p class="text-sm text-pink-700 line-clamp-3">
            {{ item.detail }}
          </p>

          <div class="mt-3 flex items-center justify-between text-pink-600 text-sm">
            <span>📅 {{ item.activity_date }}</span>
            <span>✨ ID: {{ item.id }}</span>
          </div>
        </div>
      </div>
    </div>

  </div>
</template>

<script setup>
const { data, pending, error } = await useFetch(
  "http://www.rvc.ac.th:9000/api/activity?status=1&limit=8"
);
</script>

<style scoped>
/* การ์ดน่ารักแบบผู้หญิง */
.activity-card {
  background: #ffe1ef;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0px 4px 12px rgba(255, 122, 163, 0.25);
  transition: 0.3s ease;
  border: 2px solid #ffbcd4;
}

.activity-card:hover {
  transform: translateY(-5px);
  box-shadow: 0px 8px 16px rgba(255, 122, 163, 0.35);
}

/* รูปกิจกรรม */
.img-wrap {
  width: 100%;
  height: 180px;
  overflow: hidden;
  background: #ffcee3;
}

.img-wrap img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

/* ตัดข้อความสวย ๆ */
.line-clamp-3 {
  /* สำหรับ browser ปกติ */
  line-clamp: 3;

  /* สำหรับ webkit browser */
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;

  /* ซ่อนส่วนเกิน */
  overflow: hidden;
}
</style>
