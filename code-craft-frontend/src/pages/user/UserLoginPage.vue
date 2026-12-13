<template>
  <div id="userLoginPage">
    <div class="login-container">
      <!-- 左侧装饰区域 -->
      <div class="decoration-panel">
        <div class="decoration-content">
          <div class="floating-shapes">
            <div class="shape shape-1"></div>
            <div class="shape shape-2"></div>
            <div class="shape shape-3"></div>
            <div class="shape shape-4"></div>
          </div>
          <div class="brand-section">
            <h2 class="brand-title">EduCraft AI</h2>
            <p class="brand-desc">面向课程主页与教学内容展示的应用生成平台</p>
            <div class="feature-list">
              <div class="feature-item">
                <RocketOutlined class="feature-icon" />
                <span>课程生成</span>
              </div>
              <div class="feature-item">
                <ThunderboltOutlined class="feature-icon" />
                <span>快速部署</span>
              </div>
              <div class="feature-item">
                <SafetyOutlined class="feature-icon" />
                <span>多轮修改</span>
              </div>
            </div>
          </div>
        </div>
      </div>
      <!-- 右侧表单区域 -->
      <div class="form-panel">
        <div class="form-card">
          <div class="form-header">
            <h2 class="title">欢迎回来</h2>
            <div class="desc">登录后继续生成课程主页、实验指导页与活动专题页</div>
          </div>
          <a-form :model="formState" name="basic" autocomplete="off" @finish="handleSubmit">
            <a-form-item name="userAccount" :rules="[{ required: true, message: '请输入账号' }]">
              <a-input v-model:value="formState.userAccount" placeholder="请输入账号" size="large">
                <template #prefix>
                  <UserOutlined class="input-icon" />
                </template>
              </a-input>
            </a-form-item>
            <a-form-item
              name="userPassword"
              :rules="[
                { required: true, message: '请输入密码' },
                { min: 8, message: '密码长度不能小于 8 位' },
              ]"
            >
              <a-input-password
                v-model:value="formState.userPassword"
                placeholder="请输入密码"
                size="large"
              >
                <template #prefix>
                  <LockOutlined class="input-icon" />
                </template>
              </a-input-password>
            </a-form-item>
            <div class="tips">
              没有账号？
              <RouterLink to="/user/register" class="register-link">立即注册</RouterLink>
            </div>
            <a-form-item>
              <a-button type="primary" html-type="submit" class="submit-btn" size="large">
                登录
              </a-button>
            </a-form-item>
          </a-form>
        </div>
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { userLogin } from '@/api/userController.ts'
import { useLoginUserStore } from '@/stores/loginUser.ts'
import { useRouter } from 'vue-router'
import { message } from 'ant-design-vue'
import { UserOutlined, LockOutlined, RocketOutlined, ThunderboltOutlined, SafetyOutlined } from '@ant-design/icons-vue'

const formState = reactive<API.UserLoginRequest>({
  userAccount: '',
  userPassword: '',
})

const router = useRouter()
const loginUserStore = useLoginUserStore()

const handleSubmit = async (values: any) => {
  const res = await userLogin(values)
  if (res.data.code === 0 && res.data.data) {
    await loginUserStore.fetchLoginUser()
    message.success('登录成功')
    router.push({
      path: '/',
      replace: true,
    })
  } else {
    message.error('登录失败，' + res.data.message)
  }
}
</script>

<style scoped>
#userLoginPage {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background:
    radial-gradient(circle at 18% 20%, rgba(180, 106, 61, 0.1), transparent 24%),
    linear-gradient(135deg, #f7f4ee 0%, #f2ece3 45%, #edf1ef 100%);
  padding: 20px;
}

.login-container {
  display: flex;
  width: 100%;
  max-width: 1000px;
  min-height: 600px;
  background: rgba(255, 255, 255, 0.72);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-radius: 24px;
  overflow: hidden;
  border: 1px solid rgba(90, 74, 58, 0.08);
  box-shadow: 0 28px 80px rgba(76, 60, 42, 0.12);
}

/* 左侧装饰区域 */
.decoration-panel {
  flex: 1;
  background: linear-gradient(135deg, rgba(180, 106, 61, 0.12) 0%, rgba(215, 195, 167, 0.18) 100%);
  position: relative;
  overflow: hidden;
  display: none;
}

@media (min-width: 768px) {
  .decoration-panel {
    display: flex;
    align-items: center;
    justify-content: center;
  }
}

.decoration-content {
  position: relative;
  z-index: 2;
  text-align: center;
  padding: 40px;
  color: #2f2a24;
}

.floating-shapes {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  overflow: hidden;
}

.shape {
  position: absolute;
  border-radius: 50%;
  animation: float 6s ease-in-out infinite;
}

.shape-1 {
  width: 100px;
  height: 100px;
  background: rgba(180, 106, 61, 0.08);
  top: 10%;
  left: 10%;
  animation-delay: 0s;
}

.shape-2 {
  width: 150px;
  height: 150px;
  background: rgba(215, 195, 167, 0.18);
  top: 60%;
  right: 10%;
  animation-delay: 2s;
}

.shape-3 {
  width: 80px;
  height: 80px;
  background: rgba(180, 106, 61, 0.12);
  bottom: 20%;
  left: 20%;
  animation-delay: 4s;
}

.shape-4 {
  width: 60px;
  height: 60px;
  background: rgba(255, 255, 255, 0.4);
  top: 30%;
  right: 30%;
  animation-delay: 1s;
}

@keyframes float {
  0%, 100% {
    transform: translateY(0) rotate(0deg);
  }
  50% {
    transform: translateY(-20px) rotate(10deg);
  }
}

.brand-section {
  position: relative;
  z-index: 2;
}

.brand-title {
  font-size: 32px;
  font-weight: 700;
  margin-bottom: 12px;
  color: #2f2a24;
}

.brand-desc {
  font-size: 16px;
  color: #6d6458;
  margin-bottom: 40px;
}

.feature-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
  align-items: center;
}

.feature-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 24px;
  background: rgba(255, 255, 255, 0.62);
  border-radius: 30px;
  backdrop-filter: blur(10px);
  transition: var(--transition);
  color: #3f382f;
  box-shadow: 0 0 0 1px rgba(90, 74, 58, 0.06);
}

.feature-item:hover {
  background: rgba(255, 255, 255, 0.82);
  transform: translateX(5px);
}

.feature-icon {
  font-size: 20px;
}

/* 右侧表单区域 */
.form-panel {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 40px;
}

.form-card {
  width: 100%;
  max-width: 380px;
}

.form-header {
  text-align: center;
  margin-bottom: 32px;
}

.title {
  font-size: 28px;
  font-weight: 600;
  margin-bottom: 8px;
  background: var(--primary-gradient);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.desc {
  color: #333333;
  font-size: 14px;
  font-weight: 500;
}

.input-icon {
  color: #333333;
}

:deep(.ant-input-affix-wrapper),
:deep(.ant-input) {
  border-radius: 12px;
  border: 1px solid #e8e8e8;
  transition: var(--transition);
}

:deep(.ant-input-affix-wrapper:hover),
:deep(.ant-input:hover) {
  border-color: #667eea;
}

:deep(.ant-input-affix-wrapper-focused),
:deep(.ant-input:focus) {
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.tips {
  text-align: center;
  color: #333333;
  font-size: 13px;
  margin-bottom: 16px;
  font-weight: 500;
}

.register-link {
  color: #667eea;
  font-weight: 500;
  text-decoration: none;
  transition: var(--transition);
}

.register-link:hover {
  color: #764ba2;
}

.submit-btn {
  width: 100%;
  height: 48px;
  border-radius: 12px;
  font-size: 16px;
  font-weight: 500;
  background: var(--primary-gradient);
  border: none;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
  transition: var(--transition);
}

.submit-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 25px rgba(102, 126, 234, 0.5);
}

@media (max-width: 768px) {
  .login-container {
    max-width: 450px;
    min-height: auto;
  }
}

#userLoginPage {
  background:
    radial-gradient(circle at 12% 14%, rgba(201, 100, 66, 0.1), transparent 26%),
    var(--parchment);
}

.login-container {
  background: var(--ivory);
  border: 1px solid var(--border-cream);
  box-shadow: var(--shadow-xl);
}

.decoration-panel {
  background: var(--near-black);
}

.decoration-panel::after {
  content: '';
  position: absolute;
  width: 260px;
  height: 260px;
  left: -70px;
  bottom: -80px;
  border: 1px solid rgba(201, 100, 66, 0.38);
  border-radius: 45% 55% 50% 50%;
}

.shape {
  background: rgba(201, 100, 66, 0.16);
  border: 1px solid rgba(250, 249, 245, 0.08);
}

.brand-title,
.title {
  font-family: var(--font-serif);
  font-weight: 500;
}

.brand-title {
  color: var(--ivory);
  text-shadow: none;
}

.brand-desc {
  color: var(--warm-silver);
}

.feature-item {
  background: var(--dark-surface);
  color: var(--warm-silver);
  border: 1px solid rgba(250, 249, 245, 0.08);
}

.feature-item:hover {
  background: #3d3d3a;
  transform: translateX(4px);
}

.form-panel {
  background: var(--ivory);
}

.title {
  font-size: 34px;
  background: none;
  -webkit-text-fill-color: var(--near-black);
  color: var(--near-black);
}

.desc,
.tips,
.input-icon {
  color: var(--olive-gray);
}

.register-link {
  color: var(--primary);
}

.register-link:hover {
  color: var(--primary-dark);
}

:deep(.ant-input-affix-wrapper:hover),
:deep(.ant-input:hover) {
  border-color: var(--ring-warm);
}

:deep(.ant-input-affix-wrapper-focused),
:deep(.ant-input:focus) {
  border-color: var(--focus-blue);
  box-shadow: 0 0 0 3px rgba(56, 152, 236, 0.14);
}

.submit-btn {
  background: var(--primary);
  box-shadow: 0 0 0 1px var(--primary);
}

.submit-btn:hover {
  background: var(--primary-dark);
  box-shadow: 0 0 0 1px var(--primary-dark);
}
</style>
