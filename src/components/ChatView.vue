<script setup lang="ts">
import { ref } from "vue";

type StreamEvent =
  | { type: "thinking"; content: string }
  | { type: "text"; content: string }
  | { type: "tool_call"; name: string; args: Record<string, unknown>; id?: string }
  | { type: "tool_result"; name: string; content: string; success?: boolean }
  | { type: "done"; response: string }
  | { type: "error"; message: string }
  | Record<string, unknown>;

const userInput = ref("");
const isStreaming = ref(false);

const thinkingText = ref("");
const responseText = ref("");
const toolCalls = ref<Array<{ id?: string; name: string; args: unknown }>>([]);
const toolResults = ref<Array<{ name: string; content: string; success?: boolean }>>([]);
const errors = ref<string[]>([]);

function resetState() {
  thinkingText.value = "";
  responseText.value = "";
  toolCalls.value = [];
  toolResults.value = [];
  errors.value = [];
}

async function sendMessage() {
  const content = userInput.value.trim();
  if (!content || isStreaming.value) return;

  resetState();
  isStreaming.value = true;

  try {
    const resp = await fetch("/api/chat/stream", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        message: content,
        thread_id: "web",
        enable_thinking: true,
      }),
    });

    if (!resp.body) {
      throw new Error("后端未返回可读流");
    }

    const reader = resp.body.getReader();
    const decoder = new TextDecoder("utf-8");
    let buffer = "";

    while (true) {
      const { value, done } = await reader.read();
      if (done) break;
      buffer += decoder.decode(value, { stream: true });

      let newlineIndex: number;
      while ((newlineIndex = buffer.indexOf("\n")) >= 0) {
        const line = buffer.slice(0, newlineIndex).trim();
        buffer = buffer.slice(newlineIndex + 1);
        if (!line) continue;

        try {
          const evt = JSON.parse(line) as StreamEvent;
          handleEvent(evt);
        } catch (e) {
          console.error("解析事件失败", e, line);
        }
      }
    }

    // 处理最后一块缓冲
    if (buffer.trim()) {
      try {
        const evt = JSON.parse(buffer.trim()) as StreamEvent;
        handleEvent(evt);
      } catch (e) {
        console.error("解析尾部事件失败", e, buffer);
      }
    }
  } catch (err: any) {
    errors.value.push(err?.message ?? String(err));
  } finally {
    isStreaming.value = false;
  }
}

function handleEvent(evt: StreamEvent) {
  const t = (evt as any).type;

  if (t === "thinking") {
    thinkingText.value += (evt as any).content ?? "";
    return;
  }
  if (t === "text") {
    responseText.value += (evt as any).content ?? "";
    return;
  }
  if (t === "tool_call") {
    const { id, name, args } = evt as any;
    // 如果有 id，则更新同一个工具调用；否则直接追加
    if (id) {
      const idx = toolCalls.value.findIndex((c) => c.id === id);
      if (idx >= 0) {
        toolCalls.value[idx] = { id, name, args };
      } else {
        toolCalls.value.push({ id, name, args });
      }
    } else {
      toolCalls.value.push({ id, name, args });
    }
    return;
  }
  if (t === "tool_result") {
    const { name, content, success } = evt as any;
    toolResults.value.push({ name, content, success });
    return;
  }
  if (t === "error") {
    errors.value.push((evt as any).message ?? "未知错误");
    return;
  }
  if (t === "done") {
    if (!responseText.value && (evt as any).response) {
      responseText.value = (evt as any).response;
    }
    return;
  }
}
</script>

<template>
  <div class="chat-layout">
    <section class="input-panel">
      <label class="field-label">提问</label>
      <textarea
        v-model="userInput"
        class="input-area"
        rows="3"
        placeholder="输入你的问题，例如：总结这篇文章 https://mp.weixin.qq.com/..."
        @keydown.ctrl.enter.prevent="sendMessage"
      />
      <div class="input-actions">
        <button class="btn" :disabled="isStreaming || !userInput.trim()" @click="sendMessage">
          {{ isStreaming ? "执行中..." : "发送（Ctrl+Enter）" }}
        </button>
      </div>
    </section>

    <section class="display-grid">
      <div class="panel thinking">
        <header>🧠 Thinking（思考过程）</header>
        <pre v-if="thinkingText" class="panel-body">{{ thinkingText }}</pre>
        <div v-else class="placeholder">暂无思考内容</div>
      </div>

      <div class="panel tools">
        <header>🔧 Tools（工具调用与结果）</header>
        <div class="tools-body" v-if="toolCalls.length || toolResults.length">
          <div
            v-for="(call, index) in toolCalls"
            :key="call.id || index"
            class="tool-call"
          >
            <div class="tool-call-header">
              <span class="status-dot" />
              <span class="tool-name">{{ call.name }}</span>
              <span class="tool-index">#{{ index + 1 }}</span>
            </div>
            <details class="tool-args">
              <summary>参数</summary>
              <pre>{{ JSON.stringify(call.args, null, 2) }}</pre>
            </details>
            <div v-if="toolResults[index]" class="tool-result">
              <div class="tool-result-title">
                <span
                  class="result-badge"
                  :class="{
                    success: toolResults[index].success !== false,
                    error: toolResults[index].success === false
                  }"
                >
                  {{ toolResults[index].success === false ? "失败" : "成功" }}
                </span>
                <span class="result-name">{{ toolResults[index].name }}</span>
              </div>
              <pre class="tool-result-body">{{ toolResults[index].content }}</pre>
            </div>
            <div v-else class="tool-result pending">等待工具结果...</div>
          </div>
        </div>
        <div v-else class="placeholder">暂无工具调用</div>
      </div>

      <div class="panel response">
        <header>💬 Response（模型最终回答）</header>
        <div v-if="responseText" class="panel-body markdown-like">
          <pre>{{ responseText }}</pre>
        </div>
        <div v-else class="placeholder">
          {{ isStreaming ? "正在生成回答..." : "暂无回答" }}
        </div>
      </div>

      <div class="panel errors" v-if="errors.length">
        <header>⚠️ 错误</header>
        <ul class="error-list">
          <li v-for="(err, idx) in errors" :key="idx">
            {{ err }}
          </li>
        </ul>
      </div>
    </section>
  </div>
</template>

<style scoped>
.chat-layout {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.input-panel {
  background: rgba(15, 23, 42, 0.95);
  border-radius: 12px;
  padding: 12px 14px;
  border: 1px solid rgba(148, 163, 184, 0.4);
}

.field-label {
  font-size: 13px;
  color: #e5e7eb;
  display: block;
  margin-bottom: 6px;
}

.input-area {
  width: 100%;
  resize: vertical;
  min-height: 64px;
  max-height: 180px;
  padding: 8px 10px;
  border-radius: 8px;
  border: 1px solid rgba(148, 163, 184, 0.5);
  background: rgba(15, 23, 42, 0.9);
  color: #f9fafb;
  font-size: 14px;
  outline: none;
}

.input-area:focus {
  border-color: #38bdf8;
  box-shadow: 0 0 0 1px rgba(56, 189, 248, 0.4);
}

.input-actions {
  display: flex;
  justify-content: flex-end;
  margin-top: 8px;
}

.btn {
  padding: 6px 14px;
  border-radius: 999px;
  border: none;
  background: linear-gradient(135deg, #22c55e, #3b82f6);
  color: #0f172a;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.display-grid {
  display: grid;
  grid-template-columns: 1.2fr 1.2fr;
  grid-template-rows: auto auto;
  gap: 12px;
}

@media (max-width: 960px) {
  .display-grid {
    grid-template-columns: 1fr;
  }
}

.panel {
  background: radial-gradient(circle at top left, #1e293b 0, #020617 60%);
  border-radius: 12px;
  border: 1px solid rgba(148, 163, 184, 0.4);
  padding: 10px 12px;
  min-height: 120px;
  display: flex;
  flex-direction: column;
}

.panel header {
  font-size: 13px;
  font-weight: 600;
  color: #e5e7eb;
  margin-bottom: 6px;
}

.panel-body {
  font-size: 13px;
  line-height: 1.5;
  white-space: pre-wrap;
}

.placeholder {
  font-size: 13px;
  color: #6b7280;
}

.thinking {
  border-color: rgba(56, 189, 248, 0.7);
}

.response {
  border-color: rgba(74, 222, 128, 0.7);
}

.tools {
  grid-row: span 2;
}

.tools-body {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.tool-call {
  border-radius: 8px;
  padding: 6px 8px;
  background: rgba(15, 23, 42, 0.85);
  border: 1px solid rgba(55, 65, 81, 0.8);
}

.tool-call-header {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 12px;
  margin-bottom: 4px;
}

.status-dot {
  width: 8px;
  height: 8px;
  border-radius: 999px;
  background: #eab308;
}

.tool-name {
  font-weight: 600;
  color: #e5e7eb;
}

.tool-index {
  margin-left: auto;
  color: #9ca3af;
}

.tool-args summary {
  cursor: pointer;
  font-size: 12px;
  color: #a1a1aa;
}

.tool-args pre {
  margin-top: 4px;
  font-size: 11px;
  max-height: 140px;
  overflow: auto;
}

.tool-result {
  margin-top: 6px;
  font-size: 12px;
}

.tool-result-title {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-bottom: 2px;
}

.result-badge {
  padding: 1px 6px;
  border-radius: 999px;
  font-size: 11px;
}

.result-badge.success {
  background: rgba(34, 197, 94, 0.15);
  color: #4ade80;
}

.result-badge.error {
  background: rgba(248, 113, 113, 0.18);
  color: #fca5a5;
}

.result-name {
  color: #d4d4d8;
}

.tool-result-body {
  margin: 0;
  font-size: 11px;
  max-height: 160px;
  overflow: auto;
  white-space: pre-wrap;
}

.tool-result.pending {
  font-size: 12px;
  color: #a1a1aa;
}

.markdown-like pre {
  margin: 0;
  white-space: pre-wrap;
}

.errors {
  border-color: rgba(248, 113, 113, 0.7);
}

.error-list {
  margin: 4px 0 0;
  padding-left: 18px;
  font-size: 13px;
  color: #fecaca;
}
</style>

