<script setup>
import { RouterView, useRoute } from 'vue-router'
import { Home, FileText, History, Layers, Menu, X } from 'lucide-vue-next'
import { ref } from 'vue'

const route = useRoute()
const mobileMenuOpen = ref(false)

const navItems = [
  { name: '主页', path: '/', icon: Home },
  { name: '历史记录', path: '/history', icon: History },

]
</script>

<template>
  <div class="min-h-screen bg-gray-50">
    <!-- 顶部导航栏 -->
    <nav class="bg-white border-b border-gray-200 sticky top-0 z-50 shadow-sm">
      <div class="mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between h-16">
          <!-- Logo -->
          <div class="flex items-center">
            <div class="flex-shrink-0 flex items-center gap-3">
              <div class="w-10 h-10 bg-gradient-to-br from-blue-500 to-purple-600 rounded-lg flex items-center justify-center text-white font-bold text-xl shadow-lg">
                T
              </div>
              <span class="text-xl font-bold bg-gradient-to-r from-blue-600 to-purple-600 bg-clip-text text-transparent">
                文本转图片
              </span>
            </div>
          </div>

          <!-- 桌面端导航 -->
          <div class="hidden sm:flex sm:items-center sm:space-x-2">
            <router-link
              v-for="item in navItems"
              :key="item.path"
              :to="item.path"
              class="inline-flex items-center gap-2 px-4 py-2 rounded-lg text-sm font-medium transition-all duration-200"
              :class="route.path === item.path 
                ? 'bg-blue-50 text-blue-700 shadow-sm' 
                : 'text-gray-700 hover:bg-gray-100'"
            >
              <component :is="item.icon" :size="18" />
              {{ item.name }}
            </router-link>
          </div>

          <!-- 移动端菜单按钮 -->
          <div class="flex items-center sm:hidden">
            <button
              @click="mobileMenuOpen = !mobileMenuOpen"
              class="inline-flex items-center justify-center p-2 rounded-lg text-gray-700 hover:bg-gray-100 transition-colors"
            >
              <Menu v-if="!mobileMenuOpen" :size="24" />
              <X v-else :size="24" />
            </button>
          </div>
        </div>
      </div>

      <!-- 移动端导航菜单 -->
      <div v-if="mobileMenuOpen" class="sm:hidden border-t border-gray-200 bg-white">
        <div class="px-2 pt-2 pb-3 space-y-1">
          <router-link
            v-for="item in navItems"
            :key="item.path"
            :to="item.path"
            @click="mobileMenuOpen = false"
            class="flex items-center gap-3 px-3 py-3 rounded-lg text-base font-medium transition-colors"
            :class="route.path === item.path 
              ? 'bg-blue-50 text-blue-700' 
              : 'text-gray-700 hover:bg-gray-100'"
          >
            <component :is="item.icon" :size="20" />
            {{ item.name }}
          </router-link>
        </div>
      </div>
    </nav>

    <!-- 主内容区 -->
    <main>
      <RouterView />
    </main>
  </div>
</template>

<style scoped>
.router-link-active {
  /* 活动链接样式已在模板中定义 */
}
</style>
