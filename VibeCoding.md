SDD(Specification-Driven Development)规范驱动开发。跟AI之间的“合同”，要做什么（功能需求），怎么做（技术方案），做到什么程度（质量标准）

PRD(Product Requirements Document)产品需求文档。

RAG(Retrieval-Augmented Generation)检索增强生成

MCP(Model Context Protocol)模型上下文协议。 MCP就是AI大模型的标准化工具箱，它能 访问第三方文档、外部工具或共享信息

CC Switch可视化切换工具

安装Git下载地址：https://git-scm.com/?hl=zh-cn

安装Nodejs下载地址：https://nodejs.org/zh-cn

VSCode下载与安装官方地址：https://code.visualstudio.com/

Node.js 版本18+

Npm install -g @anthropic-ai/claude-code

npm install -g @openai/codex

Claude Code （CLI Agent）

Harness（原含义马具） 脚手架（7层） AI应用开发框架：

Claude Code :CLAUDE.md项目上下文文件->Hooks会话生命周期钩子->Skills按需加载的专业知识包->Plugins Skills+Hooks+MCP打包分发->LSP(语言服务器)给AI装上IDE导航能力->MCP Servers接入外部工具与数据源->Subagents(子代理)独立上下文窗口去调研/执行。

Codex 指令文件AGENTS.md  Codex Desktop（CLI Agent）

下载地址：https://openai.com/zh-Hans-CN/codex/

Cursor（独立IDE）基于VS Code 开发的，作为独立应用，Cursor可以更深度地优化编辑器  界面，并实现更强大的Al集成，例如，Cursor Tab 和CMD-K等功能，无法通过插  件形式在现有编程环境中实现。

Copilot (IDE插件)

Qoder(多Agent平台)

CodeBuddy

Trae（字节跳动独立IDE）

Windsurf IDE（独立IDE）

本地部署（Ollama）

DeepSeek

GLM(智普大模型)

Kimi(月之暗面)

Qwen(千问)

MiniMax（稀宇科技）

安装node.js npm

git安装

Python安装pip

中转商API中转服务（国内用户），OpenRouter、CloseAI

CLAUDE.md的三个层级（由顶向下叠加生效）/init创建项目级 /memory编辑全局级

全局级：~/.claude/CLAUDE.md 作用范围所有项目都会读

项目级：项目根目录/CLAUDE.md作用范围仅本项目

文件夹级：子目录/CLAUDE.md作用范围仅该子目录

保持更新：项目级CLAUDE.md应该是动态的，项目加了功能就同步更新

足够具体：技术栈写明具体版本号，目录结构要与实际一致

写明禁忌：把”不要做什么”也写清楚（如：不要修改数据库迁移文件）

适度简洁：AI需要的是关键信息而非赘述

只放”顶层不变原则”

CLAUDE.md里加上指引： ##外部参考文档

--写API、自定义返回格式时->必读 “docs/api-conventions.md”

.claudeignore文件（类似于.gitignore）

复杂任务从Plan Mode起手，陌生代码库先/plan让AI在只读模式下先探出方案再动手

用Skills与Subagents拆解长任务：找出所有调用了某废弃API的地方、梳理某个模块的依赖图、跨50个文件的批量重命名前的影响评估。这类任务不要让主会话亲自做，而是派Subagent、写成Skill

ModelScope魔塔社区MCP广场

技能：Skill是一个文件夹，里面装着指令文档、参考资料、可执行脚本等资源。AI拿到它，就能胜任一项原本不会的特定工作。

比如一个pdf-editor技能文件夹里，可能有一份"怎么处理PDF"的操作指令、一个旋转PDF的Python脚本、一份API参考文档——

AI不需要从外部再找任何东西，这个文件夹里全有了。

1. skill.md（必须）技能说明书 # 元数据

Name:技能名

Version:版本

Description:描述

Trigger:触发

Tools:

Author:

## 执行步骤

## 输出规范

## 错误处理

## 示例

2. scripts(可选)辅助脚本

3. resource(可选)配套资源/template/

4. references(可选)参考文档

5. requirements.txt(可选)依赖申明

npx skills add anthropics/skills -g

npx skills add vercel-labs/skills -g

npx skills add vercel-labs/skills@find-skills -g -y

![](VibeCoding.assets/image1.png)

![](VibeCoding.assets/image2.png)

![](VibeCoding.assets/image3.png)

![](VibeCoding.assets/image4.png)

github.com/anthropics/skills/tree/main/skills

![](VibeCoding.assets/image5.png)

skill-creator

npx skills add anthropics/skills@frontend-design -g

/init 之后npx superpower-zh增强插件

Hermes （javscript的工具）

![](VibeCoding.assets/image6.png)

![](VibeCoding.assets/image7.png)

![](VibeCoding.assets/image8.png)

![](VibeCoding.assets/image9.png)

![](VibeCoding.assets/image10.png)

Google Stitch (UI原型设计)

Figma 的MCP插件

Open Design（open-design.ai/zh/）设计高保真原型页面

Github-mcp-server

https://github.com/github/github-mcp-server 请帮我安装这个mcp工具，我的token是：xxx.

请把当前的这个项目xxxx，同步到我的github仓库，仓库地址为：https://github.com/lechenxiang/my-claude-imooc-porject.git

dev.mysql.com

docker.com

https://hub.docker.com/

用AI安装软件，设计数据库表

在“005.后端代码（Java工程师）“目录中有“imooc-hire-dev”这个项目是我以前的一个java项目，请你以java架构师的角度来提炼这个项目的代码规范，

请你总结这个项目后保存为MD格式的文档在以下目录中：“005.后端代码（Java工程师）“

请你以大厂Java架构师的角度，制作一个基于Springboot项目的开发规范（代码规范），保存格式为markdown，保存到目录：“005.后端代码（Java工程师）”。

请你以这份java开发规范，来帮我开发后端的api内容，所有的功能和"003.前端代码（前端工程师）/backend"这个项目一致，也同样适合"003.前端代

码（前端工程师）/frontend"进行数据对接和联动，只需要修改端口就可以调用这个java项目。

java项目中的所有API端点请你检查一下，取名是否和“003.前端代码（前端工程师）/backend"这个项目一致。

请你修改前端frontend中的API地址改为http://localhost:8080，再请你启动java项目，我要进行测试

请你停止java项目，关闭8080和8081端口。前端项目“005.后端代码（Java工程师）/frontend"这个项目的端口，请你修改为适配"005.后端代码（Java

工程师）/backend"项目的端口。

SDD规范驱动开发的OpenSpec应用框架https://github.com/Fission-Al/OpenSpec

Npm install -g @fission-ai/openspec@latest

HBuilderX里面先去创建一个uniapp项目：然后再去claude code

![](VibeCoding.assets/image11.png)

![](VibeCoding.assets/image12.png)

![](VibeCoding.assets/image13.png)

![](VibeCoding.assets/image14.png)

![](VibeCoding.assets/image15.png)

![](VibeCoding.assets/image16.png)

![](VibeCoding.assets/image17.png)

![](VibeCoding.assets/image18.png)

![](VibeCoding.assets/image19.png)

![](VibeCoding.assets/image20.png)

APIMart 图像生成 gpt-image2

Find-skills 找技能

Skill-vetter 风险评估

![](VibeCoding.assets/image21.png)

![](VibeCoding.assets/image22.png)

![](VibeCoding.assets/image23.png)

![](VibeCoding.assets/image24.png)

![](VibeCoding.assets/image25.png)

![](VibeCoding.assets/image26.png)

![](VibeCoding.assets/image27.png)

![](VibeCoding.assets/image28.png)

![](VibeCoding.assets/image29.png)

Database-rlues.md

![](VibeCoding.assets/image30.png)

![](VibeCoding.assets/image31.png)

![](VibeCoding.assets/image32.png)

Api-rules.md

![](VibeCoding.assets/image33.png)

![](VibeCoding.assets/image34.png)

![](VibeCoding.assets/image35.png)

整体评审与定稿

![](VibeCoding.assets/image36.png)

![](VibeCoding.assets/image37.png)

![](VibeCoding.assets/image38.png)

![](VibeCoding.assets/image39.png)

![](VibeCoding.assets/image40.png)

clash verge 梯子

LangChain是一个构建LLM应用的开源框架

LangGraph工作编排状态图，Graph(流程图)State(状态) Node(节点)Edge(边/跳转)

![](VibeCoding.assets/image41.png)

![](VibeCoding.assets/image42.png)

LangChain单智能体架构

LangGraph多智能体架构

![](VibeCoding.assets/image43.png)

![](VibeCoding.assets/image44.png)

![](VibeCoding.assets/image45.png)

![](VibeCoding.assets/image46.png)

![](VibeCoding.assets/image47.png)
