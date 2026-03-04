# Popup Modal Component

可重用的彈窗元件，支援標題、Footer slot 與多種樣式。

## Features
- 支援標題與自訂內容
- Footer slot
- 背景點擊關閉 / ESC 關閉
- 危險提示樣式

## Local Development
```bash
npm install
npm run dev
```

## Usage
```vue
<script setup lang="ts">
import { ref } from 'vue';
import PopupModal from './components/PopupModal.vue';

const open = ref(false);
</script>

<template>
  <button @click="open = true">開啟彈窗</button>
  <PopupModal v-model:open="open" title="通知">
    <p>這是一個基本彈窗內容。</p>
    <template #footer>
      <button @click="open = false">關閉</button>
    </template>
  </PopupModal>
</template>
```

## Component API

`PopupModal` Props：
- `open`：是否顯示（搭配 `v-model:open`）
- `title`：標題文字
- `closeOnBackdrop`：點背景關閉
- `closeOnEsc`：按 ESC 關閉
- `width`：寬度
- `variant`：`default` / `danger`

Slots：
- `default`：內容區
- `footer`：底部操作區
