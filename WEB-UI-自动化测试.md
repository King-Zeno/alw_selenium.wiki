Welcome to the alw_selenium wiki!
本项目使用python+pytest+selenium
针对供应链中心web页面的数据进行获取并与数据表进行对比

## 所需第三方库
```
pip install selenium
pip install pytest
pip install xlrd
```
## selenium简介
Selenium 是一个用于 Web 系统自动化测试的工具集，现在所说的 Selenium 通常是指 Selenium Suite，其包含 Selenium IDE、Selenium WebDriver 和 Selenium Grid 三部分。

Selenium IDE：是一个 Firefox 插件，可以根据用户的基本操作自动录制脚本，然后在浏览器中进行回放。
Selenium WebDriver：WebDriver 的前身是 Selenium RC，其可以直接给浏览器发送命令模拟用户的操作。Selenium RC 为 WebDriver 的核心部分，它可以使用编程语言如 Java、C＃、PHP、Python、Ruby 和 Perld 的强大功能来创建更复杂的测试。Selenium RC 分为 ClientLibraries（编写测试脚本）和 Selenium Server（控制浏览器行为）两部分。
Selenium Grid：是一个用于运行在不同的机器、不同的浏览器并行测试的工具，用于加快测试用例的运行速度。

## 安装浏览器驱动
WebDriver 是 Selenium Tool 套件中最重要的组件，其就像一个媒介，用脚本驱动 WebDriver，WebDriver 再去控制浏览器，从而实现脚本对浏览器的操作。

只有安装了浏览器驱动才能使用 Selenium 发送指令模拟人类行为操作浏览器。不同的浏览器需要安装各自的驱动，接下来以 Chrome 浏览器为例安装 chromedriver.exe。

1.查看 Chrome 版本。
由于安装的 chromedriver.exe 版本需要和 Chrome 浏览器版本匹配，所以我们需要知道 Chrome 的版本。从 Chrome 浏览器右上角的菜单中依次选择【帮助(E)】、【关于 Google Chrome（G）】，查看浏览器的版本。

2.下载 chromedriver。
进入 chromedriver 下载地址下载 https://chromedriver.storage.googleapis.com/index.html 或使用淘宝镜像地址下载 https://npm.taobao.org/mirrors/chromedriver/ ，进入后选择对应的版本号。

3. 将 chromedriver 移至 python 所在目录下。

## 编写脚本
### 基本的浏览器开启与关闭
```
from selenium import webdriver

driver = webdriver.Chrome()
driver.get("http://amp.test.alwooo.com:8497/")
driver.close()
```

### 元素获取与操作
八大元素定位方法
```
find_element_by_id
find_element_by_name
find_element_by_xpath
find_element_by_link_text
find_element_by_partial_link_text
find_element_by_tag_name
find_element_by_class_name
find_element_by_css_selector
```
元素基础操作方法
```
click()
send_keys()
```

## 数据引入
```
def get_data(file_name):
    rows = []
    book = xlrd.open_workbook(file_name)
    sheet = book.sheet_by_index(1)
    for row_idx in range(1, sheet.nrows):
        rows.append(list(sheet.row_values(row_idx, 0, sheet.ncols)))
    return rows
```