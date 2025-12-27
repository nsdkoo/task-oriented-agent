# AI Agent 项目

这是一个基于 OpenAI API 和 SiliconFlow 平台的简单 AI Agent 实现。

## 项目结构

```
ai agent/
├── main.py              # 主程序入口
├── requirements.txt     # Python依赖包
├── .env                # 环境变量配置文件（需要自己创建）
└── src/
    ├── __init__.py     # Python包初始化文件
    ├── core.py         # Agent核心类
    ├── tools.py        # 工具函数定义
    └── utils.py        # 工具函数转JSON的工具
```

## 安装步骤

### 1. 安装依赖

```bash
pip install -r requirements.txt
```

### 2. 获取 API Key

1. 访问 [SiliconFlow](https://siliconflow.cn) 平台
2. 注册并登录账号
3. 在控制台获取你的 API Key

### 3. 配置环境变量

在项目根目录创建 `.env` 文件，内容如下：

```ini
SF_API_KEY=你的API_Key
```

将 `你的API_Key` 替换为你在 SiliconFlow 平台获取的实际 API Key。

## 运行项目

```bash
python main.py
```

## 功能说明

这个 AI Agent 支持以下工具函数：

1. **get_current_datetime()** - 获取当前日期和时间
2. **add(a, b)** - 计算两个浮点数的和
3. **compare(a, b)** - 比较两个浮点数的大小
4. **count_letter_in_string(a, b)** - 统计字符串中某个字母的出现次数

## 使用示例

运行程序后，你可以输入以下问题：

- "现在几点了？" - Agent 会调用 `get_current_datetime` 工具
- "帮我计算 3.5 + 4.2" - Agent 会调用 `add` 工具
- "比较 10 和 5 哪个大" - Agent 会调用 `compare` 工具
- "在 'hello world' 中字母 'l' 出现了几次？" - Agent 会调用 `count_letter_in_string` 工具

输入 `exit` 可以退出程序。

## 注意事项

- 确保你的 API Key 有效且有足够的余额
- 模型使用的是 `Qwen/Qwen2.5-32B-Instruct`，你也可以在 `main.py` 中修改为其他模型

