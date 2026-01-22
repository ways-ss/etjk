<script setup>
import { ref } from 'vue'

// 当前选中的功能模块
const activeModule = ref('monitoring')

// 帮助模态框状态
const helpModalVisible = ref(false)

// 模拟监控数据
const monitoringData = ref({
  cameraStatus: 'online',
  currentTime: new Date().toLocaleString(),
  temperature: 22.5,
  humidity: 55,
  noiseLevel: 45
})

// 模拟警告数据
const warnings = ref([
  { id: 1, type: '异常活动', time: '2023-10-01 14:30:00', status: '未处理' },
  { id: 2, type: '温度过高', time: '2023-10-01 13:45:00', status: '已处理' },
  { id: 3, type: '噪音过大', time: '2023-10-01 12:20:00', status: '未处理' }
])

// 模拟数据分析数据
const analysisData = ref({
  dailyActivity: [65, 59, 80, 81, 56, 55, 75],
  emotionAnalysis: [30, 45, 25],
  sleepPattern: [7, 7.5, 6.5, 8, 7.2]
})

// 模拟家长监控设置
const parentSettings = ref({
  allowedApps: ['学习软件', '益智游戏'],
  screenTimeLimit: 120,
  bedtime: '21:00',
  wakeupTime: '07:00'
})

// 切换功能模块
const switchModule = (moduleName) => {
  activeModule.value = moduleName
}

// 打开帮助模态框
const openHelpModal = () => {
  helpModalVisible.value = true
}

// 关闭帮助模态框
const closeHelpModal = () => {
  helpModalVisible.value = false
}

// 加载监控数据（需要接入后端API）
const loadMonitoringData = async () => {
  try {
    // 这里需要接入后端监控数据API
    // 示例代码：
    // const response = await fetch('/api/monitoring/data')
    // const data = await response.json()
    // if (data.success) {
    //   monitoringData.value = data.data
    // }
    
    // 模拟更新数据
    monitoringData.value.currentTime = new Date().toLocaleString()
    monitoringData.value.temperature = (20 + Math.random() * 10).toFixed(1)
    monitoringData.value.humidity = (40 + Math.random() * 40).toFixed(0)
    monitoringData.value.noiseLevel = (30 + Math.random() * 50).toFixed(0)
  } catch (error) {
    console.error('Failed to load monitoring data:', error)
  }
}

// 加载警告数据（需要接入后端API）
const loadWarnings = async () => {
  try {
    // 这里需要接入后端警告数据API
    // 示例代码：
    // const response = await fetch('/api/warnings')
    // const data = await response.json()
    // if (data.success) {
    //   warnings.value = data.data
    // }
    
    // 模拟数据不变
  } catch (error) {
    console.error('Failed to load warnings:', error)
  }
}

// 加载数据分析数据（需要接入后端API）
const loadAnalysisData = async () => {
  try {
    // 这里需要接入后端数据分析API
    // 示例代码：
    // const response = await fetch('/api/analysis/data')
    // const data = await response.json()
    // if (data.success) {
    //   analysisData.value = data.data
    // }
    
    // 模拟数据不变
  } catch (error) {
    console.error('Failed to load analysis data:', error)
  }
}

// 保存家长监控设置（需要接入后端API）
const saveParentSettings = async () => {
  try {
    // 这里需要接入后端保存设置API
    // 示例代码：
    // const response = await fetch('/api/parent/settings', {
    //   method: 'POST',
    //   headers: {
    //     'Content-Type': 'application/json'
    //   },
    //   body: JSON.stringify(parentSettings.value)
    // })
    // const data = await response.json()
    // if (data.success) {
    //   alert('设置保存成功')
    // }
    
    // 模拟保存成功
    alert('设置保存成功')
  } catch (error) {
    console.error('Failed to save parent settings:', error)
    alert('设置保存失败')
  }
}

// 页面加载时初始化数据
loadMonitoringData()
loadWarnings()
loadAnalysisData()

// 定时更新监控数据
setInterval(loadMonitoringData, 5000)
</script>

<template>
  <div class="dashboard-container">
    <!-- 顶部导航栏 -->
    <header class="dashboard-header">
      <div class="header-left">
        <h1 class="system-title">儿童智能监控系统</h1>
      </div>
      <div class="header-right">
        <button class="help-button" @click="openHelpModal">
          <span class="help-icon">❓</span> 系统帮助
        </button>
      </div>
    </header>
    
    <!-- 主内容区域 -->
    <div class="dashboard-main">
      <!-- 左侧导航菜单 -->
      <nav class="sidebar">
        <ul class="menu-list">
          <li 
            class="menu-item" 
            :class="{ active: activeModule === 'monitoring' }"
            @click="switchModule('monitoring')"
          >
            📹 实时监控
          </li>
          <li 
            class="menu-item" 
            :class="{ active: activeModule === 'analysis' }"
            @click="switchModule('analysis')"
          >
            📊 数据分析
          </li>
          <li 
            class="menu-item" 
            :class="{ active: activeModule === 'parent' }"
            @click="switchModule('parent')"
          >
            👨‍👩‍👧‍👦 家长监控
          </li>
          <li 
            class="menu-item" 
            :class="{ active: activeModule === 'warnings' }"
            @click="switchModule('warnings')"
          >
            ⚠️ 警告管理
          </li>
        </ul>
      </nav>
      
      <!-- 右侧内容区域 -->
      <main class="content-area">
        <!-- 实时监控页面 -->
        <div v-if="activeModule === 'monitoring'" class="module-content">
          <h2 class="module-title">实时监控</h2>
          
          <div class="monitoring-grid">
            <!-- 摄像头画面 -->
            <div class="camera-container">
              <div class="camera-feed">
                <div class="camera-placeholder">
                  <span class="camera-icon">📹</span>
                  <p>摄像头实时画面</p>
                  <!-- 这里需要接入摄像头视频流 -->
                </div>
                <div class="camera-status" :class="monitoringData.cameraStatus">
                  {{ monitoringData.cameraStatus === 'online' ? '在线' : '离线' }}
                </div>
              </div>
            </div>
            
            <!-- 环境数据 -->
            <div class="environment-data">
              <h3>环境数据</h3>
              <div class="data-grid">
                <div class="data-card">
                  <span class="data-label">当前时间</span>
                  <span class="data-value">{{ monitoringData.currentTime }}</span>
                </div>
                <div class="data-card">
                  <span class="data-label">温度</span>
                  <span class="data-value">{{ monitoringData.temperature }}°C</span>
                </div>
                <div class="data-card">
                  <span class="data-label">湿度</span>
                  <span class="data-value">{{ monitoringData.humidity }}%</span>
                </div>
                <div class="data-card">
                  <span class="data-label">噪音</span>
                  <span class="data-value">{{ monitoringData.noiseLevel }}dB</span>
                </div>
              </div>
            </div>
          </div>
        </div>
        
        <!-- 数据分析页面 -->
        <div v-else-if="activeModule === 'analysis'" class="module-content">
          <h2 class="module-title">数据分析</h2>
          
          <div class="analysis-grid">
            <div class="analysis-card">
              <h3>每日活动量</h3>
              <div class="chart-placeholder">
                <p>活动量图表</p>
                <!-- 这里需要使用图表库显示活动量数据 -->
              </div>
            </div>
            
            <div class="analysis-card">
              <h3>情绪分析</h3>
              <div class="chart-placeholder">
                <p>情绪分布图表</p>
                <!-- 这里需要使用图表库显示情绪分析数据 -->
              </div>
            </div>
            
            <div class="analysis-card">
              <h3>睡眠模式</h3>
              <div class="chart-placeholder">
                <p>睡眠时长图表</p>
                <!-- 这里需要使用图表库显示睡眠模式数据 -->
              </div>
            </div>
          </div>
        </div>
        
        <!-- 家长监控页面 -->
        <div v-else-if="activeModule === 'parent'" class="module-content">
          <h2 class="module-title">家长监控设置</h2>
          
          <div class="settings-form">
            <div class="form-section">
              <h3>允许使用的应用</h3>
              <div class="app-list">
                <div v-for="app in parentSettings.allowedApps" :key="app" class="app-item">
                  {{ app }}
                  <button class="remove-app">×</button>
                </div>
                <button class="add-app">+ 添加应用</button>
              </div>
            </div>
            
            <div class="form-section">
              <h3>屏幕时间限制</h3>
              <div class="form-group">
                <label for="screen-time">每日屏幕时间 (分钟)</label>
                <input 
                  type="number" 
                  id="screen-time" 
                  v-model.number="parentSettings.screenTimeLimit"
                  min="0"
                  max="480"
                />
              </div>
            </div>
            
            <div class="form-section">
              <h3>作息时间</h3>
              <div class="time-settings">
                <div class="form-group">
                  <label for="bedtime">就寝时间</label>
                  <input type="time" id="bedtime" v-model="parentSettings.bedtime" />
                </div>
                <div class="form-group">
                  <label for="wakeup-time">起床时间</label>
                  <input type="time" id="wakeup-time" v-model="parentSettings.wakeupTime" />
                </div>
              </div>
            </div>
            
            <button class="save-settings" @click="saveParentSettings">保存设置</button>
          </div>
        </div>
        
        <!-- 警告管理页面 -->
        <div v-else-if="activeModule === 'warnings'" class="module-content">
          <h2 class="module-title">警告管理</h2>
          
          <div class="warnings-list">
            <div class="warning-item" v-for="warning in warnings" :key="warning.id">
              <div class="warning-header">
                <span class="warning-type">{{ warning.type }}</span>
                <span class="warning-time">{{ warning.time }}</span>
              </div>
              <div class="warning-status" :class="warning.status === '已处理' ? 'resolved' : 'pending'">
                {{ warning.status }}
              </div>
              <button class="warning-action">
                {{ warning.status === '已处理' ? '查看详情' : '标记为已处理' }}
              </button>
            </div>
            
            <div v-if="warnings.length === 0" class="no-warnings">
              <p>暂无警告信息</p>
            </div>
          </div>
        </div>
      </main>
    </div>
    
    <!-- 帮助模态框 -->
    <div v-if="helpModalVisible" class="modal-overlay" @click="closeHelpModal">
      <div class="modal-content" @click.stop>
        <div class="modal-header">
          <h2>系统帮助说明</h2>
          <button class="modal-close" @click="closeHelpModal">×</button>
        </div>
        <div class="modal-body">
          <h3>系统功能介绍</h3>
          <ul>
            <li><strong>实时监控：</strong>查看摄像头实时画面和环境数据（温度、湿度、噪音）</li>
            <li><strong>数据分析：</strong>查看儿童的活动量、情绪分析和睡眠模式图表</li>
            <li><strong>家长监控：</strong>设置允许使用的应用、屏幕时间限制和作息时间</li>
            <li><strong>警告管理：</strong>查看和处理系统生成的各种警告信息</li>
          </ul>
          
          <h3>使用说明</h3>
          <p>1. 使用左侧导航菜单切换不同功能模块</p>
          <p>2. 实时监控页面会每5秒自动刷新一次环境数据</p>
          <p>3. 家长监控设置需要点击"保存设置"按钮才能生效</p>
          <p>4. 警告信息可以标记为已处理</p>
          
          <h3>注意事项</h3>
          <p>1. 请确保摄像头和传感器设备正常连接</p>
          <p>2. 定期检查警告信息，及时处理异常情况</p>
          <p>3. 合理设置屏幕时间限制，保护儿童视力</p>
        </div>
        <div class="modal-footer">
          <button class="modal-button" @click="closeHelpModal">关闭</button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.dashboard-container {
  width: 100%;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background-color: #f5f5f5;
}

/* 顶部导航栏 */
.dashboard-header {
  background-color: #646cff;
  color: white;
  padding: 1rem 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.system-title {
  margin: 0;
  font-size: 1.5rem;
}

.help-button {
  background-color: rgba(255, 255, 255, 0.2);
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 8px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  transition: background-color 0.25s;
}

.help-button:hover {
  background-color: rgba(255, 255, 255, 0.3);
}

.help-icon {
  font-size: 1.2rem;
}

/* 主内容区域 */
.dashboard-main {
  display: flex;
  flex: 1;
  overflow: hidden;
}

/* 左侧导航菜单 */
.sidebar {
  width: 200px;
  background-color: #fff;
  border-right: 1px solid #eee;
  padding: 1rem 0;
}

.menu-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.menu-item {
  padding: 0.75rem 1.5rem;
  cursor: pointer;
  transition: background-color 0.25s;
  border-left: 3px solid transparent;
}

.menu-item:hover {
  background-color: #f0f0f0;
}

.menu-item.active {
  background-color: #e6e8ff;
  border-left-color: #646cff;
  font-weight: 500;
}

/* 右侧内容区域 */
.content-area {
  flex: 1;
  padding: 2rem;
  overflow-y: auto;
}

.module-content {
  background-color: #fff;
  border-radius: 12px;
  padding: 2rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
}

.module-title {
  margin-top: 0;
  color: #333;
  margin-bottom: 2rem;
}

/* 监控页面样式 */
.monitoring-grid {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 2rem;
}

.camera-container {
  background-color: #f9f9f9;
  border-radius: 8px;
  padding: 1rem;
}

.camera-feed {
  position: relative;
  background-color: #000;
  border-radius: 8px;
  padding-bottom: 56.25%; /* 16:9 宽高比 */
}

.camera-placeholder {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  color: #666;
}

.camera-icon {
  font-size: 4rem;
  margin-bottom: 1rem;
}

.camera-status {
  position: absolute;
  top: 1rem;
  right: 1rem;
  padding: 0.25rem 0.75rem;
  border-radius: 4px;
  font-size: 0.875rem;
  font-weight: 500;
}

.camera-status.online {
  background-color: #dcfce7;
  color: #166534;
}

.camera-status.offline {
  background-color: #fee2e2;
  color: #991b1b;
}

.environment-data {
  background-color: #f9f9f9;
  border-radius: 8px;
  padding: 1rem;
}

.data-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
  margin-top: 1rem;
}

.data-card {
  background-color: #fff;
  padding: 1rem;
  border-radius: 8px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.data-label {
  display: block;
  font-size: 0.875rem;
  color: #666;
  margin-bottom: 0.5rem;
}

.data-value {
  display: block;
  font-size: 1.5rem;
  font-weight: 500;
  color: #333;
}

/* 数据分析页面样式 */
.analysis-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

.analysis-card {
  background-color: #f9f9f9;
  border-radius: 8px;
  padding: 1.5rem;
}

.chart-placeholder {
  background-color: #fff;
  border-radius: 8px;
  padding: 2rem;
  margin-top: 1rem;
  text-align: center;
  min-height: 200px;
  display: flex;
  justify-content: center;
  align-items: center;
  color: #666;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

/* 家长监控页面样式 */
.settings-form {
  max-width: 800px;
}

.form-section {
  margin-bottom: 2rem;
  padding-bottom: 1.5rem;
  border-bottom: 1px solid #eee;
}

.form-section:last-child {
  border-bottom: none;
  margin-bottom: 0;
  padding-bottom: 0;
}

.app-list {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  margin-top: 1rem;
}

.app-item {
  background-color: #e6e8ff;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.remove-app {
  background-color: transparent;
  border: none;
  color: #646cff;
  font-size: 1.2rem;
  cursor: pointer;
  padding: 0;
  width: 20px;
  height: 20px;
  display: flex;
  justify-content: center;
  align-items: center;
  border-radius: 50%;
  transition: background-color 0.25s;
}

.remove-app:hover {
  background-color: rgba(100, 108, 255, 0.1);
}

.add-app {
  background-color: #f0f0f0;
  border: 2px dashed #ccc;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  cursor: pointer;
  transition: all 0.25s;
}

.add-app:hover {
  background-color: #e0e0e0;
  border-color: #999;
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

.form-group input {
  width: 100%;
  max-width: 300px;
  padding: 0.5rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
}

.time-settings {
  display: flex;
  gap: 2rem;
  flex-wrap: wrap;
}

.save-settings {
  background-color: #646cff;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.25s;
}

.save-settings:hover {
  background-color: #535bf2;
}

/* 警告管理页面样式 */
.warnings-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.warning-item {
  background-color: #f9f9f9;
  border-radius: 8px;
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  position: relative;
}

.warning-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.warning-type {
  font-weight: 500;
  font-size: 1.125rem;
}

.warning-time {
  color: #666;
  font-size: 0.875rem;
}

.warning-status {
  padding: 0.25rem 0.75rem;
  border-radius: 4px;
  font-size: 0.875rem;
  font-weight: 500;
  align-self: flex-start;
}

.warning-status.pending {
  background-color: #fef3c7;
  color: #92400e;
}

.warning-status.resolved {
  background-color: #dcfce7;
  color: #166534;
}

.warning-action {
  align-self: flex-end;
  background-color: #646cff;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 6px;
  cursor: pointer;
  transition: background-color 0.25s;
}

.warning-action:hover {
  background-color: #535bf2;
}

.no-warnings {
  text-align: center;
  padding: 3rem;
  color: #666;
  background-color: #f9f9f9;
  border-radius: 8px;
}

/* 帮助模态框样式 */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-content {
  background-color: #fff;
  border-radius: 12px;
  max-width: 800px;
  width: 90%;
  max-height: 80vh;
  overflow-y: auto;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem 2rem;
  border-bottom: 1px solid #eee;
}

.modal-header h2 {
  margin: 0;
  color: #333;
}

.modal-close {
  background-color: transparent;
  border: none;
  font-size: 2rem;
  cursor: pointer;
  color: #666;
  padding: 0;
  width: 30px;
  height: 30px;
  display: flex;
  justify-content: center;
  align-items: center;
  border-radius: 4px;
  transition: background-color 0.25s;
}

.modal-close:hover {
  background-color: #f0f0f0;
}

.modal-body {
  padding: 2rem;
  line-height: 1.6;
}

.modal-body h3 {
  margin-top: 1.5rem;
  margin-bottom: 1rem;
  color: #333;
}

.modal-body ul {
  padding-left: 1.5rem;
}

.modal-body li {
  margin-bottom: 0.5rem;
}

.modal-footer {
  padding: 1.5rem 2rem;
  border-top: 1px solid #eee;
  text-align: right;
}

.modal-button {
  background-color: #646cff;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-size: 1rem;
  cursor: pointer;
  transition: background-color 0.25s;
}

.modal-button:hover {
  background-color: #535bf2;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .dashboard-main {
    flex-direction: column;
  }
  
  .sidebar {
    width: 100%;
    border-right: none;
    border-bottom: 1px solid #eee;
  }
  
  .menu-list {
    display: flex;
    overflow-x: auto;
  }
  
  .menu-item {
    white-space: nowrap;
    border-left: none;
    border-bottom: 3px solid transparent;
  }
  
  .menu-item.active {
    border-left: none;
    border-bottom-color: #646cff;
  }
  
  .monitoring-grid {
    grid-template-columns: 1fr;
  }
  
  .analysis-grid {
    grid-template-columns: 1fr;
  }
}
</style>