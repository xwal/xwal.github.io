# Alex Lin's Notes - 部署在 chaosky.tech 的个人博客
Node.js 26 + npm + Hexo 8.1.2 + NexT 8.29.1

<directory>
source/ - 文章、独立页面与静态资源。_posts/ 存放文章，同名目录存放该文章的图片
scaffolds/ - `hexo new` 使用的 Front-matter 模板
tools/ - 文章批量修改脚本
.github/workflows/ - deploy.yml 构建并发布站点
</directory>

<config>
_config.yml - Hexo 站点、插件与部署目标配置
_config.next.yml - NexT 主题配置，覆盖主题默认值
.node-version - Node 版本的唯一来源，fnm 与 deploy.yml 都读取它
package.json - 依赖清单。highlight.js 固定为 11.11.1：NexT 从顶层 node_modules 读取它；11.13.0 会把未标注语言的 Objective-C 代码块识别成其他语言
package-lock.json - 依赖锁文件，本地与 CI 都用 `npm ci` 安装
</config>

发布：推送到 source 分支即触发 deploy.yml，构建结果写入 master 分支。

[PROTOCOL]: Update this header on change, then check CLAUDE.md
