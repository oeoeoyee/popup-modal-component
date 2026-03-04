<script setup lang="ts">
import { ref } from 'vue';
import PopupModal from './components/PopupModal.vue';

const isOpen = ref(false);
const isConfirmOpen = ref(false);
</script>

<template>
  <main class="page">
    <header class="page-header">
      <h1>Popup Modal Component</h1>
      <p class="subtitle">彈窗元件示範</p>
    </header>

    <section class="demo-block">
      <button class="primary" @click="isOpen = true">開啟一般彈窗</button>
      <button class="ghost" @click="isConfirmOpen = true">開啟確認彈窗</button>
    </section>

    <PopupModal v-model:open="isOpen" title="通知">
      <p>這是一個基本彈窗內容。</p>
      <template #footer>
        <button class="ghost" @click="isOpen = false">關閉</button>
        <button class="primary" @click="isOpen = false">知道了</button>
      </template>
    </PopupModal>

    <PopupModal v-model:open="isConfirmOpen" title="確認刪除" variant="danger">
      <p>這個動作無法復原，確定要刪除嗎？</p>
      <template #footer>
        <button class="ghost" @click="isConfirmOpen = false">取消</button>
        <button class="danger" @click="isConfirmOpen = false">確認刪除</button>
      </template>
    </PopupModal>
  </main>
</template>

<style scoped>
.page {
  max-width: 840px;
  margin: 0 auto;
  padding: 32px 24px 80px;
}

.page-header {
  margin-bottom: 24px;
}

.subtitle {
  color: #667085;
  margin-top: 4px;
}

.demo-block {
  display: flex;
  gap: 12px;
}

.primary,
.ghost,
.danger {
  border-radius: 8px;
  padding: 8px 16px;
  border: none;
  cursor: pointer;
}

.primary {
  background: #2563eb;
  color: #fff;
}

.ghost {
  background: #f1f5f9;
  color: #0f172a;
}

.danger {
  background: #ef4444;
  color: #fff;
}
</style>
