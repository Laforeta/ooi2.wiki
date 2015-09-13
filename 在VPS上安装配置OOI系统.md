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

配置之前先了解一下OOI系统的基本配置。

首先ooi.py是程序的入口，它可以接受3个参数：--port、--mp和--debug。

* --port用于指定OOI系统监听的端口号，默认为8000；
* --mp用于开启多进程模式，进程数将视VPS的CPU核心数而定，即VPS有两个核就会开两个子进程，有四个核就会开四个子进程，不指定改参数时默认为单进程模式；
* --debug用于开启Tornado的调试模式，指定该参数时前述--mp参数将失效，强制使用单进程模式。

举例说明：

    ooi.py --port=9999 --mp

该命令会启动OOI系统，在9999端口上监听，同时开启多个子进程处理请求。

同时OOI系统还可以接受一下环境变量的参数来配置一些运行过程中需要的值：

* OOI_SECRET：用于设定安全cookie的密钥，请务必设置该值以确保安全性；
* OOI_KCS_DOMAIN：如果你需要为舰娘游戏的静态文件使用不同的域名（通常是做CDN的需要），请设置该参数，该参数只对普通HTTP连接有效；
* OOI_KCS_HTTPS_DOMAIN：同上，但只对安全连接有效，需要注意的是即使在普通和安全连接下要使用同一个域名，你也需要同时设置这两个参数；
* OOI_PROXY_HOST：指定OOI系统的代理服务器主机名，通常在本地调试的时候使用，比如你在国内调试OOI系统但没法直接登录DMM网站，想用岛风go代理一下；
* OOI_PROXY_PORT：指定代理服务器的端口号。

了解了上述内容之后我们来设置supervisor，先新建一个配置文件：

    vim /etc/superviosr/conf.d/ooi2.conf

不会用vim的也可以用别的什么编辑器，然后输入以下内容：

    [program:ooi2]
    command=/srv/ooi2/bin/python3 /srv/ooi2/ooi.py
    environment=OOI_SECRET="引号里请改成一段随机的字母数字，务必要改！"
    directory=/srv/ooi2
    autostart=true
    autorestart=true
    user=www-data

其中command行就是运行OOI系统的命令，可以跟上面说的三个参数，例如需要多进程的就在后面加入--mp。

environment行包含了运行OOI系统时的环境变量，可以根据需要增加，多个环境变量都写在这一行，变量之间用分号隔开，例如：

    environment=OOI_SECRET="引号里请改成一段随机的字母数字，务必要改！";OOI_KCS_DOMAIN="my_cdn_domain.com"

配置好这个文件之后就可以启动supervisor服务了：

    service supervisor restart

运行过程中OOI系统的错误日志会输出到形如/var/log/supervisor/ooi2-stderr---supervisor-2Uzl3L.log这样的文件中。

因为supervisor不能很好地管理ooi.py启动的子进程，因此如果使用了多进程模式，重启OOI服务时需要使用下面三条命令才行：

    service supervisor stop
    killall python3
    service supervisor start

如果是单进程模式的话直接用service supervisor restart就可以了。

# Nginx配置

（待续）