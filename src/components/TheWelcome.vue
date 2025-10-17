<script setup>
import { ref, onMounted } from 'vue'

const codeDisplay = ref(null)
const petalContainer = ref(null)
const vinylRecord = ref(null)
const bgMusic = ref(null)
const theEnvelope = ref(null)
const letterContent = ref(null)
const safeDoor = ref(null)
const safeSection = ref(null)
const mainHeader = ref(null)
const mainFooter = ref(null)
const envelopeSection = ref(null)

const enteredCode = ref('')
const isPlaying = ref(false)
const isEnvelopeOpen = ref(false)

const correctCodes = {
  '1910': {
    title: 'Chúc Mừng Sinh Nhật Mẹ',
    content: `
      <p class="text-base first-paragraph">
        <span class="drop-cap">M</span>ẹ yêu quý, hôm nay là ngày sinh nhật của mẹ, con muốn gửi đến mẹ những lời chúc mừng chân thành nhất. Con chúc mẹ luôn dồi dào sức khỏe, luôn vui vẻ và hạnh phúc. Luôn luôn xinh đẹp rạng rỡ mẹ nhé. 
      </p>
      <p class="text-base">
        Chúc mừng sinh nhật mẹ yêu ❤️
      </p>
      
      <p class="text-base dancing-script text-2xl text-right" style="color: #b084cc; line-height: 1.8;">
        Phạm Anh Dũng
      </p>
    `
  },
  '2906': {
    title: 'Chúc Mừng 20/10 Chị Chip',
    content: `...`
  },
  '0211': {
    title: 'Chúc Mừng 20/10 Diệu Châu',
    content: `...`
  }
}

function updateCodeDisplayText() {
  if (!codeDisplay.value) return
  let displayText = ''
  for (let i = 0; i < 4; i++) {
    if (i < enteredCode.value.length) displayText += enteredCode.value[i]
    else displayText += '_'
  }
  codeDisplay.value.textContent = displayText
}

function appendNumber(n) {
  if (enteredCode.value.length < 4) {
    enteredCode.value += String(n)
    updateCodeDisplayText()
  }
}

function clearCode() {
  enteredCode.value = ''
  updateCodeDisplayText()
  const err = document.getElementById('errorMessage')
  if (err) err.classList.add('hidden')
}

function submitCode() {
  const err = document.getElementById('errorMessage')
  if (correctCodes[enteredCode.value]) {
    if (err) err.classList.add('hidden')
    safeDoor.value.classList.add('safe-open')
    safeSection.value.classList.add('safe-section-hidden')
    mainHeader.value.classList.add('safe-section-hidden')
    mainFooter.value.classList.add('safe-section-hidden')

    setTimeout(() => {
      safeSection.value.classList.add('hidden')
      mainHeader.value.classList.add('hidden')
      mainFooter.value.classList.add('hidden')

      envelopeSection.value.classList.remove('hidden')
      envelopeSection.value.classList.add('block', 'show-large-envelope')

      const cardData = correctCodes[enteredCode.value]
      if (letterContent.value) {
        letterContent.value.innerHTML = `\n          <h3 class="text-center text-4xl dancing-script" style="color: #b084cc; text-shadow: 0 2px 4px rgba(176, 132, 204, 0.2);">${cardData.title}</h3>\n          ${cardData.content}\n        `
      }
    }, 1000)

    createConfetti()
  } else {
    if (err) err.classList.remove('hidden')
    if (codeDisplay.value) codeDisplay.value.classList.add('animate-pulse')
    setTimeout(() => codeDisplay.value && codeDisplay.value.classList.remove('animate-pulse'), 500)
  }
}

function toggleEnvelope() {
  if (!isEnvelopeOpen.value && theEnvelope.value) {
    theEnvelope.value.classList.add('envelope-open-state')
    isEnvelopeOpen.value = true
    theEnvelope.value.style.cursor = 'default'
  }
}

function createPetals() {
  const container = petalContainer.value
  if (!container) return
  const petalCount = 30
  for (let i = 0; i < petalCount; i++) {
    const petal = document.createElement('div')
    petal.className = 'petal'
    petal.style.left = Math.random() * 100 + '%'
    const size = Math.random() * 10 + 10
    petal.style.width = size + 'px'
    petal.style.height = size + 'px'
    const duration = Math.random() * 15 + 15
    petal.style.animationDuration = duration + 's'
    petal.style.animationDelay = Math.random() * 10 + 's'
    petal.style.opacity = Math.random() * 0.4 + 0.4
    container.appendChild(petal)
  }
}

function createConfetti() {
  const container = document.querySelector('.safe-container')
  if (!container) return
  const colors = ['#FF69B4', '#FFB6C1', '#FF1493', '#DB7093', '#C71585', '#F08080']
  for (let i = 0; i < 50; i++) {
    const confetti = document.createElement('div')
    confetti.className = 'confetti'
    confetti.style.position = 'absolute'
    confetti.style.left = (50 + (Math.random() - 0.5) * 40) + '%'
    confetti.style.top = (50 + (Math.random() - 0.5) * 40) + '%'
    confetti.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)]
    confetti.style.width = Math.random() * 10 + 5 + 'px'
    confetti.style.height = Math.random() * 10 + 5 + 'px'
    confetti.style.borderRadius = Math.random() > 0.5 ? '50%' : '0'
    confetti.style.transform = `rotate(${Math.random() * 360}deg)`
    confetti.style.animation = `confetti-fall-${i % 5} 3s forwards`
    confetti.style.animationDelay = `${Math.random() * 0.5}s`

    const styleSheet = document.styleSheets[0]
    let ruleExists = false
    for (let j = 0; j < styleSheet.cssRules.length; j++) {
      if (styleSheet.cssRules[j].name === `confetti-fall-${i % 5}`) {
        ruleExists = true
        break
      }
    }

    if (!ruleExists) {
      const randomEndTranslateY = 150 + Math.random() * 100
      const randomEndRotate = 720 + Math.random() * 720
      styleSheet.insertRule(`\n          @keyframes confetti-fall-${i % 5} {\n              0% { transform: translateY(0) rotate(0deg) scale(1); opacity: 1; }\n              100% { transform: translateY(${randomEndTranslateY}px) rotate(${randomEndRotate}deg) scale(0.5); opacity: 0; }\n          }\n        `, styleSheet.cssRules.length)
    }
    container.appendChild(confetti)
  }
}

onMounted(() => {
  createPetals()
  updateCodeDisplayText()

  if (bgMusic.value) {
    bgMusic.value.addEventListener('play', () => {
      isPlaying.value = true
      if (vinylRecord.value) vinylRecord.value.classList.add('playing')
    })
    bgMusic.value.addEventListener('pause', () => {
      isPlaying.value = false
      if (vinylRecord.value) vinylRecord.value.classList.remove('playing')
    })

    setTimeout(() => {
      const playPromise = bgMusic.value.play()
      if (playPromise !== undefined) {
        playPromise.then(() => {}).catch(() => { console.log('Autoplay bị chặn') })
      }
    }, 2000)
  }
})
</script>

<template>
  <div class="bg-light-pink-gradient min-h-screen flex flex-col items-center justify-center p-4">
    <div class="petal-container" ref="petalContainer"></div>

    <div class="container max-w-md mx-auto relative flex flex-col items-center justify-center min-h-screen" style="z-index: 10; position: relative;">
      <header id="mainHeader" class="text-center mb-8" ref="mainHeader">
        <h1 class="text-3xl md:text-4xl font-bold text-pink-700 dancing-script">Thiệp Chúc Mừng</h1>
        <p class="text-pink-600 mt-2">Nhập mã số bí mật để mở thiệp</p>
      </header>

      <div id="safeSection" class="bg-white rounded-3xl p-8 shadow-2xl mb-8 relative overflow-hidden transition-all duration-1000 ease-in-out" style="max-width: 420px; width: 100%;" ref="safeSection">
        <div class="safe-container mx-auto relative">
          <div class="flex items-center justify-center mb-6">
            <div class="safe-door bg-gradient-to-br from-gray-100 to-gray-50 rounded-2xl w-full h-64 px-8 py-10 relative border-4 border-gray-200 flex items-center justify-center shadow-inner" ref="safeDoor">
              <div class="text-center w-full">
                <div class="text-gray-600 text-base mb-4 font-medium">Nhập mã số</div>
                <div id="codeDisplay" class="code-display text-4xl font-mono text-gray-700 bg-white px-8 py-4 rounded-xl mb-4 mx-auto inline-block border-2 border-gray-300 shadow-sm" ref="codeDisplay">____</div>
                <div class="text-gray-400 text-sm mt-3">Nhập ngày sinh của bạn...</div>
              </div>
            </div>
          </div>

          <div class="bg-gradient-to-br from-pink-300 to-pink-400 rounded-3xl p-6 shadow-lg">
            <div class="grid grid-cols-3 gap-4 mb-4">
              <button v-for="n in [1,2,3,4,5,6,7,8,9]" :key="n" @click.prevent="appendNumber(n)" class="number-btn bg-white hover:bg-pink-50 text-pink-500 font-bold rounded-2xl py-5 transition-all duration-200 shadow-md hover:shadow-lg hover:scale-105 text-xl" :data-number="n">{{ n }}</button>
            </div>
            <div class="grid grid-cols-3 gap-4">
              <button id="clearBtn" @click.prevent="clearCode" class="bg-white hover:bg-pink-50 text-pink-500 font-bold rounded-2xl py-5 transition-all duration-200 shadow-md hover:shadow-lg hover:scale-105 text-base">Xóa</button>
              <button @click.prevent="appendNumber(0)" class="number-btn bg-white hover:bg-pink-50 text-pink-500 font-bold rounded-2xl py-5 transition-all duration-200 shadow-md hover:shadow-lg hover:scale-105 text-xl" data-number="0">0</button>
              <button id="enterBtn" @click.prevent="submitCode" class="bg-white hover:bg-pink-50 text-pink-500 font-bold rounded-2xl py-5 transition-all duration-200 shadow-md hover:shadow-lg hover:scale-1OS text-base">Mở</button>
            </div>
          </div>

          <p id="errorMessage" class="text-pink-500 mt-5 text-center text-sm hidden font-medium">
            <i class="fas fa-exclamation-circle mr-1"></i> Mã số không đúng. Vui lòng thử lại!
          </p>
        </div>
      </div>

      <div id="envelopeSection" class="hidden flex flex-col items-center justify-center" ref="envelopeSection">
        <div class="envelope-container mx-auto">
          <div id="theEnvelope" class="envelope" ref="theEnvelope" @click="toggleEnvelope">
            <div class="envelope-flap"></div>
            <div class="envelope-front-design">
              <div class="text-center">
                <i class="fas fa-heart text-3xl mb-2"></i>
                <p class="dancing-script text-2xl">Nhấp để mở</p>
              </div>
            </div>
            <div class="letter">
              <div class="letter-content handwriting" ref="letterContent">
                <h3 class="text-center text-4xl dancing-script" style="color: #b084cc; text-shadow: 0 2px 4px rgba(176, 132, 204, 0.2);">Chúc Mừng 20/10</h3>
              </div>
            </div>
          </div>
        </div>
      </div>

      <footer id="mainFooter" class="text-center mt-8 text-pink-700 text-sm" ref="mainFooter">
        <p>Thiệp Gửi Từ: Phạm Anh Dũng</p>
      </footer>
    </div>

    <div id="vinyl-record" ref="vinylRecord">
      <i class="fas fa-compact-disc"></i>
    </div>

    <audio id="bg-music" ref="bgMusic" loop>
      <source src="https://dichthuat.x10.mx/music/nhac2.mp3" type="audio/mpeg">
      Trình duyệt của bạn không hỗ trợ phát nhạc.
    </audio>
  </div>
</template>

<style>
/* --- Toàn bộ CSS của bạn giữ nguyên --- */
@import url('https://fonts.googleapis.com/css2?family=Dancing+Script:wght@400;500;600;700&family=Kalam:wght@300;400;700&display=swap');
        
body {
    font-family: sans-serif;
    /* ĐÃ XÓA DÒNG "overflow: hidden;" TẠI ĐÂY */
}

.petal-container {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    z-index: 1;
}

.petal {
    position: absolute;
    width: 15px;
    height: 15px;
    background: radial-gradient(ellipse at center, #ffb3d9 0%, #ff87c3 50%, #ff69b4 100%);
    border-radius: 50% 0 50% 0;
    opacity: 0.7;
    animation: fall linear infinite;
    transform-origin: center;
}

@keyframes fall {
    0% {
        transform: translateY(-100px) rotateZ(0deg) rotateY(0deg);
    }
    100% {
        transform: translateY(100vh) rotateZ(720deg) rotateY(360deg);
    }
}

@keyframes sway {
    0%, 100% {
        transform: translateX(0);
    }
    50% {
        transform: translateX(30px);
    }
}

.dancing-script {
    font-family: 'Dancing Script', cursive;
}
        
.handwriting {
    font-family: 'Kalam', cursive;
}
        
.safe-door {
    transition: transform 0.8s ease-in-out;
}
        
.safe-open {
    transform: translateX(-100%);
}

.safe-section-hidden {
    opacity: 0;
    transform: translateY(-50px);
    transition: opacity 1s ease-out, transform 1s ease-out;
    pointer-events: none;
    position: absolute;
    z-index: -1;
}
        
.envelope-container {
    position: relative;
    width: 250px;
    height: 170px;
    margin-bottom: 2rem;
}

.envelope {
    position: relative;
    width: 100%;
    height: 100%;
    background: linear-gradient(to bottom right, #f0f0f0, #ffffff);
    border-radius: 8px;
    box-shadow: 0 5px 20px rgba(0,0,0,0.15);
    overflow: hidden;
    cursor: pointer;
    transition: all 0.3s ease-in-out;
}

.envelope:hover:not(.envelope-open-state) {
    transform: scale(1.02);
    box-shadow: 0 5px 25px rgba(255, 105, 180, 0.4);
}

.envelope-front-design {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    color: #d0d0d0;
    z-index: 1;
    transition: opacity 0.3s;
}
        
.envelope-open-state .envelope-front-design {
    opacity: 0;
}

.envelope-flap {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 50%;
    background: linear-gradient(to bottom, #d0d0d0, #e0e0d0);
    border-radius: 8px 8px 0 0;
    transform-origin: top;
    transition: transform 0.8s cubic-bezier(0.68, -0.55, 0.27, 1.55);
    z-index: 2;
    box-shadow: 0 3px 10px rgba(0,0,0,0.1);
}

.envelope-open-state .envelope-flap {
    transform: rotateX(180deg);
    z-index: 0;
}

.letter {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: linear-gradient(135deg, #f5f0e8 0%, #faf7f0 50%, #f0ebe0 100%);
    border-radius: 6px;
    box-shadow: 0 2px 5px rgba(0,0,0,0.05);
    transform: translateY(100%);
    transition: transform 0.8s ease-out 0.3s;
    z-index: 0; 
    overflow-y: scroll; /* <-- Thuộc tính này cho phép cuộn */
    overflow-x: hidden;
    color: #6b5d7a;
}
        
.letter::-webkit-scrollbar {
    width: 8px;
}
        
.letter::-webkit-scrollbar-track {
    background: rgba(212, 207, 196, 0.3);
    border-radius: 4px;
}
        
.letter::-webkit-scrollbar-thumb {
    background: rgba(176, 132, 204, 0.5);
    border-radius: 4px;
}
        
.letter::-webkit-scrollbar-thumb:hover {
    background: rgba(176, 132, 204, 0.7);
}
        
.letter::after {
    content: '';
    position: absolute;
    top: 0;
    right: 0;
    width: 12px;
    height: 100%;
    background: linear-gradient(90deg, transparent 0%, #d4cfc4 20%, #c9c4b8 50%, #d4cfc4 80%, transparent 100%);
    box-shadow: inset -2px 0 3px rgba(0,0,0,0.1);
    pointer-events: none;
}
        
.letter-content {
    background-image: repeating-linear-gradient(
        transparent,
        transparent 31px,
        #d4b5d4 31px,
        #d4b5d4 32px
    );
    background-position: 0 0;
    padding: 2rem 2.5rem 2rem 2rem;
    min-height: 100%;
}
        
.letter-content h3 {
    background: linear-gradient(135deg, #f5f0e8 0%, #faf7f0 50%, #f0ebe0 100%);
    padding: 1rem 0;
    margin: 0 0 1.5rem 0;
}
        
.letter-content p {
    line-height: 32px;
    margin-bottom: 32px;
    text-indent: 0;
}
        
.letter-content p.first-paragraph {
    text-indent: 0;
}
        
.letter-content p .drop-cap {
    color: #b084cc;
    font-size: 2.8em;
    line-height: 1;
    font-weight: 700;
    float: left;
    margin-right: 8px;
    margin-top: -2px;
}
        
.envelope-open-state .letter {
    transform: translateY(0);
}
        
.code-display {
    letter-spacing: 0.3em;
}

.bg-light-pink-gradient {
    background: linear-gradient(to bottom right, #fbcfe8, #fbcfe8);
}

#envelopeSection.show-large-envelope .envelope-container {
    width: 90vw;
    max-width: 550px;
    height: 120vw;
    max-height: 750px;
    transition: all 1s ease-out;
}

#envelopeSection.show-large-envelope .letter {
    font-size: 1rem;
}
        
#envelopeSection.show-large-envelope .letter-content {
    padding: 2.5rem 3rem 2.5rem 2rem;
}
        
#envelopeSection.show-large-envelope .letter::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: 
        radial-gradient(circle at 20% 30%, rgba(139, 69, 19, 0.02) 0%, transparent 50%),
        radial-gradient(circle at 80% 70%, rgba(139, 69, 19, 0.015) 0%, transparent 50%);
    pointer-events: none;
}

/* --- CSS CHO ĐĨA THAN (giữ nguyên) --- */
#vinyl-record {
    position: fixed;
    bottom: 25px;
    left: 25px;
    z-index: 100;
    cursor: pointer;
}

#vinyl-record i {
    font-size: 3.5rem; /* 56px */
    color: #4a4a4a;
    text-shadow: 0 2px 5px rgba(0,0,0,0.2);
    transition: transform 0.3s ease, color 0.3s ease;
}

#vinyl-record:hover i {
    transform: scale(1.1);
    color: #2a2a2a;
}

#vinyl-record.playing i {
    animation: spin 2.5s linear infinite;
}

@keyframes spin {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
}

/* small helper for confetti */
.confetti { z-index: 50; }
</style>
