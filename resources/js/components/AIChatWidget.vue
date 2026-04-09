<template>
  <div class="ai-chat-wrapper">
    <!-- Chat Window -->
    <transition name="chat-fade">
      <div v-if="isOpen" class="ai-chat-window">
        <div class="chat-header">
          <div class="chat-header-info">
            <div class="ai-avatar">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 2a10 10 0 100 20 10 10 0 000-20z"/><path d="M12 8v4l3 3"/></svg>
            </div>
            <div>
              <div class="chat-title">Hero AI</div>
              <div class="chat-subtitle">Online • Answers instantly</div>
            </div>
          </div>
          <button @click="isOpen = false" class="close-btn">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 6L6 18M6 6l12 12"/></svg>
          </button>
        </div>
        
        <div class="chat-body" ref="chatBody">
          <div v-for="(msg, index) in messages" :key="index" :class="['message', msg.role]">
            <div class="message-bubble">{{ msg.content }}</div>
          </div>
          <div v-if="isTyping" class="message ai typing-indicator">
            <div class="message-bubble">
              <span class="dot"></span><span class="dot"></span><span class="dot"></span>
            </div>
          </div>
        </div>

        <div class="chat-input-area">
          <input 
            type="text" 
            v-model="inputMsg" 
            @keydown.enter="sendMessage"
            :placeholder="$t('home.f_msg') || 'Ask me anything...'" 
            class="chat-input"
          />
          <button @click="sendMessage" class="send-btn" :disabled="!inputMsg.trim() || isTyping">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 2L11 13M22 2l-7 20-4-9-9-4 20-7z"/></svg>
          </button>
        </div>
      </div>
    </transition>

    <!-- Floating Button -->
    <button @click="isOpen = !isOpen" class="ai-chat-button" :class="{ 'is-open': isOpen }">
      <svg v-if="!isOpen" width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"/></svg>
      <svg v-else width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 6L6 18M6 6l12 12"/></svg>
    </button>
  </div>
</template>

<script setup>
import { ref, nextTick } from 'vue';
import { useI18n } from 'vue-i18n';

const { t } = useI18n();

const isOpen = ref(false);
const inputMsg = ref('');
const messages = ref([
  { role: 'ai', content: 'Привет! Я AI-ассистент HeroComputer. Могу рассказать о наших услугах, технологиях продаж или помочь с проектом. Что вас интересует?' }
]);
const isTyping = ref(false);
const chatBody = ref(null);

const scrollToBottom = async () => {
  await nextTick();
  if (chatBody.value) {
    chatBody.value.scrollTop = chatBody.value.scrollHeight;
  }
};

const sendMessage = () => {
  if (!inputMsg.value.trim() || isTyping.value) return;
  
  messages.value.push({ role: 'user', content: inputMsg.value });
  const userText = inputMsg.value;
  inputMsg.value = '';
  scrollToBottom();
  
  // Simulate AI delay
  isTyping.value = true;
  setTimeout(() => {
    isTyping.value = false;
    messages.value.push({ 
      role: 'ai', 
      content: getMockAiResponse(userText)
    });
    scrollToBottom();
  }, 1200);
};

const getMockAiResponse = (text) => {
  const lowerText = text.toLowerCase();
  if (lowerText.includes('цен') || lowerText.includes('скольк') || lowerText.includes('прайс') || lowerText.includes('стоим')) {
    return 'Наша стандартная ставка разработки — $50 в час. Это включает написание кода, ревью, QA и менеджмент. Хотите связаться для точной оценки вашего проекта?';
  }
  if (lowerText.includes('стек') || lowerText.includes('технолог') || lowerText.includes('работа')) {
    return 'Мы используем передовой стек: Vue, React, Next.js для веба; Laravel, Node.js, Go для бэкенда. Мобильные приложения делаем на Flutter и нативно (Swift/Kotlin).';
  }
  if (lowerText.includes('привет') || lowerText.includes('здрав')) {
    return 'Здравствуйте! Чем я могу помочь сегодня? 😎';
  }
  if (lowerText.includes('контакт') || lowerText.includes('связ') || lowerText.includes('telegram')) {
    return 'Вы можете написать нам в Telegram @flutter_javid_dev или оставить заявку на странице Контакты. Мы отвечаем очень быстро!';
  }
  return 'Интересный вопрос! Я сейчас нахожусь в демо-режиме, поэтому не могу полностью ответить, но вы можете написать нам в Telegram @flutter_javid_dev для реального общения!';
};
</script>

<style scoped>
.ai-chat-wrapper {
  position: fixed;
  bottom: 2.5rem;
  right: 2.5rem;
  z-index: 9999;
}

.ai-chat-button {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  background: var(--accent);
  color: var(--white);
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 10px 25px rgba(79, 142, 255, 0.4);
  transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}
.ai-chat-button:hover {
  transform: scale(1.08);
  background: var(--accent-light);
}
.ai-chat-button.is-open {
  background: var(--surface-contact);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
  border: 1px solid rgba(255,255,255,0.1);
}

.ai-chat-window {
  position: absolute;
  bottom: 85px;
  right: 0;
  width: 380px;
  height: 550px;
  background: rgba(12, 12, 24, 0.75); /* var(--gray1) tinted */
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 24px;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.5);
  transform-origin: bottom right;
}

.chat-fade-enter-active,
.chat-fade-leave-active {
  transition: opacity 0.3s ease, transform 0.3s cubic-bezier(0.2, 0.8, 0.2, 1);
}
.chat-fade-enter-from,
.chat-fade-leave-to {
  opacity: 0;
  transform: scale(0.9) translateY(20px);
}

.chat-header {
  padding: 1.25rem 1.5rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
  background: rgba(255, 255, 255, 0.02);
}

.chat-header-info {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.ai-avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--accent), var(--accent-dark));
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
}

.chat-title {
  font-family: var(--font-h);
  font-weight: 700;
  font-size: 1.05rem;
  color: var(--white);
}

.chat-subtitle {
  font-size: 0.75rem;
  color: rgba(79,142,255, 0.8);
  font-weight: 500;
  display: flex;
  align-items: center;
  gap: 6px;
}
.chat-subtitle::before {
  content: '';
  display: inline-block;
  width: 6px;
  height: 6px;
  background: #10B981;
  border-radius: 50%;
  box-shadow: 0 0 5px rgba(16, 185, 129, 0.5);
}

.close-btn {
  color: var(--muted2);
  transition: color 0.2s;
}
.close-btn:hover {
  color: var(--white);
}

.chat-body {
  flex: 1;
  overflow-y: auto;
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.chat-body::-webkit-scrollbar {
  width: 4px;
}
.chat-body::-webkit-scrollbar-thumb {
  background: rgba(255, 255, 255, 0.1);
  border-radius: 4px;
}

.message {
  display: flex;
  flex-direction: column;
  max-width: 85%;
}

.message.user {
  align-self: flex-end;
}
.message.user .message-bubble {
  background: var(--accent);
  color: white;
  border-radius: 18px 18px 4px 18px;
  font-size: 0.95rem;
  line-height: 1.5;
}

.message.ai {
  align-self: flex-start;
}
.message.ai .message-bubble {
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.08);
  color: var(--text-primary);
  border-radius: 18px 18px 18px 4px;
  font-size: 0.95rem;
  line-height: 1.5;
}

.message-bubble {
  padding: 0.8rem 1.1rem;
  word-wrap: break-word;
}

.chat-input-area {
  padding: 1rem 1.5rem;
  border-top: 1px solid rgba(255, 255, 255, 0.05);
  display: flex;
  gap: 0.5rem;
  background: rgba(0, 0, 0, 0.2);
}

.chat-input {
  flex: 1;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 100px;
  padding: 0.7rem 1.2rem;
  color: white;
  font-size: 0.95rem;
  transition: all 0.2s;
  outline: none;
  font-family: var(--font-b);
}
.chat-input:focus {
  border-color: var(--accent);
  background: rgba(255, 255, 255, 0.08);
}
.chat-input::placeholder {
  color: var(--muted2);
}

.send-btn {
  width: 44px;
  height: 44px;
  border-radius: 50%;
  background: var(--accent);
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s cubic-bezier(0.2, 0.8, 0.2, 1);
  flex-shrink: 0;
}
.send-btn:hover:not(:disabled) {
  background: var(--accent-light);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(79, 142, 255, 0.4);
}
.send-btn:disabled {
  background: rgba(255, 255, 255, 0.1);
  color: var(--muted2);
  cursor: not-allowed;
  box-shadow: none;
}

/* Typing indicator */
.typing-indicator .message-bubble {
  display: flex;
  align-items: center;
  gap: 4px;
  padding: 1.1rem 1.2rem;
}
.dot {
  width: 6px;
  height: 6px;
  background: var(--muted);
  border-radius: 50%;
  animation: typing 1.4s infinite ease-in-out both;
}
.dot:nth-child(1) { animation-delay: -0.32s; }
.dot:nth-child(2) { animation-delay: -0.16s; }

@keyframes typing {
  0%, 80%, 100% { transform: scale(0); opacity: 0.5; }
  40% { transform: scale(1); opacity: 1; }
}

@media (max-width: 600px) {
  .ai-chat-window {
    width: calc(100vw - 3rem);
    height: 60vh;
    right: -1rem;
    bottom: 80px;
  }
}
</style>
