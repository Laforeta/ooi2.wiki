欢迎各位提督关注使用OOI系统！本文将以VPS上常见的Ubuntu 14.04操作系统为例，一步一步指导如何安装、配置OOI系统以供使用。

# VPS

首先你需要拥有一个在日本国内的VPS，其公网IP能够被DMM网站识别成日本国内的用户，然后这个VPS到DMM网站的网速和到你目标人群的网速应该都比较快，否则会有很糟糕的使用体验。VPS的配置不需要很高，基本上各个厂商最低档的配置就能服务很多人了，但是相应的OOI系统对主机的带宽要求比较高，因为有大量的静态文件需要转发。根据作者目前的经验，带宽足够的情况下（使用了CDN），3000左右的用户每天可能要用掉100~200G的流量，请根据目标人群的数量酌情选择合适的VPS带宽和流量配置。

VPS的操作系统请务必使用Linux或者FreeBSD而不是Windows，因为Windows下Tornado的效率非常低。

# 安装、更新依赖软件

本系统开发时使用了Python 3.4、PyCurl 7.19和Tornado 4.2，因此请尽量保持这些软件处于最新版本。

以Ubuntu 14.04系统为例，请在root权限下运行如下命令安装所有的依赖软件：

    apt-get update && apt-get upgrade
    apt-get install python3-pip python-virtualenv git nginx supervisor libcurl4-openssl-dev

然后运行如下命令获取OOI系统的源代码：

    cd /srv
    git clone https://github.com/kitakamiooi/ooi2.git

接下来创建一个Python 3.4的virtualenv：

    virtualenv -p /usr/bin/python3 --no-site-packages ooi2

激活virtualenv，更新并安装相关的依赖包：

    source /srv/ooi2/bin/activate
    pip install -U pip
    pip install -U setuptools
    pip install -U pycurl
    pip install -U tornado

# 获取必须的舰娘游戏文件

（待续）