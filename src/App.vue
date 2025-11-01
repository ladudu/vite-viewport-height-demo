<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import HelloWorld from './components/HelloWorld.vue'

// Method 1: window.innerHeight
const innerHeight = ref(0)

// Method 2: document.documentElement.clientHeight
const clientHeight = ref(0)

// Method 3: visualViewport API (handles mobile keyboard, zoom, etc.)
const visualViewportHeight = ref(0)

// Method 4: Using matchMedia with vh units
const vhHeight = ref(0)

// Method 5: getBoundingClientRect on viewport
const boundingHeight = ref(0)

// Method 6: screen.height (physical screen)
const screenHeight = ref(0)

// Method 7: screen.availHeight (screen minus OS taskbar)
const screenAvailHeight = ref(0)

// Additional screen measurements
const outerHeight = ref(0)
const taskbarHeight = ref(0)
const totalBrowserChromeHeight = ref(0)

// Additional info
const isFullscreen = ref(false)
const chromeUIHeight = ref(0)
const devicePixelRatio = ref(1)
const zoomLevel = ref(100)

// CSS pixels vs Device pixels
const cssPixelHeight = ref(0)
const devicePixelHeight = ref(0)

const updateViewportHeights = () => {
  // Method 1: Most common - includes scrollbar
  innerHeight.value = window.innerHeight

  // Method 2: Excludes scrollbar
  clientHeight.value = document.documentElement.clientHeight

  // Method 3: Visual Viewport (best for mobile)
  if (window.visualViewport) {
    visualViewportHeight.value = window.visualViewport.height
  }

  // Method 4: Calculate from vh units
  const vh = window.innerHeight * 0.01
  vhHeight.value = vh * 100

  // Method 5: Using getBoundingClientRect
  boundingHeight.value = document.documentElement.getBoundingClientRect().height

  // Method 6: Physical screen height
  screenHeight.value = window.screen.height

  // Method 7: Available screen height (minus OS taskbar)
  screenAvailHeight.value = window.screen.availHeight

  // Additional measurements
  outerHeight.value = window.outerHeight

  // Calculate taskbar height (理论上的估算)
  // screen.height - screen.availHeight = 系统任务栏高度
  taskbarHeight.value = window.screen.height - window.screen.availHeight

  // Total browser chrome (browser window frame + tabs + address bar)
  // screen.availHeight - window.outerHeight when maximized
  totalBrowserChromeHeight.value = Math.max(0, window.screen.availHeight - window.outerHeight)

  // Check fullscreen status
  isFullscreen.value = !!(
    document.fullscreenElement ||
    (document as any).webkitFullscreenElement ||
    (document as any).mozFullScreenElement
  )

  // Estimate Chrome UI height (address bar, tabs, etc.)
  // window.outerHeight - window.innerHeight gives browser UI (tabs, address bar)
  chromeUIHeight.value = window.outerHeight - window.innerHeight

  // Device pixel ratio (for retina displays and zoom)
  devicePixelRatio.value = window.devicePixelRatio

  // Calculate zoom level (100% = 1.0 on non-retina, varies on retina)
  // Note: This is approximate, as browser zoom affects devicePixelRatio
  zoomLevel.value = Math.round(window.devicePixelRatio * 100)

  // CSS pixels (what JavaScript reports)
  cssPixelHeight.value = window.innerHeight

  // Device pixels (actual physical pixels)
  devicePixelHeight.value = Math.round(window.innerHeight * window.devicePixelRatio)
}

onMounted(() => {
  updateViewportHeights()

  // Listen for resize events
  window.addEventListener('resize', updateViewportHeights)

  // Listen for visualViewport changes (mobile keyboards, zoom, etc.)
  if (window.visualViewport) {
    window.visualViewport.addEventListener('resize', updateViewportHeights)
    window.visualViewport.addEventListener('scroll', updateViewportHeights)
  }

  // Listen for fullscreen changes
  document.addEventListener('fullscreenchange', updateViewportHeights)
  document.addEventListener('webkitfullscreenchange', updateViewportHeights)
})

onUnmounted(() => {
  window.removeEventListener('resize', updateViewportHeights)
  if (window.visualViewport) {
    window.visualViewport.removeEventListener('resize', updateViewportHeights)
    window.visualViewport.removeEventListener('scroll', updateViewportHeights)
  }
  document.removeEventListener('fullscreenchange', updateViewportHeights)
  document.removeEventListener('webkitfullscreenchange', updateViewportHeights)
})
</script>

<template>
  <div class="container">
    <h1>Chrome Viewport Height Methods</h1>

    <div class="status-bar">
      <div class="status-item">
        <span class="label">Fullscreen:</span>
        <span :class="['value', isFullscreen ? 'yes' : 'no']">
          {{ isFullscreen ? 'Yes' : 'No' }}
        </span>
      </div>
      <div class="status-item">
        <span class="label">Device Pixel Ratio:</span>
        <span class="value highlight">{{ devicePixelRatio.toFixed(2) }}</span>
      </div>
      <div class="status-item">
        <span class="label">Zoom Level:</span>
        <span class="value highlight">{{ zoomLevel }}%</span>
      </div>
    </div>

    <div class="height-breakdown">
      <h3>高度分解图（从屏幕到视口）</h3>
      <div class="breakdown-items">
        <div class="breakdown-item">
          <span class="breakdown-label">screen.height (屏幕总高度)</span>
          <span class="breakdown-value">{{ screenHeight }}px</span>
        </div>
        <div class="breakdown-operator">−</div>
        <div class="breakdown-item highlight-taskbar">
          <span class="breakdown-label">系统任务栏</span>
          <span class="breakdown-value">{{ taskbarHeight }}px</span>
        </div>
        <div class="breakdown-operator">=</div>
        <div class="breakdown-item">
          <span class="breakdown-label">screen.availHeight (可用高度)</span>
          <span class="breakdown-value">{{ screenAvailHeight }}px</span>
        </div>
        <div class="breakdown-operator">−</div>
        <div class="breakdown-item highlight-chrome">
          <span class="breakdown-label">Chrome UI (标签+地址栏+边框)</span>
          <span class="breakdown-value">{{ chromeUIHeight }}px</span>
        </div>
        <div class="breakdown-operator">=</div>
        <div class="breakdown-item highlight-viewport">
          <span class="breakdown-label">window.innerHeight (视口)</span>
          <span class="breakdown-value">{{ innerHeight }}px</span>
        </div>
      </div>
      <div class="breakdown-note">
        注意：window.outerHeight = {{ outerHeight }}px (浏览器窗口外部高度)
      </div>
    </div>

    <div class="pixel-info">
      <div class="pixel-item">
        <h4>CSS Pixels (逻辑像素)</h4>
        <p class="pixel-value">{{ cssPixelHeight }}px</p>
        <p class="pixel-desc">JavaScript 报告的高度</p>
      </div>
      <div class="pixel-item">
        <h4>Device Pixels (物理像素)</h4>
        <p class="pixel-value">{{ devicePixelHeight }}px</p>
        <p class="pixel-desc">实际屏幕像素 = CSS像素 × DPR</p>
      </div>
    </div>

    <div class="methods">
      <div class="method primary">
        <h3>Method 1: window.innerHeight</h3>
        <p class="height">{{ innerHeight }}px</p>
        <p class="description">可视区域高度（不含Chrome UI）</p>
      </div>

      <div class="method primary">
        <h3>Method 2: document.documentElement.clientHeight</h3>
        <p class="height">{{ clientHeight }}px</p>
        <p class="description">可视区域高度（不含滚动条）</p>
      </div>

      <div class="method">
        <h3>Method 3: visualViewport.height</h3>
        <p class="height">{{ visualViewportHeight }}px</p>
        <p class="description">视觉视口（移动端键盘、缩放）</p>
      </div>

      <div class="method">
        <h3>Method 4: Calculated from vh units</h3>
        <p class="height">{{ vhHeight }}px</p>
        <p class="description">CSS vh 单位转换为像素</p>
      </div>

      <div class="method">
        <h3>Method 5: getBoundingClientRect()</h3>
        <p class="height">{{ boundingHeight }}px</p>
        <p class="description">文档元素边界框高度</p>
      </div>

      <div class="method screen">
        <h3>Method 6: screen.height</h3>
        <p class="height">{{ screenHeight }}px</p>
        <p class="description">物理屏幕总高度</p>
      </div>

      <div class="method screen">
        <h3>Method 7: screen.availHeight</h3>
        <p class="height">{{ screenAvailHeight }}px</p>
        <p class="description">可用屏幕高度（理论上不含系统任务栏）</p>
        <p class="note">实际任务栏高度: {{ taskbarHeight }}px</p>
      </div>
    </div>

    <div class="info">
      <p><strong>提示：</strong> 尝试以下操作查看高度变化：</p>
      <ul>
        <li>调整浏览器窗口大小</li>
        <li>按 F11 进入/退出全屏模式</li>
        <li><strong>按 Ctrl/Cmd +/- 缩放页面</strong> - 观察 DPR 和像素值变化</li>
        <li>在移动设备上测试（地址栏会自动隐藏）</li>
        <li>使用 Chrome DevTools 的设备模拟器</li>
      </ul>
      <div class="explain">
        <p><strong>像素说明：</strong></p>
        <p>• <strong>CSS Pixels</strong>: 浏览器报告的逻辑像素（用于布局）</p>
        <p>• <strong>Device Pixels</strong>: 实际物理像素（Retina 屏幕上 DPR = 2 或 3）</p>
        <p>• <strong>缩放影响</strong>: 浏览器缩放会改变 devicePixelRatio，进而影响像素计算</p>
      </div>
    </div>

    <HelloWorld msg="Vite + Vue" />
  </div>
</template>

<style scoped>
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
}

h1 {
  text-align: center;
  color: #42b883;
  margin-bottom: 1.5rem;
}

.status-bar {
  display: flex;
  gap: 1.5rem;
  justify-content: center;
  flex-wrap: wrap;
  background: #2a2a2a;
  padding: 1rem 1.5rem;
  border-radius: 8px;
  margin-bottom: 1rem;
  border: 2px solid #646cff;
}

.status-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.status-item .label {
  color: #888;
  font-size: 0.9rem;
}

.status-item .value {
  font-weight: bold;
  font-family: 'Courier New', monospace;
  font-size: 1.1rem;
}

.status-item .value.yes {
  color: #42b883;
}

.status-item .value.no {
  color: #888;
}

.status-item .value.highlight {
  color: #646cff;
  font-size: 1.3rem;
}

.methods {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.method {
  background: #1a1a1a;
  border: 2px solid #42b883;
  border-radius: 8px;
  padding: 1.5rem;
  transition: transform 0.2s;
}

.method.primary {
  border-color: #646cff;
  background: linear-gradient(135deg, #1a1a1a 0%, #1f1f2e 100%);
}

.method.screen {
  border-color: #f59e0b;
}

.method:hover {
  transform: translateY(-4px);
  box-shadow: 0 4px 12px rgba(66, 184, 131, 0.3);
}

.method.primary:hover {
  box-shadow: 0 4px 12px rgba(100, 108, 255, 0.4);
}

.method.screen:hover {
  box-shadow: 0 4px 12px rgba(245, 158, 11, 0.3);
}

.method h3 {
  color: #42b883;
  margin-top: 0;
  margin-bottom: 1rem;
  font-size: 1rem;
}

.method.primary h3 {
  color: #646cff;
}

.method.screen h3 {
  color: #f59e0b;
}

.height {
  font-size: 2rem;
  font-weight: bold;
  color: #fff;
  margin: 0.5rem 0;
  font-family: 'Courier New', monospace;
}

.description {
  color: #888;
  font-size: 0.875rem;
  margin: 0;
}

.info {
  background: #2a2a2a;
  border-left: 4px solid #42b883;
  padding: 1rem 1.5rem;
  border-radius: 4px;
  margin-bottom: 2rem;
}

.info p {
  margin: 0 0 0.5rem 0;
  color: #ccc;
}

.info ul {
  margin: 0.5rem 0 0 0;
  padding-left: 1.5rem;
  color: #aaa;
}

.info li {
  margin: 0.3rem 0;
}

.pixel-info {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.pixel-item {
  background: linear-gradient(135deg, #1f1f2e 0%, #2a2a3a 100%);
  border: 2px solid #646cff;
  border-radius: 8px;
  padding: 1.5rem;
  text-align: center;
}

.pixel-item h4 {
  color: #646cff;
  margin: 0 0 1rem 0;
  font-size: 1rem;
}

.pixel-value {
  font-size: 2.5rem;
  font-weight: bold;
  color: #fff;
  margin: 0.5rem 0;
  font-family: 'Courier New', monospace;
}

.pixel-desc {
  color: #888;
  font-size: 0.875rem;
  margin: 0;
}

.explain {
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid #444;
}

.explain p {
  margin: 0.3rem 0;
  font-size: 0.9rem;
}

.height-breakdown {
  background: #1f1f2e;
  border: 2px solid #42b883;
  border-radius: 8px;
  padding: 1.5rem;
  margin-bottom: 2rem;
}

.height-breakdown h3 {
  color: #42b883;
  margin: 0 0 1.5rem 0;
  text-align: center;
  font-size: 1.1rem;
}

.breakdown-items {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.breakdown-item {
  background: #2a2a3a;
  border: 2px solid #555;
  border-radius: 6px;
  padding: 0.75rem 1rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  min-width: 180px;
}

.breakdown-item.highlight-taskbar {
  border-color: #f59e0b;
  background: linear-gradient(135deg, #2a2a3a 0%, #3a2a1a 100%);
}

.breakdown-item.highlight-chrome {
  border-color: #646cff;
  background: linear-gradient(135deg, #2a2a3a 0%, #2a2a4a 100%);
}

.breakdown-item.highlight-viewport {
  border-color: #42b883;
  background: linear-gradient(135deg, #2a2a3a 0%, #1a3a2a 100%);
}

.breakdown-label {
  color: #aaa;
  font-size: 0.85rem;
  margin-bottom: 0.5rem;
  text-align: center;
}

.breakdown-value {
  color: #fff;
  font-size: 1.5rem;
  font-weight: bold;
  font-family: 'Courier New', monospace;
}

.breakdown-operator {
  color: #646cff;
  font-size: 1.5rem;
  font-weight: bold;
  padding: 0 0.5rem;
}

.breakdown-note {
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid #444;
  text-align: center;
  color: #888;
  font-size: 0.9rem;
}

.note {
  color: #f59e0b !important;
  font-size: 0.8rem !important;
  margin-top: 0.5rem !important;
  font-weight: bold;
}
</style>
