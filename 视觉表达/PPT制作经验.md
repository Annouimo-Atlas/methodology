# PPT 制作经验（初稿）

来自 2026 年 12 月[自由学习启动会](https://www.annouimo.com/research/free-learning/)制作实践。使用 HTML、CSS、JavaScript 制作可在浏览器放映的 PPT。以下是本次的具体经验，不是一套必须遵循的制作流程。数学图解的具体设计另见[数学可视化经验](数学可视化经验.md)。

## 平方和页面：图片、公式和文字各自承担表达

[早期版](https://github.com/Annouimo/free-learning/blob/9fde40567d0978daefb184563abc08f9c603b9b1/kickoff/01.html) · [重排版](https://github.com/Annouimo/free-learning/blob/299d8d43c7da36d2a85d0129b3358e36f6251344/kickoff/01.html) · [最终页面](https://www.annouimo.com/research/free-learning/#/squares)

这页的目的不是单纯推导平方和公式，而是让听众体验：同一数学结论可以有不同的理解方式。早期版本在同一画面堆叠了多个解释区，图旁的文字重复表达图本身已经显示的内容；数学归纳法的过程却不够完整，削弱了两种方法的对比。

修改后的页面左边保留完整归纳证明，右边从高斯配对引出三角形动画，公式放在共同标题区域。减少重复说明，把结论放到视觉上独立的页底。归纳法的证明是必要论据，不应为了视觉简洁而删除。只有三角形的变换需要动画，其他内容保持稳定，可以随时阅读。

这比先写大量讲稿再插入图像更接近实际的表达设计：先明确这一页需要说明什么，再分配文字、公式、图形、动画的职责。

## 第二部分：不为举例而举例

[最终页面](https://www.annouimo.com/research/free-learning/#/ai) · [页面源码](https://github.com/Annouimo/free-learning/blob/daf2ee83cc81a4ae41f977195506f75e4e8c1146/kickoff/src/slides/ai.html)

原先考虑增加多个数学案例，分别展示图解、生活比喻等方式。讨论认为，上一部分的平方和已经说明更换解释方式的价值，这里真正想告诉听众的是，可以请 AI 帮自己寻找不同的解释。

于是只用一页：左边回到学生第一次问 AI 的情境，中间突出下一句提问，右边用分岔结构列出图形辅助、物理类比、追溯动机、建立联系、计算实验和继续寻找等方向。无需逐个讲解新概念，也不为每条分支增加动画。

页面围绕一个需要理解的问题设计，其他有价值的内容若不服务于眼前目的，也可以暂不放入。

## 第三部分：不用每一幕重新建立图景

[五幕初稿源码](https://github.com/Annouimo/free-learning/blob/5804dd2652616fde792c42524c14ddf10dcdbc22/kickoff/03.html) · [重组四幕的版本](https://github.com/Annouimo/free-learning/commit/2d59139a2eb77d564febab93c2551f340b555496) · [最终演示入口](https://www.annouimo.com/research/free-learning/#/knowledge)

试讲表明，虽然每一步解释已较清楚，但行列式、秩、可逆、方程组等内容仍缺乏整体感。后续没有增加更多独立案例，而是改变讲解顺序，统一使用同一组矩阵和参照系，并让知识图在每幕后逐步增加已建立的联系。

最终从矩阵和基向量，到面积和维数，再到原像和解集，最后通过换基理解伸缩，回看起初的面积变化。知识图反复出现但保留已完成状态，前后场景因此有明确关系。

页面之间的设计与单页布局同样重要。动画和跨页对象的延续应服从论述，不能单凭单个画面是否精彩来评价。

## 第四部分：配图也在表达观点

[改图前的版本](https://github.com/Annouimo/free-learning/blob/7ebba21d9dda6c03a902e6bf60454528754079b7/kickoff/04.html) · [更换配图的提交](https://github.com/Annouimo/free-learning/commit/c4d7d75eb50479a03909b8ab06a7ed7bd30ab5bc) · [最终页面](https://www.annouimo.com/research/free-learning/#/plan)

原来“自主探索”复用了表现课堂和 AI 学习受挫的插画。发起人指出，这会给自主探索带来负面寓意。更换为学生对照电脑图解和纸笔主动探索的画面后，配图与这一阶段的行动更加一致。

审阅配图不仅看风格与画质，还应观察人物状态、动作和图中内容是否与它承担的论述一致。后续放映还发现中间 SVG 的公式被裁切；以匹配实际图片区域的视口修正，而非改变整个页面：[修改](https://github.com/Annouimo/free-learning/commit/daf2ee83cc81a4ae41f977195506f75e4e8c1146)。实际渲染是审阅的一部分。

## 技术实现和维护

[迁移 Reveal.js 与 KaTeX](https://github.com/Annouimo/free-learning/commit/d098a4b67dca1ab7ce02da4aa6616f122c3f829b) · [移除重复放映功能](https://github.com/Annouimo/free-learning/commit/0282aeaf8f1a0fbf65b33d1b6629f5ef53e4be37) · [最终源码及构建说明](https://github.com/Annouimo/free-learning/tree/main/kickoff)

这个项目早期自主实现了页间导航、画布缩放和放映控制，后来使用 Reveal.js 承担页面、分步、导航和总览，删除已有库可以完成的定制功能。KaTeX 用于数学公式；数学图形和复杂变化仍以 SVG、Canvas 与 JavaScript 实现。没有为简单的页面组织引入更重的前端框架。

源码分为各页内容、共享样式和需要的专用动画；使用轻量构建脚本同时生成多文件网站和内嵌全部资源的单文件离线版。前者适合在线发布，后者用于断网放映或分享。个人网站的正式发布与预览分离，研究栏目提供下载入口。具体做法可以直接查看项目源码，不在这里复制代码。

本次协作从内容取舍出发，逐部分讨论并制作真页面，依据真实效果调整设计，最后才迁移框架、整理及部署。许多修改来自试讲和实际查看，不是预先制定完整规范。完成目标后停止精修，后续根据新的真实使用问题再改。
