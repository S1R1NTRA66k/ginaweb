<template>
  <div class="cute-bg min-h-screen">

    <!-- HEADER อยู่ใน default เลย -->
    <header class="w-full bg-pink-100 border-b border-pink-200 shadow-sm">
      <div class="max-w-7xl mx-auto px-6 py-3 flex items-center justify-between">

        <!-- หน้าแรก -->
        <button
          class="text-pink-700 font-medium hover:text-pink-900 transition flex items-center space-x-1"
          @click="$router.push('/')"
        >
          <span>←</span>
          <span>หน้าแรก</span>
        </button>

        <!-- LOGO -->
        <h1 class="text-xl font-bold text-pink-900 flex items-center space-x-2">
          <span>🐱</span>
          <span>WEB IT GINA KAAA</span>
        </h1>

        <!-- เมนู -->
        <nav class="hidden md:flex space-x-6 text-pink-800 font-medium">
          <NuxtLink to="/activities" class="hover:text-pink-600 transition">กิจกรรม</NuxtLink>
          <NuxtLink to="/teachers" class="hover:text-pink-600 transition">ข้อมูลครู</NuxtLink>
          <NuxtLink to="/students" class="hover:text-pink-600 transition">ข้อมูลนักเรียน</NuxtLink>
          <NuxtLink to="/about" class="hover:text-pink-600 transition">ผู้จัดทำ</NuxtLink>
        </nav>

      </div>
    </header>

    <!-- เนื้อหาเพจ -->
    <main class="max-w-6xl mx-auto mt-6 px-4">
      <slot />
    </main>

  </div>
</template>

<style scoped>
/* พื้นหลังชมพูน่ารัก */
.cute-bg {
  min-height: 100vh;
  background: linear-gradient(180deg, #ffb3d9, #ff8fc7);
  position: relative;
  overflow: hidden;
}

/* หัวใจจาง ๆ */
.cute-bg::before {
  content: "♡  ♡  ♡";
  position: absolute;
  top: 18%;
  left: 10%;
  font-size: 4rem;
  color: rgba(255, 255, 255, 0.25);
  letter-spacing: 1.5rem;
}

/* ดาวน่ารัก */
.cute-bg::after {
  content: "✦ ✦ ✦";
  position: absolute;
  bottom: 15%;
  right: 12%;
  font-size: 3.4rem;
  color: rgba(255, 255, 255, 0.22);
  letter-spacing: 1rem;
}
</style>
