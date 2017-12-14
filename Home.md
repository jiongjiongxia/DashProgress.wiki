* Welcome to the DashProgress wiki!
# Use it in gradle

    allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}
    dependencies {
	        compile 'com.github.jiongjiongxia:DashProgress:v1.0'
	}
## Attribute 可配置属性
    <declare-styleable name="DashProgressView">

        <attr name="dashspace" format="dimension"/>虚线之间的空隙
        <attr name="dashwidth" format="dimension"/>虚线的宽度
        <attr name="dashpadding" format="dimension"/>进度条的内部padding
        

        <attr name="dashsmoothtime" format="integer"/>smooth效果的时间
        <attr name="dashstyle" format="boolean"/>虚线还是实线
        <attr name="dashbgcolor" format="color"/>进度条的整体背景色
        <attr name="dashunitbgcolor" format="color"/>进度条未填充时的背景色
        <attr name="dashstartcolor" format="color"/>进度条的起始颜色
        <attr name="dashmidcolor" format="color"/>进度条的中间颜色
        <attr name="dashendcolor" format="color"/>进度条的末尾颜色
        <attr name="dashdircetion_leftbottom" format="boolean"></attr>进度条的绘制方向，默认从左或者从底部开始绘制

        <attr name="dashbgradius" format="dimension"/>实心进度条此属性生效，进度条背景的圆角弧度
        <attr name="dashroate" format="integer"></attr>圆形进度条此属性生效，从x轴的正轴开始顺时针绘制为0度
        <attr name="dashinnerstokewidth" format="dimension"/>圆形进度条此属性生效，进度的宽度
    </declare-styleable>
## Dash Effect 虚线效果 && Line Effect 实线效果
<img src="https://github.com/jiongjiongxia/DashProgress/blob/master/device-2017-12-14-204231.png" width = "400" height = "640" alt="虚线" align=center />
<img src="https://github.com/jiongjiongxia/DashProgress/blob/master/device-2017-12-14-204304.png" width = "400" height = "640" alt="实线" align=center />


