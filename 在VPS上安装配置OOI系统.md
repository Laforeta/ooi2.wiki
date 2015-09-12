欢迎各位提督关注使用OOI系统！本文将以VPS上常见的Ubuntu 14.04操作系统为例，一步一步指导如何安装、配置OOI系统以供使用。

# VPS

首先你需要拥有一个在日本国内的VPS，其公网IP能够被DMM网站识别成日本国内的用户，然后这个VPS到DMM网站的网速和到你目标人群的网速应该都比较快，否则会有很糟糕的使用体验。VPS的配置不需要很高，基本上各个厂商最低档的配置就能服务很多人了，但是相应的OOI系统对主机的带宽要求比较高，因为有大量的静态文件需要转发。根据作者目前的经验，带宽足够的情况下（使用了CDN），3000左右的用户每天可能要用掉100~200G的流量，请根据目标人群的数量酌情选择合适的VPS带宽和流量配置。

VPS的操作系统请务必使用Linux或者FreeBSD而不是Windows，因为Windows下Tornado的运行效率非常低。

# 安装、更新依赖软件

本系统开发时使用了Python 3.4、PyCurl 7.19和Tornado 4.2，因此请尽量保持这些软件处于最新版本。

以Ubuntu 14.04系统为例，请以root权限运行以下命令安装所有的依赖软件：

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
    pip install pycurl
    pip install tornado
    deactivate

# 获取必须的舰娘游戏文件

舰娘系统中有极少数静态文件不适合直接转发，需要OOI系统处理一下再发送给客户端，这部分文件我们需要下载到VPS上。运行以下命令下载相关文件到/srv/_kcs目录中：

    mkdir /srv/_kcs
    cd /srv/_kcs
    wget http://203.104.209.102/kcs/resources/image/world/125_006_184_015_l.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_184_015_s.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_184_016_l.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_184_016_s.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_187_205_l.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_187_205_s.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_187_229_l.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_187_229_s.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_187_253_l.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_187_253_s.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_188_025_l.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_188_025_s.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_189_007_l.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_189_007_s.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_189_039_l.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_189_039_s.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_189_071_l.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_189_071_s.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_189_103_l.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_189_103_s.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_189_135_l.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_189_135_s.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_189_167_l.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_189_167_s.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_189_215_l.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_189_215_s.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_189_247_l.png
    wget http://203.104.209.102/kcs/resources/image/world/125_006_189_247_s.png
    wget http://203.104.209.102/kcs/resources/image/world/203_104_105_167_l.png
    wget http://203.104.209.102/kcs/resources/image/world/203_104_105_167_s.png
    wget http://203.104.209.102/kcs/resources/image/world/203_104_209_023_l.png
    wget http://203.104.209.102/kcs/resources/image/world/203_104_209_023_s.png
    wget http://203.104.209.102/kcs/resources/image/world/203_104_209_039_l.png
    wget http://203.104.209.102/kcs/resources/image/world/203_104_209_039_s.png
    wget http://203.104.209.102/kcs/resources/image/world/203_104_209_055_l.png
    wget http://203.104.209.102/kcs/resources/image/world/203_104_209_055_s.png
    wget http://203.104.209.102/kcs/resources/image/world/203_104_209_071_l.png
    wget http://203.104.209.102/kcs/resources/image/world/203_104_209_071_s.png
    wget http://203.104.209.102/kcs/resources/image/world/203_104_209_102_l.png
    wget http://203.104.209.102/kcs/resources/image/world/203_104_209_102_s.png
    wget http://203.104.209.102/kcs/resources/image/world/203_104_248_135_l.png
    wget http://203.104.209.102/kcs/resources/image/world/203_104_248_135_s.png
    wget http://203.104.209.102/kcs/mainD2.swf

# 配置supervisor

（待续）