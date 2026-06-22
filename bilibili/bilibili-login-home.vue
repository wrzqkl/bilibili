<template>
  <div class="app">
    <!-- ===== 登录遮罩 ===== -->
    <div id="login-overlay" :class="{ hide: isLoggedIn }">
      <div class="login-wrapper">
        <div class="login-header">
          <div class="logo"><span class="icon-bili">▶</span>哔哩哔哩</div>
          <div class="subtitle">(゜-゜)つロ 干杯~</div>
        </div>
        <div class="tab-bar" id="loginTabBar">
          <button
            class="tab"
            :class="{ active: loginTab === 'qr' }"
            @click="switchLoginTab('qr')"
          >扫码登录</button>
          <button
            class="tab"
            :class="{ active: loginTab === 'pwd' }"
            @click="switchLoginTab('pwd')"
          >账号登录</button>
        </div>

        <!-- 扫码面板 -->
        <div class="panel" :class="{ active: loginTab === 'qr' }" id="qr-panel">
          <div class="qr-panel">
            <div class="qr-box">
              <div class="qr-placeholder" v-show="!qrGenerated">
                <span class="qr-icon">📱</span><span>请使用手机客户端扫码</span>
              </div>
              <canvas ref="qrCanvasRef" width="150" height="150" v-show="qrGenerated"></canvas>
            </div>
            <p class="qr-tip">打开 <strong>哔哩哔哩App</strong><br>点击「我的」→ 右上角扫码图标</p>
          </div>
        </div>

        <!-- 账号登录面板 -->
        <div class="panel" :class="{ active: loginTab === 'pwd' }" id="pwd-panel">
          <form id="loginForm" novalidate autocomplete="off" @submit.prevent="handleLogin">
            <!-- 欺骗浏览器密码管理器 -->
            <input type="text" style="display:none" aria-hidden="true">
            <input type="password" style="display:none" aria-hidden="true">

            <!-- 用户名 -->
            <div class="form-group">
              <label for="username">用户名</label>
              <div class="input-wrap">
                <input
                  type="text"
                  id="username"
                  v-model="loginFormData.username"
                  placeholder="请输入用户名"
                  maxlength="32"
                  autocomplete="off"
                  :style="{ borderColor: errorFields.username ? '#ff4d4f' : 'transparent' }"
                  @input="errorFields.username = false"
                  @keydown.enter.prevent="focusAccount"
                >
              </div>
            </div>

            <!-- 手机号/邮箱 -->
            <div class="form-group">
              <label for="account">手机号 / 邮箱</label>
              <div class="input-wrap">
                <input
                  type="text"
                  id="account"
                  ref="accountInputRef"
                  v-model="loginFormData.account"
                  placeholder="请输入手机号或邮箱"
                  maxlength="64"
                  autocomplete="off"
                  :style="{ borderColor: errorFields.account ? '#ff4d4f' : 'transparent' }"
                  @input="errorFields.account = false"
                  @keydown.enter.prevent="focusPassword"
                >
              </div>
            </div>

            <!-- 密码 -->
            <div class="form-group">
              <label for="password">密码</label>
              <div class="input-wrap">
                <input
                  :type="passwordFieldType"
                  id="password"
                  ref="passwordInputRef"
                  v-model="loginFormData.password"
                  placeholder="请输入密码"
                  maxlength="32"
                  autocomplete="new-password"
                  :style="{ borderColor: errorFields.password ? '#ff4d4f' : 'transparent' }"
                  @input="errorFields.password = false"
                  @keydown.enter.prevent="handleLogin"
                >
                <button type="button" class="toggle-pwd" @click="togglePassword">{{ passwordFieldType === 'password' ? '👁' : '🙈' }}</button>
              </div>
            </div>

            <div class="form-extra">
              <label class="remember">
                <input type="checkbox" v-model="rememberMe"><span class="check-box"></span>记住密码
              </label>
              <a class="forgot" href="https://passport.bilibili.com/login#/forget-password" target="_blank" rel="noopener noreferrer" @click="showToastMsg('正在前往密码找回页面...')">忘记密码？</a>
            </div>
            <button type="submit" class="btn-login" :class="{ loading: loginLoading }">
              <span class="btn-text">登 录</span><span class="spinner"></span>
            </button>
          </form>
        </div>

        <div class="third-party">
          <div class="divider"><span>其他方式登录</span></div>
          <div class="social-icons">
            <a class="social-btn" href="https://passport.bilibili.com/login?oauth=wechat" target="_blank" rel="noopener noreferrer" title="微信登录" @click="showToastMsg('正在跳转到微信登录...')">💬</a>
            <a class="social-btn" href="https://passport.bilibili.com/login?oauth=qq" target="_blank" rel="noopener noreferrer" title="QQ登录" @click="showToastMsg('正在跳转到QQ登录...')">🐧</a>
            <a class="social-btn" href="https://passport.bilibili.com/login?oauth=weibo" target="_blank" rel="noopener noreferrer" title="微博登录" @click="showToastMsg('正在跳转到微博登录...')">📢</a>
            <a class="social-btn" href="https://passport.bilibili.com/login?oauth=apple" target="_blank" rel="noopener noreferrer" title="Apple登录" @click="showToastMsg('正在跳转到Apple登录...')">🍎</a>
          </div>
        </div>
        <div class="register-entry">还没有账号？<a href="https://passport.bilibili.com/register/phone" target="_blank" rel="noopener noreferrer" @click="showToastMsg('正在前往注册页面...')">立即注册</a></div>
      </div>
    </div>

    <!-- ===== 原有首页 ===== -->
    <div class="header">
      <div class="logo"><span class="icon">▶</span> 哔哩哔哩</div>
      <div class="actions">
        <a href="https://search.bilibili.com/" target="_blank" rel="noopener noreferrer">🔍</a>
        <a href="https://space.bilibili.com/" target="_blank" rel="noopener noreferrer">👤</a>
      </div>
    </div>

    <div class="category-scroll" id="categoryScroll">
      <span
        v-for="cat in categories"
        :key="cat.key"
        class="chip"
        :class="{ active: currentCategory === cat.key }"
        @click="switchCategory(cat.key)"
      >{{ cat.label }}</span>
    </div>

    <div class="feed" id="feed" ref="feedRef" @scroll="updateBackToTopVisibility">
      <!-- Banner 轮播（仅推荐页） -->
      <div v-if="currentCategory === 'recommend' && filteredVideoList.length > 0" class="banner-carousel" id="bannerCarousel" ref="bannerCarouselRef" @mouseenter="stopAutoPlay" @mouseleave="startAutoPlay">
        <div class="banner-track" id="bannerTrack" :style="{ transform: `translateX(-${bannerIndex * 100}%)` }">
          <a
            v-for="(banner, idx) in banners"
            :key="idx"
            class="banner-slide"
            :href="banner.url"
            target="_blank"
            rel="noopener noreferrer"
            @click.prevent="(e) => openBannerVideo(banner, e)"
          >
            <img :src="banner.img" :alt="banner.alt" loading="lazy" class="cover-img" :data-bvid="banner.bvid">
            <div class="banner-overlay"><span class="banner-title">{{ banner.title }}</span></div>
          </a>
        </div>
        <div class="banner-dots" id="bannerDots">
          <span
            v-for="(banner, idx) in banners"
            :key="idx"
            class="dot"
            :class="{ active: bannerIndex === idx }"
            @click="goToBanner(idx)"
          ></span>
        </div>
        <button class="banner-btn banner-btn-prev" @click="prevBanner">‹</button>
        <button class="banner-btn banner-btn-next" @click="nextBanner">›</button>
      </div>

      <!-- 视频列表 -->
      <div v-if="filteredVideoList.length > 0" class="video-list">
        <div
          v-for="video in filteredVideoList"
          :key="video.id"
          class="video-card"
          :class="{ removing: removingIds.has(video.id) }"
          :data-id="video.id"
          @click="(e) => handleVideoCardClick(video, e)"
        >
          <div class="thumb">
            <img :src="getCoverSrc(video)" alt="封面" loading="lazy" class="cover-img" :data-bvid="getBvid(video.url)" :data-cat="video.cat" referrerpolicy="no-referrer">
            <span class="duration">{{ video.duration }}</span>
            <span class="play-badge">▶ {{ video.views }}</span>
          </div>
          <div class="info">
            <div class="title">{{ video.title }}</div>
            <div class="meta">
              <div>👤 {{ video.author }}</div>
              <div class="stats"><span>▶ {{ video.views }}</span><span>💬 {{ video.danmaku }}</span></div>
            </div>
          </div>
          <button class="delete-btn" :data-id="video.id" title="不感兴趣" @click.stop="showModal(video)">✕</button>
        </div>
      </div>

      <!-- 空状态 -->
      <div v-else class="empty-state">
        <span class="empty-icon">📭</span>
        <div class="empty-title">暂无{{ currentCategoryLabel }}内容</div>
        <div class="empty-desc">换个分类看看其他视频吧</div>
      </div>

      <!-- 回到顶部 -->
      <div class="back-to-top-wrapper">
        <button class="back-to-top" :class="{ show: showBackToTop }" @click="scrollToTop" aria-label="回到顶部">
          <span class="arrow-up">⬆</span>
        </button>
      </div>
    </div>

    <div class="bottom-nav">
      <span class="nav-item active"><span class="nav-icon">🏠</span>首页</span>
      <a class="nav-item" href="https://search.bilibili.com/" target="_blank" rel="noopener noreferrer"><span class="nav-icon">🔍</span>搜索</a>
      <a class="nav-item" href="https://www.bilibili.com/v/popular/" target="_blank" rel="noopener noreferrer"><span class="nav-icon">🔥</span>热门</a>
      <a class="nav-item" href="https://message.bilibili.com/" target="_blank" rel="noopener noreferrer"><span class="nav-icon">💬</span>消息</a>
      <a class="nav-item" href="https://space.bilibili.com/" target="_blank" rel="noopener noreferrer"><span class="nav-icon">👤</span>我的</a>
    </div>

    <!-- PC端详情页背景遮罩 -->
    <div class="vd-backdrop" :class="{ show: isDetailOpen }" @click="closeVideoDetail"></div>

    <!-- ========== 视频详情页 ========== -->
    <div class="video-detail-page" :class="{ open: isDetailOpen }" id="videoDetailPage">
      <div class="vd-header" :class="{ scrolled: vdHeaderScrolled }" id="vdHeader">
        <button class="vd-back" @click="closeVideoDetail" title="返回"></button>
        <span class="vd-title" id="vdTitle">{{ currentVideo?.title || '视频详情' }}</span>
      </div>
      <div class="vd-scroll" id="vdScroll" ref="vdScrollRef" @scroll="onVdScroll">
        <div class="vd-player-wrap" id="vdPlayerWrap" :class="{ playing: vdPlayerLoaded }">
          <img class="vd-player-poster" id="vdPoster" :src="vdPosterSrc" alt="" referrerpolicy="no-referrer">
          <iframe id="vdPlayer" :src="vdPlayerUrl" allow="autoplay; fullscreen" allowfullscreen @load="onVdPlayerLoad"></iframe>
        </div>
        <div class="vd-info">
          <div class="vd-title-main" id="vdTitleMain">{{ currentVideo?.title }}</div>
          <div class="vd-stats" id="vdStats">
            <span v-if="currentVideo">▶ {{ currentVideo.views }}</span>
            <span v-if="currentVideo">💬 {{ currentVideo.danmaku }}</span>
            <span v-if="currentVideo">⏱ {{ currentVideo.duration }}</span>
          </div>
          <div class="vd-author-card">
            <div class="vd-avatar" id="vdAvatar">{{ currentVideo?.author?.charAt(0) }}</div>
            <span class="vd-author-name" id="vdAuthorName">{{ currentVideo?.author }}</span>
            <button class="vd-follow-btn" :class="{ followed: isFollowed }" @click="toggleFollow">
              {{ isFollowed ? '✓ 已关注' : '+ 关注' }}
            </button>
          </div>
          <div class="vd-actions">
            <button class="vd-act" :class="{ liked: isLiked }" @click="toggleLike">
              <span class="vd-act-icon">👍</span><span>点赞</span>
            </button>
            <button class="vd-act" :class="{ coined: isCoined }" @click="toggleCoin">
              <span class="vd-act-icon">🪙</span><span>投币</span>
            </button>
            <button class="vd-act" :class="{ faved: isFaved }" @click="toggleFav">
              <span class="vd-act-icon">⭐</span><span>收藏</span>
            </button>
            <button class="vd-act" @click="showShareSheet">
              <span class="vd-act-icon">↗</span><span>分享</span>
            </button>
          </div>
          <div class="vd-desc" id="vdDesc">
            <p style="margin-top:4px" v-if="currentVideo">{{ currentVideo.title }}</p>
          </div>
        </div>
        <div class="vd-related" id="vdRelated">
          <div class="vd-related-title">相关推荐</div>
          <div
            v-for="rv in relatedVideos"
            :key="rv.id"
            class="vd-related-item"
            @click="openVideoDetail(rv)"
          >
            <img class="vd-related-thumb" :src="getCoverSrc(rv)" :alt="rv.title" loading="lazy" :data-bvid="getBvid(rv.url)" :data-cat="rv.cat" referrerpolicy="no-referrer">
            <div class="vd-related-info">
              <div class="rtitle">{{ rv.title }}</div>
              <div class="rmeta">👤 {{ rv.author }} · ▶ {{ rv.views }}</div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 分享浮层 -->
    <div class="vd-mask" :class="{ show: shareSheetOpen }" @click="hideShareSheet"></div>
    <div class="vd-share-sheet" :class="{ open: shareSheetOpen }" id="vdShareSheet">
      <div class="vd-share-title">分享到</div>
      <div class="vd-share-row">
        <button class="vd-share-item" @click="shareTo('wechat')"><span class="vd-share-icon">💬</span>微信</button>
        <button class="vd-share-item" @click="shareTo('weibo')"><span class="vd-share-icon">📢</span>微博</button>
        <button class="vd-share-item" @click="shareTo('qq')"><span class="vd-share-icon">🐧</span>QQ</button>
        <button class="vd-share-item" @click="shareTo('link')"><span class="vd-share-icon">🔗</span>复制链接</button>
      </div>
      <button class="vd-share-cancel" @click="hideShareSheet">取消</button>
    </div>
  </div>

  <!-- 轻量登录toast -->
  <div class="login-toast" :class="toastClasses">{{ toastMessage }}</div>

  <!-- 删除确认弹窗 -->
  <div class="modal-overlay" :class="{ show: modalVisible }" @click.self="hideModal">
    <div class="modal-box">
      <span class="modal-icon">🤔</span>
      <div class="modal-title">确定要删除吗？</div>
      <div class="modal-desc">删除后我们会减少此类推荐</div>
      <div class="modal-actions">
        <button class="modal-cancel" @click="hideModal">取消</button>
        <button class="modal-confirm" @click="confirmDelete">确定删除</button>
      </div>
    </div>
  </div>

  <!-- 删除成功toast -->
  <div class="toast" :class="{ show: deleteToastVisible }">
    <span class="toast-icon">👌</span>
    <div>已减少此类推荐</div>
    <div class="toast-sub">我们会优化你的推荐内容</div>
  </div>
</template>

<script setup>
import { ref, reactive, computed, watch, onMounted, nextTick } from 'vue'

// ================================================================
// ★★★ 账号数据库 ★★★
// ================================================================
const userDatabase = {
  test: { account: '111111', password: '123456' },
  '王润姿': { account: '2312505003', password: '123456' },
  '郭瑾涵': { account: '2312505005', password: '123456' },
  '李睿': { account: '2312505039', password: '123456' },
  '李一佳': { account: '2312505047', password: '123456' },
  '袁冶': { account: '2312505002', password: '123456' },
}

// ========== 登录模块状态 ==========
const isLoggedIn = ref(false)
const loginTab = ref('pwd')
const qrGenerated = ref(false)
const loginLoading = ref(false)
const passwordFieldType = ref('password')
const rememberMe = ref(false)
const loginFormData = reactive({
  username: '',
  account: '',
  password: '',
})
const errorFields = reactive({
  username: false,
  account: false,
  password: false,
})

// Toast
const toastMessage = ref('')
const toastType = ref('')
const toastVisible = ref(false)
let toastTimer = null

const toastClasses = computed(() => {
  return [
    toastVisible.value ? 'show' : '',
    toastType.value,
  ]
})

function showLoginToast(msg, type = '') {
  clearTimeout(toastTimer)
  toastMessage.value = msg
  toastType.value = type
  toastVisible.value = true
  toastTimer = setTimeout(() => {
    toastVisible.value = false
  }, 2200)
}

// 模板refs
const qrCanvasRef = ref(null)
const accountInputRef = ref(null)
const passwordInputRef = ref(null)

function focusAccount() {
  accountInputRef.value?.focus()
}
function focusPassword() {
  passwordInputRef.value?.focus()
}

function togglePassword() {
  passwordFieldType.value = passwordFieldType.value === 'password' ? 'text' : 'password'
}

function switchLoginTab(tab) {
  loginTab.value = tab
  if (tab === 'qr') {
    nextTick(generateQR)
  }
}

// ★★★ 验证登录 ★★★
function validateLogin(username, account, password) {
  if (!username) return { success: false, msg: '请填写用户名' }
  if (!account) return { success: false, msg: '请填写手机号或邮箱' }
  if (!password) return { success: false, msg: '请填写密码' }
  if (!userDatabase.hasOwnProperty(username)) return { success: false, msg: '用户名不存在，请检查后重试' }
  const user = userDatabase[username]
  if (user.account !== account) return { success: false, msg: '手机号/邮箱与用户名不匹配，请检查后重试' }
  if (user.password !== password) return { success: false, msg: '密码错误，请重新输入' }
  return { success: true, msg: '登录成功！' }
}

function handleLogin() {
  errorFields.username = false
  errorFields.account = false
  errorFields.password = false

  const un = loginFormData.username.trim()
  const av = loginFormData.account.trim()
  const pv = loginFormData.password

  const result = validateLogin(un, av, pv)

  if (!result.success) {
    if (result.msg.includes('用户名')) {
      errorFields.username = true
    } else if (result.msg.includes('手机号') || result.msg.includes('邮箱') || result.msg.includes('不匹配')) {
      errorFields.account = true
    } else if (result.msg.includes('密码')) {
      errorFields.password = true
    }
    showLoginToast(result.msg, 'error')
    return
  }

  loginLoading.value = true
  setTimeout(() => {
    loginLoading.value = false
    showLoginToast(result.msg + ' 🎉', 'success')
    setTimeout(() => {
      isLoggedIn.value = true
    }, 400)
  }, 800)
}

// 记住密码提示
watch(rememberMe, (val) => {
  if (val) showLoginToast('登录成功后将为您记住密码')
})

function generateQR() {
  qrGenerated.value = true
  nextTick(() => {
    const canvas = qrCanvasRef.value
    if (!canvas) return
    const ctx = canvas.getContext('2d')
    const size = 150, moduleCount = 21, moduleSize = Math.floor(size / (moduleCount + 8))
    ctx.clearRect(0, 0, size, size)
    ctx.fillStyle = '#fff'
    ctx.fillRect(0, 0, size, size)
    const offset = 4
    function drawFinder(x, y) {
      const s = moduleSize
      ctx.fillStyle = '#18191c'
      ctx.fillRect(x, y, s * 7, s * 7)
      ctx.fillStyle = '#fff'
      ctx.fillRect(x + s, y + s, s * 5, s * 5)
      ctx.fillStyle = '#18191c'
      ctx.fillRect(x + s * 2, y + s * 2, s * 3, s * 3)
      ctx.fillStyle = '#fff'
    }
    drawFinder(offset * moduleSize, offset * moduleSize)
    drawFinder((offset + 14) * moduleSize, offset * moduleSize)
    drawFinder(offset * moduleSize, (offset + 14) * moduleSize)
    ctx.fillStyle = '#18191c'
    for (let r = 0; r < moduleCount; r++) {
      for (let c = 0; c < moduleCount; c++) {
        if (r < 8 && c < 8) continue
        if (r < 8 && c >= moduleCount - 8) continue
        if (r >= moduleCount - 8 && c < 8) continue
        if (Math.random() < 0.42) {
          ctx.fillRect((c + offset) * moduleSize, (r + offset) * moduleSize, moduleSize, moduleSize)
        }
      }
    }
    const cx = size / 2, cy = size / 2, is2 = 22
    ctx.fillStyle = '#fff'
    ctx.fillRect(cx - is2, cy - is2, is2 * 2, is2 * 2)
    ctx.fillStyle = '#fb7299'
    ctx.font = 'bold 18px sans-serif'
    ctx.textAlign = 'center'
    ctx.textBaseline = 'middle'
    ctx.fillText('B', cx, cy)
  })
}

function showToastMsg(msg) {
  showLoginToast(msg)
}

// ========== 首页数据 ==========
const categories = [
  { key: 'recommend', label: '推荐' },
  { key: 'live', label: '直播' },
  { key: 'anime', label: '动画' },
  { key: 'game', label: '游戏' },
  { key: 'knowledge', label: '知识' },
  { key: 'music', label: '音乐' },
  { key: 'movie', label: '影视' },
  { key: 'tech', label: '科技' },
  { key: 'life', label: '生活' },
  { key: 'fashion', label: '时尚' },
  { key: 'food', label: '美食' },
  { key: 'sport', label: '运动' },
  { key: 'car', label: '汽车' },
]

const ORIGINAL_DATA = [
  { id: 1, title: '我们做了个不一样的拐杖...', author: '老师好我叫何同学', views: '135.7万', danmaku: '1890', cat: 'recommend', url: 'https://www.bilibili.com/video/BV17TEC6AE3Z', duration: '07:00', cover: 'https://i1.hdslb.com/bfs/archive/eba34b3f270343f2e9d00cfe39017bc85914227f.jpg' },
  { id: 2, title: '从 LLM 到 Agent Skill，一期视频带你打通底层逻辑！', author: '马克的技术工作坊', views: '117.2万', danmaku: '1632', cat: 'knowledge', url: 'https://www.bilibili.com/video/BV1E7wtzaEdq/', duration: '32:31' },
  { id: 3, title: '【原神宝箱全收集】蒙德月之六(成就数222)风息山+空之神殿/精准分类/路线规划/蒙德宝箱攻略/摹忆因子/风之印获取途径/原神6.5', author: '你的影月月', views: '144.0万', danmaku: '3311', cat: 'game', url: 'https://www.bilibili.com/video/BV1ouDbBiEWd/', duration: '00:36' },
  { id: 4, title: 'iPhone 18 Pro Max 机模上手！全新设计细节曝光：厚度测量、配色一览', author: '油管视频搬运-Apple', views: '1549', danmaku: '1', cat: 'tech', url: 'https://www.bilibili.com/video/BV1zjJ564EZc', duration: '10:22' },
  { id: 5, title: '【无 限 城 Reaction】这一战太惨烈了！又哭又笑的我像个疯子', author: '仓鼠小姐de频道', views: '46.0万', danmaku: '1380', cat: 'anime', url: 'https://www.bilibili.com/video/BV1SxE36fETR', duration: '03:16' },
  { id: 6, title: '厨师长一镜分享"青椒炒肉丝"的门门道道，收藏并学习起来', author: '美食作家王刚R', views: '259.3万', danmaku: '8218', cat: 'food', url: 'https://www.bilibili.com/video/BV1GM41157Hz', duration: '14:59' },
  { id: 7, title: '【2026LPL第二赛段】6月14日 TES vs BLG', author: '哔哩哔哩英雄联盟赛事', views: '116.1万', danmaku: '1.0万', cat: 'game', url: 'https://www.bilibili.com/video/BV1JeJw64E9d', duration: '51:11' },
  { id: 8, title: '周杰伦JAY 《晴天》 钢琴高度还原', author: 'Czzy__', views: '100.8万', danmaku: '463', cat: 'music', url: 'https://www.bilibili.com/video/BV1We4y1g7sj', duration: '04:28' },
  { id: 9, title: '2025最新Vue3+Typescript 从进阶到实战到原理教程，如果你只会 Vue2、js，赶紧来学！ Vue3入门到精通', author: 'vue3入门到精通', views: '13.1万', danmaku: '190', cat: 'knowledge', url: 'https://www.bilibili.com/video/BV1bUTYz5EiW', duration: '04:06' },
  { id: 10, title: '《崩坏：星穹铁道》昔涟角色PV——「再度和你」', author: '崩坏星穹铁道', views: '1064.0万', danmaku: '33.2万', cat: 'game', url: 'https://www.bilibili.com/video/BV1yZ1MB1Eej', duration: '03:32' },
  { id: 11, title: '《崩坏：星穹铁道》「2026星铁奇妙夜」线上音乐演出官方录播完整版', author: '崩坏星穹铁道', views: '425.1万', danmaku: '19.6万', cat: 'live', url: 'https://www.bilibili.com/video/BV16p9UBgEhT', duration: '51:30' },
  { id: 12, title: '（克利-咕咕兰）看原神4.7前瞻直播', author: '莉亚', views: '2.8万', danmaku: '60', cat: 'live', url: 'https://www.bilibili.com/video/BV1ww4m1S7Qv', duration: '55:41' },
  { id: 13, title: '这么多真的受不了啊！2026年4月新番导视！【泛式】', author: '泛式', views: '347.6万', danmaku: '2.8万', cat: 'anime', url: 'https://www.bilibili.com/video/BV1HPNgzFEoq', duration: '22:14' },
  { id: 14, title: '奥斯卡2019最佳动画短片《包宝宝》 超温情', author: '以希同学', views: '316.3万', danmaku: '5363', cat: 'anime', url: 'https://www.bilibili.com/video/BV17b41187ME', duration: '07:18' },
  { id: 15, title: '一口气看懂量子力学，量子叠加，量子纠缠，量子通信', author: '科学认识论', views: '165.1万', danmaku: '5771', cat: 'knowledge', url: 'https://www.bilibili.com/video/BV1eN4y1w7SS', duration: '17:53' },
  { id: 16, title: '路过听到有人唱林俊杰版《起风了》？？3分16秒高燃！听完直接起飞了！！！', author: '是大大龙', views: '26.0万', danmaku: '558', cat: 'music', url: 'https://www.bilibili.com/video/BV1pT411G72y', duration: '05:10' },
  { id: 17, title: '评分9.7排名第一！无数人在它身上找到了救赎之道！电影《肖申克的救赎》', author: '顾我电影', views: '815.3万', danmaku: '3.5万', cat: 'movie', url: 'https://www.bilibili.com/video/BV1Ga4y1A7e2', duration: '28:44' },
  { id: 18, title: '2026年最期待的10部华语电影，有你想看的吗？', author: '张头头A', views: '5.6万', danmaku: '169', cat: 'movie', url: 'https://www.bilibili.com/video/BV1WGB4BCE9B', duration: '06:27' },
  { id: 19, title: '【附文稿】（完整版）埃隆·马斯克2026首次访谈：探讨人工智能、机器人技术、能源、教育、寿命和太空探索对近未来的影响。', author: 'YouTube访谈实录', views: '76.5万', danmaku: '3075', cat: 'tech', url: 'https://www.bilibili.com/video/BV1Jq6SBkEdU', duration: '2:52:10' },
  { id: 20, title: '云南旅游vlog｜一个人去大理比我想象的还要治愈一万倍！', author: '-小余转晴-', views: '119.2万', danmaku: '1920', cat: 'life', url: 'https://www.bilibili.com/video/BV1cA4112728', duration: '31:55' },
  { id: 21, title: '【2026春夏流行趋势】8分钟教你今年春夏怎么穿最时尚 | Pantone流行色 | 儒雅诗人风 | BettySays', author: 'BettySays', views: '43.8万', danmaku: '606', cat: 'fashion', url: 'https://www.bilibili.com/video/BV1yyXVB5EY3', duration: '09:00' },
  { id: 22, title: '每天卖上千个！路边小吃摊御好烧人气火爆，制作过程行云流水一气呵成', author: '迹录Fount', views: '46.5万', danmaku: '759', cat: 'food', url: 'https://www.bilibili.com/video/BV1pG4y1o73N', duration: '06:22' },
  { id: 23, title: '日本vs中国男足全场回放 2024-09-05', author: '局域网用户', views: '4.4万', danmaku: '618', cat: 'sport', url: 'https://www.bilibili.com/video/BV1eUszzJEDo', duration: '2:14:14' },
  { id: 24, title: '全网最详细！仰望U8L评测', author: '韩路有点意思', views: '16.1万', danmaku: '686', cat: 'car', url: 'https://www.bilibili.com/video/BV1yW1vBXE6T', duration: '41:27' },
  { id: 25, title: '2025年最爆笑猫狗合集 😼🐶 笑到你怀疑人生 🤣 Part 2', author: '喵星cat人', views: '43.4万', danmaku: '1174', cat: 'recommend', url: 'https://www.bilibili.com/video/BV1478VzVE2b', duration: '18:17' },
  { id: 26, title: '【日漫神曲合集】"还记得那些年熬夜追过的番"', author: 'Cugino', views: '3242', danmaku: '7', cat: 'recommend', url: 'https://www.bilibili.com/video/BV17ApmzKEEz', duration: '37:49' },
]

const currentCategory = ref('recommend')

const deletedIds = reactive({
  recommend: [], live: [], anime: [], game: [], knowledge: [],
  music: [], movie: [], tech: [], life: [], fashion: [],
  food: [], sport: [], car: [],
})

const removingIds = ref(new Set())

// Banner 数据
const banners = [
  { img: "data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='400' height='140'%3E%3Crect fill='%23fb7299' width='400' height='140'/%3E%3Ctext fill='rgba(255,255,255,0.8)' x='200' y='70' text-anchor='middle' dominant-baseline='central' font-size='42'%3E▶%3C/text%3E%3C/svg%3E", alt: 'AI技术前沿', title: '🔥 热门推荐：AI 技术前沿', url: 'https://www.bilibili.com/video/BV1E7wtzaEdq', bvid: 'BV1E7wtzaEdq' },
  { img: "data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='400' height='140'%3E%3Crect fill='%23fdcb6e' width='400' height='140'/%3E%3Ctext fill='rgba(255,255,255,0.8)' x='200' y='70' text-anchor='middle' dominant-baseline='central' font-size='42'%3E▶%3C/text%3E%3C/svg%3E", alt: '美食教程', title: '🍳 美食教程：青椒炒肉丝', url: 'https://www.bilibili.com/video/BV1GM41157Hz', bvid: 'BV1GM41157Hz' },
  { img: "data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='400' height='140'%3E%3Crect fill='%233399ff' width='400' height='140'/%3E%3Ctext fill='rgba(255,255,255,0.8)' x='200' y='70' text-anchor='middle' dominant-baseline='central' font-size='42'%3E▶%3C/text%3E%3C/svg%3E", alt: '星穹铁道', title: '🎮 星穹铁道：昔涟角色PV', url: 'https://www.bilibili.com/video/BV1yZ1MB1Eej', bvid: 'BV1yZ1MB1Eej' },
  { img: "data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='400' height='140'%3E%3Crect fill='%23e17055' width='400' height='140'/%3E%3Ctext fill='rgba(255,255,255,0.8)' x='200' y='70' text-anchor='middle' dominant-baseline='central' font-size='42'%3E▶%3C/text%3E%3C/svg%3E", alt: '肖申克的救赎', title: '🎬 肖申克的救赎：评分9.7', url: 'https://www.bilibili.com/video/BV1Ga4y1A7e2', bvid: 'BV1Ga4y1A7e2' },
]

const bannerIndex = ref(0)
const feedRef = ref(null)
const bannerCarouselRef = ref(null)
const showBackToTop = ref(false)
const scrollThreshold = 200

let autoPlayTimer = null

function nextBanner() {
  bannerIndex.value = (bannerIndex.value + 1) % banners.length
  resetAutoPlay()
}
function prevBanner() {
  bannerIndex.value = (bannerIndex.value - 1 + banners.length) % banners.length
  resetAutoPlay()
}
function goToBanner(idx) {
  bannerIndex.value = idx
  resetAutoPlay()
}
function startAutoPlay() {
  stopAutoPlay()
  autoPlayTimer = setInterval(nextBanner, 4000)
}
function stopAutoPlay() {
  if (autoPlayTimer) {
    clearInterval(autoPlayTimer)
    autoPlayTimer = null
  }
}
function resetAutoPlay() {
  startAutoPlay()
}

// 当前分类标签
const currentCategoryLabel = computed(() => {
  const map = { recommend:'推荐', live:'直播', anime:'动画', game:'游戏', knowledge:'知识', music:'音乐', movie:'影视', tech:'科技', life:'生活', fashion:'时尚', food:'美食', sport:'运动', car:'汽车' }
  return map[currentCategory.value] || currentCategory.value
})

// 过滤后的视频列表
const filteredVideoList = computed(() => {
  let list = currentCategory.value === 'recommend'
    ? ORIGINAL_DATA.slice()
    : ORIGINAL_DATA.filter(v => v.cat === currentCategory.value)
  const deleted = deletedIds[currentCategory.value] || []
  return list.filter(v => !deleted.includes(v.id))
})

// 提取BV号
function getBvid(url) {
  const m = url.match(/BV[a-zA-Z0-9]+/)
  return m ? m[0] : null
}

// 占位封面
const coverCache = {}

const HARDCODED_COVERS = {
  'BV1E7wtzaEdq': 'https://i0.hdslb.com/bfs/archive/fbafd1a0092b225c0b3adbbb28f931ea9eac5cf6.jpg',
  'BV1ouDbBiEWd': 'https://i0.hdslb.com/bfs/archive/118092453e52705a99a8e74a1b498588100c90ce.jpg',
  'BV1zjJ564EZc': 'https://i1.hdslb.com/bfs/archive/05746f782aa103a42b60cde6dbafeea4db849da5.jpg',
  'BV1SxE36fETR': 'https://i1.hdslb.com/bfs/archive/b31743b9c186e8c6e90948ab23b300668c59c709.jpg',
  'BV1GM41157Hz': 'https://i1.hdslb.com/bfs/archive/520cd422f60d38924e41d377d9899d2f5fbe434d.jpg',
  'BV1JeJw64E9d': 'https://i2.hdslb.com/bfs/archive/4831e4af6c81aec7f025a491ca08e42f503a63b2.jpg',
  'BV1We4y1g7sj': 'https://i2.hdslb.com/bfs/archive/ec7f8686d50496aa62d190e20c160943f586ca67.jpg',
  'BV1bUTYz5EiW': 'https://i2.hdslb.com/bfs/archive/fc672e36278883fb50c594169e6366c014a14eae.png',
  'BV1yZ1MB1Eej': 'https://i2.hdslb.com/bfs/archive/1d16055b7a39010990688cc2eed6cd546899f279.jpg',
  'BV16p9UBgEhT': 'https://i2.hdslb.com/bfs/archive/68d6b3fe2a973cff2d5adebef1ae2f9f9218cc72.jpg',
  'BV1ww4m1S7Qv': 'https://i2.hdslb.com/bfs/archive/3deceacd63172b261bf0af21c368ebe8815cf029.png',
  'BV1HPNgzFEoq': 'https://i2.hdslb.com/bfs/archive/114d71e6d97c5e5fa7c13284afe5b0c1404ae2b6.jpg',
  'BV17b41187ME': 'https://i0.hdslb.com/bfs/archive/a4a1949e7fd977ed2a90bafe2cb08a865b99ad5f.jpg',
  'BV1eN4y1w7SS': 'https://i1.hdslb.com/bfs/archive/5e9f663bd283c79a1b055964c61b808886d6ee3e.jpg',
  'BV1pT411G72y': 'https://i0.hdslb.com/bfs/archive/0d991b2d26c9b1644e377cda5fcc3debe6ce0821.jpg',
  'BV1Ga4y1A7e2': 'https://i1.hdslb.com/bfs/archive/933ff0c324af25616b8212528c897d615f6fccc9.jpg',
  'BV1WGB4BCE9B': 'https://i0.hdslb.com/bfs/archive/3bfe7ece420c151fe2609e8708c60e1a711e3aef.jpg',
  'BV1Jq6SBkEdU': 'https://i2.hdslb.com/bfs/archive/6e1dc378d1a8feceb60d30124abd91557313a135.jpg',
  'BV1cA4112728': 'https://i0.hdslb.com/bfs/archive/ef68bf80ef022ebbeb08f87e0e5e410e5a0a009d.jpg',
  'BV1yyXVB5EY3': 'https://i1.hdslb.com/bfs/archive/08765a2b9883658fe54eb56a7c7ad820fc5290b5.jpg',
  'BV1pG4y1o73N': 'https://i2.hdslb.com/bfs/archive/b1a65fe39259d011c3eba331b45ff6967f81ce74.jpg',
  'BV1eUszzJEDo': 'https://i2.hdslb.com/bfs/archive/45cb56557aaf6a666476bf14e7883228e5bff3f6.jpg',
  'BV1yW1vBXE6T': 'https://i2.hdslb.com/bfs/archive/dbd740f8c0dc50606250b86490ea9ceea68adfd1.jpg',
  'BV1478VzVE2b': 'https://i1.hdslb.com/bfs/archive/5e6d3394a33a556601b1758d0ef060eb7cc30b28.png',
  'BV17ApmzKEEz': 'https://i2.hdslb.com/bfs/archive/6e817f216227ba839ef532abb797d984ae33e786.jpg',
  'BV17TEC6AE3Z': 'https://i1.hdslb.com/bfs/archive/eba34b3f270343f2e9d00cfe39017bc85914227f.jpg',
}

for (const k in HARDCODED_COVERS) {
  coverCache[k] = HARDCODED_COVERS[k]
}

function getPlaceholderCover(cat) {
  const colors = {
    recommend: ['#fb7299', '#ff5e85'], live: ['#ff6699', '#ff3377'],
    anime: ['#ff9933', '#ff6600'], game: ['#3399ff', '#0066cc'],
    knowledge: ['#00b894', '#008866'], music: ['#a55eea', '#7c3aed'],
    movie: ['#e17055', '#c0392b'], tech: ['#0984e3', '#0565b0'],
    life: ['#00cec9', '#009999'], fashion: ['#fd79a8', '#e84393'],
    food: ['#fdcb6e', '#f39c12'], sport: ['#6c5ce7', '#4834d4'],
    car: ['#636e72', '#2d3436'],
  }
  const c = colors[cat] || colors['recommend']
  const name = currentCategoryLabel.value
  const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="280" height="176">`
    + `<defs><linearGradient id="g" x1="0%" y1="0%" x2="100%" y2="100%">`
    + `<stop offset="0%" stop-color="${c[0]}"/>`
    + `<stop offset="100%" stop-color="${c[1]}"/>`
    + `</linearGradient></defs>`
    + `<rect fill="url(#g)" width="280" height="176" rx="6"/>`
    + `<text fill="rgba(255,255,255,0.25)" x="140" y="78" text-anchor="middle" dominant-baseline="central" font-size="56" font-weight="700">▶</text>`
    + `<text fill="rgba(255,255,255,0.9)" x="140" y="138" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="600">${name}</text>`
    + `</svg>`
  return 'data:image/svg+xml,' + encodeURIComponent(svg)
}

function getCoverSrc(video) {
  const bvid = getBvid(video.url)
  return video.cover || coverCache[bvid] || getPlaceholderCover(video.cat)
}

// 异步获取封面
function extractPicFromJson(json) {
  if (json && json.code === 0 && json.data && json.data.pic) {
    return json.data.pic.replace(/^http:/, 'https:')
  }
  return null
}

async function tryFetch(url) {
  try {
    const resp = await fetch(url, { mode: 'cors', credentials: 'omit' })
    if (!resp.ok) return null
    return await resp.json()
  } catch (e) { return null }
}

function tryXHR(url) {
  return new Promise(function (resolve) {
    try {
      const xhr = new XMLHttpRequest()
      xhr.open('GET', url, true)
      xhr.timeout = 8000
      xhr.onload = function () {
        if (xhr.status >= 200 && xhr.status < 300) {
          try { resolve(JSON.parse(xhr.responseText)) }
          catch (e) { resolve(null) }
        } else { resolve(null) }
      }
      xhr.onerror = function () { resolve(null) }
      xhr.ontimeout = function () { resolve(null) }
      xhr.send()
    } catch (e) { resolve(null) }
  })
}

async function fetchCoverFromBilibili(bvid) {
  if (!bvid) return null
  if (coverCache[bvid]) return coverCache[bvid]

  const apiUrl = 'https://api.bilibili.com/x/web-interface/view?bvid=' + bvid
  let json, pic

  json = await tryFetch(apiUrl)
  pic = extractPicFromJson(json)
  if (pic) { coverCache[bvid] = pic; return pic }

  json = await tryFetch('https://api.allorigins.win/raw?url=' + encodeURIComponent(apiUrl))
  pic = extractPicFromJson(json)
  if (pic) { coverCache[bvid] = pic; return pic }

  json = await tryFetch('https://api.codetabs.com/v1/proxy?quest=' + encodeURIComponent(apiUrl))
  pic = extractPicFromJson(json)
  if (pic) { coverCache[bvid] = pic; return pic }

  json = await tryXHR(apiUrl)
  pic = extractPicFromJson(json)
  if (pic) { coverCache[bvid] = pic; return pic }

  return null
}

function loadAllCovers() {
  nextTick(() => {
    const imgs = document.querySelectorAll('img.cover-img[data-bvid]')
    imgs.forEach(img => {
      const bvid = img.dataset.bvid
      if (!bvid) return
      fetchCoverFromBilibili(bvid).then(realCover => {
        if (realCover) {
          img.src = realCover
          img.onerror = function () {
            this.src = getPlaceholderCover(this.dataset.cat)
          }
        }
      })
    })
  })
}

// 删除确认弹窗
const modalVisible = ref(false)
const pendingDeleteVideo = ref(null)
const deleteToastVisible = ref(false)
let deleteToastTimer = null

function showModal(video) {
  pendingDeleteVideo.value = video
  modalVisible.value = true
}

function hideModal() {
  modalVisible.value = false
  pendingDeleteVideo.value = null
}

function confirmDelete() {
  const video = pendingDeleteVideo.value
  if (!video) return
  if (!deletedIds[currentCategory.value]) deletedIds[currentCategory.value] = []
  if (!deletedIds[currentCategory.value].includes(video.id)) {
    deletedIds[currentCategory.value].push(video.id)
  }
  removingIds.value.add(video.id)
  setTimeout(() => {
    removingIds.value.delete(video.id)
    deletedIds[currentCategory.value] = [...deletedIds[currentCategory.value]]
  }, 300)
  showDeleteToast()
  hideModal()
}

function showDeleteToast() {
  deleteToastVisible.value = true
  if (deleteToastTimer) clearTimeout(deleteToastTimer)
  deleteToastTimer = setTimeout(() => {
    deleteToastVisible.value = false
    deleteToastTimer = null
  }, 2000)
}

function switchCategory(cat) {
  currentCategory.value = cat
  nextTick(() => {
    if (feedRef.value) feedRef.value.scrollTop = 0
    showBackToTop.value = false
  })
  if (cat === 'recommend') {
    nextTick(startAutoPlay)
  } else {
    stopAutoPlay()
  }
}

function updateBackToTopVisibility() {
  if (feedRef.value) {
    showBackToTop.value = feedRef.value.scrollTop > scrollThreshold
  }
}

function scrollToTop() {
  if (feedRef.value) {
    feedRef.value.scrollTo({ top: 0, behavior: 'smooth' })
    showBackToTop.value = false
  }
}

function handleVideoCardClick(video, e) {
  if (e.target.closest('.delete-btn')) return
  openVideoDetail(video)
}

function openBannerVideo(banner, e) {
  const bvid = banner.bvid
  if (!bvid) return
  const video = ORIGINAL_DATA.find(v => getBvid(v.url) === bvid)
  if (video) {
    openVideoDetail(video)
  } else {
    window.open(banner.url, '_blank')
  }
}

// ========== 视频详情页 ==========
const isDetailOpen = ref(false)
const currentVideo = ref(null)
const vdHeaderScrolled = ref(false)
const vdPlayerLoaded = ref(false)
const vdPosterSrc = ref('')
const vdPlayerUrl = ref('')
const vdScrollRef = ref(null)

const isFollowed = ref(false)
const isLiked = ref(false)
const isCoined = ref(false)
const isFaved = ref(false)

const shareSheetOpen = ref(false)

const relatedVideos = computed(() => {
  if (!currentVideo.value) return []
  let related = ORIGINAL_DATA.filter(v => v.id !== currentVideo.value.id && v.cat === currentVideo.value.cat)
  if (related.length < 4) {
    const extra = ORIGINAL_DATA.filter(v => v.id !== currentVideo.value.id && v.cat !== currentVideo.value.cat)
    related = related.concat(extra)
  }
  return related.slice(0, 4)
})

function openVideoDetail(video) {
  currentVideo.value = video
  isDetailOpen.value = true
  const bvid = getBvid(video.url)

  if (coverCache[bvid]) {
    vdPosterSrc.value = coverCache[bvid]
  } else {
    vdPosterSrc.value = getPlaceholderCover(video.cat)
    if (bvid) {
      fetchCoverFromBilibili(bvid).then(realCover => {
        if (realCover) vdPosterSrc.value = realCover
      })
    }
  }

  vdPlayerLoaded.value = false
  vdPlayerUrl.value = bvid
    ? 'https://player.bilibili.com/player.html?bvid=' + bvid + '&page=1&high_quality=1&autoplay=0'
    : ''

  isLiked.value = false
  isCoined.value = false
  isFaved.value = false
  isFollowed.value = false

  nextTick(() => {
    if (vdScrollRef.value) {
      vdScrollRef.value.scrollTop = 0
    }
    vdHeaderScrolled.value = false
  })

  document.body.style.overflow = 'hidden'
}

function closeVideoDetail() {
  isDetailOpen.value = false
  document.body.style.overflow = ''
  setTimeout(() => {
    if (!isDetailOpen.value) {
      vdPlayerUrl.value = ''
      vdPlayerLoaded.value = false
    }
  }, 350)
}

function onVdScroll() {
  if (vdScrollRef.value) {
    vdHeaderScrolled.value = vdScrollRef.value.scrollTop > 10
  }
}

function onVdPlayerLoad() {
  vdPlayerLoaded.value = true
}

function toggleFollow() {
  isFollowed.value = !isFollowed.value
  showLoginToast(isFollowed.value ? '关注成功' : '已取消关注', isFollowed.value ? 'success' : '')
}

function toggleLike() {
  isLiked.value = !isLiked.value
  showLoginToast(isLiked.value ? '已点赞 👍' : '已取消点赞')
}

function toggleCoin() {
  if (!isCoined.value) {
    isCoined.value = true
    showLoginToast('已投币 🪙', 'success')
  } else {
    showLoginToast('今日已投过币啦', 'error')
  }
}

function toggleFav() {
  isFaved.value = !isFaved.value
  showLoginToast(isFaved.value ? '已收藏 ⭐' : '已取消收藏')
}

function showShareSheet() {
  shareSheetOpen.value = true
}

function hideShareSheet() {
  shareSheetOpen.value = false
}

function shareTo(platform) {
  const link = currentVideo.value ? currentVideo.value.url : ''
  if (platform === 'link') {
    if (navigator.clipboard) {
      navigator.clipboard.writeText(link).then(() => {
        showLoginToast('链接已复制 📋', 'success')
      })
    } else {
      showLoginToast('链接：' + link)
    }
  } else {
    const names = { wechat: '微信', weibo: '微博', qq: 'QQ' }
    showLoginToast('已跳转到' + (names[platform] || platform) + '分享', 'success')
  }
  hideShareSheet()
}

// ========== 生命周期 ==========
onMounted(() => {
  // 清空登录表单
  loginFormData.username = ''
  loginFormData.account = ''
  loginFormData.password = ''
  rememberMe.value = false

  setTimeout(() => {
    loginFormData.username = ''
    loginFormData.account = ''
    loginFormData.password = ''
  }, 100)
  setTimeout(() => {
    if (loginFormData.username) loginFormData.username = ''
    if (loginFormData.account) loginFormData.account = ''
    if (loginFormData.password) loginFormData.password = ''
  }, 500)

  // Banner 自动播放（初始推荐页）
  startAutoPlay()

  // 加载封面
  loadAllCovers()
})
</script>

<style scoped>
* { margin: 0; padding: 0; box-sizing: border-box; }
*:focus {
  outline: none !important;
  box-shadow: none !important;
  -webkit-tap-highlight-color: transparent !important;
}
input:focus {
  outline: none !important;
  box-shadow: 0 0 0 3px rgba(251,114,153,0.08) !important;
  border-color: #fb7299 !important;
}
.app {
  width: 100%; max-width: 1280px; height: 100vh;
  background: #fff; position: relative;
  box-shadow: 0 0 0 1px rgba(0,0,0,0.08);
  display: flex; flex-direction: column;
  overflow: hidden;
}
@media (min-width: 769px) {
  .app { box-shadow: 0 0 30px rgba(0,0,0,0.1); }
}
@media (max-width: 768px) {
  .app { max-width: 100%; box-shadow: none; }
}

/* ---------- 登录遮罩 ---------- */
#login-overlay {
  position: fixed;
  inset: 0;
  z-index: 200;
  background: rgba(244, 245, 247, 0.96);
  backdrop-filter: blur(6px);
  -webkit-backdrop-filter: blur(6px);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 20px;
  transition: opacity 0.4s ease, transform 0.4s ease;
  opacity: 1;
  transform: scale(1);
  pointer-events: auto;
}
#login-overlay.hide {
  opacity: 0;
  transform: scale(0.96);
  pointer-events: none;
}
.login-wrapper {
  width: 100%;
  max-width: 380px;
  background: #fff;
  border-radius: 16px;
  box-shadow: 0 8px 40px rgba(0,0,0,0.08);
  padding: 32px 28px 28px;
  animation: slideUp 0.4s ease-out;
  position: relative;
  z-index: 2;
}
@keyframes slideUp {
  from { opacity: 0; transform: translateY(18px); }
  to { opacity: 1; transform: translateY(0); }
}
.login-header {
  text-align: center;
  margin-bottom: 24px;
}
.login-header .logo {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 24px;
  font-weight: 700;
  color: #fb7299;
}
.login-header .logo .icon-bili {
  width: 38px;
  height: 38px;
  background: linear-gradient(135deg, #fb7299, #ff5e85);
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
  color: #fff;
  box-shadow: 0 4px 12px rgba(251,114,153,0.35);
}
.login-header .subtitle {
  margin-top: 4px;
  font-size: 13px;
  color: #9499a0;
}
.tab-bar {
  display: flex;
  margin-bottom: 20px;
  border-bottom: 2px solid #e3e5e7;
}
.tab-bar .tab {
  flex: 1;
  text-align: center;
  padding: 10px 0;
  font-size: 15px;
  font-weight: 500;
  color: #9499a0;
  cursor: pointer;
  border: none;
  background: none;
  transition: color 0.2s;
  position: relative;
}
.tab-bar .tab.active {
  color: #fb7299;
}
.tab-bar .tab.active::after {
  content: "";
  position: absolute;
  bottom: -2px;
  left: 50%;
  transform: translateX(-50%);
  width: 32px;
  height: 2px;
  background: #fb7299;
  border-radius: 1px;
}
.panel {
  display: none;
  animation: fadeIn 0.2s ease;
}
.panel.active {
  display: block;
}
@keyframes fadeIn {
  from { opacity: 0; transform: translateX(-4px); }
  to { opacity: 1; transform: translateX(0); }
}
.qr-panel {
  text-align: center;
  padding: 4px 0 10px;
}
.qr-box {
  display: inline-block;
  width: 150px;
  height: 150px;
  background: #f1f2f5;
  border: 2px dashed #d0d4d9;
  border-radius: 8px;
  position: relative;
  margin-bottom: 12px;
}
.qr-box .qr-placeholder {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: #9499a0;
  font-size: 12px;
  gap: 4px;
}
.qr-box .qr-icon { font-size: 40px; opacity: 0.5; }
.qr-tip {
  font-size: 12px;
  color: #9499a0;
  line-height: 1.6;
}
.form-group {
  margin-bottom: 14px;
}
.form-group label {
  display: block;
  font-size: 13px;
  font-weight: 500;
  color: #18191c;
  margin-bottom: 4px;
}
.input-wrap {
  position: relative;
}
.input-wrap input {
  width: 100%;
  height: 44px;
  padding: 0 14px;
  font-size: 14px;
  color: #18191c;
  background: #f4f5f7;
  border: 1px solid transparent;
  border-radius: 8px;
  outline: none;
  transition: all 0.2s;
}
.input-wrap input:focus {
  background: #fff;
  border-color: #fb7299;
  box-shadow: 0 0 0 3px rgba(251,114,153,0.08);
}
.input-wrap input::placeholder { color: #c0c4cc; }
.input-wrap .toggle-pwd {
  position: absolute;
  right: 12px;
  top: 50%;
  transform: translateY(-50%);
  background: none;
  border: none;
  color: #9499a0;
  cursor: pointer;
  font-size: 18px;
  padding: 4px;
}
.form-extra {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 18px;
  font-size: 13px;
}
.form-extra .remember {
  display: flex;
  align-items: center;
  gap: 6px;
  color: #9499a0;
  cursor: pointer;
}
.form-extra .remember input { display: none; }
.form-extra .remember .check-box {
  width: 16px;
  height: 16px;
  border: 1.5px solid #c0c4cc;
  border-radius: 3px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
}
.form-extra .remember input:checked + .check-box {
  background: #fb7299;
  border-color: #fb7299;
}
.form-extra .remember input:checked + .check-box::after {
  content: "✓";
  color: #fff;
  font-size: 11px;
  font-weight: 700;
}
.form-extra .forgot {
  color: #9499a0;
  text-decoration: none;
}
.btn-login {
  width: 100%;
  height: 46px;
  border: none;
  border-radius: 8px;
  background: linear-gradient(135deg, #fb7299, #ff5e85);
  color: #fff;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  letter-spacing: 1px;
  transition: all 0.25s;
  box-shadow: 0 4px 14px rgba(251,114,153,0.3);
  position: relative;
  overflow: hidden;
}
.btn-login:active { transform: scale(0.97); }
.btn-login.loading { pointer-events: none; opacity: 0.75; }
.btn-login .spinner {
  display: none;
  width: 20px;
  height: 20px;
  border: 2px solid rgba(255,255,255,0.4);
  border-top-color: #fff;
  border-radius: 50%;
  animation: spin 0.6s linear infinite;
  position: absolute;
  top: 50%;
  left: 50%;
  margin: -10px 0 0 -10px;
}
@keyframes spin { to { transform: rotate(360deg); } }
.btn-login.loading .btn-text { opacity: 0; }
.btn-login.loading .spinner { display: block; }
.third-party {
  margin-top: 18px;
  text-align: center;
}
.third-party .divider {
  display: flex;
  align-items: center;
  gap: 14px;
  margin-bottom: 14px;
}
.third-party .divider::before,
.third-party .divider::after {
  content: "";
  flex: 1;
  height: 1px;
  background: #e3e5e7;
}
.third-party .divider span {
  font-size: 12px;
  color: #9499a0;
  flex-shrink: 0;
}
.social-icons {
  display: flex;
  justify-content: center;
  gap: 20px;
}
.social-icons .social-btn {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  border: 1px solid #e3e5e7;
  background: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
  cursor: pointer;
  text-decoration: none;
  color: #9499a0;
  transition: all 0.2s;
}
.social-icons .social-btn:hover {
  border-color: #fb7299;
  color: #fb7299;
}
.register-entry {
  text-align: center;
  margin-top: 18px;
  font-size: 13px;
  color: #9499a0;
}
.register-entry a {
  color: #fb7299;
  text-decoration: none;
  font-weight: 500;
  margin-left: 4px;
}
.login-toast {
  position: fixed;
  top: 24px;
  left: 50%;
  transform: translateX(-50%) translateY(-120px);
  background: #18191c;
  color: #fff;
  padding: 10px 24px;
  border-radius: 20px;
  font-size: 14px;
  z-index: 9999;
  pointer-events: none;
  white-space: nowrap;
  transition: transform 0.35s cubic-bezier(0.16,1,0.3,1);
  box-shadow: 0 8px 24px rgba(0,0,0,0.15);
}
.login-toast.show { transform: translateX(-50%) translateY(0); }
.login-toast.success { background: #52c41a; }
.login-toast.error { background: #ff4d4f; }

/* ----- 首页头部 ----- */
.header {
  background: #fff; padding: 0 20px; height: 56px;
  display: flex; align-items: center; justify-content: space-between;
  border-bottom: 1px solid #e3e5e7; flex-shrink: 0;
  position: sticky; top: 0; z-index: 30;
}
.header .logo { display: flex; align-items: center; gap: 8px; font-weight: 700; font-size: 20px; color: #fb7299; }
.header .logo .icon { width: 32px; height: 32px; background: #fb7299; border-radius: 8px; display: flex; align-items: center; justify-content: center; color: #fff; font-size: 16px; }
.header .actions { display: flex; gap: 12px; }
.header .actions a { font-size: 22px; text-decoration: none; color: #9499a0; padding: 6px; border-radius: 8px; transition: background 0.2s; }
.header .actions a:hover { background: #f4f5f7; }
@media (max-width: 768px) {
  .header { padding: 0 16px; height: 48px; }
  .header .logo { font-size: 18px; }
  .header .logo .icon { width: 28px; height: 28px; font-size: 14px; }
}

.category-scroll {
  background: #fff;
  padding: 10px 8px;
  white-space: nowrap;
  overflow-x: auto;
  border-bottom: 1px solid #e3e5e7;
  flex-shrink: 0;
  width: 100%;
  scrollbar-width: thin;
  scrollbar-color: #fb7299 transparent;
  -webkit-overflow-scrolling: touch;
}
.category-scroll::-webkit-scrollbar { height: 3px; }
.category-scroll::-webkit-scrollbar-track { background: transparent; }
.category-scroll::-webkit-scrollbar-thumb { background: #fb7299; border-radius: 10px; }
.category-scroll .chip {
  display: inline-block; padding: 7px 18px; font-size: 14px;
  color: #9499a0; cursor: pointer; border-radius: 20px;
  transition: all 0.2s; margin: 0 2px;
  flex-shrink: 0;
  -webkit-tap-highlight-color: transparent;
  user-select: none;
}
.category-scroll .chip:hover { color: #fb7299; background: #fce8ef; }
.category-scroll .chip.active { color: #fb7299; font-weight: 600; background: #fce8ef; }

.feed { flex: 1; overflow-y: auto; padding-bottom: 16px; position: relative; }
.feed::-webkit-scrollbar { width: 6px; }
.feed::-webkit-scrollbar-track { background: transparent; }
.feed::-webkit-scrollbar-thumb { background: #e0e0e0; border-radius: 3px; }
@media (max-width: 768px) {
  .feed::-webkit-scrollbar { display: none; }
}

.banner-carousel {
  position: relative;
  width: calc(100% - 24px);
  margin: 8px 12px;
  height: 140px;
  overflow: hidden;
  flex-shrink: 0;
  background: #f0f0f0;
  border-radius: 12px;
}
@media (min-width: 769px) {
  .banner-carousel { height: 240px; margin: 12px 20px; width: calc(100% - 40px); border-radius: 14px; }
}
@media (min-width: 1025px) {
  .banner-carousel { height: 320px; max-width: 1000px; margin: 16px auto; border-radius: 16px; }
}
.banner-carousel.hidden { display: none; }
.banner-track {
  display: flex;
  width: 100%;
  height: 100%;
  transition: transform 0.5s ease;
}
.banner-slide {
  flex: 0 0 100%;
  height: 100%;
  position: relative;
  text-decoration: none;
  display: block;
  -webkit-tap-highlight-color: transparent;
}
.banner-slide img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}
.banner-slide .banner-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  padding: 12px 16px;
  background: linear-gradient(to top, rgba(0,0,0,0.7), transparent);
  border-radius: 0 0 12px 12px;
}
.banner-slide .banner-title {
  color: #fff;
  font-size: 14px;
  font-weight: 600;
  text-shadow: 0 1px 4px rgba(0,0,0,0.3);
}
.banner-dots {
  position: absolute;
  bottom: 8px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 6px;
  z-index: 2;
}
.banner-dots .dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: rgba(255,255,255,0.5);
  cursor: pointer;
  transition: all 0.3s;
  -webkit-tap-highlight-color: transparent;
}
.banner-dots .dot.active {
  background: #fb7299;
  width: 18px;
  border-radius: 3px;
}
.banner-btn {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 28px;
  height: 28px;
  border: none;
  border-radius: 50%;
  background: rgba(0,0,0,0.4);
  color: #fff;
  font-size: 18px;
  cursor: pointer;
  z-index: 3;
  display: flex;
  align-items: center;
  justify-content: center;
  backdrop-filter: blur(4px);
  opacity: 0;
  transition: opacity 0.3s, background 0.2s;
  -webkit-tap-highlight-color: transparent;
}
.banner-carousel:hover .banner-btn { opacity: 1; }
.banner-btn:hover { background: rgba(0,0,0,0.7); }
.banner-btn-prev { left: 6px; }
.banner-btn-next { right: 6px; }
@media (max-width: 768px) {
  .banner-btn { opacity: 0.6; width: 24px; height: 24px; font-size: 14px; }
}

/* 视频卡片 */
.video-list {
  display: flex;
  flex-direction: column;
}
@media (min-width: 769px) {
  .video-list {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 16px;
    padding: 12px 20px;
  }
}
@media (min-width: 1100px) {
  .video-list {
    grid-template-columns: repeat(3, 1fr);
    padding: 16px 24px;
  }
}

.video-card {
  display: flex;
  gap: 12px;
  padding: 12px 16px;
  cursor: pointer;
  background: #fff;
  transition: all 0.3s ease;
  text-decoration: none;
  color: inherit;
  position: relative;
  -webkit-tap-highlight-color: transparent;
}
@media (max-width: 768px) {
  .video-card { border-bottom: 1px solid #f1f2f5; }
}
@media (min-width: 769px) {
  .video-card {
    flex-direction: column;
    border-radius: 12px;
    border: 1px solid #f1f2f5;
    padding: 0;
    overflow: hidden;
  }
  .video-card:hover {
    box-shadow: 0 4px 16px rgba(0,0,0,0.08);
    transform: translateY(-2px);
  }
}
.video-card:active { background: #f9f9fa; }
@media (min-width: 769px) {
  .video-card:active { background: #f9f9fa; transform: scale(0.98); }
}
.video-card.removing {
  transform: translateX(100%);
  opacity: 0;
}
@media (min-width: 769px) {
  .video-card.removing {
    transform: scale(0.8);
    opacity: 0;
  }
}
.video-card .thumb {
  width: 140px;
  height: 88px;
  border-radius: 6px;
  flex-shrink: 0;
  position: relative;
  overflow: hidden;
  background: #e0e0e0;
}
@media (min-width: 769px) {
  .video-card .thumb {
    width: 100%;
    height: 0;
    padding-top: 56.25%;
    border-radius: 0;
  }
  .video-card .thumb img {
    position: absolute;
    top: 0; left: 0;
  }
}
.video-card .thumb img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}
.video-card .thumb .duration {
  position: absolute;
  bottom: 4px;
  right: 4px;
  background: rgba(0,0,0,0.7);
  color: #fff;
  font-size: 11px;
  padding: 1px 6px;
  border-radius: 3px;
}
.video-card .thumb .play-badge {
  position: absolute;
  bottom: 4px;
  left: 4px;
  background: rgba(0,0,0,0.65);
  color: #fff;
  font-size: 10px;
  padding: 1px 6px;
  border-radius: 3px;
}
.video-card .info {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  min-width: 0;
  padding: 2px 0;
  padding-right: 28px;
}
@media (min-width: 769px) {
  .video-card .info {
    padding: 12px 14px 14px;
    padding-right: 14px;
  }
}
.video-card .info .title {
  font-size: 14px;
  font-weight: 500;
  color: #18191c;
  line-height: 1.4;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
@media (min-width: 769px) {
  .video-card .info .title { font-size: 15px; }
}
.video-card .info .meta {
  font-size: 12px;
  color: #9499a0;
  display: flex;
  flex-direction: column;
  gap: 2px;
}
.video-card .info .meta .stats {
  display: flex;
  gap: 12px;
}
.video-card .delete-btn {
  position: absolute;
  top: 12px;
  right: 12px;
  width: 28px;
  height: 28px;
  border: none;
  background: rgba(255,255,255,0.9);
  color: #999;
  font-size: 16px;
  cursor: pointer;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
  z-index: 2;
  padding: 0;
  line-height: 1;
  -webkit-tap-highlight-color: transparent;
  backdrop-filter: blur(4px);
}
@media (max-width: 768px) {
  .video-card .delete-btn { width: 22px; height: 22px; background: transparent; top: 12px; right: 12px; }
}
.video-card .delete-btn:hover { background: #ff4d4f; color: #fff; }
.video-card .delete-btn:active { background: #e8e8e8; }

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  z-index: 999;
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.3s ease;
}
.modal-overlay.show {
  opacity: 1;
  pointer-events: auto;
}
.modal-box {
  background: #fff;
  border-radius: 16px;
  padding: 28px 24px 20px;
  max-width: 320px;
  width: 90%;
  transform: scale(0.9);
  transition: transform 0.3s ease;
  text-align: center;
}
.modal-overlay.show .modal-box { transform: scale(1); }
.modal-box .modal-icon { font-size: 42px; display: block; margin-bottom: 8px; }
.modal-box .modal-title { font-size: 17px; font-weight: 600; color: #18191c; margin-bottom: 6px; }
.modal-box .modal-desc { font-size: 14px; color: #9499a0; margin-bottom: 20px; line-height: 1.5; }
.modal-box .modal-actions { display: flex; gap: 12px; }
.modal-box .modal-actions button {
  flex: 1;
  padding: 10px 0;
  border: none;
  border-radius: 10px;
  font-size: 15px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s;
  -webkit-tap-highlight-color: transparent;
}
.modal-box .modal-actions .modal-cancel { background: #f1f2f5; color: #61666d; }
.modal-box .modal-actions .modal-cancel:hover { background: #e5e6ea; }
.modal-box .modal-actions .modal-confirm { background: #fb7299; color: #fff; }
.modal-box .modal-actions .modal-confirm:hover { background: #e85a82; }

.toast {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%) scale(0.9);
  background: rgba(0, 0, 0, 0.78);
  color: #fff;
  padding: 20px 32px;
  border-radius: 12px;
  font-size: 15px;
  z-index: 1000;
  opacity: 0;
  pointer-events: none;
  transition: all 0.3s ease;
  text-align: center;
  max-width: 320px;
  backdrop-filter: blur(8px);
}
.toast.show {
  opacity: 1;
  transform: translate(-50%, -50%) scale(1);
  pointer-events: none;
}
.toast .toast-icon { font-size: 36px; display: block; margin-bottom: 8px; }
.toast .toast-sub { font-size: 13px; color: rgba(255,255,255,0.7); margin-top: 4px; }

.empty-state {
  text-align: center;
  padding: 60px 20px;
  color: #9499a0;
  grid-column: 1 / -1;
}
.empty-state .empty-icon { font-size: 56px; display: block; margin-bottom: 12px; }
.empty-state .empty-title { font-size: 16px; font-weight: 500; color: #18191c; margin-bottom: 4px; }
.empty-state .empty-desc { font-size: 13px; color: #b0b5bc; }

.vd-backdrop {
  position: fixed; inset: 0; z-index: 49;
  background: rgba(0,0,0,0.4);
  opacity: 0; pointer-events: none; transition: opacity 0.3s;
}
.vd-backdrop.show { opacity: 1; pointer-events: auto; }

.bottom-nav {
  display: flex; height: 60px; background: #fff;
  border-top: 1px solid #e3e5e7; flex-shrink: 0;
}
.bottom-nav .nav-item {
  flex: 1; display: flex; flex-direction: column; align-items: center;
  justify-content: center; gap: 3px; cursor: pointer;
  color: #9499a0; font-size: 12px; text-decoration: none;
  -webkit-tap-highlight-color: transparent;
  transition: color 0.2s, background 0.2s;
}
.bottom-nav .nav-item:hover { color: #fb7299; background: #fce8ef; }
.bottom-nav .nav-item.active { color: #fb7299; font-weight: 600; }
.bottom-nav .nav-item .nav-icon { font-size: 22px; line-height: 1; }
@media (min-width: 769px) {
  .bottom-nav { height: 64px; }
  .bottom-nav .nav-item { font-size: 13px; max-width: 200px; }
}

.back-to-top-wrapper {
  display: flex;
  justify-content: flex-end;
  position: fixed;
  bottom: 80px;
  right: 20px;
  z-index: 40;
  pointer-events: none;
}
@media (min-width: 769px) {
  .back-to-top-wrapper { bottom: 90px; right: 32px; }
}
.back-to-top-wrapper .back-to-top {
  pointer-events: auto;
  position: relative;
  float: none;
  margin: 0;
  width: 36px;
  height: 36px;
  border: none;
  border-radius: 50%;
  background: rgba(251, 114, 153, 0.2);
  color: #fb7299;
  font-size: 16px;
  cursor: pointer;
  backdrop-filter: blur(6px);
  -webkit-backdrop-filter: blur(6px);
  box-shadow: 0 1px 8px rgba(251, 114, 153, 0.08);
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  opacity: 0;
  transform: scale(0.5) translateY(8px);
  pointer-events: none;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 1px solid rgba(251, 114, 153, 0.1);
  -webkit-tap-highlight-color: transparent;
}
.back-to-top.show {
  opacity: 1;
  transform: scale(1) translateY(0);
  pointer-events: auto;
}
.back-to-top:hover { background: rgba(251, 114, 153, 0.3); transform: scale(1.05); }
.back-to-top:active { transform: scale(0.88); }
.back-to-top .arrow-up { line-height: 1; font-size: 16px; font-weight: 600; }

/* ========== 视频详情页 ========== */
.video-detail-page {
  position: fixed; inset: 0; z-index: 50;
  background: #fff; display: flex; flex-direction: column;
  transform: translateX(100%);
  transition: transform 0.32s cubic-bezier(0.22, 0.61, 0.36, 1);
  will-change: transform;
}
.video-detail-page.open { transform: translateX(0); }

@media (min-width: 769px) {
  .video-detail-page {
    width: 90vw; max-width: 900px; height: 90vh;
    top: 5vh; left: 50%; right: auto; bottom: auto;
    border-radius: 16px;
    box-shadow: 0 20px 60px rgba(0,0,0,0.3);
    transform: translateX(calc(-50% + 60px));
    opacity: 0;
    transition: transform 0.32s cubic-bezier(0.22,0.61,0.36,1), opacity 0.25s ease;
  }
  .video-detail-page.open {
    transform: translateX(-50%);
    opacity: 1;
  }
}
.vd-header {
  display: flex; align-items: center; height: 48px; padding: 0 4px;
  background: #fff; flex-shrink: 0;
  border-bottom: 1px solid transparent; transition: border-color 0.2s;
}
.vd-header.scrolled { border-bottom-color: #e3e5e7; }
.vd-header .vd-back {
  width: 40px; height: 40px; display: flex; align-items: center; justify-content: center;
  cursor: pointer; border: none; background: none; flex-shrink: 0;
}
.vd-header .vd-back::before {
  content: ''; display: block; width: 10px; height: 10px;
  border-left: 2px solid #18191c; border-bottom: 2px solid #18191c;
  transform: translateX(2px) rotate(45deg);
}
.vd-header .vd-back:active { opacity: 0.5; }
.vd-header .vd-title {
  flex: 1; font-size: 15px; font-weight: 600; color: #18191c;
  overflow: hidden; text-overflow: ellipsis; white-space: nowrap; padding-right: 12px;
}
.vd-scroll { flex: 1; overflow-y: auto; -webkit-overflow-scrolling: touch; }
.vd-scroll::-webkit-scrollbar { display: none; }
.vd-player-wrap { position: relative; width: 100%; padding-top: 56.25%; background: #000; }
.vd-player-wrap iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: none; }
.vd-player-poster {
  position: absolute; inset: 0; width: 100%; height: 100%;
  object-fit: cover; z-index: 1; pointer-events: none; transition: opacity 0.4s;
}
.vd-player-wrap.playing .vd-player-poster { opacity: 0; }
.vd-info { padding: 14px 16px; }
.vd-info .vd-title-main {
  font-size: 16px; font-weight: 600; color: #18191c;
  line-height: 1.5; margin-bottom: 10px;
  display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden;
}
.vd-stats {
  display: flex; gap: 16px; font-size: 12px; color: #9499a0;
  margin-bottom: 14px; flex-wrap: wrap;
}
.vd-author-card {
  display: flex; align-items: center; gap: 10px;
  padding: 12px 0; border-top: 1px solid #f1f2f5; border-bottom: 1px solid #f1f2f5; margin-bottom: 12px;
}
.vd-author-card .vd-avatar {
  width: 36px; height: 36px; border-radius: 50%;
  background: linear-gradient(135deg, #fb7299, #00a1d6);
  flex-shrink: 0; display: flex; align-items: center; justify-content: center;
  color: #fff; font-size: 14px; font-weight: 600;
}
.vd-author-card .vd-author-name { flex: 1; font-size: 14px; font-weight: 500; color: #18191c; }
.vd-author-card .vd-follow-btn {
  padding: 6px 16px; border-radius: 16px; border: 1px solid #fb7299;
  background: #fff; color: #fb7299; font-size: 13px;
  cursor: pointer; transition: all 0.2s; white-space: nowrap; font-weight: 500;
}
.vd-author-card .vd-follow-btn:active { background: #fb7299; color: #fff; }
.vd-author-card .vd-follow-btn.followed { background: #c0c4cc; color: #fff; border-color: #c0c4cc; }
.vd-actions {
  display: flex; justify-content: space-around; padding: 10px 0 14px;
  border-bottom: 1px solid #f1f2f5; margin-bottom: 12px;
}
.vd-actions .vd-act {
  display: flex; flex-direction: column; align-items: center; gap: 4px;
  cursor: pointer; background: none; border: none; padding: 6px 12px;
  font-size: 11px; color: #9499a0; transition: color 0.2s;
  -webkit-tap-highlight-color: transparent;
}
.vd-actions .vd-act .vd-act-icon { font-size: 24px; transition: transform 0.2s; }
.vd-actions .vd-act:active .vd-act-icon { transform: scale(1.2); }
.vd-actions .vd-act.liked { color: #fb7299; }
.vd-actions .vd-act.coined { color: #ffa940; }
.vd-actions .vd-act.faved { color: #ffc53d; }
.vd-desc { font-size: 13px; color: #9499a0; line-height: 1.7; margin-bottom: 16px; }
.vd-desc .vd-desc-tag {
  display: inline-block; background: #f1f2f5; color: #00a1d6;
  font-size: 11px; padding: 2px 8px; border-radius: 10px; margin-right: 6px; margin-bottom: 4px;
}
.vd-related { padding: 0 16px 24px; }
.vd-related .vd-related-title { font-size: 15px; font-weight: 600; color: #18191c; margin-bottom: 12px; }
.vd-related .vd-related-item {
  display: flex; gap: 10px; padding: 10px 0;
  border-bottom: 1px solid #f1f2f5; cursor: pointer;
}
.vd-related .vd-related-item:active { background: #fafafa; }
.vd-related .vd-related-thumb {
  width: 112px; height: 70px; border-radius: 6px;
  flex-shrink: 0; object-fit: cover; background: #e0e0e0;
}
.vd-related .vd-related-info { flex: 1; min-width: 0; display: flex; flex-direction: column; gap: 6px; }
.vd-related .vd-related-info .rtitle { font-size: 13px; font-weight: 500; color: #18191c; line-height: 1.4; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }
.vd-related .vd-related-info .rmeta { font-size: 11px; color: #9499a0; }

/* 分享浮层 */
.vd-share-sheet {
  position: fixed; bottom: 0; left: 0; right: 0; z-index: 60;
  background: #fff; border-radius: 16px 16px 0 0;
  padding: 20px 16px calc(20px + env(safe-area-inset-bottom, 8px));
  box-shadow: 0 -4px 20px rgba(0,0,0,0.12);
  transform: translateY(100%); transition: transform 0.3s cubic-bezier(0.22,0.61,0.36,1);
}
@media (min-width: 769px) {
  .vd-share-sheet {
    left: 50%; right: auto; bottom: 50%;
    width: 400px;
    transform: translate(-50%, 50%) scale(0.9);
    border-radius: 16px;
    opacity: 0;
    transition: transform 0.3s cubic-bezier(0.22,0.61,0.36,1), opacity 0.3s;
  }
  .vd-share-sheet.open {
    transform: translate(-50%, 50%) scale(1);
    opacity: 1;
  }
}
.vd-share-sheet.open { transform: translateY(0); }
.vd-share-sheet .vd-share-title { font-size: 15px; font-weight: 600; text-align: center; margin-bottom: 16px; color: #18191c; }
.vd-share-sheet .vd-share-row { display: flex; justify-content: space-around; }
.vd-share-sheet .vd-share-item {
  display: flex; flex-direction: column; align-items: center; gap: 8px;
  cursor: pointer; background: none; border: none; font-size: 12px; color: #9499a0;
}
.vd-share-sheet .vd-share-item .vd-share-icon {
  width: 48px; height: 48px; border-radius: 50%; display: flex;
  align-items: center; justify-content: center; font-size: 24px; background: #f4f5f7;
}
.vd-share-sheet .vd-share-cancel {
  display: block; width: 100%; margin-top: 16px; padding: 12px;
  border: none; background: #f4f5f7; border-radius: 24px;
  font-size: 14px; color: #18191c; cursor: pointer; font-weight: 500;
}
.vd-share-sheet .vd-share-cancel:active { background: #e3e5e7; }
.vd-mask {
  position: fixed; inset: 0; z-index: 55; background: rgba(0,0,0,0.4);
  opacity: 0; pointer-events: none; transition: opacity 0.3s;
}
.vd-mask.show { opacity: 1; pointer-events: auto; }
</style>

<!-- 全局样式：body 在组件外部，不能用 scoped -->
<style>
body {
  font-family: -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif;
  background: #f4f5f7;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  height: 100vh;
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
</style>
