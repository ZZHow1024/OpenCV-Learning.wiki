<p>参考课程：</p>
<p><strong>【<em>黑马程序员</em> OpenCV入门教程】</strong></p>
<p>[<a href="https://www.bilibili.com/video/BV1Fo4y1d7JL">https://www.bilibili.com/video/BV1Fo4y1d7JL</a>]</p>
<p>@ZZHow(ZZHow1024)</p>
<h1>2.1图像的基础操作</h1>
<ul>
<li>
<p>读取图像</p>
<pre><code class="language-python">cv2.imread(path, flag)
</code></pre>
<ul>
<li>参数
<ul>
<li>要读取的图像路径</li>
<li>读取方式的标志
<ul>
<li>cv.IMREAD_COLOR：以彩色模式加载图像，任何图像的透明度都将被忽略。（默认参数）(-1)</li>
<li>cv.IMREAD_GRAYSCALE：以灰度模式加载图像(0)</li>
<li>cv.IMREAD_UNCHANGED：包括 alpha 通道的加载图像模式(1)</li>
</ul>
</li>
</ul>
</li>
<li><strong>注意：如果加载的路径有错误，不会报错，会返回一个 None 值</strong></li>
</ul>
</li>
<li>
<p>显示图像</p>
<pre><code class="language-python">cv2.imshow(title, image) # 通过 OpenCV 显示
matplotlib.pyplot.imshow(image[:, :, ::-1]) # 通过 matplotlib 显示
</code></pre>
<ul>
<li>参数
<ul>
<li>显示图像的窗口名称，以字符串类型表示</li>
<li>要加载的图像</li>
</ul>
</li>
<li><strong>注意：在调用 OpenCV 的显示图像的 API 后，要调用 cv.waitKey 给图像绘制留下时间</strong></li>
</ul>
</li>
<li>
<p>案例：以灰度模式读取图像，分别用 OpenCV 和 matplotlib 的 API 显示图像，最后保存灰度图像</p>
<pre><code class="language-python">import cv2 as cv
import matplotlib.pyplot as plt

image = cv.imread(&quot;image.jpg&quot;, cv.IMREAD_GRAYSCALE)

cv.imshow(&quot;image&quot;, image)
cv.waitKey(0)
cv.destroyAllWindows()

plt.imshow(image, cmap=&quot;gray&quot;)
plt.show()

cv.imwrite(&quot;image_gray.jpg&quot;, image)
</code></pre>
<ul>
<li>案例演示：<a href="https://github.com/ZZHow1024/OpenCV-Learning/blob/main/02OpenCV%E5%9F%BA%E6%9C%AC%E6%93%8D%E4%BD%9C/image_io.py"><strong>image_io.py</strong></a></li>
</ul>
</li>
<li>
<p>绘制几何图形</p>
<ul>
<li>
<p>绘制直线</p>
<pre><code class="language-python">cv2.line(image, start, end, color, thickness)
</code></pre>
<ul>
<li>参数
<ul>
<li>image：要绘制直线的图像</li>
<li>start, end：直线的起点和终点</li>
<li>color：线条的颜色</li>
<li>thickness：线条宽度</li>
</ul>
</li>
</ul>
</li>
<li>
<p>绘制矩形</p>
<pre><code class="language-python">cv2.rectangle(image, leftupper, rightdown, color, thickness)
</code></pre>
<ul>
<li>参数
<ul>
<li>image：要绘制矩形的图像</li>
<li>leftupper, rightdown：矩形的左上角和右下角坐标</li>
<li>color：线条的颜色</li>
<li>thickness：线条宽度</li>
</ul>
</li>
</ul>
</li>
<li>
<p>绘制圆形</p>
<pre><code class="language-python">cv2.circle(image, centerpoint, r, color, thickness)
</code></pre>
<ul>
<li>参数
<ul>
<li>img：要绘制圆形的图像</li>
<li>centerpoint, r：圆心和半径</li>
<li>color：线条的颜色</li>
<li>thickness：线条宽度，为 -1 时生成闭合图案并填充颜色</li>
</ul>
</li>
</ul>
</li>
<li>
<p>向图像中添加文字</p>
<pre><code class="language-python">cv2.putText(image, text, station, font, fontsize, color, thickness, linetype))
</code></pre>
<ul>
<li>参数
<ul>
<li>image：图像</li>
<li>text：要写入的文本数据</li>
<li>station：文本的放置位置</li>
<li>font：字体</li>
<li>fontsize：字体大小</li>
<li>color：文本颜色</li>
<li>thickness：线条宽度</li>
<li>linetype：<code>LINE_8</code>（默认）、<code>LINE_4</code>、<code>LINE_AA</code></li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<p>案例：生成一个全黑的图像，然后在里面绘制图像（直线、矩形 和 圆形）并添加文字（OpenCV）</p>
<pre><code class="language-python">import numpy as np
import cv2 as cv
import matplotlib.pyplot as plt

image = np.zeros((512, 512, 3), np.uint8)

cv.line(image, (0, 0), (511, 511), (0, 0, 255), 3)
cv.rectangle(image, (0, 0), (300, 300), (255, 0, 0), 3)
cv.circle(image, (512 &gt;&gt; 1, 512 &gt;&gt; 1), 30, (0, 255, 0), -1)
cv.putText(image, 'OpenCV', (100, 200), cv.FONT_HERSHEY_SIMPLEX, 3, (255, 255, 255), 2, cv.LINE_AA)

plt.imshow(image[:, :, ::-1])
plt.title('OpenCV 绘制图形')
plt.show()
</code></pre>
<ul>
<li>案例演示：<a href="https://github.com/ZZHow1024/OpenCV-Learning/blob/main/02OpenCV%E5%9F%BA%E6%9C%AC%E6%93%8D%E4%BD%9C/draw_graphics.py"><strong>draw_graphics.py</strong></a></li>
</ul>
</li>
<li>
<p>获取并修改图像中的像素点</p>
<ul>
<li>可以通过行和列的坐标值获取该像素点的像素值
<ul>
<li>对于 BGR 图像，它返回一个蓝，绿，红值的数组</li>
<li>对于灰度图像，仅返回相应的强度值</li>
</ul>
</li>
</ul>
<pre><code class="language-python">px = image[10, 10] # 获取某个像素点的像素值
blue = image[100, 100, 0] # 仅获取蓝色通道的强度值
image[100, 100] = [255, 255, 255] # 修改某个位置的像素值
</code></pre>
<ul>
<li>案例演示：<a href="https://github.com/ZZHow1024/OpenCV-Learning/blob/main/02OpenCV%E5%9F%BA%E6%9C%AC%E6%93%8D%E4%BD%9C/modify_pixels.ipynb"><strong>modify_pixels.ipynb</strong></a></li>
</ul>
</li>
<li>
<p>获取图像的属性</p>
<ul>
<li>
<p>图像属性包括<strong>形状（行数</strong>、<strong>列数</strong> 和 <strong>通道数）</strong>、<strong>数据类型</strong>、<strong>大小</strong>（<strong>像素数</strong>）等</p>

属性 | API
-- | --
形状 | image.shape
数据类型 | image.dtype
图像大小 | image.size


</li>
<li>
<p>案例演示：<a href="https://github.com/ZZHow1024/OpenCV-Learning/blob/main/02OpenCV%E5%9F%BA%E6%9C%AC%E6%93%8D%E4%BD%9C/get_image_properties.ipynb"><strong>get_image_properties.ipynb</strong></a></p>
</li>
</ul>
</li>
<li>
<p>图像通道的拆分与合并</p>
<ul>
<li>有时需要将 BGR 图像分割为单个通道</li>
<li>有时需要将单独的通道合并成 BGR 图像</li>
</ul>
<pre><code class="language-python">b, g, r = cv.split(image) # 通道拆分
image = cv.merge((b, g, r)) # 通道合并
</code></pre>
</li>
<li>
<p>色彩空间的改变</p>
<ul>
<li>OpenCV 中有 150 多种颜色空间转换方法</li>
<li>最广泛使用的转换方法有两种，<strong>BGR → Gray</strong> 和 <strong>BGR → HSV</strong></li>
</ul>
<pre><code class="language-python">cv.cvtColor(image, flag)
</code></pre>
<ul>
<li>参数
<ul>
<li>image：进行颜色空间转换的图像</li>
<li>flag：转换类型
<ul>
<li>cv.COLOR_BGR2GRAY：<strong>BGR → Gray</strong></li>
<li>cv.COLOR_BGR2HSV：<strong>BGR → HSV</strong></li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ul>
<h1>2.2算数操作</h1>
<ul>
<li>图像的加法
<ul>
<li>可以使用 OpenCV 的 <code>cv2.add()</code> 函数把两幅图像相加，或者可以简单地通过 NumPy 操作添加两个图像，如 <code>res = image1 +image2</code></li>
<li>两个图像应该具有相同的大小和类型，或者第二个图像可以是标量值</li>
<li>注意：OpenCV 加法和 NumPy 加法之间存在差异
<ul>
<li>OpenCV 的加法是<strong>饱和操作</strong></li>
<li>NumPy 的加法是<strong>模运算</strong></li>
</ul>
</li>
</ul>
</li>
<li>图像的混合
<ul>
<li>其实也是加法，但是两幅图像的权重不同，这就会给人一种<strong>混合</strong>或者<strong>透明</strong>的感觉</li>
<li>图像混合的计算公式：
<ul>
<li>$g(x) = (1 - \alpha) f_0(x) + \alpha f_1(x)$</li>
<li>通过修改 $\alpha$ 的值 (0~1)，可以实现非常炫酷的混合</li>
</ul>
</li>
<li>将两幅图混合在一起
<ul>
<li>第一幅图的权重是 $\alpha$，第二幅图的权重是 $\beta$</li>
<li>函数 <code>cv2.addWeighted()</code> 可以按下面的公式对图片进行混合操作：
<ul>
<li>$dist = \alpha ⋅ image_1 + \beta ⋅ image_2 + \gamma$</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>案例演示：<a href="https://github.com/ZZHow1024/OpenCV-Learning/blob/main/02OpenCV%E5%9F%BA%E6%9C%AC%E6%93%8D%E4%BD%9C/arithmetic_operations.ipynb"><strong>arithmetic_operations.ipynb</strong></a></li>
</ul>