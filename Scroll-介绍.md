Scroll类是滚动的一个封装类，可以实现View的平滑滚动效果。
典型用法
`
private void smoothScrollBy(int dx, int dy) {
		mScroller.startScroll(getScrollX(), 0, dx, dy, 500);
		invalidate();
	}
`