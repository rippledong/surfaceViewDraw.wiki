### 简介
经典扫雷游戏，使用surfaceview开发，自定义CustomSurfaceView，可将不同层级的图层分类管理，助于代码优化
演示：
https://user-images.githubusercontent.com/16425420/219595822-6e4b9335-3c79-4cf4-b8bc-8155a1714133.mp4

### 代码说明
#### 新建绘制棋盘view 继承SurfaceViewDraw与SurfaceViewTouch
`public class ClearanceView implements SurfaceViewDraw, SurfaceViewTouch`
#### 实现draw方法与onTouchEvent方法
`public void draw(Canvas canvas) {
…………
}`
`public boolean onTouchEvent(MotionEvent event) {
…………
}`
CustomSurfaceView中添加ClearanceView后，会根据添加进的子view一一进行绘制，以实现游戏动态刷新的效果