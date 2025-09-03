
# 接口自动化测试框架

项目分享——一个基于 Pytest 和 Allure 的接口自动化测试框架，采用 YAML 格式进行数据驱动测试。该框架实现了测试逻辑与测试数据的分离，支持多环境配置与动态参数处理。

## 项目结构

```
├── base/                    # 核心封装层
│   └── apiutil.py          # 请求处理基类
├── common/                  # 公共工具模块
│   ├── assertions.py       # 断言工具类
│   ├── debugtalk.py        # 动态函数库
│   ├── readyaml.py         # YAML 读写工具
│   ├── recordlog.py        # 日志记录工具
│   └── sendrequest.py      # 请求发送工具
├── conf/                   # 配置中心
│   ├── config.ini         # 主配置文件
│   └── operationConfig.py # 配置读取工具
├── data/                   # 测试数据目录
├── logs/                   # 日志文件目录
├── report/                 # 测试报告目录
│   └── allureReport/      # Allure 报告输出目录
├── temp/                   # 临时文件目录
├── testcase/               # 测试用例集
│   ├── BusinessInterface/  # 业务流程测试用例
│   ├── ProductManager/     # 商品管理模块测试用例
│   └── SingleInterface/    # 单接口测试用例
├── conftest.py            # Pytest 配置文件
├── environment.xml        # 环境信息配置
├── run.py                 # 项目运行入口
└── requirements.txt       # 依赖包列表
```

## 环境要求

- Python 3.7+
- Allure Commandline 2.13+

## 安装步骤

1. 安装项目依赖
```bash
pip install -r requirements.txt
```

2. 安装 Allure 命令行工具
- Mac: `brew install allure`
- Windows: `scoop install allure`
- Linux: 参考 [Allure 官方安装指南](https://docs.qameta.io/allure/)

## 运行方法

### 方式一：使用运行脚本
```bash
python run.py
```

### 方式二：分步执行
1. 运行测试用例
```bash
pytest testcase/ --alluredir=./temp/allure-results -v
```

2. 生成测试报告
```bash
allure generate ./temp/allure-results -o ./report/allure-report --clean
```

3. 查看报告
```bash
allure open ./report/allure-report
```

## 测试用例格式

测试用例采用 YAML 格式编写，示例：

```yaml
- base_info:
    api_name: "用户登录接口"
    url: "/api/v1/login"
    method: "post"
    header:
      Content-Type: "application/json"

  test_case:
    case_name: "成功登录-输入正确用户名和密码"
    json:
      username: "testuser"
      password: "${get_encrypted_password(123456)}"
    validation:
      - "eq": [$.code, 200]
      - "contains": $.data.token
    extract:
      userToken: $.data.token
```

## 功能特性

- 数据驱动测试：YAML 文件管理测试用例
- 动态参数处理：支持 `${function()}` 语法调用自定义函数
- 多环境支持：通过配置文件管理不同环境参数
- 自动化报告：集成 Allure 生成详细测试报告
- 异常处理：完善的日志记录和错误处理机制

## 报告功能

测试执行后生成 Allure 报告，包含：
- 测试执行概览和统计信息
- 用例执行详情和历史趋势
- 请求和响应数据记录
- 断言结果和失败分析

## 持续集成

框架可通过命令行集成到 CI/CD 流程中，支持 Jenkins、GitLab CI 等工具。







## 数据流
```mermaid
flowchart TD
    A[开始执行测试] --> B[读取YAML测试用例<br>testcase/目录]
    
    subgraph B1 [解析用例内容]
        B2[base_info<br>接口基本信息]
        B3[test_case<br>测试数据与验证规则]
    end

    B --> B1
    
    B1 --> C[加载配置参数<br>conf/config.ini]
    C --> D[执行动态参数替换<br>调用debugtalk.py中函数]
    
    subgraph E [核心请求处理流程]
        F[构造HTTP请求]
        G[发送请求<br>sendrequest.py]
        H[接收接口响应]
    end
    
    D --> E
    
    H --> I[记录详细日志<br>logs/目录]
    H --> J[提取响应数据<br>保存至extract.yaml]
    H --> K[执行断言验证<br>assertions.py]
    
    I & J & K --> L[生成Allure原始结果<br>temp/目录]
    
    L --> M[生成HTML测试报告<br>report/allureReport/]
    
    M --> N[测试完成]
    
    style E fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    style M fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```


1.  **测试启动**：从读取YAML测试用例开始
2.  **配置加载**：从配置文件获取环境参数
3.  **动态处理**：执行参数替换和函数调用
4.  **请求周期**：构造、发送请求和接收响应的完整流程
5.  **响应处理**：日志记录、数据提取和断言验证
6.  **报告生成**：最终生成Allure测试报告

图中不同颜色高亮了核心处理流程（蓝色）和最终输出（绿色），是整个框架的数据流和关键处理节点。