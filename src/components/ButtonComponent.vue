<template>
  <button class="button" :class="color" @click="handleClick()">{{ text }}</button>
</template>

<script setup lang="ts">

type ButtonColor = 'button-primary' | 'button-secondary' | 'button-success' | 'button-danger' | 'button-warning' | 'button-info'

interface Props {
  text: string
  color?: ButtonColor
}

withDefaults(defineProps<Props>(), {
  color: 'button-primary'
})



const emit = defineEmits(['clickBtn'])

const handleClick = () => emit('clickBtn')

</script>

<style scoped>
.button {
  display: inline-block;
  padding: 0.6rem 1.2rem;
  font-size: 1rem;
  font-weight: 500;
  text-align: center;
  text-decoration: none;
  color: #000;
  background-color: transparent;
  border: none;
  border-radius: 0.375rem;
  cursor: pointer;
  transition: all 0.2s ease-in-out;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -2px rgba(0, 0, 0, 0.1);
}

.button:hover {
  background-color: transparent;
  box-shadow: 0 6px 8px -1px rgba(0, 0, 0, 0.15), 0 3px 6px -2px rgba(0, 0, 0, 0.2);
}

.button:active {
  transform: scale(0.98);
  box-shadow: 0 2px 4px -1px rgba(0, 0, 0, 0.1), 0 1px 2px -1px rgba(0, 0, 0, 0.1);
}

.button-primary {
  color: #fff;
  background-color: #0d6efd;
}

.button-primary:hover {
  color: #fff;
  background-color: #0b5ed7;
}

.button-secondary {
  color: #fff;
  background-color: #6c757d;
}

.button-secondary:hover {
  color: #fff;
  background-color: #5a6268;
}

.button-success {
  color: #fff;
  background-color: #198754;
}

.button-success:hover {
  color: #fff;
  background-color: #157347;
}

.button-danger {
  color: #fff;
  background-color: #dc3545;
}

.button-danger:hover {
  color: #fff;
  background-color: #b02a37;
}

.button-warning {
  background-color: #ffc107;
  color: #fff;
}

.button-warning:hover {
  color: #fff;
  background-color: #e0a800;
}

.button-info {
  background-color: #0dcaf0;
}

.button-info:hover {
  background-color: #0993bd;
}

.button:disabled,
.button.disabled {
  background-color: #6c757d;
  cursor: not-allowed;
  opacity: 0.65;
  box-shadow: none;
}
</style>