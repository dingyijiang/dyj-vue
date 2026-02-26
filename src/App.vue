<script setup lang="ts">
import ChatView from "./components/ChatView.vue";
</script>

<template>
  <div class="app-shell">
    <header class="app-header">
      <h1>Skills Agent 可视化</h1>
      <p class="subtitle">基于 LangChain Skills Agent 的流式问答与执行过程展示</p>
    </header>
    <main class="app-main">
      <ChatView />
    </main>
  </div>
</template>

<style scoped>
.app-shell {
  max-width: 1200px;
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.app-header h1 {
  margin: 0;
  font-size: 24px;
}

.subtitle {
  margin: 4px 0 0;
  font-size: 13px;
  color: #a1a1aa;
}

.app-main {
  flex: 1;
}
</style>
