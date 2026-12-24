<div align="center">

# 猫猫头音乐 · 管理端

猫猫头音乐的后台管理系统，用来维护用户、歌曲、歌手和歌单。

![Vue](https://img.shields.io/badge/Vue-3-4FC08D?logo=vuedotjs&logoColor=white)
![Quasar](https://img.shields.io/badge/Quasar-2-1976D2?logo=quasar&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-2-646CFF?logo=vite&logoColor=white)


<img src="docs/images/music.png" width="800" alt="歌曲管理">

<img src="docs/images/artist.png" width="800" alt="歌手管理">

</div>

> [!NOTE]
> 这是 2022 年的个人学习项目，已停止开发，部分功能没有做完，不要直接用于生产环境。

## 相关仓库

| 仓库 | 说明 |
| --- | --- |
| [CatHat-Music-BackEnd](https://github.com/GnaixEuy/CatHat-Music-BackEnd) | 后端：Spring Boot 接口服务 |
| **CatHat-Music-FrontEnd-admin**（本仓库） | 管理端：Vue 3 + Quasar 后台 |
| [CatHat-Music-FrontEnd-mp](https://github.com/GnaixEuy/CatHat-Music-FrontEnd-mp) | 小程序：微信小程序客户端 |
| [CatHat-Music-FrontEnd-APP](https://github.com/GnaixEuy/CatHat-Music-FrontEnd-APP) | APP：Flutter 客户端 |

## 功能

| 页面 | 内容 |
| --- | --- |
| 登录 | 只允许拥有 `ROLE_ADMIN` 角色的用户进入 |
| 用户管理 | 用户列表、添加用户 |
| 歌曲管理 | 按名称检索、添加、编辑、上架、下架，上传音乐文件，选择歌手 |
| 歌手管理 | 添加、编辑、上传照片，设置和取消推荐 |
| 歌单管理 | 歌单列表、添加歌单、上传封面 |

文件由浏览器直传腾讯云 COS，临时密钥从后端获取。

## 技术栈

Vue 3、Vite 2、Quasar 2、Vue Router 4、Vuex 4、Axios、腾讯云 COS JS SDK

## 运行项目

先启动[后端](https://github.com/GnaixEuy/CatHat-Music-BackEnd)，再启动管理端。已在 Node.js 18 下验证。

1. 克隆项目并安装依赖。请使用 Yarn，`package-lock.json` 与依赖不同步，`npm ci` 会失败

   ```bash
   git clone https://github.com/GnaixEuy/CatHat-Music-FrontEnd-admin.git && cd CatHat-Music-FrontEnd-admin
   ```

   ```bash
   yarn install --frozen-lockfile
   ```

2. 设置后端地址。默认是 `http://localhost`（80 端口），后端用其他端口时新建 `.env.local`，这个文件已被 Git 忽略

   ```bash
   echo 'VITE_API_HOST=http://localhost:8080' > .env.local
   ```

3. 启动，然后打开 <http://localhost:3000>

   ```bash
   yarn dev
   ```

登录页已预填后端的初始管理员账号，直接点登录即可。构建生产版本用 `yarn build`。

## 项目结构

```text
src
├── api           # 接口封装
├── components    # 歌手选择、文件上传组件
├── composables   # 列表查询、弹窗、COS 上传等组合函数
├── pages         # 页面
├── router        # 路由，侧边栏菜单也由它生成
├── store         # 登录用户和站点设置
├── utils         # 登录状态、状态字典、消息提示
└── permission.js # 登录和角色校验
```

## 已知问题

- 控制台页面是空白的，还没有内容
- 用户列表不显示第一页用户：后端这个接口的页码从 0 开始，管理端传的是 1
- 歌单的编辑功能没有实现，歌单里也不能添加歌曲
- 歌单的上架状态直接显示英文，没有翻译
- 登录页的「记住我」开关没有作用
