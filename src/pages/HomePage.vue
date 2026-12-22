<template>
    <section>
        <h1>ยินดีต้อนรับสู่ร้านค้าชุมชน โดย วรพนิต</h1>
        <p>สนับสนุนสินค้าจากกลุ่มแม่บ้านและผู้สูงวัยในชุมชน</p>
        <router-link to="/products">ดูสินค้าทั้งหมด</router-link>

        <!-- 🧪 ชั่วคราว: ทดสอบ RLS – ลบออกหลังทดสอบเสร็จ -->
        <p><button @click="tryInsert">🧪 ทดสอบเพิ่มสินค้าโดยไม่ผ่านหลังบ้าน</button></p>
        <p role="status">{{ testMsg }}</p>
    </section> 
</template>

<script setup>
import { ref } from 'vue';
import { addProduct } from '../store.js';

const testMsg = ref('');
async function tryInsert() {
  const problem = await addProduct({ title: 'ทดสอบ RLS', price: 1 });
  testMsg.value = problem
    ? '🛡️ ฐานข้อมูลปฏิเสธ: ' + problem
    : '⚠️ เพิ่มได้ – ถ้ายังไม่ได้ล็อกอิน แปลว่ากฎ RLS ยังไม่ทำงาน';
}
</script>


