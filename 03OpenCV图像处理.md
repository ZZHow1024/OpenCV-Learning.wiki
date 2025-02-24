<p>参考课程：</p>
<p><strong>【<em>黑马程序员</em> OpenCV入门教程】</strong></p>
<p>[<a href="https://www.bilibili.com/video/BV1Fo4y1d7JL">https://www.bilibili.com/video/BV1Fo4y1d7JL</a>]</p>
<p>@ZZHow(ZZHow1024)</p>
<h1>1.1几何变换</h1>
<ul>
<li>
<p>图像缩放</p>
<ul>
<li>对图像的大小进行调整，即使图像放大或缩小</li>
</ul>
<pre><code class="language-python">cv2.resize(src, dsize, fx=0, fy=0, interpolation=cv2.INTER_LINEAR)
</code></pre>
<ul>
<li>参数
<ul>
<li>
<p>src：输入图像</p>
</li>
<li>
<p>dsize：绝对尺寸，直接指定调整后图像的大小</p>
</li>
<li>
<p>fx, fy：相对尺寸，将 dsize 设置为 None，然后将 fx 和 fy 设置为比例因子即可</p>
</li>
<li>
<p>interpolation：插值方法</p>

插值 | 含义
-- | --
cv2.INTER_LINEAR | 双线性插值法
cv2.INTER_NEAREST | 量近邻插值
cv2.INTER_AREA | 像素区域重采样**（默认）**
cv2.INTER_CUBIC | 双三次插值


</li>
<li>
<p>kernel：核结构</p>
</li>
</ul>
</li>
</ul>
</li>
<li>
<p>案例演示：<a href="https://github.com/ZZHow1024/OpenCV-Learning/blob/main/03OpenCV%E5%9B%BE%E5%83%8F%E5%A4%84%E7%90%86/morphological_operations.ipynb"><strong>morphological_operations.ipynb</strong></a></p>
</li>
</ul>
<h1>1.3图像平滑</h1>
<ul>
<li>图像噪声
<ul>
<li>椒盐噪声（脉冲噪声）
<ul>
<li>是一种随机出现的白点或者黑点，可能是亮的区域有黑色像素或是在暗的区域有白色像素（或是两者皆有）</li>
<li>成因：影像讯号受到突如其来的强烈干扰而产生、类比数位转换器或位元传输错误等
<ul>
<li>例如
<ul>
<li>失效的感应器导致像素值为最小值</li>
<li>饱和的感应器导致像素值为最大值</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>高斯噪声（正态噪声）
<ul>
<li>是指噪声密度函数服从高斯分布的一类噪声</li>
<li>高斯随机变量 $z$ 的概率密度函数：$p(z) = \frac{1}{\sqrt{2\pi}σ} e^{\frac{-(z - μ)^2}{2σ^2}}$
<ul>
<li>其中，$z$ 表示灰度值， 表示 $z$ 的平均值或期望值，$σ$ 表示 $z$ 的标准差；标准差的平方 $σ^2$ 称为 $z$ 的方差</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>滤波器
<ul>
<li>
<p>均值滤波</p>
<ul>
<li>采用均值滤波模板对图像噪声进行滤除</li>
<li>令 $S_{xy}$ 表示中心在 $(x, y)$ 点，尺寸为 $m×n$ 的矩形子图像窗口的坐标
组</li>
<li>数学表达式：$\hat{f}(x, y) = \frac{1}{mn}\sum_{(s, t) ∈ S_{xy}}g(s, t)$</li>
<li>优点：算法简单，计算速度较快</li>
<li>缺点：去噪的同时去除了很多细节部分，将图像变得模糊</li>
</ul>
<pre><code class="language-python">cv2.blur(src, ksize, anchor, borderType)
</code></pre>
<ul>
<li>参数
<ul>
<li>src：输入图像</li>
<li>ksize：卷积核的大小</li>
<li>anchor：默认值 $(-1, -1)$，表示核中心</li>
<li>borderType：边界类型</li>
</ul>
</li>
</ul>
</li>
<li>
<p>高斯滤波</p>
<ul>
<li>二维高斯是构建高斯滤波器的基础</li>
<li>概率分布函数：$G(x, y) = \frac{1}{2\piσ^2}exp\{-\frac{x^2 + y^2}{2σ^2}\}$</li>
<li>高斯平滑在从图像中去除<strong>高斯噪声</strong>方面非常有效</li>
<li>高斯平滑的流程
<ol>
<li>确定权重矩阵</li>
<li>计算高斯模糊</li>
</ol>
</li>
</ul>
<pre><code class="language-python">cv2.GaussianBlur(src, ksize, sigmaX, sigmaY, borderType)
</code></pre>
<ul>
<li>参数
<ul>
<li>src：输入图像</li>
<li>ksize：高斯卷积核的大小
<ul>
<li><strong>注意：卷积核的宽度和高度都应为奇数，且可以不同</strong></li>
</ul>
</li>
<li>sigmaX：水平方向的标准差</li>
<li>sigmaY：垂直方向的标准差，默认值为 0，表示与 sigmaX 相同</li>
<li>borderType：填充边界类型</li>
</ul>
</li>
</ul>
</li>
<li>
<p>中值滤波</p>
<ul>
<li>中值滤波是一种典型的非线性滤波技术，基本思想是用像素点邻域灰度值的中值来代替该像素点的灰度值</li>
<li>中值滤波对<strong>椒盐噪声</strong>来说尤其有用，因为它不依赖于邻域内那些与典型值差别很大的值</li>
</ul>
<pre><code class="language-python">cv2.medianBlur(src, ksize)
</code></pre>
<ul>
<li>参数
<ul>
<li>src：输入图像</li>
<li>ksize：卷积核的大小</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>案例演示：<a href="https://github.com/ZZHow1024/OpenCV-Learning/blob/main/03OpenCV%E5%9B%BE%E5%83%8F%E5%A4%84%E7%90%86/image_smoothing.ipynb"><strong>image_smoothing.ipynb</strong></a></li>
</ul>
<h1>1.4直方图</h1>
<ul>
<li>
<p>灰度直方图</p>
<ul>
<li>
<p>原理</p>
<ul>
<li>直方图是对数据进行统计的一种方法，并且将统计值组织到一系列实现定义好的 bin 当中
<ul>
<li>其中，bin 为直方图中经常用到的一个概念，可以译为<strong>直条</strong>或<strong>组距</strong>，其数值是从数据中计算出的特征统计量，这些数据可以是诸如梯度、方向、色彩或任何其他特征</li>
</ul>
</li>
<li><strong>注意：直方图是根据灰度图进行绘制的，而不是彩色图像</strong></li>
<li>直方图的一些<strong>术语</strong>和<strong>细节</strong>：
<ul>
<li>dims：需要统计的特征数目</li>
<li>bins：每个特征空间子区段的数目，可译为<strong>直条</strong>或<strong>组距</strong></li>
<li>range：要统计特征的取值范围</li>
</ul>
</li>
<li>直方图的<strong>意义</strong>：
<ul>
<li>直方图是图像中像素强度分布的图形表达方式</li>
<li>它统计了每一个强度值所具有的像素个数</li>
<li>不同的图像的直方图可能是相同的</li>
</ul>
</li>
</ul>
</li>
<li>
<p>直方图的计算和绘制</p>
<ul>
<li>使用 OpenCV 中的方法统计直方图，并使用 matplotlib 将其绘制出来</li>
</ul>
<pre><code class="language-python">cv2.calcHist([image], [channel], mask, [histSize], [range])
</code></pre>
<ul>
<li>image：原图像，当传入函数时应该用中括号口括起来</li>
<li>channel：通道
<ul>
<li>如果输入图像是灰度图，它的值就是[1]</li>
<li>如果是彩色图像的话，传入的参数可以是 [0], [1], [2] 它们分别对应着通道 B, G, R</li>
</ul>
</li>
<li>mask：掩模图像</li>
<li>histSize：bin 的数目</li>
<li>range：像素值范围，通常为 [0, 256]</li>
</ul>
</li>
</ul>
</li>
<li>
<p>掩膜的应用</p>
<ul>
<li>掩膜是用选定的图像、图形或物体，对要处理的图像进行挡，来控制图像处理的区域</li>
<li>用途
<ul>
<li>提取感兴趣区域</li>
<li>屏蔽作用</li>
<li>结构特征提取</li>
<li>特殊形状图像制作</li>
</ul>
</li>
</ul>
</li>
<li>
<p>直方图均衡化</p>
<ul>
<li>原理：把原始图像的灰度直方图从比较集中的某个灰度区间变成在更广泛灰度范围内的分布</li>
<li>应用：扩大图像像素值的分布范围，提高图像的对比度</li>
</ul>
<pre><code class="language-python">cv2.equalizeHist(image)
</code></pre>
<ul>
<li>参数
<ul>
<li>image：灰度图像</li>
</ul>
</li>
</ul>
</li>
<li>
<p>自适应的直方图均衡化</p>
<ul>
<li>对整个图像进行直方图均衡化效果并不好</li>
<li>自适应的直方图均衡化：整幅图像被分成很多小块，这些小块被称为 <strong>tiles</strong>（在 OpenCV 中 <strong>tiles</strong> 的大小默认是 8 × 8），然后再对每一个小块分别进行直方图均衡化，最后为了去除每一个小块之间的边界，再使用双线性差值对每一小块进行拼接</li>
</ul>
<pre><code class="language-python">cl = cv2.createCLAHE(clipLimit, tileGridSize)
result = cl.apply(image)
</code></pre>
<ul>
<li>createCLAHE 参数
<ul>
<li>clipLimit：对比度限制，默认是 40</li>
<li>tileGridSize：分块的大小，默认为 8 × 8</li>
</ul>
</li>
<li>apply 参数
<ul>
<li>image：灰度图像</li>
</ul>
</li>
</ul>
</li>
<li>
<p>案例演示：<a href="https://github.com/ZZHow1024/OpenCV-Learning/blob/main/03OpenCV%E5%9B%BE%E5%83%8F%E5%A4%84%E7%90%86/histogram.ipynb"><strong>histogram.ipynb</strong></a></p>
</li>
</ul>
<h1>1.5边缘检测</h1>
<ul>
<li>
<p>概述</p>
<ul>
<li>目的：标识数字图像中亮度变化明显的点</li>
<li>作用：大幅度地减少了数据量，并且剔除了可以认为不相关的信息，保留了图像重要的结构属性</li>
<li>边缘检测方法
<ul>
<li>基于搜索
<ul>
<li>通过寻找图像<strong>一阶导数</strong>中的最大值来检测边界，然后利用计算结果估计边缘的局部方向，通常采用梯度的方向，并利用此方向找到局部梯度模的最大值</li>
<li>代表算法：Sobel 算子和 Scharr 算子</li>
</ul>
</li>
<li>基于零穿越
<ul>
<li>通过寻找图像<strong>二阶导数</strong>零穿越来寻找边界</li>
<li>代表算法：Laplacian 算子</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<p>Sobel 算子</p>
<ul>
<li>Sobel 边缘检测算法比较简单，实际应用中效率比 Canny <strong>效率更高</strong>，但是边缘不如Canny 检测的准确</li>
<li>注意：当内核大小为 3 时，Sobel 内核可能产生比较明显的误差，为解决这一问题，我们使用 Scharr 函数，但该函数仅作用于大小为 3 的内核</li>
<li>Scharr 函数该函数的运算与 Sobel 函数<strong>一样快</strong>，但结果却<strong>更加精确</strong></li>
</ul>
<pre><code class="language-python">cv2.Sobel(src, ddepth, dx, dy, dst, ksize, scale, delta, borderType)
</code></pre>
<ul>
<li>参数
<ul>
<li>src：传入的图像</li>
<li>ddepth：图像的深度</li>
<li>dx 和 dy：指求导的阶数，0 表示这个方向上没有求导，取值为0、1</li>
<li>ksize：是 Sobel 算子的大小，即卷积核的大小，必须为奇数 1、3、5、7，默认为 3
<ul>
<li><strong>注意：如果 ksize=-1，就演变成为 3 × 3 的 Scharr 算子</strong></li>
</ul>
</li>
<li>scale：缩放导数的比例常数，默认情况为没有伸缩系数</li>
<li>borderType：图像边界的模式，默认值为 cv2.BORDER_DEFAULT</li>
</ul>
</li>
</ul>
<pre><code class="language-python">Scale_abs = cv2.convertScaleAbs(x) # 格式转换
result = cv2.addWeighted(src1, alpha, src2, beta) # 图像混合
</code></pre>
</li>
<li>
<p>Laplacian 算子</p>
<ul>
<li>Laplacian 是利用二阶导数来检测边缘</li>
</ul>
<pre><code class="language-python">cv2.Laplacian(src, ddepth, ksize)
</code></pre>
<ul>
<li>参数
<ul>
<li>src：需要处理的图像</li>
<li>ddepth：图像的深度，-1 表示采用的是原图像相同的深度，目标图像的深度必须大于等于原图像的深度</li>
<li>ksize：算子的大小，即卷积核的大小，必须为 1, 3, 5, 7</li>
</ul>
</li>
</ul>
</li>
<li>
<p>Canny 边缘检测</p>
<ul>
<li>Canny 边缘检测算法是一种非常流行的边缘检测算法，是 John F. Canny 于 1986 年提出的，被认为是最优的边缘检测算法</li>
<li>原理
<ol>
<li>噪声去除：高斯滤波</li>
<li>计算图像梯度：sobel 算子，计算梯度大小和方向</li>
<li>非极大值抑制：利用梯度方向像素来判断当前像素是否为边界点</li>
<li>滞后阈值：设置两个阈值，确定最终的边界</li>
</ol>
</li>
</ul>
<pre><code class="language-python">cv2.Canny(image, threshold1, threshold2)
</code></pre>
<ul>
<li>参数
<ul>
<li>image：灰度图</li>
<li>threshold1：minval，较小的阈值将间断的边缘连接起来</li>
<li>threshold2：maxval，较大的阈值检测图像中明显的边缘</li>
</ul>
</li>
</ul>
</li>
<li>
<p>案例演示：<a href="https://github.com/ZZHow1024/OpenCV-Learning/blob/main/03OpenCV%E5%9B%BE%E5%83%8F%E5%A4%84%E7%90%86/edge_detection.ipynb"><strong>edge_detection.ipynb</strong></a></p>
</li>
</ul>
<h1>1.6模板匹配</h1>
<ul>
<li>在给定的图片中查找和模板最相似的区域，该算法的输入包括模板和图片，整个任务的思路就是按照滑窗的思路不断的移动模板图片，计算其与图像中对应区域的匹配度，最终将匹配度最高的区域选择为最终的结果</li>
</ul>
<pre><code class="language-python">cv2.matchTemplate(image, template, method)
</code></pre>
<ul>
<li>参数
<ul>
<li>img：要进行模板匹配的图像</li>
<li>template：模板</li>
<li>method：实现模板匹配的算法
<ol>
<li>平方差匹配(<code>cv.TM_SQDIFF</code>)：利用模板与图像之间的平方差进行匹配，最好的匹配是 0，匹配越差，匹配的值越大</li>
<li>相关匹配(<code>cv.TM_CCORR</code>)：利用模板与图像间的乘法进行匹配，数值越大表示匹配程度较高，越小表示匹配效果差</li>
<li>利用相关系数匹配(<code>cv.TM_CCOEFF</code>)：利用模板与图像间的相关系数匹配，1 表示完美的匹配，-1 表示最差的匹配</li>
</ol>
</li>
</ul>
</li>
<li>完成匹配
<ul>
<li>使用 <code>cv.minMaxLoc</code> 方法查找最大值所在的位置即可</li>
<li>如果使用平方差作为比较方法，则最小值位置是最佳匹配位置</li>
</ul>
</li>
<li>案例演示：<a href="https://github.com/ZZHow1024/OpenCV-Learning/blob/main/03OpenCV%E5%9B%BE%E5%83%8F%E5%A4%84%E7%90%86/template_matching.ipynb"><strong>template_matching.ipynb</strong></a></li>
</ul>
<h1>1.7霍夫变换</h1>
<ul>
<li>
<p>霍夫变换常用来提取图像中的直线和圆等几何形状</p>
</li>
<li>
<p>霍夫线检测</p>
<pre><code class="language-python">cv2.HoughLines(image, rho, theta, threshold)
</code></pre>
<ul>
<li>参数
<ul>
<li>img：检测的图像，要求是二值化的图像，所以在调用霍夫变换之前首先要进行二值化，或者进行 Canny 边缘检测</li>
<li>rho：$ρ$ 的精确度</li>
<li>theta：$θ$ 的精确度</li>
<li>threshold：阈值，只有累加器中的值高于该阈值时才被认为是直线</li>
</ul>
</li>
</ul>
</li>
<li>
<p>霍夫圆检测</p>
<ul>
<li>OpenCV 中使用<strong>霍夫梯度法</strong>进行圆形的检测</li>
<li>霍夫梯度法将霍夫圆检测范围两个阶段
<ol>
<li>检测圆心</li>
<li>利用圆心推导出圆半径</li>
</ol>
</li>
</ul>
<pre><code class="language-python">cv2.HoughCircles(image, method, dp, minDist, param1=100, param2=100, minRadius=0, maxRadius=0)
</code></pre>
<ul>
<li>参数
<ul>
<li>image：输入图像，应输入灰度图像</li>
<li>method：使用霍夫变换圆检测的算法，参数为 <code>cv.HOUGH_GRADIENT</code></li>
<li>dp：霍夫空间的分辦率，dp=1 时表示霍夫空间与输入图像空间的大小一致，dp=2 时霍夫空间是输入图像空间的一半，以此类推</li>
<li>minDist：圆心之间的最小距离，如果检测到的两个圆心之间距离小于该值，则认为它们是同一个圆心</li>
<li>param1：边缘检测时使用 Canny 算子的高阈值，低阈值是高阈值的一半</li>
<li>param2：检测圆心和确定半径时所共有的阈值</li>
<li>minRadius：所检测到的圆半径的最小值</li>
<li>maxRadius：所检测到的圆半径的最大值</li>
</ul>
</li>
</ul>
</li>
<li>
<p>案例演示：<a href="https://github.com/ZZHow1024/OpenCV-Learning/blob/main/03OpenCV%E5%9B%BE%E5%83%8F%E5%A4%84%E7%90%86/hough_transform.ipynb"><strong>hough_transform.ipynb</strong></a></p>
</li>
</ul>