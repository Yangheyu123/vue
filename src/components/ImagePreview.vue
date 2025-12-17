<script setup>
import { ref, watch, onMounted } from 'vue'
import { Download, Copy, Check, Upload } from 'lucide-vue-next'

const props = defineProps({
    config: {
        type: Object,
        required: true
    }
})

const emit = defineEmits(['update:config'])

const canvasRef = ref(null)
const containerRef = ref(null)
const copied = ref(false)
const isDragging = ref(false)

const drawCanvas = () => {
    const canvas = canvasRef.value
    if (!canvas) return
    const ctx = canvas.getContext('2d')
    if (!ctx) return

    const {
        text,
        fontSize,
        lineHeight,
        fontWeight,
        padding,
        maxWidth,
        minHeight,
        backgroundColor,
        backgroundImages,
        useGradient,
        gradientStart,
        gradientEnd,
    } = props.config

    ctx.font = `${fontWeight} ${fontSize}px Arial`

    const paragraphs = text.split('\n')
    const lines = []
    const contentWidth = maxWidth - padding * 2

    paragraphs.forEach(paragraph => {
        if (paragraph === '') {
            lines.push('')
            return
        }

        const chars = paragraph.split('')
        let currentLine = ''

        for (const char of chars) {
            const testLine = currentLine + char
            const metrics = ctx.measureText(testLine)
            if (metrics.width > contentWidth && currentLine !== '') {
                lines.push(currentLine)
                currentLine = char
            } else {
                currentLine = testLine
            }
        }
        lines.push(currentLine)
    })

    // Calculate canvas height
    const totalLineHeight = fontSize * lineHeight
    const textHeight = lines.length * totalLineHeight
    const canvasHeight = Math.max(minHeight, textHeight + padding * 2)

    // Set canvas size
    const dpr = window.devicePixelRatio || 1
    canvas.width = maxWidth * dpr
    canvas.height = canvasHeight * dpr
    canvas.style.width = `${maxWidth}px`
    canvas.style.height = `${canvasHeight}px`

    ctx.scale(dpr, dpr)

    // Draw Background
    const drawContent = () => {
        if (useGradient && (!backgroundImages || backgroundImages.length === 0)) {
            const grad = ctx.createLinearGradient(0, 0, maxWidth, canvasHeight)
            grad.addColorStop(0, gradientStart)
            grad.addColorStop(1, gradientEnd)
            ctx.fillStyle = grad
            ctx.fillRect(0, 0, maxWidth, canvasHeight)
        } else if (!backgroundImages || backgroundImages.length === 0) {
            ctx.fillStyle = backgroundColor
            ctx.fillRect(0, 0, maxWidth, canvasHeight)
        }

        drawText(ctx, lines, totalLineHeight)
    }

    if (backgroundImages && backgroundImages.length > 0) {
        // Load all images
        const imagePromises = backgroundImages.map(img => {
            return new Promise((resolve, reject) => {
                const image = new Image()
                image.src = img.url
                image.onload = () => resolve(image)
                image.onerror = reject
            })
        })

        Promise.all(imagePromises).then(images => {
            let yOffset = 0
            images.forEach(img => {
                const scale = maxWidth / img.width
                const drawHeight = img.height * scale
                ctx.drawImage(img, 0, yOffset, maxWidth, drawHeight)
                yOffset += drawHeight
            })

            // Fill remaining background if any
            if (yOffset < canvasHeight) {
                ctx.save()
                ctx.globalCompositeOperation = 'destination-over'
                if (useGradient) {
                    const grad = ctx.createLinearGradient(0, 0, maxWidth, canvasHeight)
                    grad.addColorStop(0, gradientStart)
                    grad.addColorStop(1, gradientEnd)
                    ctx.fillStyle = grad
                } else {
                    ctx.fillStyle = backgroundColor
                }
                ctx.fillRect(0, yOffset, maxWidth, canvasHeight - yOffset)
                ctx.restore()
            }

            drawText(ctx, lines, totalLineHeight)
        }).catch(() => {
            // Fallback if images fail
            drawContent()
        })
    } else {
        drawContent()
    }
}

const drawText = (ctx, lines, totalLineHeight) => {
    const {
        fontSize,
        fontWeight,
        textAlign,
        textColor,
        padding,
        maxWidth,
        letterSpacing
    } = props.config

    ctx.font = `${fontWeight} ${fontSize}px Arial`
    ctx.fillStyle = textColor
    ctx.textBaseline = 'top'

    lines.forEach((line, index) => {
        const y = padding + index * totalLineHeight
        let x = padding

        if (textAlign === 'center') {
            const metrics = ctx.measureText(line)
            x = (maxWidth - metrics.width) / 2
        } else if (textAlign === 'right') {
            const metrics = ctx.measureText(line)
            x = maxWidth - padding - metrics.width
        }

        ctx.fillText(line, x, y)
    })
}

const handleDownload = () => {
    const canvas = canvasRef.value
    if (!canvas) return

    const link = document.createElement('a')
    link.download = `text-image-${Date.now()}.png`
    link.href = canvas.toDataURL('image/png')
    link.click()
    
    // 保存到历史记录
    saveToHistory(canvas.toDataURL('image/png'))
}

const handleCopy = () => {
    const canvas = canvasRef.value
    if (!canvas) return

    canvas.toBlob(blob => {
        if (blob) {
            const item = new ClipboardItem({ 'image/png': blob })
            navigator.clipboard.write([item])
            copied.value = true
            setTimeout(() => copied.value = false, 2000)
            
            // 保存到历史记录
            saveToHistory(canvas.toDataURL('image/png'))
        }
    })
}

const saveToHistory = (imageData) => {
    const historyItem = {
        id: Date.now(),
        timestamp: Date.now(),
        imageData: imageData,
        config: { ...props.config },
        text: props.config.text
    }
    
    // 获取现有历史
    const existing = localStorage.getItem('imageHistory')
    let history = existing ? JSON.parse(existing) : []
    
    // 添加新项到开头
    history.unshift(historyItem)
    
    // 限制历史记录数量（最多50条）
    if (history.length > 50) {
        history = history.slice(0, 50)
    }
    
    // 保存
    localStorage.setItem('imageHistory', JSON.stringify(history))
}

const handleDragOver = (e) => {
    e.preventDefault()
    isDragging.value = true
}

const handleDragLeave = (e) => {
    e.preventDefault()
    isDragging.value = false
}

const handleDrop = async (e) => {
    e.preventDefault()
    isDragging.value = false

    const files = Array.from(e.dataTransfer.files)
    const imageFiles = files.filter(file => file.type.startsWith('image/'))

    if (imageFiles.length === 0) return

    const promises = imageFiles.map(file => new Promise((resolve) => {
        const reader = new FileReader()
        reader.onloadend = () => resolve({
            id: Math.random().toString(36).substr(2, 9) + Date.now().toString(36),
            url: reader.result
        })
        reader.readAsDataURL(file)
    }))

    const newImages = await Promise.all(promises)
    emit('update:config', {
        ...props.config,
        backgroundImages: [...props.config.backgroundImages, ...newImages]
    })
}

watch(() => props.config, drawCanvas, { deep: true })
onMounted(drawCanvas)
</script>

<template>
    <div class="h-full flex flex-col bg-gray-50/50">
        <!-- Toolbar -->
        <div class="h-16 border-b border-gray-200 bg-white px-6 flex items-center justify-between">
            <h2 class="text-lg font-semibold text-gray-700">预览</h2>
            <div class="flex gap-3">
                <button
                    @click="handleCopy"
                    class="flex items-center gap-2 px-4 py-2 bg-white border border-gray-300 text-gray-700 rounded-lg hover:bg-gray-50 transition-colors shadow-sm"
                >
                    <Check v-if="copied" :size="18" class="text-green-500" />
                    <Copy v-else :size="18" />
                    {{ copied ? '已复制' : '复制' }}
                </button>
                <button
                    @click="handleDownload"
                    class="flex items-center gap-2 px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors shadow-sm"
                >
                    <Download :size="18" />
                    下载图片
                </button>
            </div>
        </div>

        <!-- Canvas Area -->
        <div
            ref="containerRef"
            class="flex-1 overflow-auto p-8 flex items-center justify-center bg-[url('https://grainy-gradients.vercel.app/noise.svg')] bg-gray-100 relative"
            @dragover="handleDragOver"
            @dragleave="handleDragLeave"
            @drop="handleDrop"
        >
            <div v-if="isDragging" class="absolute inset-0 z-50 bg-blue-500/20 backdrop-blur-sm flex items-center justify-center border-4 border-blue-500 border-dashed m-4 rounded-xl">
                <div class="bg-white p-6 rounded-xl shadow-xl flex flex-col items-center gap-3 animate-bounce">
                    <Upload :size="48" class="text-blue-500" />
                    <p class="text-lg font-semibold text-blue-600">释放以添加图片</p>
                </div>
            </div>
            <div class="shadow-2xl rounded-sm overflow-hidden transition-all duration-300">
                <canvas ref="canvasRef" class="block bg-white" />
            </div>
        </div>
    </div>
</template>
