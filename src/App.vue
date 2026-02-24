<script setup>
import { ref, reactive, onMounted, watchEffect, nextTick } from 'vue'

const STORAGE_KEY = 'countdown_config'

const config = reactive({
  target: { min: 101, max: 999 },
  blocks: Array.from({ length: 6 }, () => ({
    mode: 'range',
    value: 1,
    min: 1,
    max: 10
  })),
  pageCount: 1
})

const generatedPages = ref([])
const isPreview = ref(false)

// Load from LocalStorage
onMounted(() => {
  const saved = localStorage.getItem(STORAGE_KEY)
  if (saved) {
    try {
      const parsed = JSON.parse(saved)
      Object.assign(config.target, parsed.target)
      Object.assign(config.pageCount, parsed.pageCount)
      parsed.blocks.forEach((block, i) => {
        if (config.blocks[i]) Object.assign(config.blocks[i], block)
      })
      config.pageCount = parsed.pageCount || 1
    } catch (e) {
      console.error('Failed to load config', e)
    }
  }
})

// Save to LocalStorage
watchEffect(() => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify({
    target: config.target,
    blocks: config.blocks,
    pageCount: config.pageCount
  }))
})

function getRandomInt(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min
}

function generate() {
  const pages = []
  
  for (let p = 0; p < config.pageCount; p++) {
    const targetValue = getRandomInt(config.target.min, config.target.max)
    const pageNumbers = []
    
    // To avoid duplicates within a page
    const used = new Set()
    
    config.blocks.forEach(block => {
      let val
      let attempts = 0
      do {
        if (block.mode === 'fixed') {
          val = block.value
        } else {
          val = getRandomInt(block.min, block.max)
        }
        attempts++
        // If it's fixed, we can't really avoid duplicates if multiple blocks are fixed to the same value
        // but for ranges, we try to find a unique one
      } while (used.has(val) && attempts < 100 && block.mode !== 'fixed')
      
      used.add(val)
      pageNumbers.push(val)
    })
    
    pages.push({
      target: targetValue,
      numbers: pageNumbers
    })
  }
  
  generatedPages.value = pages
}

async function handlePrint() {
  generate()
  await nextTick()
  window.print()
}

function togglePreview() {
  if (!generatedPages.value.length) generate()
  isPreview.value = !isPreview.value
}
</script>

<template>
  <div :class="{ 'preview-mode': isPreview }">
    <button @click="togglePreview" class="preview-toggle">
      {{ isPreview ? 'Close Preview' : 'Show Preview' }}
    </button>
  <div class="setup-container">
    <h1>Countdown Generator</h1>
    
    <div class="setup-card">
      <div class="section">
        <label class="section-title">Target Number Range</label>
        <div class="input-row">
          <input type="number" v-model.number="config.target.min" placeholder="Min">
          <span>to</span>
          <input type="number" v-model.number="config.target.max" placeholder="Max">
        </div>
      </div>

      <div class="section">
        <label class="section-title">Number Blocks (6 total)</label>
        <div class="grid">
          <div v-for="(block, index) in config.blocks" :key="index" class="block-config">
            <div class="block-header">
              <span>Block {{ index + 1 }}</span>
              <select v-model="block.mode">
                <option value="fixed">Fixed</option>
                <option value="range">Range</option>
              </select>
            </div>
            
            <div v-if="block.mode === 'fixed'" class="input-row">
              <input type="number" v-model.number="block.value">
            </div>
            <div v-else class="input-row">
              <input type="number" v-model.number="block.min" placeholder="Min">
              <input type="number" v-model.number="block.max" placeholder="Max">
            </div>
          </div>
        </div>
      </div>

      <div class="section">
        <label class="section-title">Pages to Print</label>
        <input type="number" v-model.number="config.pageCount" min="1" style="width: 100px;">
      </div>

      <button @click="handlePrint" class="btn-primary">
        Generate & Print
      </button>
    </div>
  </div>

  <!-- This part is hidden by CSS except during print -->
  <div class="print-container">
    <div v-for="(page, index) in generatedPages" :key="index" class="page-break">
      <div class="target-number">
        {{ page.target }}
      </div>
      <div class="numbers-grid">
        <div v-for="(num, idx) in page.numbers" :key="idx" class="sub-number">
          {{ num }}
        </div>
      </div>
      <div class="decorative-lines">
        <div class="line" v-for="n in 5" :key="n"></div>
      </div>
    </div>
  </div>
</div>
</template>
