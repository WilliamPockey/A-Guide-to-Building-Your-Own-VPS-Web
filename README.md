# A-Guide-to-Building-Your-Own-VPS-Web
A guide prepared for who want to build their own website(including website, blog and vpn)
# 云服务器推荐+域名购买+服务搭建(博客+VPN+QWEN3)
## 开始前的准备
>1.外币银行卡（如果不想要域名的话ZFB也可以就可以。没有的可以用U卡，比如ROOGOO）

>2.20美元

## 第一步：云服务器购买
本教程只推荐两个便宜的VPS，Racknerd和CloudCone，都是美国的云服务器商，不需要实名认证和一系列报备流程，日常都可以淘到100左右一年（续费同样）的VPS（云服务器）。

配置推荐（同时运行以上三项服务，如果只是想搭个个人博客或VPN，1h1g（1个CPU核心和1G内存）也够用）：
> CPU: 2核及以上，AMD的CPU一般更新一点且性能更好
> 内存：1.5G及以上，三项满负载1.5勉强够用
> 硬盘：看需求，如果不是搭建博客而是个人网站，建议20G以上，（我的简易视频网站占了10G）、
> 带宽：美国云服务商给的带宽一般都有1Gb以上，个人用够用
> 月流量：一般都够用，1T以上随便选
> 操作系统：这个是买了后自己随便选的，建议Debian12（耗费资源最低）或者Ubuntu20/22

购买流程很简单，跟着网站流程就行，基本就一两步，比买域名简单很多。另外购买时可能会要填域名，不管你需不需要域名都可以先跳过。

购买完成后查阅邮件得到服务器IP以及ROOT账号和密码，同时服务商一般会提供一个控制面板，在网站上找到即可，可以开关服务器以及监控服务器资源情况。确认无误后在本地笔记本/电脑上打开cmd（不知道在哪就按win+r，输入cmd），输入以下命令
```bash
ssh root@你的VPS的IP地址
```
输入密码即可进入你的VPS并管理。

## 第二步：域名购买(不需要域名的跳过，本步需要PayPal或者外币卡)
推荐买（注册）域名的服务商：NameCheap或CloudFlare
> NameCheap:老牌域名服务商；自定义域名配上小众后缀很便宜，一年几块钱，但续费很贵，不过可以明年换个后缀>_<
> CloudFlare:一个很不错的域名解析服务商，为个人运维者提供的免费服务特别优秀，包含DDOS、DNS解析等；注册小众域名费用一般，但是续费价格不会变，这点适合想拥有长期域名的开发者

这里以NameCheap为例，输入你想要的域名，然后选个便宜的后缀，之后点击checkout（显示多出来的费用是税以及ICANN服务费）

取消Domain Registration的自动续费（Auto-Renew）
勾选Domain Privacy的Enable（免费的）
之后Confirm Order，按照提示信息购买即可
购买完成后，点击Domain List->你的域名那栏->Manage，进入域名管理页面
<img width="1715" height="565" alt="屏幕截图(587)" src="https://github.com/user-attachments/assets/b91dd73f-6084-4549-9778-e762608a231a" />


接下来两种情况随便选择：
> 1.直接将域名跟你的VPS绑定：点击上方Advanced DNS，点击ADD NEW RECORD。先添加一个A RECORD，HOST设置为@，Value填写你的VPS的IP地址。然后添加一个CNAME RECORD，HOST设置为www，Value填写你的域名，不用加www。
> ![v2-1e5e296e8b825d0c3b8c72e6512d6cbb_r](https://github.com/user-attachments/assets/824e126e-b4c0-498f-a38c-3c600cde010e)


> 2.使用CloudFlare绑定域名：这一方法能使用CloudFlare提供的免费防DDOS服务和DNS保护服务，但是由于加入了中转节点，会导致本来延迟就不低（美国东海岸200ms）的连接更慢（虽然有方法缓解，但比较麻烦，这里就不说了）。在CloudFlare注册账号后，点击左侧导航栏-网站-添加站点。输入你的域名，下一步选择Free Plan，继续便可以看到CF提供的两个名称服务器。复制然后回到NameCheap，选择Domain-Nameservers，选择Custom DNS，将两个地址复制到这里，然后回到CF点击继续即可。
> <img width="1429" height="803" alt="屏幕截图(588)" src="https://github.com/user-attachments/assets/102f8e81-e278-46cf-a7b6-9aa15bda43b5" />


## 第三步：服务搭建
### STEP0:
SSH连接到服务器后，可以先修改你的VPS的root账号的密码
```bash
passwd
```
### STEP1:
更新系统，以修复所有已知漏洞
```bash
apt update
apt upgrade -y
```
### STEP2（可选）:
创建一个新的管理员用户，并关闭root的SSH连接，以避免其他人对你的root账号进行暴力破解
```bash
adduser admin_user #创建新用户用户名称，随便写
usermod -aG sudo admin_user #授予root权限，名称要与上面一致
```
配置防火墙
```bash
apt install ufw -y #安装防火墙
ufw default deny incoming #拒绝所有进入流量
ufw default allow outgoing #允许所有出去流量
ufw allow ssh #允许ssh连接
ufw allow http #允许80端口
ufw allow https #允许443端口
ufw enable #启用防火墙
ufw status #查看防火墙状态
```
禁止root登入
```bash
nano /etc/ssh/sshd_config
```
按方向键往下找到PermitRootLogin yes，将yes修改为no
然后按下Ctrl+X退出，按Y确认，按回车确认文件名即可。

重启SSH服务
```bash
systemctl restart sshd
```
### STEP3:
部署个人网页，首先安装Nginx
```bash
sudo apt install nginx -y
```
确认Nginx在active状态，并检查防火墙状态
```bash
sudo systemctl status nginx
sudo ufw status #查看NGINX HTTP和HTTPS处于ALLOW状态，如果不是执行sudo ufw allow 'Nginx Full'
```
现在打开浏览器，输入域名或者VPS的IP，看到Welcome to nginx!的页面就说明配置正确。
然后将你的个人页面上传到VPS(可以让AI帮你写一个页面)
```bash
sudo mkdir -p /var/www/mywebsite #创建一个目录用来放网站代码和资源
```
在本地电脑上的cmd中使用scp命令上传你的网页代码文件
```bash
scp index.html admin_user@yourdomain.com:/var/www/mywebsite/
scp style.css admin_user@yourdomain.com:/var/www/mywebsite/
scp script.js admin_user@yourdomain.com:/var/www/mywebsite/
```
修改Nginx配置，让其指向你的网页首页
```bash
sudo nano /etc/nginx/sites-available/default
```
会有几个Server{}，找到监听443的那个（listen 443 ssl default_server，千万不要看错了！！）。
将原有的
```json
location / {
    root /var/www/html;
    index index.html index.htm;
}
```
修改为
```bash
location / {
    root /var/www/mywebsite;  # 修改这里指向你的新目录
    index index.html;         # 如果你的主页文件名叫 index.html就这样写，不然改成你的主页文件名
}
```
赋予Nginx权限，使其能够读取上传的文件
```bash
sudo chown -R www-data:www-data /var/www/mywebsite
```
测试并重启Nginx
```bash
sudo nginx -t
sudo systemctl restart nginx
```

### STEP4（有域名的执行此步骤，否则跳过）:
获取SSL证书，否则浏览器会警告网站不安全（虽然无所谓）
安装Certbot
```bash
sudo apt install certbot python3-certbot-nginx -y
```
为域名配置证书
```bash
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com #输入你的域名
```
接下来可能会要求输入一些信息（比如邮箱，电话，可以随便填），不想输入的执行
```bash
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com  --register-unsafely-without-email #输入你的域名
```
### STEP5:
安装V2RAY
```bash
sudo bash -c "$(curl -L https://github.com/v2fly/fhs-install-v2ray/raw/master/install-release.sh)" #下载并安装v2ray
```
生成UUID（用于连接VPN时的认证）
```bash
cat /proc/sys/kernel/random/uuid #生成一个随机UUID
```
复制生成的UUID，然后打开V2RAY配置文件
```bash
sudo nano /usr/local/etc/v2ray/config.json
```
将以下内容覆盖原文件（一般是空的，这时鼠标右键黏贴就行，如果不是可以按住Ctrl+k快速删除），同时将刚才的UUID填写到settings-clients-id处，并自己想一个路径填写到streamSettins-wsSettings-path处，后面会用到
```json
{
  "log": {
    "loglevel": "warning"
  },
  "inbounds": [
    {
      "listen": "127.0.0.1",
      "port": 10086,
      "protocol": "vless",
      "settings": {
        "clients": [
          {
            "id": "YOUR_UUID_HERE",
            "flow": ""
          }
        ],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "ws",
        "security": "none",
        "wsSettings": {
          "path": "/YOUR_SECRET_PATH_HERE"
        }
      }
    }
  ],
  "outbounds": [
    {
      "protocol": "freedom",
      "settings": {}
    }
  ]
}
```
重启和检查v2ray
```bash
sudo systemctl restart v2ray
sudo systemctl status v2ray #看到绿色的active就可以下一步了
```
接下来通过配置让Nginx解析v2ray服务
```bash
sudo nano /etc/nginx/sites-available/default
```
会有几个Server{}，找到**监听443的那个**（listen 443 ssl default_server，千万不要看错了！！）。在location / { ... } 这个块的下面，**添加**（不要修改或覆盖原本的块），此处YOUR_SECRET_PATH_HERE要修改为上面
> 并自己想一个路径填写到streamSettins-wsSettings-path处

的同款地址
```json
location /YOUR_SECRET_PATH_HERE {
        if ($http_upgrade != "websocket") {
            return 404;
        }
        proxy_redirect off;
        proxy_pass http://127.0.0.1:10086;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
```
按下ctrl+x，y，enter即可保存
测试配置
```bash
sudo nginx -t #检查语法
sudo systemctl restart nginx #重启nginx
```
到此就成功部署了v2ray服务，它使用了VLESS、WS、TLS，更加安全，但速度可能会稍稍慢一点。

### STEP6:
在本地电脑配置以连接VPS进行代理
此处以Clash为例，新建一个文件，命名为config.yaml（名字随意，后缀必须是yaml），输入以下内容
```yaml
proxies:

  - name: "MyVPS-VLESS-IP"            # 随便命名
    type: vless
    server: "x.y.z.o"          # 填写你的VPS的IP
    port: 443
    uuid: "x" # 填写与前面相同UUID (认证用)
    network: ws
    tls: true
    udp: true
    servername: "x.y"        # 填写你的域名
    ws-opts:
      path: "/YOUR_SECRET_PATH_HERE"             # 填写与前面相同的路径
      headers:
        Host: "x.y"

proxy-groups:

  - name: 🚀 延迟优选
    type: url-test
    proxies:
      - "MyVPS-VLESS-IP"
        # 与上面proxies里定义的name保持一致
    url: 'http://www.gstatic.com/generate_204'
    interval: 300

  - name: 🎯 全球直连
    type: select
    proxies:
      - DIRECT
      - 🚀 延迟优选

rules:
  - GEOIP,CN,DIRECT
  - MATCH,🚀 延迟优选             # 或者其他代理组
```
在clash里导入config.yaml即可使用
### STEP7:
部署Qwen3-0.6b的Q8量化版本（勉强能用）
安装llama.cpp
```bash
sudo apt update
sudo apt install -y cmake #编译库
git clone https://github.com/ggerganov/llama.cpp.git #大模型运行框架
cd llama.cpp
mkdir build #把编译的乱七八糟的文件放在这
cd build
cmake .. -DLLAMA_CURL=OFF #检查环境
cmake --build . --config Release #开始编译
```
这一步骤会稍微耗时，可以另开一个SSH窗口同时下载模型，先切换到llama.cpp文件夹下，然后下载模型
```bash
cd llama.cpp
wget https://huggingface.co/ggml-org/Qwen3-0.6BGGUF/resolve/main/Qwen3-0.6B-Q8_0.gguf
```
下载好就可以运行模型了，设定的端口（比如8080）如果想开放给其他主机记得开放防火墙(sudo ufw allow 8080/tcp)
```bash
./build/bin/llama-server -m qwen3-0.6b-q8.gguf --host 0.0.0.0 --port 8080 -c 512 #c控制输出的字符数，避免内存爆炸
```
运行没问题的话可以新开个服务器窗口进行测试
```bash
curl http://localhost:8060/completion \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "<s>[INST] 请介绍一下你自己 [/INST]",
    "temperature": 0.7,
    "max_tokens": 512,
    "stream": true
  }'
```
可以看到流式输出的回答
**到此为止，你就获得了一个个人博客+VPN+大模型的VPS了，祝使用愉快！**




## 参考链接
> [NameCheap注册、购买及域名设置教程](https://zhuanlan.zhihu.com/p/620554859 "NameCheap注册、购买及域名设置教程")
> 
> [实用教程：如何通过CloudFlare添加自己的域名站点，创建自定义域访问Workers服务](https://blog.cmyang.cn/archives/cloudflare-custom-domain "实用教程：如何通过CloudFlare添加自己的域名站点，创建自定义域访问Workers服务")
