<script setup>
import { onMounted, ref } from 'vue'

const notes = ref([])
const text = ref('')
const error = ref('')

async function load() {
  const res = await fetch('/api/notes')
  notes.value = await res.json()
}

async function add() {
  error.value = ''
  if (!text.value.trim()) return
  const res = await fetch('/api/notes', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ text: text.value }),
  })
  if (!res.ok) {
    error.value = (await res.json()).error || '添加失败'
    return
  }
  text.value = ''
  await load()
}

async function remove(id) {
  await fetch(`/api/notes/${id}`, { method: 'DELETE' })
  await load()
}

onMounted(load)
</script>

<template>
  <main class="board">
    <h1>Note Board</h1>
    <form class="composer" @submit.prevent="add">
      <input v-model="text" placeholder="写点什么..." maxlength="200" />
      <button type="submit">添加</button>
    </form>
    <p v-if="error" class="error">{{ error }}</p>
    <ul v-if="notes.length" class="notes">
      <li v-for="n in notes" :key="n.id">
        <span>{{ n.text }}</span>
        <small>{{ n.createdAt }}</small>
        <button type="button" @click="remove(n.id)">删除</button>
      </li>
    </ul>
    <p v-else class="empty">还没有便签</p>
  </main>
</template>

<style>
body {
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  background: #f6f7f9;
  color: #222;
}
.board {
  max-width: 640px;
  margin: 48px auto;
  padding: 24px;
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.06);
}
.composer {
  display: flex;
  gap: 8px;
  margin-bottom: 16px;
}
.composer input {
  flex: 1;
  padding: 8px 12px;
  border: 1px solid #d5d9df;
  border-radius: 6px;
}
button {
  padding: 8px 14px;
  border: 0;
  border-radius: 6px;
  background: #2f6fed;
  color: #fff;
  cursor: pointer;
}
.notes {
  list-style: none;
  padding: 0;
  margin: 0;
}
.notes li {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 10px 0;
  border-top: 1px solid #eef0f3;
}
.notes li span {
  flex: 1;
}
.notes li small {
  color: #888;
}
.notes li button {
  background: #e5484d;
}
.error {
  color: #e5484d;
}
.empty {
  color: #888;
}
</style>
