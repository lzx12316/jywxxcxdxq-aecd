# 基于微信小程序的小区服务管理系统pf

> 🎓 **计算机毕业设计 · 基于微信小程序的小区服务管理系统pf**
>
> 本仓库只放**项目介绍 + 运行截图**（截图是站点带水印的原图，存在仓库 `images/` 里）。
>
> 👉 **完整可运行源码 / 数据库脚本 / 部署文档：[点我获取](https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E5%B0%8F%E5%8C%BA%E6%9C%8D%E5%8A%A1%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9Fpf?utm_source=github)**
>
> 💬 咨询微信：**ir9372**　|　🌐 更多项目：[极客代码 geekcode.top](https://geekcode.top/?utm_source=github)
>
> 📌 项目详情页：<https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E5%B0%8F%E5%8C%BA%E6%9C%8D%E5%8A%A1%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9Fpf?utm_source=github>


<table><td width="230" align="center"><a href="https://geekcode.top/?utm_source=github"><img src="images/15.jpg" alt="微信名片" width="220"></a><br><b>扫码加微信 ir9372</b></td><td valign="middle">📦 源码 = 项目介绍 + 全部运行截图 + 数据库 + 部署文档<br>👉 点上方任意截图，直接跳到 <b>极客代码 geekcode.top</b> 详情页</td></table>

---

<h1>基于微信小程序的小区服务管理系统pf</h1>
<h2>项目概述</h2>
<p>本项目为基于微信小程序的小区服务管理系统，旨在通过数字化手段提升社区管理效率与居民生活体验。系统采用前后端分离架构，前端包含面向居民的微信小程序端及面向物业管理人员的 Web 后台管理端，后端基于 Java 技术栈构建。核心功能涵盖小区公告发布、房屋信息管理、安保人员排班与分配、用户反馈处理、在线客服聊天以及论坛交流等模块。适用人群主要为小区居民（使用小程序端）和物业管理工作人员（使用后台端）。技术架构上，后端选用 Spring Boot 框架结合 MyBatis-Plus 进行数据持久化，使用 Shiro 实现权限控制，Thymeleaf 渲染后台页面；小程序端通过 REST API 与后端交互。该系统解决了传统小区管理中信息传递滞后、人员调度混乱及服务响应慢的问题，实现了社区服务的智能化与规范化。</p>
<h2>技术架构</h2>
<h3>1. 总体架构设计</h3>
<p>系统采用典型的 B/S 架构与 C/S 混合模式，具体分为三层：表现层、业务逻辑层和数据访问层。</p>
<ul>
<li><strong>表现层</strong>：由微信小程序前端（用户端）和 Thymeleaf 模板引擎生成的 Web 后台页面（管理端）组成。</li>
<li><strong>业务逻辑层</strong>：基于 Spring Boot 框架，负责处理 HTTP 请求、业务规则校验及事务管理。</li>
<li><strong>数据访问层</strong>：使用 MyBatis-Plus 作为 ORM 框架，直接与 MySQL 数据库交互，提供高效的 CRUD 操作支持。</li>
</ul>
<h3>2. 前后端交互方式</h3>
<ul>
<li><strong>小程序端与后端</strong>：采用 RESTful API 风格进行通信。小程序通过 <code>wx.request</code>发起 JSON 格式的数据请求，后端 Controller 接收请求并返回标准 JSON 数据。这种无状态交互确保了接口的通用性和安全性。</li>
<li><strong>Web 后台与后端</strong>：由于后台页面由 Thymeleaf 服务端渲染，前端页面直接嵌入在 Spring Boot 应用中。表单提交通过传统的 POST/GET 请求发送至后端 Controller，后端处理后重定向或刷新页面。</li>
</ul>
<h3>3. 核心技术选型理由</h3>
<ul>
<li><strong>Spring Boot</strong>：简化了 Spring 应用的初始搭建和开发过程，内置 Tomcat 容器，适合快速构建微服务或单体应用，具备良好的生态兼容性。</li>
<li><strong>MyBatis-Plus</strong>：在 MyBatis 基础上增强，提供了通用的 CRUD 接口和多表查询功能，大幅减少了样板代码，提升了开发效率。</li>
<li><strong>Apache Shiro</strong>：轻量级的安全框架，用于处理身份认证（Authentication）、授权（Authorization）、会话管理和加密。相比 Spring Security，Shiro 配置更灵活，适合中小型项目的权限管理需求。</li>
<li><strong>Thymeleaf</strong>：现代服务器端 Java 模板引擎，能够自然地在 HTML 中显示动态内容，且支持静态原型预览，便于后台管理界面的开发与维护。</li>
<li><strong>MySQL</strong>：关系型数据库，成熟稳定，支持事务处理，满足小区管理系统对数据一致性和完整性的要求。</li>
</ul>
<h2>功能模块</h2>
<p>根据提供的路由列表、Controller 名称及截图功能，系统主要划分为以下两大模块：</p>
<h3>1. Web 后台管理端</h3>
<p>后台管理端供物业管理员使用，主要通过浏览器访问，负责系统的核心数据管理与业务流程监控。</p>
<table>
<thead>
<tr>
<th align="left">功能模块</th>
<th align="left">对应路由/Controller</th>
<th align="left">主要功能描述</th>
</tr>
</thead>
<tbody><tr>
<td align="left"><strong>用户管理</strong></td>
<td align="left"><code>/users</code>, <code>UsersController</code></td>
<td align="left">管理系统注册用户，包括账号增删改查、角色分配及基本信息维护。</td>
</tr>
<tr>
<td align="left"><strong>员工管理</strong></td>
<td align="left"><code>/yuangong</code></td>
<td align="left">管理物业内部员工信息，如职位、联系方式及在职状态。</td>
</tr>
<tr>
<td align="left"><strong>房屋管理</strong></td>
<td align="left"><code>/fangwu</code>, <code>FangwuController</code></td>
<td align="left">录入和维护小区楼栋、单元、房号及业主关联信息。</td>
</tr>
<tr>
<td align="left"><strong>安保管理</strong></td>
<td align="left"><code>/anbao</code>, <code>AnbaoController</code></td>
<td align="left">管理安保人员档案、巡逻记录及值班安排。</td>
</tr>
<tr>
<td align="left"><strong>安保分配</strong></td>
<td align="left"><code>/anbaoFenpei</code>, <code>AnbaoFenpeiController</code></td>
<td align="left">将安保任务或岗位分配给具体的安保人员，实现责任到人。</td>
</tr>
<tr>
<td align="left"><strong>公告管理</strong></td>
<td align="left"><code>/gonggao</code>, <code>GonggaoController</code></td>
<td align="left">发布小区通知、停水停电公告等，支持富文本编辑与定时发布。</td>
</tr>
<tr>
<td align="left"><strong>反馈管理</strong></td>
<td align="left"><code>/fankiu</code>, <code>FankiuController</code></td>
<td align="left">接收并处理居民提交的投诉、建议或服务请求，跟踪处理状态。</td>
</tr>
<tr>
<td align="left"><strong>论坛管理</strong></td>
<td align="left"><code>/forum</code>, <code>ForumController</code></td>
<td align="left">审核和管理居民发布的帖子、评论，维护社区讨论区秩序。</td>
</tr>
<tr>
<td align="left"><strong>客服聊天</strong></td>
<td align="left"><code>/chat</code>, <code>ChatController</code></td>
<td align="left">提供在线即时通讯功能，管理员可回复居民咨询。</td>
</tr>
<tr>
<td align="left"><strong>字典管理</strong></td>
<td align="left"><code>/dictionary...</code></td>
<td align="left">维护系统基础数据字典，如性别、房屋类型、反馈状态、公告类型等，确保数据标准化。</td>
</tr>
<tr>
<td align="left"><strong>轮播图管理</strong></td>
<td align="left"><code>/weixui</code> (推测)</td>
<td align="left">管理小程序首页展示的轮播图片资源，用于宣传或重要通知展示。</td>
</tr>
<tr>
<td align="left"><strong>系统配置</strong></td>
<td align="left"><code>/config</code>, <code>ConfigController</code></td>
<td align="left">设置系统参数，如上传文件路径、默认头像、网站标题等全局配置。</td>
</tr>
<tr>
<td align="left"><strong>登录认证</strong></td>
<td align="left"><code>/login</code> (隐含)</td>
<td align="left">管理员账号登录入口，集成 Shiro 进行身份验证。</td>
</tr>
</tbody></table>
<p><em>(注：路由中的 <code>/anpai</code>, <code>/fenpei</code> 分别对应“安排”和“分配”功能，通常涉及安保或维修任务的调度；<code>/dictionaryAnbaoFenpei</code> 等为相关字典项。)</em></p>
<h3>2. 微信小程序用户端</h3>
<p>小程序端面向小区居民，提供便捷的信息获取与服务申请渠道。基于后台功能推断其前端能力如下：</p>
<table>
<thead>
<tr>
<th align="left">功能模块</th>
<th align="left">核心功能描述</th>
</tr>
</thead>
<tbody><tr>
<td align="left"><strong>首页浏览</strong></td>
<td align="left">展示轮播图、最新公告、常用服务入口及社区热点话题。</td>
</tr>
<tr>
<td align="left"><strong>公告资讯</strong></td>
<td align="left">查看物业发布的各类通知，支持图文详情阅读。</td>
</tr>
<tr>
<td align="left"><strong>我的房屋</strong></td>
<td align="left">绑定并查看个人名下房产信息，可能包含缴费记录或门禁权限状态。</td>
</tr>
<tr>
<td align="left"><strong>服务反馈</strong></td>
<td align="left">填写并提交投诉、报修或建议表单，实时查看反馈处理进度。</td>
</tr>
<tr>
<td align="left"><strong>在线聊天</strong></td>
<td align="left">与物业客服进行一对一文字沟通，咨询相关问题。</td>
</tr>
<tr>
<td align="left"><strong>社区论坛</strong></td>
<td align="left">浏览邻居发布的帖子，参与讨论，点赞或评论。</td>
</tr>
<tr>
<td align="left"><strong>个人中心</strong></td>
<td align="left">修改个人资料（昵称、头像、手机号），查看消息通知，退出登录。</td>
</tr>
</tbody></table>
<p><em>(注：小程序具体页面结构需依据 <code>app.json</code> 确认，但基于后端提供的 API 能力，上述功能是必然存在的映射。)</em></p>
<h2>用户角色与权限</h2>
<p>系统基于 Apache Shiro 框架实现细粒度的权限控制，主要定义了两类核心角色：</p>
<h3>1. 超级管理员 / 物业管理员 (Admin)</h3>
<ul>
<li><strong>访问范围</strong>：Web 后台管理系统。</li>
<li><strong>权限特征</strong>：拥有最高权限，可对系统进行全量管理。</li>
<li><strong>具体权限</strong>：</li>
<li><strong>数据管理权</strong>：对所有实体（用户、房屋、公告、反馈等）执行创建、读取、更新、删除（CRUD）操作。</li>
<li><strong>流程控制权</strong>：审批用户反馈，指派安保任务，审核论坛帖子。</li>
<li><strong>配置权</strong>：修改系统字典、轮播图内容及全局配置参数。</li>
<li><strong>用户管理权</strong>：重置密码、禁用账号、分配后台子角色（若存在多级管理员）。</li>
</ul>
<h3>2. 普通用户 / 小区居民 (User)</h3>
<ul>
<li><strong>访问范围</strong>：微信小程序前端。</li>
<li><strong>权限特征</strong>：仅具备自身数据的读写权限及部分公共信息的只读权限。</li>
<li><strong>具体权限</strong>：</li>
<li><strong>信息查看权</strong>：浏览公开的公告、论坛帖子、轮播图及帮助文档。</li>
<li><strong>个人数据操作权</strong>：注册/登录、修改个人信息、查看自己的房屋绑定状态。</li>
<li><strong>服务申请权</strong>：提交反馈单、发起客服聊天会话。</li>
<li><strong>互动权</strong>：在论坛发帖、回复评论（受后台审核机制约束）。</li>
<li><strong>限制</strong>：无法访问任何后台管理接口，无法查看其他用户的隐私数据。</li>
</ul>
<h3>3. 权限交互示意</h3>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E5%B0%8F%E5%8C%BA%E6%9C%8D%E5%8A%A1%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9Fpf?utm_source=github" title="查看完整源码"><img src="images/01.jpg" alt="架构图"></a></p>
<h2>项目特色与创新点</h2>
<ol>
<li><p><strong>闭环的服务管理体系</strong>：
   项目不仅仅是一个信息发布平台，而是构建了从“问题提出”（用户反馈/聊天）到“任务分配”（安保分配/安排）再到“结果处理”（反馈状态更新）的完整业务闭环。通过 <code>Fankiu</code>（反馈）与 <code>AnbaoFenpei</code>（安保分配）等模块的联动，实现了物业服务的精细化调度。</p>
</li>
<li><p><strong>多维度的数据字典驱动</strong>：
   系统设计了丰富的字典模块（如 <code>dictionaryFankiuZhuangtai</code>, <code>dictionaryLoudong</code>, <code>dictionaryFangwu</code> 等），将非结构化的业务状态转化为标准化的枚举值。这不仅保证了前后端数据的一致性，也为后续的数据统计和分析提供了结构化基础。</p>
</li>
<li><p><strong>即时通讯与异步处理的结合</strong>：
   集成了 <code>ChatController</code> 实现实时客服聊天，同时保留 <code>Feedback</code> 异步工单系统。这种双轨制服务模式既满足了紧急问题的快速响应，又保障了复杂问题的流程化追踪，提升了用户体验。</p>
</li>
<li><p><strong>轻量级且安全的权限架构</strong>：
   摒弃了复杂的 RBAC 多层级模型，针对小区管理场景采用了简洁高效的角色划分。利用 Shiro 的注解式权限控制，在代码层面清晰隔离了管理端与用户端的接口访问权限，降低了越权访问的安全风险。</p>
</li>
<li><p><strong>多端协同的统一后端支撑</strong>：
   同一套 Java 后端代码同时支撑 Web 管理端（Thymeleaf 渲染）和微信小程序端（REST API），避免了多端重复开发业务逻辑，保证了数据源的绝对一致性，降低了维护成本。</p>
</li>
</ol>
<h2>部署环境</h2>
<p>为确保系统正常运行，需准备以下软硬件环境：</p>
<h3>1. 硬件环境</h3>
<ul>
<li><strong>服务器</strong>：推荐配置 CPU 2核及以上，内存 4GB 及以上，硬盘 50GB 以上。</li>
<li><strong>开发机</strong>：Windows/macOS/Linux 任意主流操作系统，内存 8GB 以上。</li>
</ul>
<h3>2. 软件环境</h3>
<ul>
<li><strong>JDK</strong>：Java Development Kit 1.8 或更高版本（兼容 Spring Boot 2.x/3.x 系列）。</li>
<li><strong>数据库</strong>：MySQL 5.7 或 MySQL 8.0+。需启用 InnoDB 存储引擎以支持事务。</li>
<li><strong>构建工具</strong>：Maven 3.6+ 或 Gradle（用于依赖管理和项目打包）。</li>
<li><strong>Web 服务器</strong>：内置 Tomcat（Spring Boot 自带），无需单独安装外部 Tomcat/Nginx（生产环境建议前置 Nginx 做反向代理和 SSL 卸载）。</li>
<li><strong>前端开发工具</strong>：</li>
<li><strong>微信小程序</strong>：微信开发者工具（WeChat DevTools）。</li>
<li><strong>Node.js</strong>：如果小程序前端使用了 Vue/Uni-app 等框架编译，需安装 Node.js v14+ 及 npm/yarn。若为原生小程序开发，则仅需微信开发者工具。</li>
<li><strong>IDE</strong>：IntelliJ IDEA 或 Eclipse（用于后端开发）。</li>
</ul>
<h3>3. 关键配置文件说明</h3>
<ul>
<li><code>application.yml</code> / <code>application.properties</code>：需配置数据库连接 URL、用户名、密码，以及 Shiro 相关的密钥或 Realm 配置。</li>
<li><code>pom.xml</code>：确保引入 <code>spring-boot-starter-web</code>, <code>mybatis-plus-boot-starter</code>, <code>shiro-spring</code>, <code>mysql-connector-java</code> 等核心依赖。</li>
</ul>
<h2>五、技术特性</h2>
<ul>
<li>前后端集成部署，前端资源打包至后端 static 目录</li>
<li>使用 MyBatis-Plus 简化数据访问层开发</li>
<li>集成 Shiro 权限框架实现角色权限控制</li>
</ul>
<h2>六、功能模块截图</h2>
<h3>微信小程序用户端</h3>
<h4>后台-安保</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E5%B0%8F%E5%8C%BA%E6%9C%8D%E5%8A%A1%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9Fpf?utm_source=github" title="查看完整源码"><img src="images/02.jpg" alt="后台-安保"></a></p>
<h4>后台-登录页</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E5%B0%8F%E5%8C%BA%E6%9C%8D%E5%8A%A1%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9Fpf?utm_source=github" title="查看完整源码"><img src="images/03.jpg" alt="后台-登录页"></a></p>
<h4>后台-反馈</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E5%B0%8F%E5%8C%BA%E6%9C%8D%E5%8A%A1%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9Fpf?utm_source=github" title="查看完整源码"><img src="images/04.jpg" alt="后台-反馈"></a></p>
<h4>后台-房屋</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E5%B0%8F%E5%8C%BA%E6%9C%8D%E5%8A%A1%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9Fpf?utm_source=github" title="查看完整源码"><img src="images/05.jpg" alt="后台-房屋"></a></p>
<h4>后台-公告</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E5%B0%8F%E5%8C%BA%E6%9C%8D%E5%8A%A1%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9Fpf?utm_source=github" title="查看完整源码"><img src="images/06.jpg" alt="后台-公告"></a></p>
<h4>后台-分配</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E5%B0%8F%E5%8C%BA%E6%9C%8D%E5%8A%A1%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9Fpf?utm_source=github" title="查看完整源码"><img src="images/07.jpg" alt="后台-分配"></a></p>
<h4>后台首页</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E5%B0%8F%E5%8C%BA%E6%9C%8D%E5%8A%A1%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9Fpf?utm_source=github" title="查看完整源码"><img src="images/08.jpg" alt="后台首页"></a></p>
<h4>后台-反馈处理</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E5%B0%8F%E5%8C%BA%E6%9C%8D%E5%8A%A1%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9Fpf?utm_source=github" title="查看完整源码"><img src="images/09.jpg" alt="后台-反馈处理"></a></p>
<h4>后台-轮播图</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E5%B0%8F%E5%8C%BA%E6%9C%8D%E5%8A%A1%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9Fpf?utm_source=github" title="查看完整源码"><img src="images/10.jpg" alt="后台-轮播图"></a></p>
<h4>后台-员工</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E5%B0%8F%E5%8C%BA%E6%9C%8D%E5%8A%A1%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9Fpf?utm_source=github" title="查看完整源码"><img src="images/11.jpg" alt="后台-员工"></a></p>
<h4>后台-客服聊天</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E5%B0%8F%E5%8C%BA%E6%9C%8D%E5%8A%A1%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9Fpf?utm_source=github" title="查看完整源码"><img src="images/12.jpg" alt="后台-客服聊天"></a></p>
<h3>后台管理端</h3>
<h4>后台-安保分配</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E5%B0%8F%E5%8C%BA%E6%9C%8D%E5%8A%A1%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9Fpf?utm_source=github" title="查看完整源码"><img src="images/13.jpg" alt="后台-安保分配"></a></p>
<h4>后台-安排</h4>
<p><a href="https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E5%B0%8F%E5%8C%BA%E6%9C%8D%E5%8A%A1%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9Fpf?utm_source=github" title="查看完整源码"><img src="images/14.jpg" alt="后台-安排"></a></p>

---

## 获取完整源码

| 项目 | 说明 |
| --- | --- |
| 项目名 | 基于微信小程序的小区服务管理系统pf |
| 运行截图 | 本文 14 张（站点带水印原图，仓库 `images/` 目录） |
| 完整源码 | [https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E5%B0%8F%E5%8C%BA%E6%9C%8D%E5%8A%A1%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9Fpf?utm_source=github](https://geekcode.top/archives/%E5%9F%BA%E4%BA%8E%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E5%B0%8F%E5%8C%BA%E6%9C%8D%E5%8A%A1%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9Fpf?utm_source=github) |
| 咨询微信 | **ir9372**（备注：jingpin-yuanma） |
| 更多项目 | [极客代码 geekcode.top](https://geekcode.top/?utm_source=github) |

> 需要源码、部署、改配置、跑不起来等问题，加微信 ir9372 沟通，说明项目名即可。
