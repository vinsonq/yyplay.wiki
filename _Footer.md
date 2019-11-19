curl转不同语言实现 https://curl.trillworks.com/

请求库安装
requests

selenium  自动化测试工具，利用它我们可以驱动浏览器执行特定的动作，如点击、下拉等操作。对于一些JavaScript渲染的页面来说，这种抓取方式非常有效

ChromeDriver 
from selenuim import webdriver
browser = webdriver.Chrome()

GeckoDriver
from selenuim import webdriver
browser = webdriver.Firefox()

PhantomJS
PhantomJS 是一个无界面的、可脚本编程的WebKit 浏览器引擎，它原生支持多种Web 标准： DOM
操作、css 选择器、JSON 、Canvas 以及SVG 。
Selenium 支持PhantomJS ，这样在运行的时候就不会再弹出一个浏览器了。而且PhantomJS 的运
行效率也很高，还支持各种参数配置，使用非常方便。下面我们就来了解一下PhantomJS 的安装过程。
from selenium import webdriver
browser = webdriver.PhantomJS()
browser.get('https://www.baidu.com')
print(browser.current_url)

aiohttp
requests 库是一个阻塞式HTTP 请求库，当我们发出一个请求后，程序会一直等待服务
器响应，直到得到响应后，程序才会进行下一步处理。其实，这个过程比较耗费时间。如果程序可以在
这个等待过程中做一些其他的事情，如进行请求的调度、响应的处理等，那么爬取效率一定会大大提高。
官方还推荐安装如下两个库： 一个是字符编码检测库cchardet ，另一个是加速DNS 的解析
库aiodns

解析库
lxml 支持HTML 和XML 的解析，支持XPath 解析方式，而且解析效率非常高
Beautiful Soup HTML 或XML 的解析库，我们可以用它来方便地从网页中提取数据。它拥有强大的API 和多样的解析方式
from bs4 import BeautifulSoup
soup = BeautifulSoup('<p>Hello</p>', 'lxml')
print(soup.p.string)

pyquery  同样是一个强大的网页解析工具，它提供了和jQuery 类似的语法来解析HTML 文梢， 支持css 选择器，使用非常方便。

tesserocr
brew install imagemagick
brew install tesseract --all-languages
pip3 install tesserocr pillow
https://raw.githubusercontent.com/Python3WebSpider/TestTess/master/image.png
tesseract image.png result -l eng && cat result.txt
export LC_ALL=C
import tesserocr
from PIL import Image
image = Image.open('/Users/yangyu/Downloads/image.png')
print(tesserocr.image_to_text(image))

数据库的安装
mysql
mongo
redis

存储库的安装
pymysql
import pymysql
pymysql.VERSION

pymongo
import pymongo
pymongo.version

redis
import redis
redis.VERSION

redisdump
安装ruby
gem install redis-dump
redis dump
redis-load

web库的安装
Flask 是一个轻量级的Web 服务程序，它简单、易用、灵活，这里主要用来做一些API 服务。
from flask import Flask
app = Flask(__name__)

@app.route("/")
def hello():
   return "Hello World!"

if __name__ =="__main__":
   app.run()

http://127.0.0.1:5000/

Tornado 是一个支持异步的Web 框架，通过使用非阻塞I/O 流，它可以支撑成千上万的开放连接，
效率非常高
import tornado.ioloop
import tornado.web

class MainHandler(tornado.web.RequestHandler):
    def get(self):
        self.write("hello,world")


def make_app():
    return tornado.web.Application([(r"/", MainHandler)])


if __name__ == "__main__":
    app = make_app()
    app.listen(8888)
    tornado.ioloop.IOLoop.current().start()

http://127.0.0.1:8888/

APP爬取相关库的安装
除了Web 网页，爬虫也可以抓取App 的数据。App 中的页面要加载出来，首先需要获取数据，而
这些数据一般是通过请求服务器的接口来获取的。由于App 没有浏览器这种可以比较直观地看到后台
请求的工具，所以主要用一些抓包技术来抓取数据。
本书介绍的抓包工具有Charles 、mitmproxy 和mitmdump。一些简单的接口可以通过Charles 或
mitmproxy 分析，找出规律，然后直接用程序模拟来抓取了。但是如果遇到更复杂的接口，就需要利
用mitmdump 对接Python 来对抓取到的请求和响应进行实时处理和保存。另外，既然要做规模采集，
就需要自动化App 的操作而不是人工去采集，所以这里还需要一个工具叫作Appium ，它可以像
Selenium 一样对App 进行自动化控制，如自动化模拟App 的点击、下拉等操作。

现在很多页面都在向HTTPS 方向发展， HTTPS 通信协议应用得越来越广泛。如果一个App 通信
应用了HTTPS 协议，那么它通信的数据都会是被加密的，常规的截包方法是无法识、别请求内部的数
据的。
安装完成后，如果我们想要做HTTPS 抓包的话，那么还需要配置一下相关SSL 证书。接下来，
我们再看看各个平台下的证书配置过程。
Charles 是运行在PC 端的， 我们要抓取的是App 端的数据，所以要在PC 和手机端都安装证书。

mitmproxy 是一个支持HTTP 和HTTPS 的抓包程序， 类似Fiddl町、C harles 的功能， 只不过它通
过控制台的形式操作。
此外， mitmproxy 还有两个关联组件， 一个是mitmdump ，它是mitmproxy 的命令行接口，利用它
可以对接Python 脚本，实现监听后的处理；另一个是mitmweb ，它是一个Web 程序，通过它以沾楚
地观察到mitmproxy 捕获的请求。

