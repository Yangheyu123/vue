<script setup>
import { ref, onMounted, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import ControlPanel from '../components/ControlPanel.vue'
import ImagePreview from '../components/ImagePreview.vue'
import { DEFAULT_CONFIG } from '../types'

const route = useRoute()
const router = useRouter()
const config = ref({ ...DEFAULT_CONFIG })

// 处理路由参数
onMounted(() => {
    console.log('Home.vue mounted, 检查 sessionStorage...')
    console.log('当前 config.text:', config.value.text)
    
    // 首先检查 sessionStorage 中是否有待导入的数据
    const importedText = sessionStorage.getItem('importedText')
    const importedImage = sessionStorage.getItem('importedImage')
    
    if (importedText) {
        console.log('✅ 发现待导入的文本，长度:', importedText.length)
        console.log('文本内容预览:', importedText.substring(0, 100))
        
        // 创建新的 config 对象来触发响应式更新
        config.value = {
            ...config.value,
            text: importedText
        }
        
        console.log('✅ 文本已设置到 config.value.text')
        console.log('更新后的 config.text:', config.value.text.substring(0, 100))
        
        sessionStorage.removeItem('importedText')
    }
    
    if (importedImage) {
        console.log('✅ 发现待导入的图片')
        const newImage = {
            id: Date.now().toString(),
            url: importedImage
        }
        config.value = {
            ...config.value,
            backgroundImages: [...config.value.backgroundImages, newImage]
        }
        console.log('✅ 图片已设置到 backgroundImages')
        sessionStorage.removeItem('importedImage')
    }
    
    // 然后处理路由参数
    handleRouteQuery()
})

watch(() => route.query, () => {
    handleRouteQuery()
}, { deep: true })

const handleRouteQuery = () => {
    const { action, text, imageData, historyId, templateId } = route.query
    
    console.log('handleRouteQuery 调用, action:', action)
    
    if (action === 'setText') {
        // 优先从 sessionStorage 读取
        const importedText = sessionStorage.getItem('importedText')
        if (importedText) {
            console.log('✅ 从 sessionStorage 加载文本, 长度:', importedText.length)
            console.log('文本预览:', importedText.substring(0, 100))
            
            config.value = {
                ...config.value,
                text: importedText
            }
            
            console.log('✅ 文本已更新到 config')
            sessionStorage.removeItem('importedText')
        } else if (text) {
            console.log('✅ 从 URL 参数加载文本')
            config.value = {
                ...config.value,
                text: decodeURIComponent(text)
            }
        }
    }
    
    if (action === 'setBackground') {
        // 优先从 sessionStorage 读取
        const importedImage = sessionStorage.getItem('importedImage')
        const imageUrl = importedImage || imageData
        
        if (imageUrl) {
            console.log('✅ 设置背景图片')
            const newImage = {
                id: Date.now().toString(),
                url: imageUrl
            }
            
            config.value = {
                ...config.value,
                backgroundImages: [...config.value.backgroundImages, newImage]
            }
            
            if (importedImage) {
                sessionStorage.removeItem('importedImage')
            }
        }
    }
    
    if (action === 'loadHistory' && historyId) {
        const history = localStorage.getItem('imageHistory')
        if (history) {
            const items = JSON.parse(history)
            const item = items.find(h => h.id === parseInt(historyId))
            if (item && item.config) {
                console.log('✅ 从历史记录加载配置')
                config.value = { ...item.config }
            }
        }
    }
    
    if (action === 'loadTemplate' && templateId) {
        const templateConfig = sessionStorage.getItem('templateConfig')
        if (templateConfig) {
            console.log('✅ 从模板加载配置')
            config.value = { ...JSON.parse(templateConfig) }
            sessionStorage.removeItem('templateConfig')
        }
    }
    
    // 清除查询参数
    if (action) {
        console.log('清除路由查询参数')
        router.replace({ name: 'home', query: {} })
    }
}
</script>

<template>
  <div class="h-[calc(100vh-4rem)] w-full bg-gray-50 flex overflow-hidden">
    <!-- Left Panel - Control Panel -->
    <div class="w-[400px] flex-shrink-0 h-full border-r border-gray-200 bg-white shadow-xl">
      <ControlPanel v-model:config="config" />
    </div>

    <!-- Right Area - Preview -->
    <div class="flex-1 h-full">
      <ImagePreview v-model:config="config" />
    </div>
  </div>
</template>
