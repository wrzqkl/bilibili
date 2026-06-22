<script>
	export default {
		onLaunch: function() {
			console.log('App Launch')
		},
		onShow: function() {
			console.log('App Show')
		},
		onHide: function() {
			console.log('App Hide')
		}
	}
</script>

<style>
	/* 全局变量 */
	page {
		--bili-pink: #fb7299;
		--bili-bg: #f1f2f3;
		--bili-white: #ffffff;
		--bili-text: #18191c;
		--bili-text-secondary: #9499a0;
		--bili-text-light: #c0c4cc;
		--bili-border: #e3e5e7;
		font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "HarmonyOS Sans", sans-serif;
		background-color: var(--bili-bg);
		height: 100%;
	}

	/* 基础重置 */
	view, text, image, scroll-view {
		box-sizing: border-box;
	}
	
	* {
		margin: 0;
		padding: 0;
	}
</style>