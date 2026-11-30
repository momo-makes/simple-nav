# simple-nav
一个极简的个人导航页，收录常用网站。
🌌 NeonNav - 极简全栈导航站 (Cloudflare Workers 单文件版)
一款轻量级、零成本、高颜值的个人导航页。前端展示 + 后台管理 + 访客提交，所有功能浓缩在一个单文件 JS 中。基于 Cloudflare Workers 和 KV 存储构建，让你无需购买服务器即可拥有专属的炫酷主页。

✨ 核心特性
🚀 极致轻量：纯单文件架构，零额外依赖，直接部署为 Cloudflare Worker。

🎨 双主题切换：内置 Neon (霓虹科技暗黑风) 和 Business (清新磨砂亮色风) 两种精美 UI。

📱 完美响应式：PC 端采用优雅侧边栏，移动端自动切换为汉堡菜单与横向滑动分类栏。

🛠️ 强大的后台管理：

链接管理：支持一键抓取网站元数据（标题/描述/图标）、粘贴图片自动压缩上传（Base64）、拖拽排序、自定义角标。

审核管理：访客可前端提交收录，管理员可后台批量通过或拒绝。

布局定制：支持按分类独立设置 PC 端列数、手机端列数以及最大显示行数。

⚡ Cache API 缓存：自动利用 Cloudflare 边缘缓存，大幅提升访问速度，减轻 KV 读取压力。

🔒 安全鉴权：基于 HMAC 签名的 Token 验证机制，保护你的后台接口安全。

❄️ 彩蛋特效：默认霓虹主题自带优雅的粒子飘落特效。

🛠️ 部署要求与环境准备
在开始部署之前，你需要准备以下东西：

一个 Cloudflare 账号（免费版即可）。

（可选但强烈推荐）一个你自己的域名。如果没有，Cloudflare 会分配一个 *.workers.dev 的免费二级域名（注：国内部分地区可能无法直接访问，建议绑定自定义域名）。

核心依赖项：
Cloudflare Workers：负责运行此代码。

Cloudflare KV：负责存储你的配置和链接数据。

环境变量：用于保护你的后台密码。

🚀 部署指南 (两种方式)
方式一：在线面板部署（最简单，推荐新手）
无需懂任何命令行，直接在网页上完成：

创建 KV 命名空间

登录 Cloudflare 控制台，进入 Workers & Pages -> KV。

点击 创建命名空间，命名为 LINKS_DB（名字可自定义，但绑定变量时需保持一致）。

创建 Worker 项目

进入 Workers & Pages，点击 创建应用程序 -> 创建 Worker。

给项目起个名字（例如 momo-nav），点击部署。

粘贴代码

部署后，点击 编辑代码。

将项目中的 worker.js（或者你刚才复制的代码）全部粘贴进去，覆盖掉原有的默认代码。

配置环境变量 (必做)

返回到该 Worker 的设置页面，点击 设置 -> 变量 -> 添加环境变量。

添加变量名：ADMIN_PASSWORD，值：你设置的后台登录密码。

（可选进阶）添加变量名：ADMIN_SECRET，值：一段随机乱码（用于给 Token 签名，如果不设置会默认使用密码）。

绑定 KV 存储 (必做)

在设置页面，点击 变量 -> KV 命名空间绑定。

变量名称 填入：LINKS_DB (必须完全一致，因为代码里写的是 env.LINKS_DB)。

KV 命名空间 选择你刚才创建的那个。

重新部署：点击右上角的“保存并部署”。

方式二：Wrangler CLI 部署（适合进阶用户）
如果你喜欢在本地用命令操作：

bash
# 1. 克隆仓库
git clone https://github.com/momo-makes/你的仓库名.git
cd 你的仓库名

# 2. 安装 Wrangler
npm install -g wrangler

# 3. 登录 Cloudflare
wrangler login

# 4. 修改 wrangler.toml (如果没有可自行创建并配置 KV)
# 5. 发布代码
wrangler publish
📖 使用说明
如何进入后台？
在浏览器中直接访问你的域名并在后面加上 /admin，例如：https://你的域名.com/admin。

输入你刚才设置的 ADMIN_PASSWORD 即可登录。

隐藏入口：连续点击你网站左上角的 Logo 5次，也会弹出登录框。

如何添加数据？
在后台“系统配置”中修改网站标题、副标题等基本信息。

在“分类管理”中编辑你的分类图标（支持 FontAwesome 代码或图片 URL）、列数等。

在“链接管理”中添加你的首个链接，填入 URL 后点击“获取信息”，系统会自动帮你抓取图标和标题。

🛡️ 开源协议
本项目采用 MIT License 开源协议。你可以随意修改、分发、商用，保留原作者署名即可。

Powered by Cloudflare Workers | Crafted with ❤️ by momo-makes
