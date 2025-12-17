<script setup>
import { ref, onMounted, computed } from 'vue'
import { useRouter } from 'vue-router'
import { Clock, Trash2, Download, Image as ImageIcon, ArrowLeft, Search } from 'lucide-vue-next'

const router = useRouter()
const historyItems = ref([])
const searchQuery = ref('')

onMounted(() => {
    loadHistory()
})

const loadHistory = () => {
    const saved = localStorage.getItem('imageHistory')
    if (saved) {
        historyItems.value = JSON.parse(saved)
    }
}

const saveHistory = () => {
    localStorage.setItem('imageHistory', JSON.stringify(historyItems.value))
}

const filteredHistory = computed(() => {
    if (!searchQuery.value) return historyItems.value
    
    const query = searchQuery.value.toLowerCase()
    return historyItems.value.filter(item => 
        item.text?.toLowerCase().includes(query) ||
        item.config?.text?.toLowerCase().includes(query)
    )
})

const deleteItem = (id) => {
    if (confirm('确定要删除这条历史记录吗?')) {
        historyItems.value = historyItems.value.filter(item => item.id !== id)
        saveHistory()
    }
}

const clearAll = () => {
    if (confirm('确定要清空所有历史记录吗?此操作不可恢复!')) {
        historyItems.value = []
        saveHistory()
    }
}

const downloadImage = (item) => {
    const link = document.createElement('a')
    link.download = `history-${item.id}.png`
    link.href = item.imageData
    link.click()
}

const useHistoryItem = (item) => {
    router.push({
        name: 'home',
        query: {
            action: 'loadHistory',
            historyId: item.id
        }
    })
}

const formatDate = (timestamp) => {
    const date = new Date(timestamp)
    const now = new Date()
    const diffMs = now - date
    const diffMins = Math.floor(diffMs / 60000)
    const diffHours = Math.floor(diffMs / 3600000)
    const diffDays = Math.floor(diffMs / 86400000)
    
    if (diffMins < 1) return '刚刚'
    if (diffMins < 60) return `${diffMins}分钟前`
    if (diffHours < 24) return `${diffHours}小时前`
    if (diffDays < 7) return `${diffDays}天前`
    
    return date.toLocaleDateString('zh-CN', { 
        year: 'numeric', 
        month: 'short', 
        day: 'numeric' 
    })
}

const goBack = () => {
    router.push('/')
}
</script>

<template>
    <div class="min-h-screen bg-gradient-to-br from-purple-50 via-pink-50 to-blue-50">
        <!-- Header -->
        <header class="bg-white/80 backdrop-blur-md border-b border-gray-200 sticky top-0 z-10">
            <div class="max-w-7xl mx-auto px-6 py-4">
                <div class="flex items-center justify-between mb-4">
                    <div class="flex items-center gap-4">
                        <button 
                            @click="goBack"
                            class="flex items-center gap-2 px-4 py-2 text-gray-600 hover:text-gray-900 hover:bg-gray-100 rounded-lg transition-colors"
                        >
                            <ArrowLeft :size="20" />
                            返回
                        </button>
                        <div>
                            <h1 class="text-2xl font-bold text-gray-800">历史记录</h1>
                            <p class="text-sm text-gray-500">查看和管理你的创作历史</p>
                        </div>
                    </div>
                    <button
                        v-if="historyItems.length > 0"
                        @click="clearAll"
                        class="flex items-center gap-2 px-4 py-2 text-red-600 hover:bg-red-50 rounded-lg transition-colors"
                    >
                        <Trash2 :size="18" />
                        清空全部
                    </button>
                </div>

                <!-- Search Bar -->
                <div class="relative">
                    <Search :size="20" class="absolute left-3 top-1/2 -translate-y-1/2 text-gray-400" />
                    <input
                        v-model="searchQuery"
                        type="text"
                        placeholder="搜索历史记录..."
                        class="w-full pl-10 pr-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                    />
                </div>
            </div>
        </header>

        <main class="max-w-7xl mx-auto px-6 py-8">
            <!-- History Grid -->
            <div v-if="filteredHistory.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <div
                    v-for="item in filteredHistory"
                    :key="item.id"
                    class="bg-white rounded-xl shadow-sm hover:shadow-lg transition-all overflow-hidden group border border-gray-200"
                >
                    <!-- Image Preview -->
                    <div class="relative aspect-video bg-gray-100 overflow-hidden">
                        <img
                            v-if="item.imageData"
                            :src="item.imageData"
                            :alt="'历史记录 ' + item.id"
                            class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                        />
                        <div v-else class="w-full h-full flex items-center justify-center">
                            <ImageIcon :size="48" class="text-gray-300" />
                        </div>
                        
                        <!-- Overlay Actions -->
                        <div class="absolute inset-0 bg-black/50 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center gap-2">
                            <button
                                @click="useHistoryItem(item)"
                                class="px-4 py-2 bg-white text-gray-900 rounded-lg hover:bg-gray-100 transition-colors font-medium"
                            >
                                使用
                            </button>
                            <button
                                @click="downloadImage(item)"
                                class="p-2 bg-white text-gray-900 rounded-lg hover:bg-gray-100 transition-colors"
                                title="下载"
                            >
                                <Download :size="18" />
                            </button>
                            <button
                                @click="deleteItem(item.id)"
                                class="p-2 bg-red-500 text-white rounded-lg hover:bg-red-600 transition-colors"
                                title="删除"
                            >
                                <Trash2 :size="18" />
                            </button>
                        </div>
                    </div>

                    <!-- Info -->
                    <div class="p-4">
                        <div class="flex items-start justify-between gap-2 mb-2">
                            <p class="text-sm text-gray-600 line-clamp-2 flex-1">
                                {{ item.config?.text || item.text || '无文本内容' }}
                            </p>
                        </div>
                        
                        <div class="flex items-center gap-2 text-xs text-gray-400">
                            <Clock :size="14" />
                            <span>{{ formatDate(item.timestamp) }}</span>
                        </div>

                        <!-- Config Info -->
                        <div class="mt-3 pt-3 border-t border-gray-100 flex flex-wrap gap-2">
                            <span class="px-2 py-1 bg-gray-100 text-xs text-gray-600 rounded">
                                {{ item.config?.maxWidth }}×{{ item.config?.minHeight }}
                            </span>
                            <span class="px-2 py-1 bg-gray-100 text-xs text-gray-600 rounded">
                                {{ item.config?.fontSize }}px
                            </span>
                            <span 
                                class="px-2 py-1 text-xs text-white rounded"
                                :style="{ backgroundColor: item.config?.backgroundColor }"
                            >
                                背景色
                            </span>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Empty State -->
            <div v-else class="text-center py-16">
                <div class="w-24 h-24 mx-auto mb-6 bg-gray-100 rounded-full flex items-center justify-center">
                    <Clock :size="48" class="text-gray-300" />
                </div>
                <h3 class="text-xl font-semibold text-gray-700 mb-2">
                    {{ searchQuery ? '没有找到匹配的记录' : '还没有历史记录' }}
                </h3>
                <p class="text-gray-500 mb-6">
                    {{ searchQuery ? '尝试其他搜索关键词' : '创建你的第一张图片吧!' }}
                </p>
                <button
                    @click="goBack"
                    class="px-6 py-3 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors"
                >
                    开始创作
                </button>
            </div>
        </main>
    </div>
</template>

<style scoped>
.line-clamp-2 {
    display: -webkit-box;
    -webkit-line-clamp: 2;
    line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
}
</style>
