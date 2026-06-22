<template>
	<view class="phone-frame">
		<!-- 自定义头部 -->
		<view class="chat-header">
			<view class="back-btn" @click="goBack">
				<text>‹</text>
			</view>
			<view class="chat-info">
				<view class="chat-avatar">{{ chatIcon }}</view>
				<text class="chat-name">{{ chatTitle }}</text>
			</view>
			<view class="header-action" @click="showToast('更多')">
				<text>···</text>
			</view>
		</view>

		<!-- 消息列表 -->
		<scroll-view class="msg-scroll" scroll-y="true" :scroll-with-animation="true" :scroll-into-view="scrollToId" ref="msgScroll">
			<view class="msg-container">
				<view
					v-for="(msg, idx) in messages"
					:key="idx"
					:id="'msg-' + idx"
					class="msg-row"
					:class="{ 'msg-self': msg.isSelf }"
				>
					<view v-if="!msg.isSelf" class="msg-avatar-text">{{ chatIcon }}</view>
					<view class="msg-bubble" :class="{ 'bubble-self': msg.isSelf }">
						<text class="bubble-text">{{ msg.text }}</text>
					</view>
					<view v-if="msg.isSelf" class="msg-avatar-text self-avatar">👤</view>
				</view>
			</view>
			<view style="height: 20rpx;"></view>
		</scroll-view>

		<!-- 输入栏 -->
		<view class="input-bar">
			<view class="input-row">
				<input
					class="msg-input"
					v-model="inputText"
					placeholder="发送消息..."
					@confirm="sendMessage"
				/>
				<view class="send-btn" @click="sendMessage">
					<text>发送</text>
				</view>
			</view>
		</view>

		<!-- Toast -->
		<view class="toast" :class="{ show: toastVisible }">
			<text>{{ toastMessage }}</text>
		</view>
	</view>
</template>

<script>
export default {
	data() {
		return {
			chatTitle: '聊天',
			chatIcon: '💬',
			toastMessage: '',
			toastVisible: false,
			toastTimer: null,
			inputText: '',
			scrollToId: '',
			messages: [
				{ text: '你好！欢迎来到聊天室~', isSelf: false },
				{ text: '有什么可以帮你的吗？', isSelf: false }
			]
		}
	},
	onLoad(options) {
		if (options.title) {
			this.chatTitle = decodeURIComponent(options.title)
		}
		if (options.icon) {
			this.chatIcon = decodeURIComponent(options.icon)
		}
		// 添加初始消息
		if (this.chatTitle !== '聊天') {
			this.messages = [
				{ text: '你好！这是和 ' + this.chatTitle + ' 的对话', isSelf: false },
				{ text: '点击下方输入框开始聊天吧~', isSelf: false }
			]
		}
	},
	methods: {
		goBack() {
			uni.navigateBack()
		},
		showToast(msg) {
			clearTimeout(this.toastTimer)
			this.toastMessage = msg
			this.toastVisible = true
			this.toastTimer = setTimeout(() => {
				this.toastVisible = false
			}, 1800)
		},
		sendMessage() {
			var text = this.inputText.trim()
			if (!text) return
			this.messages.push({ text: text, isSelf: true })
			this.inputText = ''
			// 滚动到底部
			var self = this
			this.$nextTick(function() {
				self.scrollToId = 'msg-' + (self.messages.length - 1)
			})
			// 模拟自动回复
			setTimeout(() => {
				var replies = ['好的，收到！', '嗯嗯，我明白了~', '这个想法不错！', '稍等我看看...', 'ok~']
				var reply = replies[Math.floor(Math.random() * replies.length)]
				this.messages.push({ text: reply, isSelf: false })
				this.$nextTick(function() {
					self.scrollToId = 'msg-' + (self.messages.length - 1)
				})
			}, 800)
		}
	}
}
</script>

<style scoped>
* { margin: 0; padding: 0; box-sizing: border-box; }

.phone-frame {
	width: 100%;
	height: 100vh;
	background: #f4f5f7;
	display: flex;
	flex-direction: column;
	position: relative;
	overflow: hidden;
	font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "Microsoft YaHei", sans-serif;
}

/* 头部 */
.chat-header {
	background: #fff;
	display: flex;
	align-items: center;
	padding: 0 8px;
	height: 48px;
	flex-shrink: 0;
	border-bottom: 1px solid #e3e5e7;
	gap: 10px;
}
.back-btn {
	font-size: 30px;
	color: #18191c;
	line-height: 1;
	padding: 4px 6px;
	font-weight: 300;
}
.chat-info {
	flex: 1;
	display: flex;
	align-items: center;
	gap: 8px;
	min-width: 0;
}
.chat-avatar {
	width: 34px;
	height: 34px;
	border-radius: 50%;
	background: linear-gradient(135deg, #e0e0e0, #ccc);
	display: flex;
	align-items: center;
	justify-content: center;
	font-size: 18px;
	flex-shrink: 0;
}
.chat-name {
	font-size: 16px;
	font-weight: 600;
	color: #18191c;
	white-space: nowrap;
	overflow: hidden;
	text-overflow: ellipsis;
}
.header-action {
	font-size: 22px;
	color: #9499a0;
	padding: 4px 8px;
	letter-spacing: 2px;
}

/* 消息区 */
.msg-scroll {
	flex: 1;
	overflow-y: auto;
	background: #f4f5f7;
}
.msg-container {
	padding: 12px 14px;
	display: flex;
	flex-direction: column;
	gap: 10px;
}
.msg-row {
	display: flex;
	align-items: flex-start;
	gap: 8px;
	max-width: 85%;
}
.msg-self {
	align-self: flex-end;
	flex-direction: row-reverse;
}
.msg-avatar-text {
	width: 34px;
	height: 34px;
	border-radius: 50%;
	background: linear-gradient(135deg, #e0e0e0, #ccc);
	display: flex;
	align-items: center;
	justify-content: center;
	font-size: 18px;
	flex-shrink: 0;
}
.self-avatar {
	background: linear-gradient(135deg, #fb7299, #ff5e85);
}
.msg-bubble {
	background: #fff;
	border-radius: 12px;
	padding: 10px 14px;
	box-shadow: 0 1px 2px rgba(0,0,0,0.04);
}
.bubble-self {
	background: #fb7299;
}
.bubble-text {
	font-size: 14px;
	color: #18191c;
	line-height: 1.5;
	word-break: break-word;
}
.bubble-self .bubble-text {
	color: #fff;
}

/* 输入栏 */
.input-bar {
	background: #fff;
	padding: 8px 12px;
	flex-shrink: 0;
	border-top: 1px solid #e3e5e7;
	padding-bottom: env(safe-area-inset-bottom, 8px);
}
.input-row {
	display: flex;
	align-items: center;
	gap: 10px;
}
.msg-input {
	flex: 1;
	height: 36px;
	padding: 0 14px;
	font-size: 14px;
	color: #18191c;
	background: #f1f2f5;
	border: 1px solid transparent;
	border-radius: 18px;
	outline: none;
}
.msg-input:focus {
	background: #fff;
	border-color: #fb7299;
}
.send-btn {
	background: #fb7299;
	color: #fff;
	padding: 8px 18px;
	border-radius: 18px;
	font-size: 13px;
	font-weight: 500;
	flex-shrink: 0;
}
.send-btn:active {
	background: #e85a82;
}

/* Toast */
.toast {
	position: fixed;
	top: 50%;
	left: 50%;
	transform: translate(-50%, -50%) scale(0.9);
	background: rgba(0, 0, 0, 0.78);
	color: #fff;
	padding: 12px 24px;
	border-radius: 12px;
	font-size: 14px;
	z-index: 999;
	opacity: 0;
	pointer-events: none;
	transition: all 0.3s ease;
}
.toast.show { opacity: 1; transform: translate(-50%, -50%) scale(1); }
</style>
