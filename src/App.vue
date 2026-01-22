<script setup>
import { ref } from 'vue'
import LoginRegister from './components/LoginRegister.vue'
import MainDashboard from './components/MainDashboard.vue'

// 页面状态管理
const currentPage = ref('login') // 'login', 'register', 'dashboard'

// 切换到登录页面
const goToLogin = () => {
  currentPage.value = 'login'
}

// 切换到注册页面
const goToRegister = () => {
  currentPage.value = 'register'
}

// 登录成功，跳转到主页面
const loginSuccess = () => {
  currentPage.value = 'dashboard'
}
</script>

<template>
  <div class="app-container">
    <!-- 登录注册页面 -->
    <LoginRegister 
      v-if="currentPage === 'login' || currentPage === 'register'" 
      :mode="currentPage"
      @go-to-login="goToLogin"
      @go-to-register="goToRegister"
      @login-success="loginSuccess"
    />
    
    <!-- 主页面 -->
    <MainDashboard v-else-if="currentPage === 'dashboard'" />
  </div>
</template>

<style scoped>
.app-container {
  width: 100%;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}
</style>
