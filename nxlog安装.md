# nxlog安装

## centos6环境nxlog安装
下载安装包: <a href="https://nxlog.co/products/all/download" target="_blank">下载页</a>

安装过程如下: 

```bash
yum install libdbi.x86_64

#上传nxlog-ce-2.9.1504-1_rhel6.x86_64.rpm到/tmp目录下

rpm -ivh /tmp/nxlog-ce-2.9.1504-1_rhel6.x86_64.rpm

sudo service nxlog start
```

## centos7环境nxlog安装

下载安装包: <a href="https://nxlog.co/products/all/download" target="_blank">下载页</a>

安装过程如下: 

```bash
yum -y install libdbi.x86_64 apr perl openssl

rpm -ivh /tmp/nxlog-ce-2.9.1716-1_rhel7.x86_64.rpm

sudo systemctl start nxlog
```