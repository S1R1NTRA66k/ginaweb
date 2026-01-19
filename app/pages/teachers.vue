<template>
  <div>
    <h1 class="text-3xl font-bold text-pink-800 mb-6 flex items-center space-x-2">
      <span>🐱</span>
      <span>ข้อมูลครูประจำแผนก</span>
    </h1>

    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">

      <div
        v-for="(teacher, i) in teachers"
        :key="i"
        class="teacher-card"
      >

        <div class="img-wrap">
          <img :src="teacher.img" alt="" />
        </div>

        <div class="p-4 text-center">
          <h2 class="text-xl font-bold text-pink-900">{{ teacher.name }}</h2>
          <p class="text-pink-700 mt-1">{{ teacher.position }}</p>
        </div>

      </div>

    </div>

  </div>
</template>

<script setup>
const teachers = [
  {
    name: "นายเชาวฤทธิ์ ลำพาย",
    position: "ผู้อำนวยการ",
    img: "https://dept.rvc.ac.th/images/people/5440600024871.jpg"
  },
  {
    name: "นางสาวรัชญา คนธขจร",
    position: "รองผู้อำนวยการ",
    img: "https://dept.rvc.ac.th/images/people/3470800060149.jpg"
  },
  {
    name: "นายสุระชัย วิเศษโวหาร",
    position: "หัวหน้าแผนก",
    img: "https://dept.rvc.ac.th/images/people/3451400598282.jpg"
  },
  {
    name: "นางสาวสุภาดา คำตา",
    position: "ครูประจำแผนก",
    img: "teacher.img || 'https://i.pravatar.cc/300?u='+i"
  },
  {
    name: "นายนพพล อินศร",
    position: "ครูประจำแผนก",
    img: "https://dept.rvc.ac.th/images/people/1440100096241.jpg"
  },
  {
    name: "ผ.ศ.สุธี เกินกลาง",
    position: "ครูประจำแผนก",
    img: "https://dept.rvc.ac.th/images/people/3309600100600.jpg"
  }
];
</script>

<style scoped>
.teacher-card {
  background: #ffe1ef;
  border-radius: 20px;
  overflow: hidden;
  border: 2px solid #ffbcd4;
  box-shadow: 0 4px 12px rgba(255, 122, 163, 0.25);
  transition: 0.3s ease;
}

.teacher-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 8px 18px rgba(255, 122, 163, 0.35);
}

.img-wrap {
  width: 100%;
  height: 230px;
  background: #ffcee3;
  overflow: hidden;
}

.img-wrap img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
</style>
