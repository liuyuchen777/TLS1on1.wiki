# 欢迎来到TLS1on1 Wiki

这里会涵盖开发相关文档，包括不仅限：设计文档，roadmap，技术栈解释，相关技术博客等。

# 文档

开放相关文档在`./docs`下，包括开发环境配置等等。

设计相关文档放在wiki里。

## 技术文档

- [Tech Stack Explain](https://github.com/liuyuchen777/TLS1on1/wiki/Tech-Stack-Explain)

## 设计文档

- [Serverless System (deprecated)](https://github.com/liuyuchen777/TLS1on1/wiki/Serverless-System)
- [Profile/User System](https://github.com/liuyuchen777/TLS1on1/wiki/Profile-User-System)
- [Chat System](https://github.com/liuyuchen777/TLS1on1/wiki/Chat-System)

## 学习资料

- [AWS Learn](https://github.com/liuyuchen777/TLS1on1/wiki/AWS-Learn)

# 工作流程

## Git的使用

- 不在master主分支上提交，修复bug的分支命名为`bug/xxx`，新功能的分支命名为`feature/xxx`，开发文档相关的为`document/xxx`，然后发起PR。
- 现阶段暂时没有CI/CD，Merge PR不强制要求Approval，但建议@liuychen777 review一下。
