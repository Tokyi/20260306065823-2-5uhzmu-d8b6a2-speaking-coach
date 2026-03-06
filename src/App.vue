<template>
  <div class="app">
    <header class="header">
      <h1>🎯 AI 口语陪练</h1>
      <p class="subtitle">知行学伴 · 智能学习助手 Demo</p>
    </header>

    <!-- Step 1: 学习目标设置 -->
    <section v-if="step === 1" class="section">
      <h2>设置你的学习目标</h2>
      <div class="goal-form">
        <div class="form-group">
          <label>当前英语水平</label>
          <select v-model="userGoal.level" class="input">
            <option value="beginner">初级 - 能简单交流</option>
            <option value="intermediate">中级 - 日常对话流畅</option>
            <option value="advanced">高级 - 需要专业提升</option>
          </select>
        </div>
        <div class="form-group">
          <label>学习目标场景</label>
          <select v-model="userGoal.scene" class="input">
            <option value="daily">日常生活对话</option>
            <option value="business">商务英语</option>
            <option value="travel">旅行出行</option>
            <option value="exam">考试备考</option>
          </select>
        </div>
        <div class="form-group">
          <label>具体目标（可选）</label>
          <input 
            v-model="userGoal.target" 
            type="text" 
            class="input"
            placeholder="例如：提升面试表达能力"
          />
        </div>
        <button class="btn-primary" @click="startPractice">
          开始练习
        </button>
      </div>
    </section>

    <!-- Step 2: 对话练习 -->
    <section v-if="step === 2" class="section">
      <div class="practice-header">
        <h2>对话练习</h2>
        <span class="tag">{{ sceneName }}</span>
      </div>
      
      <div class="chat-container">
        <div class="message ai-message">
          <div class="avatar">🤖</div>
          <div class="bubble">
            {{ aiOpening }}
          </div>
        </div>
        
        <div v-if="userResponse" class="message user-message">
          <div class="avatar">👤</div>
          <div class="bubble">{{ userResponse }}</div>
        </div>
        
        <div v-if="aiReply" class="message ai-message">
          <div class="avatar">🤖</div>
          <div class="bubble">{{ aiReply }}</div>
        </div>
      </div>
      
      <div v-if="!userResponse" class="input-area">
        <textarea 
          v-model="userInput" 
          class="text-input"
          placeholder="输入你的回复..."
          rows="3"
        ></textarea>
        <button class="btn-primary" @click="submitResponse">
          发送
        </button>
      </div>
      
      <div v-else class="actions">
        <button class="btn-secondary" @click="resetPractice">
          重新练习
        </button>
        <button class="btn-primary" @click="getFeedback">
          获取反馈
        </button>
      </div>
    </section>

    <!-- Step 3: AI 反馈 -->
    <section v-if="step === 3" class="section">
      <h2>📊 口语反馈报告</h2>
      
      <div class="feedback-cards">
        <div class="feedback-card">
          <h3>🗣️ 表达流畅度</h3>
          <div class="score">{{ feedback.fluency.score }}/10</div>
          <p>{{ feedback.fluency.comment }}</p>
        </div>
        
        <div class="feedback-card">
          <h3>📚 词汇使用</h3>
          <div class="score">{{ feedback.vocabulary.score }}/10</div>
          <p>{{ feedback.vocabulary.comment }}</p>
          <div v-if="feedback.vocabulary.suggestions.length" class="suggestions">
            <strong>建议词汇：</strong>
            <span v-for="word in feedback.vocabulary.suggestions" :key="word" class="word-tag">
              {{ word }}
            </span>
          </div>
        </div>
        
        <div class="feedback-card">
          <h3>✅ 语法准确性</h3>
          <div class="score">{{ feedback.grammar.score }}/10</div>
          <p>{{ feedback.grammar.comment }}</p>
          <div v-if="feedback.grammar.corrections.length" class="corrections">
            <strong>改进建议：</strong>
            <ul>
              <li v-for="(c, i) in feedback.grammar.corrections" :key="i">
                {{ c }}
              </li>
            </ul>
          </div>
        </div>
        
        <div class="feedback-card highlight">
          <h3>💡 综合建议</h3>
          <p>{{ feedback.overall }}</p>
        </div>
      </div>
      
      <button class="btn-primary" @click="generatePlan">
        生成学习计划
      </button>
    </section>

    <!-- Step 4: 学习计划 -->
    <section v-if="step === 4" class="section">
      <h2>📅 7天学习计划</h2>
      <p class="plan-desc">根据你的练习表现，为你定制了专属学习计划</p>
      
      <div class="plan-stats">
        <div class="stat-item">
          <span class="stat-value">{{ studyPlan.totalMinutes }}</span>
          <span class="stat-label">总学习时长</span>
        </div>
        <div class="stat-item">
          <span class="stat-value">{{ studyPlan.dailyAvg }}</span>
          <span class="stat-label">日均时长</span>
        </div>
        <div class="stat-item">
          <span class="stat-value">{{ studyPlan.focus }}</span>
          <span class="stat-label">重点突破</span>
        </div>
      </div>
      
      <div class="plan-days">
        <div v-for="(day, index) in studyPlan.days" :key="index" class="day-card">
          <div class="day-header">
            <span class="day-number">Day {{ index + 1 }}</span>
            <span class="day-duration">{{ day.duration }}分钟</span>
          </div>
          <h4>{{ day.title }}</h4>
          <ul class="day-tasks">
            <li v-for="(task, tIndex) in day.tasks" :key="tIndex">
              {{ task }}
            </li>
          </ul>
        </div>
      </div>
      
      <div class="actions">
        <button class="btn-secondary" @click="resetAll">
          重新开始
        </button>
        <button class="btn-primary" @click="exportPlan">
          导出计划
        </button>
      </div>
    </section>

    <footer class="footer">
      <p>Demo 生成时间: 2026-03-06 | 知行学伴 · 学习产品经理岗位演示</p>
    </footer>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const step = ref(1)
const userGoal = ref({
  level: 'intermediate',
  scene: 'daily',
  target: ''
})
const userInput = ref('')
const userResponse = ref('')
const aiReply = ref('')

const sceneNames = {
  daily: '日常对话',
  business: '商务场景',
  travel: '旅行出行',
  exam: '考试备考'
}

const sceneName = computed(() => sceneNames[userGoal.value.scene])

const aiOpening = computed(() => {
  const openings = {
    daily: "Hi there! I'm your AI speaking partner. How was your day? What did you do today?",
    business: "Hello! Let's practice some business English. Could you tell me about your current project or work responsibilities?",
    travel: "Hey! Ready to practice travel English? Imagine you're planning a trip - where would you like to go?",
    exam: "Hi! Let's work on your exam preparation. What area would you like to focus on today - speaking fluency or vocabulary?"
  }
  return openings[userGoal.value.scene]
})

const feedback = ref({
  fluency: { score: 0, comment: '' },
  vocabulary: { score: 0, comment: '', suggestions: [] },
  grammar: { score: 0, comment: '', corrections: [] },
  overall: ''
})

const studyPlan = ref({
  totalMinutes: 0,
  dailyAvg: 0,
  focus: '',
  days: []
})

function startPractice() {
  step.value = 2
}

function submitResponse() {
  if (!userInput.value.trim()) return
  userResponse.value = userInput.value
  
  // 模拟 AI 回复
  setTimeout(() => {
    const replies = [
      "That's interesting! Tell me more about that. What else do you enjoy doing?",
      "I see! That's a great topic. How long have you been interested in that?",
      "Really? That sounds fascinating. What motivated you to get into that?",
      "Nice! I'd love to hear more details. Can you elaborate on that?"
    ]
    aiReply.value = replies[Math.floor(Math.random() * replies.length)]
  }, 500)
}

function resetPractice() {
  userInput.value = ''
  userResponse.value = ''
  aiReply.value = ''
}

function getFeedback() {
  // 模拟 AI 反馈分析
  const responses = userResponse.value
  
  // 简单规则模拟评分
  const wordCount = responses.split(' ').length
  const hasComplexWords = /\b(however|therefore|meanwhile|furthermore|nevertheless)\b/i.test(responses)
  
  feedback.value = {
    fluency: {
      score: Math.min(8 + Math.floor(wordCount / 10), 10),
      comment: wordCount > 15 
        ? '表达较为流畅，能够连贯地组织语言。建议继续保持练习，提升语速自然度。'
        : '表达基本清晰，可以尝试使用更多连接词让表达更流畅。'
    },
    vocabulary: {
      score: hasComplexWords ? 8 : 6,
      comment: hasComplexWords 
        ? '词汇使用较为丰富，能够运用一些高级词汇。'
        : '基础词汇掌握良好，建议尝试使用更多同义替换来丰富表达。',
      suggestions: hasComplexWords 
        ? ['additionally', 'consequently', 'in contrast']
        : ['however', 'therefore', 'meanwhile', 'additionally']
    },
    grammar: {
      score: 7,
      comment: '整体语法结构正确，有少量小错误但不影响理解。',
      corrections: [
        '注意时态一致性',
        '可数名词注意单复数',
        '介词搭配可以更加准确'
      ]
    },
    overall: wordCount > 20 
      ? '整体表现不错！建议继续扩展词汇量，并多练习复杂句型的使用。保持每日练习，口语能力会持续提升。'
      : '基础扎实，建议增加每次练习的时长和深度，尝试表达更复杂的想法。'
  }
  
  step.value = 3
}

function generatePlan() {
  // 生成7天学习计划
  const focusArea = feedback.value.vocabulary.score < 7 ? '词汇扩展' : 
                    feedback.value.grammar.score < 7 ? '语法强化' : '表达流畅度'
  
  studyPlan.value = {
    totalMinutes: 140,
    dailyAvg: 20,
    focus: focusArea,
    days: [
      {
        duration: 20,
        title: '基础热身 + 词汇积累',
        tasks: ['复习今日反馈中的建议词汇', '跟读练习 10 分钟', '场景对话模拟']
      },
      {
        duration: 15,
        title: '听力输入强化',
        tasks: ['听一段英语播客/新闻', '记录 3 个新表达', '影子跟读练习']
      },
      {
        duration: 25,
        title: '口语输出练习',
        tasks: ['自我介绍 2 分钟', '描述一张图片', 'AI 对话练习 10 分钟']
      },
      {
        duration: 20,
        title: `${focusArea}专项训练`,
        tasks: ['针对性练习题', '错题回顾', '相关场景模拟']
      },
      {
        duration: 20,
        title: '场景应用实战',
        tasks: [`${sceneName.value}场景对话`, '角色扮演练习', '录音自我评估']
      },
      {
        duration: 25,
        title: '综合练习日',
        tasks: ['自由话题讨论', '观点表达练习', 'AI 对话获取反馈']
      },
      {
        duration: 15,
        title: '复习巩固',
        tasks: ['本周新学词汇复习', '薄弱环节强化', '制定下周目标']
      }
    ]
  }
  
  step.value = 4
}

function resetAll() {
  step.value = 1
  userGoal.value = { level: 'intermediate', scene: 'daily', target: '' }
  userInput.value = ''
  userResponse.value = ''
  aiReply.value = ''
}

function exportPlan() {
  const planText = `
7天学习计划 - AI口语陪练
生成时间: ${new Date().toLocaleString()}

【学习目标】
当前水平: ${userGoal.value.level}
学习场景: ${sceneName.value}
${userGoal.value.target ? `具体目标: ${userGoal.value.target}` : ''}

【本周重点】${studyPlan.value.focus}
总时长: ${studyPlan.value.totalMinutes}分钟 | 日均: ${studyPlan.value.dailyAvg}分钟

${studyPlan.value.days.map((day, i) => `
Day ${i + 1} - ${day.title} (${day.duration}分钟)
${day.tasks.map(t => `- ${t}`).join('\n')}
`).join('\n')}

加油！坚持练习，口语能力一定会提升！
  `.trim()
  
  const blob = new Blob([planText], { type: 'text/plain' })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = '7天学习计划.txt'
  a.click()
  URL.revokeObjectURL(url)
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background: #f5f7fa;
  color: #333;
}

.app {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}

.header {
  text-align: center;
  padding: 40px 0;
}

.header h1 {
  font-size: 32px;
  color: #1a1a1a;
  margin-bottom: 8px;
}

.subtitle {
  color: #666;
  font-size: 16px;
}

.section {
  background: white;
  border-radius: 16px;
  padding: 32px;
  margin-bottom: 24px;
  box-shadow: 0 2px 12px rgba(0,0,0,0.08);
}

.section h2 {
  font-size: 24px;
  margin-bottom: 24px;
  color: #1a1a1a;
}

.goal-form {
  max-width: 400px;
}

.form-group {
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  margin-bottom: 8px;
  font-weight: 500;
  color: #555;
}

.input {
  width: 100%;
  padding: 12px 16px;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 15px;
  transition: border-color 0.2s;
}

.input:focus {
  outline: none;
  border-color: #4a90d9;
}

.btn-primary {
  background: #4a90d9;
  color: white;
  border: none;
  padding: 14px 32px;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-primary:hover {
  background: #3a7bc8;
}

.btn-secondary {
  background: #f0f0f0;
  color: #555;
  border: none;
  padding: 14px 32px;
  border-radius: 8px;
  font-size: 16px;
  cursor: pointer;
  margin-right: 12px;
}

.btn-secondary:hover {
  background: #e0e0e0;
}

/* Chat */
.practice-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.tag {
  background: #e8f4fd;
  color: #4a90d9;
  padding: 6px 14px;
  border-radius: 20px;
  font-size: 14px;
}

.chat-container {
  background: #f8f9fa;
  border-radius: 12px;
  padding: 20px;
  margin-bottom: 20px;
  min-height: 200px;
}

.message {
  display: flex;
  align-items: flex-start;
  margin-bottom: 16px;
}

.message:last-child {
  margin-bottom: 0;
}

.user-message {
  flex-direction: row-reverse;
}

.avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
  background: white;
  margin: 0 12px;
  flex-shrink: 0;
}

.bubble {
  background: white;
  padding: 14px 18px;
  border-radius: 18px;
  max-width: 70%;
  box-shadow: 0 1px 3px rgba(0,0,0,0.08);
}

.user-message .bubble {
  background: #4a90d9;
  color: white;
}

.input-area {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.text-input {
  width: 100%;
  padding: 14px 18px;
  border: 1px solid #ddd;
  border-radius: 12px;
  font-size: 15px;
  resize: vertical;
}

.text-input:focus {
  outline: none;
  border-color: #4a90d9;
}

.actions {
  display: flex;
  gap: 12px;
}

/* Feedback */
.feedback-cards {
  display: grid;
  gap: 16px;
  margin-bottom: 24px;
}

.feedback-card {
  background: #f8f9fa;
  border-radius: 12px;
  padding: 20px;
}

.feedback-card h3 {
  font-size: 16px;
  margin-bottom: 12px;
  color: #555;
}

.feedback-card.highlight {
  background: #e8f4fd;
}

.score {
  font-size: 32px;
  font-weight: bold;
  color: #4a90d9;
  margin-bottom: 8px;
}

.suggestions, .corrections {
  margin-top: 12px;
  padding-top: 12px;
  border-top: 1px solid #e0e0e0;
}

.word-tag {
  display: inline-block;
  background: white;
  padding: 4px 10px;
  border-radius: 4px;
  margin: 4px 4px 0 0;
  font-size: 13px;
  color: #4a90d9;
}

/* Plan */
.plan-desc {
  color: #666;
  margin-bottom: 20px;
}

.plan-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
  margin-bottom: 24px;
}

.stat-item {
  background: #f8f9fa;
  padding: 20px;
  border-radius: 12px;
  text-align: center;
}

.stat-value {
  display: block;
  font-size: 28px;
  font-weight: bold;
  color: #4a90d9;
}

.stat-label {
  font-size: 13px;
  color: #888;
}

.plan-days {
  display: grid;
  gap: 12px;
  margin-bottom: 24px;
}

.day-card {
  background: #f8f9fa;
  border-radius: 12px;
  padding: 16px 20px;
  border-left: 4px solid #4a90d9;
}

.day-header {
  display: flex;
  justify-content: space-between;
  margin-bottom: 8px;
}

.day-number {
  font-weight: 600;
  color: #4a90d9;
}

.day-duration {
  font-size: 13px;
  color: #888;
}

.day-card h4 {
  font-size: 15px;
  margin-bottom: 10px;
}

.day-tasks {
  list-style: none;
  padding-left: 0;
}

.day-tasks li {
  padding: 4px 0;
  color: #666;
  font-size: 14px;
}

.day-tasks li::before {
  content: "✓ ";
  color: #4a90d9;
}

.footer {
  text-align: center;
  padding: 40px 0;
  color: #999;
  font-size: 13px;
}
</style>
