<script setup>
import { computed, onUnmounted, ref } from 'vue';

const minutes = ref(5);
const left = ref(minutes.value * 60);
const running = ref(false);
let endsAt = 0;
let handle;

const time = computed(() => {
  const pad = (n) => String(n).padStart(2, '0');
  return `${pad(Math.floor(left.value / 60))}:${pad(left.value % 60)}`;
});
const state = computed(() => {
  if (running.value) return 'running';
  if (left.value === 0) return 'done';
  return left.value < minutes.value * 60 ? 'paused' : 'ready';
});

function pause() {
  clearInterval(handle);
  running.value = false;
}

function start() {
  if (left.value === 0) reset();
  endsAt = Date.now() + left.value * 1000;
  running.value = true;
  handle = setInterval(() => {
    left.value = Math.max(0, Math.ceil((endsAt - Date.now()) / 1000));
    if (left.value === 0) pause();
  }, 250);
}

function reset() {
  pause();
  left.value = minutes.value * 60;
}

onUnmounted(pause);
</script>

<template>
  <div class="app">
    <h1>Countdown</h1>
    <div id="time" class="time" role="timer">{{ time }}</div>
    <label>
      {{ minutes }} min
      <input v-model.number="minutes" type="range" min="1" max="60" :disabled="running" @input="reset" />
    </label>
    <div class="btns">
      <button id="start" @click="running ? pause() : start()">{{ running ? 'Pause' : 'Start' }}</button>
      <button @click="reset">Reset</button>
    </div>
    <p id="state" class="state">{{ state }}</p>
  </div>
</template>
