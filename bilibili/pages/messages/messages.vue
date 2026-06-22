<template>
  <view class="phone-frame">
    <!-- Toast -->
    <view class="toast" :class="[toastType, { show: toastVisible }]">
      <text>{{ toastMessage }}</text>
    </view>

    <!-- 页面内容 -->
    <view class="page-content">
      <!-- 头部 -->
      <view class="page-header">
        <text class="header-title">消息</text>
      </view>

      <!-- 消息标签 -->
      <view class="msg-tabs">
        <text class="mtab active" data-tab="reply" @click="switchTab(0)">回复我的</text>
        <text class="mtab" :class="{ active: currentTab === 1 }" data-tab="at" @click="switchTab(1)">@我的</text>
        <text class="mtab" :class="{ active: currentTab === 2 }" data-tab="like" @click="switchTab(2)">收到的赞</text>
      </view>

      <!-- 消息列表 -->
      <scroll-view class="msg-list-wrap" scroll-y="true">
        <view class="msg-list">
          <view
            v-for="(m, idx) in msgData"
            :key="idx"
            class="msg-item"
            @click="openChat(m)"
          >
            <view class="avatar">
              <text class="avatar-text">{{ m.icon }}</text>
              <view v-if="m.unread" class="unread-dot"></view>
            </view>
            <view class="msg-body">
              <view class="msg-title">
                <text>{{ m.title }}</text>
                <text class="time">{{ m.time }}</text>
              </view>
              <view class="msg-preview-row">
                <text class="msg-preview">{{ m.preview }}</text>
                <text v-if="m.count > 0" class="msg-count">{{ m.count }}</text>
              </view>
            </view>
          </view>
        </view>
      </scroll-view>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      toastMessage: '',
      toastVisible: false,
      toastType: '',
      toastTimer: null,
      currentTab: 0,
      msgData: [
        { icon: '🐱', title: '系统通知', preview: '欢迎来到哔哩哔哩！请完善你的个人资料...', time: '刚刚', unread: true, count: 3 },
        { icon: '🐶', title: 'UP主小课堂', preview: '回复了你的评论："讲得太好了，学到了很多！"', time: '5分钟前', unread: true, count: 1 },
        { icon: '🐰', title: '动漫资讯站', preview: '点赞了你的评论', time: '12分钟前', unread: false, count: 0 },
        { icon: '🦊', title: '科技美学官方', preview: '关注了你', time: '1小时前', unread: false, count: 0 },
        { icon: '🐼', title: 'B站大会员', preview: '你的大会员将在7天后到期，点击续费...', time: '2小时前', unread: false, count: 0 },
        { icon: '🐨', title: '创作中心', preview: '你的视频《周末Vlog》审核已通过', time: '昨天', unread: false, count: 0 },
        { icon: '🐮', title: '神秘人', preview: '@了你：来看看这个视频！', time: '昨天', unread: true, count: 1 },
        { icon: '🐯', title: '游戏区助手', preview: '恭喜！你的投稿入选了本周精选', time: '2天前', unread: false, count: 0 }
      ]
    }
  },
  methods: {
    showToast(msg, type) {
      clearTimeout(this.toastTimer)
      this.toastMessage = msg
      this.toastType = type || ''
      this.toastVisible = true
      this.toastTimer = setTimeout(() => {
        this.toastVisible = false
      }, 2200)
    },
    switchTab(idx) {
      this.currentTab = idx
      this.showToast('已切换到：' + ['回复我的', '@我的', '收到的赞'][idx], '')
    },
    openChat(item) {
      uni.navigateTo({
        url: '/pages/chat/chat?title=' + encodeURIComponent(item.title) + '&icon=' + encodeURIComponent(item.icon)
      })
    }
  }
}
</script>

<style scoped>
* { margin: 0; padding: 0; box-sizing: border-box; }

.phone-frame {
  width: 100%;
  max-width: 430px;
  height: 100vh;
  background: #f4f5f7;
  position: relative;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  margin: 0 auto;
  font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "HarmonyOS Sans", "Microsoft YaHei", sans-serif;
}

@media (min-width: 431px) {
  .phone-frame {
    box-shadow: 0 0 0 1px rgba(0,0,0,0.08), 0 20px 60px rgba(0,0,0,0.15);
  }
}

/* Toast */
.toast {
  position: fixed;
  top: 24px;
  left: 50%;
  transform: translateX(-50%) translateY(-120px);
  background: #18191c;
  color: #fff;
  padding: 12px 28px;
  border-radius: 20px;
  font-size: 14px;
  z-index: 9999;
  pointer-events: none;
  white-space: nowrap;
  transition: transform 0.35s cubic-bezier(0.16,1,0.3,1);
  box-shadow: 0 8px 24px rgba(0,0,0,0.18);
}
.toast.show { transform: translateX(-50%) translateY(0); }
.toast.success { background: #52c41a; }
.toast.error { background: #ff4d4f; }

/* 页面内容 */
.page-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

/* 头部 */
.page-header {
  background: #fff;
  padding: 0 16px;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-shrink: 0;
  border-bottom: 1px solid #e3e5e7;
}
.page-header .header-title {
  font-size: 17px;
  font-weight: 600;
  color: #18191c;
}

/* 标签栏 */
.msg-tabs {
  display: flex;
  background: #fff;
  flex-shrink: 0;
  border-bottom: 1px solid #e3e5e7;
}
.msg-tabs .mtab {
  flex: 1;
  text-align: center;
  padding: 12px 0;
  font-size: 13px;
  color: #9499a0;
  position: relative;
  transition: color 0.2s;
}
.msg-tabs .mtab.active {
  color: #fb7299;
  font-weight: 600;
}
.msg-tabs .mtab.active::after {
  content: "";
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 20px;
  height: 2px;
  background: #fb7299;
  border-radius: 1px;
}

/* 消息列表滚动区 */
.msg-list-wrap {
  flex: 1;
  overflow-y: auto;
  -webkit-overflow-scrolling: touch;
}

/* 消息列表 */
.msg-list {
  background: #fff;
}
.msg-item {
  display: flex;
  gap: 12px;
  padding: 14px 16px;
  border-bottom: 1px solid #f1f2f5;
  align-items: flex-start;
  transition: background 0.15s;
}
.msg-item:active {
  background: #fafafa;
}

/* 头像 */
.avatar {
  width: 44px;
  height: 44px;
  border-radius: 50%;
  flex-shrink: 0;
  background: linear-gradient(135deg, #e0e0e0, #ccc);
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}
.avatar-text {
  font-size: 22px;
  line-height: 1;
}
.avatar .unread-dot {
  position: absolute;
  top: 0;
  right: 0;
  width: 10px;
  height: 10px;
  background: #ff4d4f;
  border-radius: 50%;
  border: 2px solid #fff;
}

/* 消息主体 */
.msg-body {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.msg-title {
  font-size: 14px;
  font-weight: 500;
  color: #18191c;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.msg-title .time {
  font-size: 11px;
  color: #c0c4cc;
  font-weight: 400;
}
.msg-preview-row {
  display: flex;
  align-items: center;
}
.msg-preview {
  font-size: 13px;
  color: #9499a0;
  flex: 1;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.msg-count {
  display: inline-block;
  background: #ff4d4f;
  color: #fff;
  font-size: 10px;
  min-width: 18px;
  height: 16px;
  line-height: 16px;
  text-align: center;
  border-radius: 8px;
  padding: 0 5px;
  flex-shrink: 0;
  margin-left: 6px;
}
</style>
