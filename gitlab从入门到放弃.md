## 整体架构

- 全景图

![Simplified Component Overview](https://docs.gitlab.com/ce/development/img/architecture_simplified.png)



- 请求生命周期

![image-20210330110351301]()



## 重要概念



- **Omnibus**

> The official deb/rpm packages (also known as **Omnibus** GitLab) that contains a bundle of GitLab and the components it depends on, including PostgreSQL, Redis, and Sidekiq.
>
> 就是一个官方集成包（包含所需的各种组件）

- ce/ee

> ce: 社区版   ==看文档的时候注意链接  是ce还是ee==  
>
> ee: 企业版 

- Puma(ruby)  - [github链接](https://github.com/puma/puma)

> gitlab的web服务器(多线程)  13.0之后默认用 Puma .  之前用的Unicorn(多进程)   类似与gunicorn.
>
> 从unicorn -> puma 优势是 降低40%的内存消耗

- Sidekiq(ruby)- [sideiq-github](https://github.com/mperham/sidekiq)

> efficient background processing for Ruby  就是ruby应用后台队列任务 类似与django的 celery

- [gitaly](https://gitlab.com/gitlab-org/gitaly)    (Golang/Ruby)  [docs](https://docs.gitlab.com/ce/administration/gitaly/)

> git repository 的读写。 对外提供rpc接口 Gitaly manages only Git repository access for GitLab

- workhorse(Golang) - [重要的workhorse](https://gitlab.com/gitlab-org/gitlab/-/blob/master/workhorse/doc/architecture/gitlab_features.md)

> important ==business logic== such as request authentication and validation happens in ==Rails==, whereas the “heavy lifting”, ==scaling and serving the binary data==, happens in ==Workhorse==
>
> **HTTP requests such as file downloads, file uploads, Git push/pull and Git archive downloads.**
>
> 类似与网关 根据请求类型来分发到不通的后台 且自己也会处理业务逻辑比如（图片）. git clone 操作会转发给 gitaly 处理 . 	
>
> 下图是个处理头像的例子 



- [runners](https://docs.gitlab.com/runner/)

> 执行CI/CD 的环境  

- [Executors](https://docs.gitlab.com/runner/executors/README.html)

> 兼容各种runners（主机/docker/k8s/ssh）



## 安装 -[官方链接](https://docs.gitlab.com/ce/install/index.html)



- 系统要求

> CPU: **4 cores** is the recommended
> RAM: **4GB** RAM is the required minimum memory size and supports up to 500 users



- 下载链接

> https://packages.gitlab.com/gitlab/gitlab-ce  - 官方



- 安装

```
开放80端口 
安装 postfix
export EXTERNAL_URL="http://yourip"
rpm -Uvh gitlab-ce-13.7.8-ce.0.el7.x86_64.rpm
sudo gitlab-ctl reconfigure
```



- 设置

```
打开 http://ip  用root用户登陆会让你设置密码
```



- 安装完成后  看下目录



> /run/gitlab - TODO
> /etc/gitlab      [配置](https://docs.gitlab.com/omnibus/settings/backups.html#backup-and-restore-omnibus-gitlab-configuration)
>
>   |--- gitlab.rb   配置文件 重要 
>
>   |--- gitlab-secrets.json ：   access to your GitLab server and ‘secure variables’ stored in GitLab CI
>
> /var/log/gitlab  [日志目录](https://docs.gitlab.com/ce/administration/logs.html#log-system)
>
>    |--- gitlab-rails
>
>    |---- nginx:   入口日志
>
> /var/opt/gitlab    数据存储
>
> ​    |---- git-data:  重点关注 git仓库    [如何更改这个目录]()
>
> ​    |---- postgres:  重点关注 数据库
>
> ​    |---- redis:  缓存数据
>
> ​    |----- gitlab-ci:   构建记录数据
>
> ​    | ----- *-exporter:  收集metrics 数据 监控用
>
> /opt/gitlab：  TODO
> /opt/gitlab/embedded/
> 
> 







- 卸载

```
gitlab-ctl stop
rpm -e gitlab-ce-13.7.8-ce.0.el7.x86_64.rpm
find / -name gitlab   找到相关目录
```

