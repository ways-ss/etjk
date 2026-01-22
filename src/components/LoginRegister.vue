<script setup>
import { ref } from 'vue'

// 接收props
const props = defineProps({
  mode: {
    type: String,
    default: 'login'
  }
})

// 定义事件
const emit = defineEmits(['go-to-login', 'go-to-register', 'login-success'])

// 表单数据
const loginForm = ref({
  username: '',
  password: ''
})

const registerForm = ref({
  username: '',
  email: '',
  password: '',
  confirmPassword: ''
})

// 表单验证错误
const loginErrors = ref({})
const registerErrors = ref({})

// 切换到登录页面
const handleGoToLogin = () => {
  emit('go-to-login')
}

// 切换到注册页面
const handleGoToRegister = () => {
  emit('go-to-register')
}

// 登录表单验证
const validateLoginForm = () => {
  loginErrors.value = {}
  let isValid = true
  
  if (!loginForm.value.username.trim()) {
    loginErrors.value.username = '请输入用户名'
    isValid = false
  }
  
  if (!loginForm.value.password) {
    loginErrors.value.password = '请输入密码'
    isValid = false
  }
  
  return isValid
}

// 注册表单验证
const validateRegisterForm = () => {
  registerErrors.value = {}
  let isValid = true
  
  if (!registerForm.value.username.trim()) {
    registerErrors.value.username = '请输入用户名'
    isValid = false
  }
  
  if (!registerForm.value.email.trim()) {
    registerErrors.value.email = '请输入邮箱'
    isValid = false
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(registerForm.value.email)) {
    registerErrors.value.email = '请输入有效的邮箱地址'
    isValid = false
  }
  
  if (!registerForm.value.password) {
    registerErrors.value.password = '请输入密码'
    isValid = false
  } else if (registerForm.value.password.length < 6) {
    registerErrors.value.password = '密码长度不能少于6位'
    isValid = false
  }
  
  if (registerForm.value.password !== registerForm.value.confirmPassword) {
    registerErrors.value.confirmPassword = '两次输入的密码不一致'
    isValid = false
  }
  
  return isValid
}

// 登录提交
const handleLogin = async () => {
  if (!validateLoginForm()) return
  
  try {
    // 这里需要接入后端登录API
    // 示例代码：
    // const response = await fetch('/api/login', {
    //   method: 'POST',
    //   headers: {
    //     'Content-Type': 'application/json'
    //   },
    //   body: JSON.stringify(loginForm.value)
    // })
    // const data = await response.json()
    // if (data.success) {
    //   emit('login-success')
    // } else {
    //   loginErrors.value.global = data.message
    // }
    
    // 模拟登录成功
    emit('login-success')
  } catch (error) {
    loginErrors.value.global = '登录失败，请稍后重试'
    console.error('Login error:', error)
  }
}

// 注册提交
const handleRegister = async () => {
  if (!validateRegisterForm()) return
  
  try {
    // 这里需要接入后端注册API
    // 示例代码：
    // const response = await fetch('/api/register', {
    //   method: 'POST',
    //   headers: {
    //     'Content-Type': 'application/json'
    //   },
    //   body: JSON.stringify({
    //     username: registerForm.value.username,
    //     email: registerForm.value.email,
    //     password: registerForm.value.password
    //   })
    // })
    // const data = await response.json()
    // if (data.success) {
    //   handleGoToLogin()
    // } else {
    //   registerErrors.value.global = data.message
    // }
    
    // 模拟注册成功后跳转到登录页面
    handleGoToLogin()
  } catch (error) {
    registerErrors.value.global = '注册失败，请稍后重试'
    console.error('Register error:', error)
  }
}
</script>

<template>
  <div class="login-register-container">
    <div class="form-wrapper">
      <!-- 登录表单 -->
      <div v-if="props.mode === 'login'" class="form-container">
        <h2 class="form-title">登录</h2>
        
        <!-- 全局错误信息 -->
        <div v-if="loginErrors.global" class="error-message global-error">
          {{ loginErrors.global }}
        </div>
        
        <form @submit.prevent="handleLogin" class="login-form">
          <div class="form-group">
            <label for="login-username">用户名</label>
            <input
              type="text"
              id="login-username"
              v-model="loginForm.username"
              placeholder="请输入用户名"
              class="form-input"
            />
            <div v-if="loginErrors.username" class="error-message">
              {{ loginErrors.username }}
            </div>
          </div>
          
          <div class="form-group">
            <label for="login-password">密码</label>
            <input
              type="password"
              id="login-password"
              v-model="loginForm.password"
              placeholder="请输入密码"
              class="form-input"
            />
            <div v-if="loginErrors.password" class="error-message">
              {{ loginErrors.password }}
            </div>
          </div>
          
          <button type="submit" class="submit-button">登录</button>
        </form>
        
        <div class="form-footer">
          <p>还没有账号？ <button @click="handleGoToRegister" class="link-button">立即注册</button></p>
        </div>
      </div>
      
      <!-- 注册表单 -->
      <div v-else-if="props.mode === 'register'" class="form-container">
        <h2 class="form-title">注册</h2>
        
        <!-- 全局错误信息 -->
        <div v-if="registerErrors.global" class="error-message global-error">
          {{ registerErrors.global }}
        </div>
        
        <form @submit.prevent="handleRegister" class="register-form">
          <div class="form-group">
            <label for="register-username">用户名</label>
            <input
              type="text"
              id="register-username"
              v-model="registerForm.username"
              placeholder="请输入用户名"
              class="form-input"
            />
            <div v-if="registerErrors.username" class="error-message">
              {{ registerErrors.username }}
            </div>
          </div>
          
          <div class="form-group">
            <label for="register-email">邮箱</label>
            <input
              type="email"
              id="register-email"
              v-model="registerForm.email"
              placeholder="请输入邮箱"
              class="form-input"
            />
            <div v-if="registerErrors.email" class="error-message">
              {{ registerErrors.email }}
            </div>
          </div>
          
          <div class="form-group">
            <label for="register-password">密码</label>
            <input
              type="password"
              id="register-password"
              v-model="registerForm.password"
              placeholder="请输入密码（至少6位）"
              class="form-input"
            />
            <div v-if="registerErrors.password" class="error-message">
              {{ registerErrors.password }}
            </div>
          </div>
          
          <div class="form-group">
            <label for="register-confirm-password">确认密码</label>
            <input
              type="password"
              id="register-confirm-password"
              v-model="registerForm.confirmPassword"
              placeholder="请再次输入密码"
              class="form-input"
            />
            <div v-if="registerErrors.confirmPassword" class="error-message">
              {{ registerErrors.confirmPassword }}
            </div>
          </div>
          
          <button type="submit" class="submit-button">注册</button>
        </form>
        
        <div class="form-footer">
          <p>已有账号？ <button @click="handleGoToLogin" class="link-button">立即登录</button></p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.login-register-container {
  width: 100%;
  max-width: 400px;
  background-color: #fff;
  border-radius: 12px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  overflow: hidden;
}

.form-wrapper {
  padding: 2rem;
}

.form-container {
  width: 100%;
}

.form-title {
  text-align: center;
  color: #333;
  margin-bottom: 1.5rem;
}

.error-message {
  color: #dc2626;
  font-size: 0.875rem;
  margin-top: 0.25rem;
}

.global-error {
  margin-bottom: 1rem;
  padding: 0.5rem;
  background-color: #fee2e2;
  border-radius: 4px;
  text-align: center;
}

.form-group {
  margin-bottom: 1rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 500;
  color: #333;
}

.form-input {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 1rem;
  transition: border-color 0.25s;
}

.form-input:focus {
  outline: none;
  border-color: #646cff;
  box-shadow: 0 0 0 2px rgba(100, 108, 255, 0.2);
}

.submit-button {
  width: 100%;
  padding: 0.75rem;
  background-color: #646cff;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 1rem;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.25s;
  margin-top: 1rem;
}

.submit-button:hover {
  background-color: #535bf2;
}

.form-footer {
  margin-top: 1.5rem;
  text-align: center;
  color: #666;
}

.link-button {
  background: none;
  border: none;
  color: #646cff;
  cursor: pointer;
  font-size: inherit;
  padding: 0;
  text-decoration: underline;
}

.link-button:hover {
  color: #535bf2;
}
</style>