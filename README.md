# CG-assignment-2
作业二：光照与纹理映射
代码目录结构如下：
<img width="1376" height="1190" alt="image" src="https://github.com/user-attachments/assets/02eb5fff-787b-4bdf-a0b7-a3c2782ddd31" />

主要考核：光照计算、纹理映射、凹凸纹理、阴影图等。具体任务要求如
下：
1. 球面三角化与纹理映射（2 分）：
· 在顶点着色器中正确处理球面顶点变换(shaders\task1_sphere.vert)；
· 在片段着色器中实现纹理采样(shaders\task1_sphere.frag)
2. 纹理贴图反走样（2 分）:
· 在片段着色器中实现 Mipmap 或多重采样(shaders\task2_antialias.frag)
3. Blinn-Phong 光照模型(3 分)：
· Flat Shading：修改顶点着色器（shaders\task3_flat.vert）和片段着色
器（shaders\ task3_flat.frag）
· Gouraud Shading：修改顶点着色器（shaders\task3_gouraud.vert）和
片段着色器（shaders\task3_gouraud.frag）
· Phong Shading：修改顶点着色器（shaders\task3_phong.vert）和片
段着色器（shaders\task3_phong.frag）
4. Bump Mapping（2 分）：
· 在片段着色器中读取高度图，扰动法线并应用到光照计算
（shaders\task4_bump.frag）
5. 阴影贴图（1 分）：
· 在着色器中实现阴影计算（shaders\task5_shadow.vert，
shaders\task5_shadow.frag）
6. 自由创作（可选，2 分）：
· 在现有的框架下，重写一个顶点着色器和片元着色器，渲染场景可以
不变，用着色器自定义渲染效果，例如实现金属、玻璃等不同材质效
果，添加天空盒或环境反射等。没有具体要求，自由发挥即可。
Ps：为了更好地对比效果，可以修改 py 文件里的一些参数，例如相机位
置、球面几何精细度等。
作业提交要求：
i) 代码 + 报告
j) 报告里需简要说明每个考核点的实现过程，并给出最终渲染的结果图
像。
k) 会根据代码实现细节和渲染的结果图进行给分。
