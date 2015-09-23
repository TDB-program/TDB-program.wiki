### 1.开放HTTP和系统防火墙的SSH访问
`#yum install curl openssh-server postfix cronie`                           
`#service postfix start`                        
`#chkconfig postfix on`
`#lokkit -s http -s ssh`                              
### 2.添加GitLab包服务器和安装包                                     
`#curl https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.rpm.sh | sudo bash`                    
`#yum install gitlab-ce`                                   
### 3.配置和启动GitLab                           
`#gitlab-ctl reconfigure`                       
### 4.登陆并修改密码
在浏览器打开地址“http://localhost”                    
username:root                            
初始password:5iveL!fe                     
登陆后修改密码                                                                                 