<template>
  <div class="space-y-10">

    <!-- 1) คำคม / วิสัยทัศน์ -->
    <section class="section-card">
      <h2 class="title"> คำคมวิสัยทัศน์ </h2>
      <p class="subtitle">
        “เทคโนโลยีไม่ใช่แค่เครื่องมือ แต่คือพลังที่ช่วยสร้างอนาคตที่ดีกว่า”
      </p>
    </section>


    <!-- 2) ข้อมูลนักศึกษา -->
    <section class="section-card">
      <h2 class="title">🎓 ข้อมูลผู้จัดทำ</h2>

      <div class="flex flex-col items-center mt-4">

        <div class="profile-pic">
          <img src="/icons/222.png" alt="">
        </div>

        <h3 class="text-2xl font-bold text-pink-900 mt-3">นางสาวสิรินทร์ทรา จอมคำสิงห์</h3>
        <p class="text-pink-700 mt-1">นักศึกษาแผนกเทคโนโลยีสารสนเทศ</p>

        <div class="mt-4 text-pink-800 space-y-1 text-center">
          <p>รหัสนักศึกษา: 68319010015</p>
          <p>ระดับชั้น: ปวส.1</p>
          <p>ปีการศึกษา: 2568</p>
        </div>

      </div>
    </section>


    <!-- 3) ข้อมูลติดต่อสถานศึกษา -->
    <section class="section-card">
      <h2 class="title">🏫 ข้อมูลติดต่อสถานศึกษา</h2>

      <div class="mt-4 space-y-2 text-pink-800">

        <p><strong>สถานศึกษา:</strong> วิทยาลัยอาชีวศึกษาร้อยเอ็ด</p>
        <p><strong>ที่อยู่:</strong> 148 ตำบลในเมือง อำเภอเมือง จังหวัดร้อยเอ็ด 45000</p>
        <p><strong>โทรศัพท์:</strong> 043-511999</p>
        <p><strong>เว็บไซต์:</strong> <a href="http://www.rvc.ac.th" target="_blank" class="text-pink-600 underline">www.rvc.ac.th</a></p>

      </div>
    </section>

  </div>
</template>

<script setup>
// ไม่ต้องมี script
</script>

<style scoped>
.section-card {
  background: #ffe1ef;
  padding: 25px;
  border-radius: 20px;
  border: 2px solid #ffbcd4;
  box-shadow: 0 4px 14px rgba(255, 122, 163, 0.25);
}

.title {
  font-size: 1.8rem;
  font-weight: bold;
  color: #d12c79;
  text-align: center;
}

.subtitle {
  text-align: center;
  color: #c7568d;
  font-size: 1.1rem;
  margin-top: 10px;
}

/* รูปนักศึกษา */
.profile-pic {
  width: 160px;
  height: 160px;
  border-radius: 50%;
  overflow: hidden;
  border: 4px solid #ffbcd4;
  box-shadow: 0 4px 10px rgba(255, 122, 163, 0.25);
}

.profile-pic img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
</style>
