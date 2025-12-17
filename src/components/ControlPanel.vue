<script setup>
import { computed } from 'vue'
import draggable from 'vuedraggable'
import {
    Type,
    Palette,
    Layout,
    Image as ImageIcon,
    AlignLeft,
    AlignCenter,
    AlignRight,
    Bold,
    MoveVertical,
    Maximize,
    X,
    Trash2,
    GripVertical
} from 'lucide-vue-next'

const props = defineProps({
    config: {
        type: Object,
        required: true
    }
})

const emit = defineEmits(['update:config'])

const handleChange = (key, value) => {
    emit('update:config', { ...props.config, [key]: value })
}

const backgroundImages = computed({
    get: () => props.config.backgroundImages,
    set: (newImages) => {
        handleChange('backgroundImages', newImages)
    }
})

const handleImageUpload = async (e) => {
    const files = Array.from(e.target.files || [])
    if (files.length === 0) return

    const promises = files.map(file => new Promise((resolve) => {
        const reader = new FileReader()
        reader.onloadend = () => resolve({
            id: Math.random().toString(36).substr(2, 9) + Date.now().toString(36),
            url: reader.result
        })
        reader.readAsDataURL(file)
    }))

    const newImages = await Promise.all(promises)
    handleChange('backgroundImages', [...props.config.backgroundImages, ...newImages])
    e.target.value = '' // Reset input
}

const removeImage = (id) => {
    const newImages = props.config.backgroundImages.filter(img => img.id !== id)
    handleChange('backgroundImages', newImages)
}
</script>

<template>
    <div class="h-full overflow-y-auto bg-white/80 backdrop-blur-md border-r border-white/20 p-6 space-y-8">
        <div>
            <h2 class="text-2xl font-bold bg-gradient-to-r from-blue-600 to-purple-600 bg-clip-text text-transparent mb-6">
                设置面板
            </h2>

            <!-- Text Input -->
            <div class="space-y-4">
                <label class="block text-sm font-medium text-gray-700 flex items-center gap-2">
                    <Type :size="16" />
                    这是文本内容啊啊
                </label>
                <textarea
                    :value="config.text"
                    @input="(e) => handleChange('text', e.target.value)"
                    placeholder="在此输入您的文本..."
                    class="w-full h-32 px-4 py-3 bg-white border border-gray-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:border-transparent resize-none transition-all"
                />
            </div>
        </div>

        <!-- Typography -->
        <div class="space-y-4">
            <h3 class="text-sm font-semibold text-gray-900 uppercase tracking-wider flex items-center gap-2">
                <Type :size="16" />
                排版设置
            </h3>

            <div class="grid grid-cols-2 gap-4">
                <div>
                    <label class="text-xs text-gray-500 mb-1 block">字号 ({{ config.fontSize }}px)</label>
                    <input
                        type="range"
                        min="12"
                        max="72"
                        :value="config.fontSize"
                        @input="(e) => handleChange('fontSize', Number(e.target.value))"
                        class="w-full accent-blue-600"
                    />
                </div>
                <div>
                    <label class="text-xs text-gray-500 mb-1 block">行高 ({{ config.lineHeight }})</label>
                    <input
                        type="range"
                        min="1"
                        max="3"
                        step="0.1"
                        :value="config.lineHeight"
                        @input="(e) => handleChange('lineHeight', Number(e.target.value))"
                        class="w-full accent-blue-600"
                    />
                </div>
            </div>

            <div class="flex gap-2 p-1 bg-gray-100 rounded-lg w-fit">
                <button
                    @click="handleChange('textAlign', 'left')"
                    :class="`p-2 rounded-md transition-all ${config.textAlign === 'left' ? 'bg-white shadow-sm text-blue-600' : 'text-gray-500 hover:text-gray-700'}`"
                >
                    <AlignLeft :size="18" />
                </button>
                <button
                    @click="handleChange('textAlign', 'center')"
                    :class="`p-2 rounded-md transition-all ${config.textAlign === 'center' ? 'bg-white shadow-sm text-blue-600' : 'text-gray-500 hover:text-gray-700'}`"
                >
                    <AlignCenter :size="18" />
                </button>
                <button
                    @click="handleChange('textAlign', 'right')"
                    :class="`p-2 rounded-md transition-all ${config.textAlign === 'right' ? 'bg-white shadow-sm text-blue-600' : 'text-gray-500 hover:text-gray-700'}`"
                >
                    <AlignRight :size="18" />
                </button>
                <div class="w-px bg-gray-300 mx-1" />
                <button
                    @click="handleChange('fontWeight', config.fontWeight === 'bold' ? 'normal' : 'bold')"
                    :class="`p-2 rounded-md transition-all ${config.fontWeight === 'bold' ? 'bg-white shadow-sm text-blue-600' : 'text-gray-500 hover:text-gray-700'}`"
                >
                    <Bold :size="18" />
                </button>
            </div>
        </div>

        <!-- Appearance -->
        <div class="space-y-4">
            <h3 class="text-sm font-semibold text-gray-900 uppercase tracking-wider flex items-center gap-2">
                <Palette :size="16" />
                外观样式
            </h3>

            <div class="grid grid-cols-2 gap-4">
                <div>
                    <label class="text-xs text-gray-500 mb-1 block">文字颜色</label>
                    <div class="flex items-center gap-2">
                        <input
                            type="color"
                            :value="config.textColor"
                            @input="(e) => handleChange('textColor', e.target.value)"
                            class="h-8 w-8 rounded cursor-pointer border-0 p-0"
                        />
                        <span class="text-xs text-gray-600 font-mono">{{ config.textColor }}</span>
                    </div>
                </div>

                <div>
                    <label class="text-xs text-gray-500 mb-1 block">背景类型</label>
                    <div class="flex items-center gap-2">
                        <label class="inline-flex items-center">
                            <input
                                type="checkbox"
                                :checked="config.useGradient"
                                @change="(e) => handleChange('useGradient', e.target.checked)"
                                class="rounded border-gray-300 text-blue-600 shadow-sm focus:border-blue-300 focus:ring focus:ring-blue-200 focus:ring-opacity-50"
                            />
                            <span class="ml-2 text-sm text-gray-600">渐变</span>
                        </label>
                    </div>
                </div>
            </div>

            <div v-if="config.useGradient" class="grid grid-cols-2 gap-4 animate-in fade-in slide-in-from-top-2">
                <div>
                    <label class="text-xs text-gray-500 mb-1 block">起始颜色</label>
                    <input
                        type="color"
                        :value="config.gradientStart"
                        @input="(e) => handleChange('gradientStart', e.target.value)"
                        class="h-8 w-full rounded cursor-pointer border-0 p-0"
                    />
                </div>
                <div>
                    <label class="text-xs text-gray-500 mb-1 block">结束颜色</label>
                    <input
                        type="color"
                        :value="config.gradientEnd"
                        @input="(e) => handleChange('gradientEnd', e.target.value)"
                        class="h-8 w-full rounded cursor-pointer border-0 p-0"
                    />
                </div>
            </div>
            <div v-else>
                <label class="text-xs text-gray-500 mb-1 block">背景颜色</label>
                <div class="flex items-center gap-2">
                    <input
                        type="color"
                        :value="config.backgroundColor"
                        @input="(e) => handleChange('backgroundColor', e.target.value)"
                        class="h-8 w-8 rounded cursor-pointer border-0 p-0"
                    />
                    <span class="text-xs text-gray-600 font-mono">{{ config.backgroundColor }}</span>
                </div>
            </div>

            <div>
                <label class="text-xs text-gray-500 mb-1 block flex items-center gap-2">
                    <ImageIcon :size="14" />
                    背景图片 (可选)
                </label>
                <input
                    type="file"
                    accept="image/*"
                    multiple
                    @change="handleImageUpload"
                    class="block w-full text-sm text-gray-500 file:mr-4 file:py-2 file:px-4 file:rounded-full file:border-0 file:text-sm file:font-semibold file:bg-blue-50 file:text-blue-700 hover:file:bg-blue-100"
                />
                <div v-if="config.backgroundImages.length > 0" class="mt-4 space-y-3">
                    <draggable
                        v-model="backgroundImages"
                        item-key="id"
                        class="grid grid-cols-3 gap-2"
                    >
                        <template #item="{ element }">
                            <div class="relative group aspect-square touch-none">
                                <img
                                    :src="element.url"
                                    alt="Background"
                                    class="w-full h-full object-cover rounded-md border border-gray-200"
                                />
                                <div
                                    class="absolute inset-0 bg-black/0 group-hover:bg-black/10 transition-colors cursor-move flex items-center justify-center opacity-0 group-hover:opacity-100"
                                >
                                    <GripVertical class="text-white drop-shadow-md" :size="20" />
                                </div>
                                <button
                                    @click.stop="removeImage(element.id)"
                                    class="absolute -top-1 -right-1 bg-red-500 text-white p-0.5 rounded-full opacity-0 group-hover:opacity-100 transition-opacity shadow-sm hover:bg-red-600 z-10"
                                    title="删除图片"
                                >
                                    <X :size="12" />
                                </button>
                            </div>
                        </template>
                    </draggable>
                    <button
                        @click="handleChange('backgroundImages', [])"
                        class="flex items-center justify-center gap-1 text-xs text-red-500 hover:text-red-700 w-full py-1 hover:bg-red-50 rounded transition-colors"
                    >
                        <Trash2 :size="12" />
                        清除所有图片
                    </button>
                </div>
            </div>
        </div>

        <!-- Layout -->
        <div class="space-y-4">
            <h3 class="text-sm font-semibold text-gray-900 uppercase tracking-wider flex items-center gap-2">
                <Layout :size="16" />
                布局设置
            </h3>

            <div class="space-y-4">
                <div>
                    <label class="text-xs text-gray-500 mb-1 block flex items-center gap-2">
                        <Maximize :size="14" />
                        画布宽度 ({{ config.maxWidth }}px)
                    </label>
                    <input
                        type="range"
                        min="300"
                        max="1200"
                        step="10"
                        :value="config.maxWidth"
                        @input="(e) => handleChange('maxWidth', Number(e.target.value))"
                        class="w-full accent-blue-600"
                    />
                </div>

                <div>
                    <label class="text-xs text-gray-500 mb-1 block flex items-center gap-2">
                        <MoveVertical :size="14" />
                        内边距 ({{ config.padding }}px)
                    </label>
                    <input
                        type="range"
                        min="0"
                        max="100"
                        :value="config.padding"
                        @input="(e) => handleChange('padding', Number(e.target.value))"
                        class="w-full accent-blue-600"
                    />
                </div>
            </div>
        </div>
    </div>
</template>
