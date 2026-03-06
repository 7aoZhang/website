<script setup>
import { onMounted, ref } from 'vue'

const isLoading = ref(true)

const stickers = ['SQUID MODE', 'INK UP', 'BATTLE READY']

const skills = [
  { name: '产品设计', value: 88, color: '#18f0ff' },
  { name: '前端开发', value: 93, color: '#ff4d00' },
  { name: '数据分析', value: 80, color: '#d657ff' },
  { name: '视觉表达', value: 90, color: '#63ff2f' }
]

const tags = ['Vue', 'TypeScript', 'Motion', '数据洞察', '游戏化交互', '叙事设计']

const projects = [
  {
    name: 'Neon Turf Lab',
    intro: '用涂鸦地图风格做的实验性作品库，支持主题切换和动态滤镜。',
    link: 'https://github.com/',
    gradient: 'linear-gradient(120deg, #63ff2f 0%, #18f0ff 45%, #2f34ff 100%)'
  },
  {
    name: 'Ink Mission Board',
    intro: '将个人目标拆成“任务局”，通过关卡机制追踪完成进度。',
    link: 'https://github.com/',
    gradient: 'linear-gradient(120deg, #ff4d00 0%, #ff2db9 45%, #d657ff 100%)'
  },
  {
    name: 'Street Pulse Dashboard',
    intro: '面向创作者的数据看板，强化可视化节奏和实时反馈体验。',
    link: 'https://github.com/',
    gradient: 'linear-gradient(120deg, #ffe600 0%, #ff4d00 35%, #2f34ff 100%)'
  }
]

const contacts = [
  { name: 'GitHub', value: '@7aoZhang', href: 'https://github.com/7aoZhang' },
  { name: 'Email', value: 'taocheung77@gmail.com', href: 'mailto:taocheung77@gmail.com' },
  { name: 'Social', value: '@inkwave.dev', href: 'https://x.com/' }
]

onMounted(() => {
  setTimeout(() => {
    isLoading.value = false
  }, 1200)
})
</script>

<template>
  <transition name="splash-fade">
    <div v-if="isLoading" class="splash-loader">
      <div class="loader-ink"></div>
      <p>INKING THE PAGE...</p>
    </div>
  </transition>

  <main class="page">
    <section class="hero">
      <div class="hero-grid">
        <article class="hero-main ink-panel">
          <p class="ui-label">PLAYER CARD</p>
          <h1>
            7AO ZHANG
            <span>NEON FRONTEND CREATOR</span>
          </h1>
          <p class="hero-desc">
            我把产品逻辑、前端技术与街头视觉揉在一起，
            做出像游戏战场一样有节奏、有冲击、有反馈的数字体验。
          </p>
          <div class="hero-actions">
            <a href="#projects" class="action main">查看任务卡</a>
            <a href="#contact" class="action sub">联机联系</a>
          </div>
          <div class="sticker-row">
            <span v-for="sticker in stickers" :key="sticker">{{ sticker }}</span>
          </div>
        </article>

        <article class="avatar-card ink-panel">
          <div class="avatar-ring">
            <div class="avatar-core">MY AVATAR</div>
          </div>
          <p class="avatar-title">CREATIVE STRIKER</p>
          <p class="avatar-sub">前端开发 · 视觉设计 · 体验策划</p>
        </article>
      </div>
    </section>

    <section class="about section-shell">
      <article class="tilt-card left">
        <h2>关于我</h2>
        <p>
          我习惯把每个页面当作“可游玩的界面”，
          通过不规则布局、强烈色彩和互动反馈，让信息传达更有记忆点。
        </p>
        <p>
          从品牌站到数据看板，我关注的不只是美观，
          更是“用户在每一秒里感受到的情绪变化”。
        </p>
      </article>
      <article class="tilt-card right">
        <h3>我的标签</h3>
        <div class="tag-wall">
          <span v-for="tag in tags" :key="tag">{{ tag }}</span>
        </div>
      </article>
    </section>

    <section id="projects" class="projects section-shell">
      <header class="section-title">
        <p>MISSION BOARD</p>
        <h2>项目展示</h2>
      </header>
      <div class="project-grid">
        <article v-for="item in projects" :key="item.name" class="project-card">
          <div class="project-shot" :style="{ background: item.gradient }">
            <span>PROJECT SCREEN</span>
          </div>
          <h3>{{ item.name }}</h3>
          <p>{{ item.intro }}</p>
          <a :href="item.link" target="_blank" rel="noreferrer">进入项目</a>
        </article>
      </div>
    </section>

    <section class="skills section-shell">
      <header class="section-title">
        <p>SKILL PANEL</p>
        <h2>技能状态</h2>
      </header>
      <div class="skill-panel">
        <article v-for="item in skills" :key="item.name" class="skill-row">
          <div class="skill-text">
            <h3>{{ item.name }}</h3>
            <p>{{ item.value }}%</p>
          </div>
          <div class="meter">
            <span :style="{ width: `${item.value}%`, background: item.color }"></span>
          </div>
        </article>
      </div>
    </section>

    <section id="contact" class="contact section-shell">
      <header class="section-title">
        <p>DROP A SIGNAL</p>
        <h2>联系我</h2>
      </header>
      <div class="contact-grid">
        <a v-for="item in contacts" :key="item.name" :href="item.href" target="_blank" rel="noreferrer">
          <strong>{{ item.name }}</strong>
          <span>{{ item.value }}</span>
        </a>
      </div>
    </section>
  </main>
</template>

<style scoped>
.page {
  width: min(1120px, 100%);
  margin: 0 auto;
  padding: 2rem 1.1rem 4rem;
  color: #fff;
  position: relative;
}

.page::before {
  content: '';
  position: fixed;
  inset: 0;
  pointer-events: none;
  background:
    radial-gradient(circle at 15% 20%, rgba(99, 255, 47, 0.2) 0 8%, transparent 8.5%),
    radial-gradient(circle at 83% 16%, rgba(255, 45, 185, 0.22) 0 10%, transparent 10.5%),
    radial-gradient(circle at 76% 70%, rgba(24, 240, 255, 0.18) 0 11%, transparent 11.5%),
    radial-gradient(circle at 30% 85%, rgba(255, 77, 0, 0.18) 0 9%, transparent 9.5%);
  z-index: -1;
}

.splash-loader {
  position: fixed;
  inset: 0;
  z-index: 20;
  display: grid;
  place-items: center;
  background: #090909;
}

.splash-loader p {
  font-size: 1.1rem;
  font-weight: 900;
  letter-spacing: 0.12em;
  margin: 0;
}

.loader-ink {
  width: 220px;
  aspect-ratio: 1;
  border-radius: 43% 57% 64% 36% / 35% 35% 65% 65%;
  background: radial-gradient(circle, #63ff2f 0, #18f0ff 40%, #ff2db9 80%);
  margin-bottom: 1rem;
  animation: ink-expand 1.2s infinite;
}

.hero-grid {
  display: grid;
  gap: 1rem;
  grid-template-columns: 1.2fr 0.8fr;
}

.ink-panel {
  border: 4px solid #101010;
  border-radius: 34px;
  box-shadow: 8px 8px 0 #000;
  position: relative;
  overflow: hidden;
}

.hero-main {
  background: linear-gradient(135deg, #63ff2f 0%, #18f0ff 35%, #2f34ff 100%);
  padding: 2rem;
  color: #101010;
  transform: rotate(-1deg);
}

.ui-label {
  margin: 0 0 0.75rem;
  display: inline-block;
  background: #101010;
  color: #fff;
  padding: 0.4rem 0.65rem;
  font-weight: 800;
  transform: rotate(-3deg);
}

h1 {
  margin: 0;
  font-size: clamp(2.25rem, 7vw, 4.5rem);
  line-height: 0.95;
  letter-spacing: 0.02em;
  font-weight: 900;
  text-shadow: 3px 3px 0 rgba(255, 255, 255, 0.5);
}

h1 span {
  display: block;
  font-size: clamp(0.82rem, 2.2vw, 1rem);
  margin-top: 0.7rem;
  letter-spacing: 0.24em;
}

.hero-desc {
  max-width: 560px;
  font-size: 1.05rem;
  font-weight: 700;
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.7rem;
  margin-top: 1.1rem;
}

.action {
  border: 3px solid #111;
  text-decoration: none;
  font-weight: 900;
  padding: 0.65rem 1.1rem;
  transition: transform 0.22s ease, background 0.22s ease;
}

.action.main {
  background: #101010;
  color: #fff;
}

.action.sub {
  background: #ff2db9;
  color: #101010;
}

.action:hover {
  transform: translateY(-5px) scale(1.03);
  background: #ffe600;
}

.sticker-row {
  margin-top: 1.3rem;
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
}

.sticker-row span {
  background: #fff;
  border: 3px solid #101010;
  color: #101010;
  padding: 0.3rem 0.65rem;
  font-size: 0.8rem;
  font-weight: 900;
  transform: rotate(var(--rot));
}

.sticker-row span:nth-child(1) {
  --rot: -6deg;
}

.sticker-row span:nth-child(2) {
  --rot: 5deg;
}

.sticker-row span:nth-child(3) {
  --rot: -2deg;
}

.avatar-card {
  background: linear-gradient(150deg, #ff4d00 0%, #ff2db9 42%, #d657ff 100%);
  padding: 1.5rem 1.3rem;
  display: grid;
  place-items: center;
  transform: rotate(2deg);
}

.avatar-ring {
  width: min(250px, 85%);
  aspect-ratio: 1;
  border-radius: 48% 52% 56% 44% / 43% 37% 63% 57%;
  background: #101010;
  padding: 0.9rem;
  animation: bob 2.8s ease-in-out infinite;
}

.avatar-core {
  width: 100%;
  height: 100%;
  border-radius: inherit;
  display: grid;
  place-items: center;
  font-weight: 900;
  letter-spacing: 0.07em;
  background: radial-gradient(circle at 35% 30%, #ffe600, #63ff2f 45%, #18f0ff);
  color: #101010;
}

.avatar-title {
  margin: 0.9rem 0 0.3rem;
  font-weight: 900;
  font-size: 1.2rem;
}

.avatar-sub {
  margin: 0;
  font-weight: 700;
  text-align: center;
}

.section-shell {
  margin-top: 1.25rem;
  position: relative;
}

.about {
  display: grid;
  grid-template-columns: 1.1fr 0.9fr;
  gap: 1rem;
}

.tilt-card {
  border: 3px solid #111;
  border-radius: 26px;
  padding: 1.5rem;
  box-shadow: 7px 7px 0 #000;
}

.tilt-card.left {
  background: linear-gradient(135deg, #111 0%, #272727 100%);
  transform: rotate(-1.2deg);
}

.tilt-card.right {
  background: linear-gradient(135deg, #ffe600 0%, #ff8c00 100%);
  color: #111;
  transform: rotate(1.5deg);
}

.tilt-card h2,
.tilt-card h3 {
  margin: 0 0 0.7rem;
  font-size: clamp(1.5rem, 4vw, 2.2rem);
}

.tag-wall {
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
}

.tag-wall span {
  border: 2px solid #111;
  background: #fff;
  font-weight: 900;
  padding: 0.35rem 0.7rem;
  transform: rotate(var(--t));
}

.tag-wall span:nth-child(odd) {
  --t: -3deg;
}

.tag-wall span:nth-child(even) {
  --t: 2deg;
}

.section-title p {
  margin: 0;
  color: #ffe600;
  font-weight: 800;
  letter-spacing: 0.1em;
}

.section-title h2 {
  margin: 0.2rem 0 1rem;
  font-size: clamp(1.8rem, 5vw, 3rem);
  letter-spacing: 0.02em;
}

.project-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 0.9rem;
}

.project-card {
  border: 3px solid #111;
  border-radius: 24px;
  background: #fff;
  color: #111;
  padding: 0.85rem;
  transform: rotate(var(--r));
  transition: transform 0.25s ease, box-shadow 0.25s ease;
  box-shadow: 6px 6px 0 #000;
}

.project-card:nth-child(1) {
  --r: -1.8deg;
}

.project-card:nth-child(2) {
  --r: 1.4deg;
}

.project-card:nth-child(3) {
  --r: -1deg;
}

.project-card:hover {
  transform: translateY(-8px) rotate(0);
  box-shadow: 10px 10px 0 #000;
}

.project-shot {
  height: 150px;
  border-radius: 16px;
  border: 3px solid #111;
  display: grid;
  place-items: center;
  font-weight: 900;
  letter-spacing: 0.08em;
  color: #111;
}

.project-card h3 {
  margin: 0.75rem 0 0.45rem;
  font-size: 1.3rem;
}

.project-card p {
  margin: 0 0 0.8rem;
  font-weight: 600;
}

.project-card a {
  text-decoration: none;
  color: #fff;
  font-weight: 800;
  background: #111;
  padding: 0.45rem 0.7rem;
  border-radius: 12px;
  display: inline-block;
}

.skill-panel {
  border: 3px solid #111;
  border-radius: 26px;
  padding: 1.15rem;
  background: linear-gradient(135deg, #181818 0%, #232323 100%);
}

.skill-row + .skill-row {
  margin-top: 0.8rem;
}

.skill-text {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.4rem;
}

.skill-text h3,
.skill-text p {
  margin: 0;
  font-size: 1rem;
  font-weight: 800;
}

.meter {
  height: 18px;
  border: 2px solid #fff;
  border-radius: 999px;
  overflow: hidden;
}

.meter span {
  display: block;
  height: 100%;
  border-radius: inherit;
  animation: fill-in 1.4s ease;
}

.contact-grid {
  display: grid;
  gap: 0.8rem;
  grid-template-columns: repeat(3, minmax(0, 1fr));
}

.contact-grid a {
  text-decoration: none;
  border: 3px solid #111;
  border-radius: 20px;
  padding: 0.9rem;
  color: #101010;
  background: linear-gradient(125deg, #63ff2f 0%, #18f0ff 45%, #ffe600 100%);
  box-shadow: 6px 6px 0 #000;
  transition: transform 0.25s ease;
}

.contact-grid a:nth-child(2) {
  background: linear-gradient(125deg, #ff4d00 0%, #ff2db9 55%, #d657ff 100%);
}

.contact-grid a:nth-child(3) {
  background: linear-gradient(125deg, #ffe600 0%, #ff8c00 35%, #ff2db9 100%);
}

.contact-grid a:hover {
  transform: translateY(-6px) scale(1.01);
}

.contact-grid strong {
  display: block;
  font-size: 1.1rem;
  margin-bottom: 0.2rem;
}

.contact-grid span {
  font-weight: 700;
}

.splash-fade-enter-active,
.splash-fade-leave-active {
  transition: opacity 0.45s ease;
}

.splash-fade-enter-from,
.splash-fade-leave-to {
  opacity: 0;
}

@keyframes bob {
  0%,
  100% {
    transform: translateY(0) rotate(0deg);
  }
  50% {
    transform: translateY(-10px) rotate(3deg);
  }
}

@keyframes ink-expand {
  0% {
    transform: scale(0.72);
    opacity: 0.35;
  }
  70% {
    transform: scale(1.12);
    opacity: 1;
  }
  100% {
    transform: scale(0.88);
    opacity: 0.65;
  }
}

@keyframes fill-in {
  from {
    width: 0;
  }
}

@media (max-width: 980px) {
  .hero-grid,
  .about,
  .project-grid,
  .contact-grid {
    grid-template-columns: 1fr;
  }

  .hero-main,
  .avatar-card,
  .tilt-card {
    transform: rotate(0deg);
  }

  .project-card {
    transform: rotate(0deg);
  }
}

@media (max-width: 640px) {
  .page {
    padding: 1rem 0.85rem 2.4rem;
  }

  .hero-main,
  .avatar-card,
  .tilt-card,
  .skill-panel {
    border-radius: 20px;
  }

  .hero-main {
    padding: 1.35rem;
  }

  .avatar-card {
    padding: 1.15rem;
  }
}
</style>
