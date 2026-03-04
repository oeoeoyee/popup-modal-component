<script setup lang="ts">
import { computed, onMounted, onUnmounted } from 'vue';

type Props = {
  open: boolean;
  title?: string;
  closeOnBackdrop?: boolean;
  closeOnEsc?: boolean;
  width?: string;
  variant?: 'default' | 'danger';
};

const props = withDefaults(defineProps<Props>(), {
  title: '',
  closeOnBackdrop: true,
  closeOnEsc: true,
  width: '420px',
  variant: 'default',
});

const emit = defineEmits<{
  (event: 'update:open', value: boolean): void;
}>();

const close = () => emit('update:open', false);

const onBackdrop = () => {
  if (props.closeOnBackdrop) close();
};

const onKeydown = (event: KeyboardEvent) => {
  if (!props.open) return;
  if (props.closeOnEsc && event.key === 'Escape') close();
};

const headerClass = computed(() => ({
  header: true,
  danger: props.variant === 'danger',
}));

onMounted(() => {
  window.addEventListener('keydown', onKeydown);
});

onUnmounted(() => {
  window.removeEventListener('keydown', onKeydown);
});
</script>

<template>
  <teleport to="body">
    <div v-if="open" class="overlay" @click.self="onBackdrop">
      <div class="modal" :style="{ width }">
        <header v-if="title" :class="headerClass">
          <h3>{{ title }}</h3>
          <button class="close" type="button" aria-label="close" @click="close">×</button>
        </header>
        <section class="content">
          <slot />
        </section>
        <footer class="footer">
          <slot name="footer">
            <button class="ghost" type="button" @click="close">關閉</button>
          </slot>
        </footer>
      </div>
    </div>
  </teleport>
</template>

<style scoped>
.overlay {
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.45);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
  z-index: 50;
}

.modal {
  background: #ffffff;
  border-radius: 12px;
  box-shadow: 0 20px 48px rgba(15, 23, 42, 0.2);
  overflow: hidden;
}

.header {
  padding: 16px 20px;
  border-bottom: 1px solid #e2e8f0;
  display: flex;
  align-items: center;
  justify-content: space-between;
  color: #0f172a;
}

.header.danger {
  color: #b91c1c;
}

.content {
  padding: 20px;
  color: #334155;
}

.footer {
  padding: 16px 20px;
  border-top: 1px solid #e2e8f0;
  display: flex;
  justify-content: flex-end;
  gap: 8px;
}

.close {
  border: none;
  background: transparent;
  font-size: 20px;
  cursor: pointer;
}

.ghost {
  border-radius: 8px;
  padding: 8px 16px;
  border: none;
  background: #f1f5f9;
}
</style>
