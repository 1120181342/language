# Language Translator

一个基于本地模型的简约语言翻译程序。

## 功能特点

- **本地模型**: 使用 Helsinki-NLP 的 MarianMT 翻译模型，无需联网
- **多语言支持**: 支持中英文、日语、法语、德语、西班牙语互译
- **简洁Web界面**: 响应式设计，支持桌面和移动设备
- **输入限制**: 最大支持 10,000 个单词
- **超时控制**: 翻译时间限制在 5 秒内

## 支持的语言

| 语言 | 代码 |
|------|------|
| 中文 | zh |
| 英文 | en |
| 日文 | ja |
| 法文 | fr |
| 德文 | de |
| 西班牙文 | es |

## 安装

### 1. 创建虚拟环境

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Linux/Mac
source venv/bin/activate
```

### 2. 安装依赖

```bash
pip install -r requirements.txt
```

## 使用方法

### 启动Web服务

```bash
python app.py
```

服务启动后，在浏览器中访问: `http://localhost:5000`

### API接口

**POST /api/translate**

```bash
curl -X POST http://localhost:5000/api/translate \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Hello world",
    "target_language": "zh",
    "source_language": ""
  }'
```

参数:
- `text`: 要翻译的文本（必填）
- `target_language`: 目标语言名称或代码（必填）
- `source_language`: 源语言名称或代码（可选，留空则自动检测）

响应:
```json
{
  "success": true,
  "translation": "你好世界",
  "source_language": "en",
  "target_language": "zh",
  "word_count": 2,
  "translation_time": 0.85
}
```

**GET /api/languages**

获取支持的语言列表。

## 运行测试

```bash
python -m pytest test_translator.py -v
```

## 项目结构

```
language/
├── app.py              # Flask Web应用
├── translator.py       # 核心翻译模块
├── test_translator.py  # 测试文件
├── requirements.txt    # 依赖列表
├── templates/
│   └── index.html      # 前端界面
└── README.md
```

## 技术栈

- **后端**: Flask
- **翻译模型**: Helsinki-NLP/opus-mt-* (通过 transformers)
- **前端**: 原生 HTML/CSS/JavaScript
- **运行时**: Python 3.8+

## 注意事项

1. **模型下载**: 首次运行时会自动下载翻译模型（约 300MB 左右），请确保网络畅通
2. **GPU支持**: 如果有 NVIDIA GPU 并安装了 CUDA 版本的 PyTorch，翻译速度会更快
3. **大文本处理**: 文本会自动分段翻译，每段不超过 500 tokens

## 许可证

MIT