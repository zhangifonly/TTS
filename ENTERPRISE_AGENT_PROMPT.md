# 企业AI Agent虚拟员工平台 - 开发指令

## 项目概述

请帮我构建一个**企业级AI Agent虚拟员工平台**，实现以下核心目标：

### 愿景
打造一个智能化的企业服务平台，通过AI Agent解决各业务部门的实际工作需求，实现AI虚拟员工功能，降低人力成本，提升工作效率。

### 核心价值
- 🎯 提供7×24小时不间断智能服务
- 💰 降低企业人力成本40-60%
- ⚡ 提升工作效率3-5倍
- 🔧 标准化业务流程，减少人为错误
- 🧠 持续学习企业知识，不断优化服务质量

---

## 技术架构要求

### 整体架构（三层架构）

```
Frontend (前端层)
    ↓
Backend API (后端服务层)
    ↓
AI & Data Layer (AI与数据层)
```

### 技术栈规范

#### **后端技术栈（必需）**
- **语言**：Python 3.10+
- **Web框架**：FastAPI（异步高性能）
- **LLM集成**：
  - LangChain / LlamaIndex（Agent框架）
  - 支持多LLM提供商（Claude API、OpenAI、国产大模型）
- **数据库**：
  - PostgreSQL（主数据库）
  - ChromaDB / Milvus（向量数据库）
  - Redis（缓存、会话管理）
- **异步任务**：Celery + Redis
- **认证授权**：JWT + OAuth2

#### **前端技术栈（必需）**
- **框架**：React 18 + TypeScript
- **构建工具**：Vite
- **UI组件库**：Ant Design / shadcn/ui
- **状态管理**：Zustand / Redux Toolkit
- **HTTP客户端**：Axios
- **实时通信**：WebSocket
- **可视化**：ECharts（数据图表）、React Flow（工作流设计器）

#### **DevOps（推荐）**
- Docker + Docker Compose
- 环境变量管理（.env）
- 日志系统（structlog）
- 监控告警（可选）

---

## 项目目录结构

请创建以下完整的项目结构：

```
enterprise-agent-platform/
│
├── backend/                              # 后端服务
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py                       # FastAPI入口
│   │   │
│   │   ├── api/                          # API路由
│   │   │   ├── __init__.py
│   │   │   ├── v1/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── agents.py             # Agent管理接口
│   │   │   │   ├── chat.py               # 对话接口
│   │   │   │   ├── knowledge.py          # 知识库接口
│   │   │   │   ├── workflows.py          # 工作流接口
│   │   │   │   ├── users.py              # 用户管理
│   │   │   │   └── integrations.py       # 第三方集成
│   │   │   └── deps.py                   # 依赖注入
│   │   │
│   │   ├── core/                         # 核心业务逻辑
│   │   │   ├── __init__.py
│   │   │   ├── config.py                 # 配置管理
│   │   │   ├── security.py               # 安全相关
│   │   │   │
│   │   │   ├── agents/                   # Agent实现
│   │   │   │   ├── __init__.py
│   │   │   │   ├── base.py               # Agent基类
│   │   │   │   ├── customer_service.py   # 客服Agent
│   │   │   │   ├── sales.py              # 销售Agent
│   │   │   │   ├── hr.py                 # HR Agent
│   │   │   │   ├── finance.py            # 财务Agent
│   │   │   │   └── factory.py            # Agent工厂
│   │   │   │
│   │   │   ├── llm/                      # LLM集成
│   │   │   │   ├── __init__.py
│   │   │   │   ├── provider.py           # LLM提供商抽象
│   │   │   │   ├── claude_client.py      # Claude客户端
│   │   │   │   ├── openai_client.py      # OpenAI客户端
│   │   │   │   └── prompts/              # 提示词模板
│   │   │   │       ├── customer_service.txt
│   │   │   │       ├── sales.txt
│   │   │   │       └── ...
│   │   │   │
│   │   │   ├── knowledge/                # 知识库系统（RAG）
│   │   │   │   ├── __init__.py
│   │   │   │   ├── vector_store.py       # 向量存储
│   │   │   │   ├── document_processor.py # 文档处理
│   │   │   │   ├── retriever.py          # 检索器
│   │   │   │   └── chunker.py            # 文本分块
│   │   │   │
│   │   │   ├── workflow/                 # 工作流引擎
│   │   │   │   ├── __init__.py
│   │   │   │   ├── engine.py             # 工作流引擎
│   │   │   │   ├── nodes.py              # 节点定义
│   │   │   │   └── executor.py           # 执行器
│   │   │   │
│   │   │   └── tools/                    # Agent工具集
│   │   │       ├── __init__.py
│   │   │       ├── web_search.py         # 网络搜索
│   │   │       ├── database.py           # 数据库查询
│   │   │       ├── email.py              # 邮件发送
│   │   │       └── calculator.py         # 计算器
│   │   │
│   │   ├── models/                       # 数据模型（SQLAlchemy）
│   │   │   ├── __init__.py
│   │   │   ├── agent.py                  # Agent模型
│   │   │   ├── conversation.py           # 对话模型
│   │   │   ├── message.py                # 消息模型
│   │   │   ├── knowledge_base.py         # 知识库模型
│   │   │   ├── document.py               # 文档模型
│   │   │   └── user.py                   # 用户模型
│   │   │
│   │   ├── schemas/                      # Pydantic模式
│   │   │   ├── __init__.py
│   │   │   ├── agent.py
│   │   │   ├── chat.py
│   │   │   ├── knowledge.py
│   │   │   └── user.py
│   │   │
│   │   ├── services/                     # 业务服务层
│   │   │   ├── __init__.py
│   │   │   ├── agent_service.py          # Agent服务
│   │   │   ├── chat_service.py           # 对话服务
│   │   │   ├── knowledge_service.py      # 知识库服务
│   │   │   └── user_service.py           # 用户服务
│   │   │
│   │   ├── db/                           # 数据库
│   │   │   ├── __init__.py
│   │   │   ├── session.py                # 数据库会话
│   │   │   └── migrations/               # Alembic迁移
│   │   │
│   │   └── utils/                        # 工具函数
│   │       ├── __init__.py
│   │       ├── logger.py                 # 日志工具
│   │       └── helpers.py                # 辅助函数
│   │
│   ├── tests/                            # 测试
│   │   ├── __init__.py
│   │   ├── test_agents.py
│   │   ├── test_chat.py
│   │   └── test_knowledge.py
│   │
│   ├── requirements.txt                  # 依赖列表
│   ├── requirements-dev.txt              # 开发依赖
│   ├── .env.example                      # 环境变量示例
│   ├── alembic.ini                       # 数据库迁移配置
│   └── Dockerfile                        # Docker配置
│
├── frontend/                             # 前端应用
│   ├── public/
│   │   └── favicon.ico
│   │
│   ├── src/
│   │   ├── main.tsx                      # 入口文件
│   │   ├── App.tsx                       # 根组件
│   │   ├── vite-env.d.ts
│   │   │
│   │   ├── pages/                        # 页面组件
│   │   │   ├── Dashboard/                # 仪表盘
│   │   │   │   └── index.tsx
│   │   │   ├── Agents/                   # Agent管理
│   │   │   │   ├── index.tsx
│   │   │   │   ├── AgentList.tsx
│   │   │   │   ├── AgentDetail.tsx
│   │   │   │   └── CreateAgent.tsx
│   │   │   ├── Chat/                     # 聊天界面
│   │   │   │   ├── index.tsx
│   │   │   │   └── ChatWindow.tsx
│   │   │   ├── Knowledge/                # 知识库管理
│   │   │   │   ├── index.tsx
│   │   │   │   ├── DocumentList.tsx
│   │   │   │   └── Upload.tsx
│   │   │   ├── Workflow/                 # 工作流设计
│   │   │   │   ├── index.tsx
│   │   │   │   └── Designer.tsx
│   │   │   └── Settings/                 # 设置
│   │   │       └── index.tsx
│   │   │
│   │   ├── components/                   # 通用组件
│   │   │   ├── Layout/                   # 布局组件
│   │   │   │   ├── MainLayout.tsx
│   │   │   │   ├── Sidebar.tsx
│   │   │   │   └── Header.tsx
│   │   │   ├── AgentCard/                # Agent卡片
│   │   │   │   └── index.tsx
│   │   │   ├── MessageBubble/            # 消息气泡
│   │   │   │   └── index.tsx
│   │   │   └── Loading/                  # 加载组件
│   │   │       └── index.tsx
│   │   │
│   │   ├── services/                     # API服务
│   │   │   ├── api.ts                    # Axios配置
│   │   │   ├── agentService.ts           # Agent API
│   │   │   ├── chatService.ts            # 对话API
│   │   │   ├── knowledgeService.ts       # 知识库API
│   │   │   └── authService.ts            # 认证API
│   │   │
│   │   ├── stores/                       # 状态管理
│   │   │   ├── useAuthStore.ts           # 认证状态
│   │   │   ├── useChatStore.ts           # 聊天状态
│   │   │   └── useAgentStore.ts          # Agent状态
│   │   │
│   │   ├── hooks/                        # 自定义Hooks
│   │   │   ├── useWebSocket.ts           # WebSocket Hook
│   │   │   └── useAgent.ts               # Agent Hook
│   │   │
│   │   ├── types/                        # TypeScript类型
│   │   │   ├── agent.ts
│   │   │   ├── chat.ts
│   │   │   └── knowledge.ts
│   │   │
│   │   ├── utils/                        # 工具函数
│   │   │   ├── request.ts                # 请求封装
│   │   │   └── format.ts                 # 格式化工具
│   │   │
│   │   └── styles/                       # 样式文件
│   │       └── global.css
│   │
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   └── .env.example
│
├── docker/
│   ├── docker-compose.yml                # Docker编排
│   ├── backend.Dockerfile
│   ├── frontend.Dockerfile
│   └── nginx.conf                        # Nginx配置
│
├── docs/                                 # 文档
│   ├── API.md                            # API文档
│   ├── ARCHITECTURE.md                   # 架构设计
│   ├── DEPLOYMENT.md                     # 部署指南
│   └── USER_GUIDE.md                     # 用户手册
│
├── scripts/                              # 脚本工具
│   ├── init_db.py                        # 初始化数据库
│   └── seed_data.py                      # 种子数据
│
├── .gitignore
├── README.md                             # 项目说明
└── LICENSE
```

---

## 核心功能需求

### 第一阶段：MVP核心功能（优先实现）

#### 1. Agent管理系统
- [ ] **Agent CRUD操作**
  - 创建Agent（名称、描述、类型、系统提示词）
  - 查询Agent列表
  - 更新Agent配置
  - 删除Agent
  - Agent启用/禁用状态

- [ ] **Agent类型**（首批实现2-3个）
  - ✅ 客服Agent（最优先）
  - ✅ 销售Agent
  - ⭕ HR Agent
  - ⭕ 财务Agent

#### 2. 对话系统
- [ ] **实时对话**
  - WebSocket实时通信
  - 流式响应（SSE）
  - 多轮对话上下文管理
  - 对话历史记录
  - 对话会话管理

- [ ] **对话增强**
  - 打字指示器
  - 消息已读状态
  - 快捷回复建议
  - 富文本消息支持（图片、文件）

#### 3. 知识库系统（RAG）
- [ ] **文档管理**
  - 文档上传（支持PDF、TXT、Markdown、Word）
  - 文档列表与搜索
  - 文档预览
  - 文档删除

- [ ] **向量化与检索**
  - 文档自动分块
  - 向量化存储（Embedding）
  - 语义检索
  - 混合检索（关键词+语义）
  - 检索结果重排序

#### 4. 用户认证与权限
- [ ] **认证系统**
  - 用户注册/登录
  - JWT令牌管理
  - 密码加密存储
  - 会话管理

- [ ] **权限控制**
  - 基于角色的访问控制（RBAC）
  - Agent访问权限
  - 知识库权限隔离

#### 5. 管理后台界面
- [ ] **仪表盘**
  - 今日对话统计
  - Agent使用排行
  - 热门问题分析
  - 系统健康监控

- [ ] **Agent管理界面**
  - Agent列表页
  - Agent创建/编辑页
  - Agent详情页
  - Agent性能分析

- [ ] **对话界面**
  - 聊天窗口组件
  - 消息列表
  - 输入框（支持文件上传）
  - Agent切换

- [ ] **知识库管理界面**
  - 文档上传界面
  - 文档列表与管理
  - 文档预览

### 第二阶段：高级功能（后续扩展）
- [ ] 工作流引擎（可视化设计器）
- [ ] 多Agent协作
- [ ] 企业集成（企业微信、钉钉）
- [ ] 数据分析与报表
- [ ] 语音交互（集成TTS/ASR）
- [ ] 多租户支持
- [ ] API开放平台

---

## 核心模块实现指南

### 1. Agent基类设计（重要）

请实现一个灵活、可扩展的Agent基类，要求：

```python
# backend/app/core/agents/base.py

from abc import ABC, abstractmethod
from typing import List, Dict, Any, Optional
from langchain.agents import AgentExecutor
from langchain.tools import BaseTool
from langchain.memory import ConversationBufferMemory

class BaseAgent(ABC):
    """
    企业Agent基类

    所有具体的Agent（如客服、销售）都应继承此类
    """

    def __init__(
        self,
        agent_id: str,
        name: str,
        description: str,
        llm_provider,
        knowledge_base,
        config: Dict[str, Any] = None
    ):
        """
        初始化Agent

        Args:
            agent_id: Agent唯一标识
            name: Agent名称
            description: Agent描述
            llm_provider: LLM提供商实例
            knowledge_base: 知识库实例
            config: 额外配置
        """
        pass

    @abstractmethod
    def get_system_prompt(self) -> str:
        """
        返回Agent的系统提示词

        每个具体Agent必须实现此方法，定义其角色和行为规范
        """
        pass

    @abstractmethod
    def get_tools(self) -> List[BaseTool]:
        """
        返回Agent可使用的工具列表

        例如：客服Agent可能需要[查询订单、创建工单]等工具
        """
        pass

    async def chat(
        self,
        message: str,
        conversation_id: str,
        user_id: str,
        context: Optional[Dict] = None
    ) -> Dict[str, Any]:
        """
        处理用户消息并返回响应

        流程：
        1. 从知识库检索相关内容
        2. 构建完整上下文
        3. 调用LLM生成响应
        4. 保存对话历史

        Returns:
            {
                "message": "响应内容",
                "sources": ["知识库来源"],
                "metadata": {}
            }
        """
        pass

    def _retrieve_knowledge(self, query: str) -> List[Dict]:
        """从知识库检索相关知识"""
        pass

    def _build_context(
        self,
        message: str,
        knowledge: List[Dict],
        history: List[Dict],
        context: Dict
    ) -> str:
        """构建完整的上下文"""
        pass
```

**具体Agent示例（客服Agent）：**

```python
# backend/app/core/agents/customer_service.py

from .base import BaseAgent
from langchain.tools import Tool

class CustomerServiceAgent(BaseAgent):
    """智能客服Agent"""

    def get_system_prompt(self) -> str:
        return """
        你是一位专业、热情的企业客服代表。你的职责是：

        1. 回答客户问题，提供准确的产品/服务信息
        2. 识别客户情绪，对不满的客户表示理解和安抚
        3. 遇到无法解决的复杂问题时，引导客户转人工客服
        4. 必要时创建工单，记录客户问题

        回答风格：
        - 礼貌、耐心、富有同理心
        - 简洁清晰，避免冗长
        - 提供具体解决方案，而非模糊回答
        - 使用积极正面的语言

        知识库使用：
        - 优先使用知识库中的信息回答
        - 如果知识库没有相关信息，诚实告知客户
        """

    def get_tools(self) -> List[Tool]:
        return [
            Tool(
                name="query_order",
                func=self._query_order,
                description="根据订单号查询订单状态、物流信息。输入：订单号"
            ),
            Tool(
                name="create_ticket",
                func=self._create_ticket,
                description="为复杂或紧急问题创建工单。输入：问题描述"
            ),
            Tool(
                name="search_faq",
                func=self._search_faq,
                description="搜索常见问题解答。输入：问题关键词"
            ),
            Tool(
                name="transfer_to_human",
                func=self._transfer_human,
                description="将对话转接至人工客服。输入：转接原因"
            )
        ]

    async def _query_order(self, order_id: str) -> str:
        """查询订单工具（示例）"""
        # TODO: 实际对接订单系统API
        return f"订单{order_id}的状态：已发货，预计3天内送达"

    async def _create_ticket(self, issue: str) -> str:
        """创建工单工具（示例）"""
        # TODO: 实际对接工单系统
        return f"已创建工单 #12345，我们的团队将在24小时内处理"
```

### 2. LLM提供商抽象层

实现一个统一的LLM接口，支持切换不同的LLM提供商：

```python
# backend/app/core/llm/provider.py

from abc import ABC, abstractmethod
from typing import List, Dict, AsyncIterator

class BaseLLMProvider(ABC):
    """LLM提供商基类"""

    @abstractmethod
    async def chat(
        self,
        messages: List[Dict[str, str]],
        temperature: float = 0.7,
        max_tokens: int = 2000,
        stream: bool = False
    ) -> str | AsyncIterator[str]:
        """
        发送对话请求

        Args:
            messages: 消息列表 [{"role": "user", "content": "..."}]
            temperature: 温度参数
            max_tokens: 最大token数
            stream: 是否流式返回
        """
        pass

    @abstractmethod
    async def embed(self, text: str) -> List[float]:
        """生成文本向量"""
        pass


# backend/app/core/llm/claude_client.py

import anthropic
from .provider import BaseLLMProvider

class ClaudeProvider(BaseLLMProvider):
    """Claude LLM提供商"""

    def __init__(self, api_key: str, model: str = "claude-3-5-sonnet-20241022"):
        self.client = anthropic.AsyncAnthropic(api_key=api_key)
        self.model = model

    async def chat(self, messages, temperature=0.7, max_tokens=2000, stream=False):
        if stream:
            return self._chat_stream(messages, temperature, max_tokens)
        else:
            response = await self.client.messages.create(
                model=self.model,
                max_tokens=max_tokens,
                temperature=temperature,
                messages=messages
            )
            return response.content[0].text

    async def _chat_stream(self, messages, temperature, max_tokens):
        async with self.client.messages.stream(
            model=self.model,
            max_tokens=max_tokens,
            temperature=temperature,
            messages=messages
        ) as stream:
            async for text in stream.text_stream:
                yield text


# backend/app/core/llm/openai_client.py

from openai import AsyncOpenAI
from .provider import BaseLLMProvider

class OpenAIProvider(BaseLLMProvider):
    """OpenAI LLM提供商"""

    def __init__(self, api_key: str, model: str = "gpt-4"):
        self.client = AsyncOpenAI(api_key=api_key)
        self.model = model

    async def chat(self, messages, temperature=0.7, max_tokens=2000, stream=False):
        response = await self.client.chat.completions.create(
            model=self.model,
            messages=messages,
            temperature=temperature,
            max_tokens=max_tokens,
            stream=stream
        )

        if stream:
            async for chunk in response:
                if chunk.choices[0].delta.content:
                    yield chunk.choices[0].delta.content
        else:
            return response.choices[0].message.content
```

### 3. 知识库RAG系统

```python
# backend/app/core/knowledge/vector_store.py

import chromadb
from typing import List, Dict
from sentence_transformers import SentenceTransformer

class VectorStore:
    """向量存储管理"""

    def __init__(self, persist_directory: str = "./data/chroma"):
        self.client = chromadb.PersistentClient(path=persist_directory)
        self.embedder = SentenceTransformer('paraphrase-multilingual-MiniLM-L12-v2')

    def create_collection(self, name: str):
        """创建知识库集合"""
        return self.client.create_collection(name=name)

    def add_documents(
        self,
        collection_name: str,
        documents: List[str],
        metadatas: List[Dict],
        ids: List[str]
    ):
        """添加文档到向量库"""
        collection = self.client.get_collection(collection_name)
        embeddings = self.embedder.encode(documents).tolist()

        collection.add(
            embeddings=embeddings,
            documents=documents,
            metadatas=metadatas,
            ids=ids
        )

    def search(
        self,
        collection_name: str,
        query: str,
        top_k: int = 5
    ) -> List[Dict]:
        """语义检索"""
        collection = self.client.get_collection(collection_name)
        query_embedding = self.embedder.encode([query])[0].tolist()

        results = collection.query(
            query_embeddings=[query_embedding],
            n_results=top_k
        )

        return [
            {
                "content": doc,
                "metadata": meta,
                "distance": dist
            }
            for doc, meta, dist in zip(
                results['documents'][0],
                results['metadatas'][0],
                results['distances'][0]
            )
        ]


# backend/app/core/knowledge/document_processor.py

from typing import List
import PyPDF2
from docx import Document

class DocumentProcessor:
    """文档处理器"""

    def process_file(self, file_path: str, file_type: str) -> str:
        """处理文件并提取文本"""
        if file_type == 'pdf':
            return self._process_pdf(file_path)
        elif file_type == 'docx':
            return self._process_docx(file_path)
        elif file_type == 'txt':
            return self._process_txt(file_path)
        else:
            raise ValueError(f"Unsupported file type: {file_type}")

    def _process_pdf(self, file_path: str) -> str:
        """处理PDF"""
        with open(file_path, 'rb') as file:
            reader = PyPDF2.PdfReader(file)
            text = ""
            for page in reader.pages:
                text += page.extract_text()
        return text

    def _process_txt(self, file_path: str) -> str:
        """处理TXT"""
        with open(file_path, 'r', encoding='utf-8') as file:
            return file.read()

    def chunk_text(self, text: str, chunk_size: int = 500, overlap: int = 50) -> List[str]:
        """文本分块"""
        chunks = []
        start = 0

        while start < len(text):
            end = start + chunk_size
            chunk = text[start:end]
            chunks.append(chunk)
            start = end - overlap

        return chunks
```

### 4. FastAPI路由设计

```python
# backend/app/api/v1/chat.py

from fastapi import APIRouter, WebSocket, Depends, HTTPException
from typing import List
from ...schemas.chat import ChatRequest, ChatResponse
from ...services.chat_service import ChatService
from ...api.deps import get_current_user

router = APIRouter()

@router.post("/chat", response_model=ChatResponse)
async def chat(
    request: ChatRequest,
    current_user = Depends(get_current_user),
    chat_service: ChatService = Depends()
):
    """
    发送消息给Agent

    Request Body:
    {
        "agent_id": "agent-123",
        "message": "你好，我想咨询...",
        "conversation_id": "conv-456"
    }
    """
    try:
        response = await chat_service.send_message(
            agent_id=request.agent_id,
            message=request.message,
            conversation_id=request.conversation_id,
            user_id=current_user.id
        )
        return response
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))


@router.websocket("/ws/chat/{conversation_id}")
async def websocket_chat(
    websocket: WebSocket,
    conversation_id: str,
    chat_service: ChatService = Depends()
):
    """WebSocket实时对话"""
    await websocket.accept()

    try:
        while True:
            data = await websocket.receive_json()

            # 流式响应
            async for chunk in chat_service.stream_message(
                agent_id=data['agent_id'],
                message=data['message'],
                conversation_id=conversation_id,
                user_id=data['user_id']
            ):
                await websocket.send_json({
                    "type": "message_chunk",
                    "content": chunk
                })

            await websocket.send_json({"type": "message_complete"})

    except Exception as e:
        await websocket.close(code=1000)


# backend/app/api/v1/agents.py

from fastapi import APIRouter, Depends, HTTPException
from typing import List
from ...schemas.agent import AgentCreate, AgentUpdate, AgentResponse
from ...services.agent_service import AgentService

router = APIRouter()

@router.post("/agents", response_model=AgentResponse)
async def create_agent(
    agent: AgentCreate,
    agent_service: AgentService = Depends()
):
    """创建新Agent"""
    return await agent_service.create(agent)


@router.get("/agents", response_model=List[AgentResponse])
async def list_agents(
    skip: int = 0,
    limit: int = 100,
    agent_service: AgentService = Depends()
):
    """获取Agent列表"""
    return await agent_service.get_list(skip=skip, limit=limit)


@router.get("/agents/{agent_id}", response_model=AgentResponse)
async def get_agent(
    agent_id: str,
    agent_service: AgentService = Depends()
):
    """获取Agent详情"""
    agent = await agent_service.get_by_id(agent_id)
    if not agent:
        raise HTTPException(status_code=404, detail="Agent not found")
    return agent


@router.put("/agents/{agent_id}", response_model=AgentResponse)
async def update_agent(
    agent_id: str,
    agent: AgentUpdate,
    agent_service: AgentService = Depends()
):
    """更新Agent"""
    return await agent_service.update(agent_id, agent)


@router.delete("/agents/{agent_id}")
async def delete_agent(
    agent_id: str,
    agent_service: AgentService = Depends()
):
    """删除Agent"""
    await agent_service.delete(agent_id)
    return {"message": "Agent deleted successfully"}
```

### 5. 数据库模型设计

```python
# backend/app/models/agent.py

from sqlalchemy import Column, String, Text, Boolean, DateTime, JSON
from sqlalchemy.sql import func
from ..db.session import Base

class Agent(Base):
    __tablename__ = "agents"

    id = Column(String(50), primary_key=True)
    name = Column(String(100), nullable=False)
    type = Column(String(50), nullable=False)  # customer_service, sales, hr, etc.
    description = Column(Text)
    system_prompt = Column(Text, nullable=False)
    config = Column(JSON, default={})  # 额外配置
    is_active = Column(Boolean, default=True)
    created_at = Column(DateTime(timezone=True), server_default=func.now())
    updated_at = Column(DateTime(timezone=True), onupdate=func.now())


# backend/app/models/conversation.py

from sqlalchemy import Column, String, ForeignKey, DateTime, JSON
from sqlalchemy.orm import relationship
from ..db.session import Base

class Conversation(Base):
    __tablename__ = "conversations"

    id = Column(String(50), primary_key=True)
    agent_id = Column(String(50), ForeignKey("agents.id"))
    user_id = Column(String(50), ForeignKey("users.id"))
    title = Column(String(200))
    metadata = Column(JSON, default={})
    created_at = Column(DateTime(timezone=True), server_default=func.now())

    messages = relationship("Message", back_populates="conversation")


# backend/app/models/message.py

from sqlalchemy import Column, String, Text, ForeignKey, DateTime, Enum
from sqlalchemy.sql import func
from ..db.session import Base
import enum

class MessageRole(str, enum.Enum):
    USER = "user"
    ASSISTANT = "assistant"
    SYSTEM = "system"

class Message(Base):
    __tablename__ = "messages"

    id = Column(String(50), primary_key=True)
    conversation_id = Column(String(50), ForeignKey("conversations.id"))
    role = Column(Enum(MessageRole), nullable=False)
    content = Column(Text, nullable=False)
    metadata = Column(JSON, default={})  # 可存储来源、工具调用等
    created_at = Column(DateTime(timezone=True), server_default=func.now())
```

---

## 前端实现要点

### React组件示例

```tsx
// frontend/src/pages/Chat/ChatWindow.tsx

import React, { useState, useEffect, useRef } from 'react';
import { Input, Button, Spin } from 'antd';
import { SendOutlined } from '@ant-design/icons';
import MessageBubble from '../../components/MessageBubble';
import { chatService } from '../../services/chatService';

interface Message {
  id: string;
  role: 'user' | 'assistant';
  content: string;
  timestamp: string;
}

export const ChatWindow: React.FC<{ agentId: string }> = ({ agentId }) => {
  const [messages, setMessages] = useState<Message[]>([]);
  const [inputValue, setInputValue] = useState('');
  const [loading, setLoading] = useState(false);
  const messagesEndRef = useRef<HTMLDivElement>(null);

  const scrollToBottom = () => {
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  };

  useEffect(() => {
    scrollToBottom();
  }, [messages]);

  const handleSend = async () => {
    if (!inputValue.trim()) return;

    const userMessage: Message = {
      id: Date.now().toString(),
      role: 'user',
      content: inputValue,
      timestamp: new Date().toISOString()
    };

    setMessages(prev => [...prev, userMessage]);
    setInputValue('');
    setLoading(true);

    try {
      const response = await chatService.sendMessage({
        agent_id: agentId,
        message: inputValue,
        conversation_id: 'current-conv-id' // 从状态管理获取
      });

      const assistantMessage: Message = {
        id: Date.now().toString(),
        role: 'assistant',
        content: response.message,
        timestamp: new Date().toISOString()
      };

      setMessages(prev => [...prev, assistantMessage]);
    } catch (error) {
      console.error('发送消息失败:', error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="chat-window">
      <div className="messages-container">
        {messages.map(msg => (
          <MessageBubble key={msg.id} message={msg} />
        ))}
        {loading && <Spin />}
        <div ref={messagesEndRef} />
      </div>

      <div className="input-area">
        <Input
          value={inputValue}
          onChange={e => setInputValue(e.target.value)}
          onPressEnter={handleSend}
          placeholder="输入消息..."
          suffix={
            <Button
              type="primary"
              icon={<SendOutlined />}
              onClick={handleSend}
              loading={loading}
            />
          }
        />
      </div>
    </div>
  );
};
```

---

## 环境配置要求

### backend/.env
```env
# 数据库
DATABASE_URL=postgresql://user:password@localhost:5432/enterprise_agent

# Redis
REDIS_URL=redis://localhost:6379/0

# LLM API Keys
CLAUDE_API_KEY=sk-ant-xxx
OPENAI_API_KEY=sk-xxx

# JWT
SECRET_KEY=your-secret-key-change-in-production
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

# 向量数据库
CHROMA_PERSIST_DIR=./data/chroma

# 应用配置
DEBUG=True
ALLOWED_ORIGINS=http://localhost:5173,http://localhost:3000
```

### backend/requirements.txt
```txt
# Web框架
fastapi==0.104.1
uvicorn[standard]==0.24.0
python-multipart==0.0.6

# 数据库
sqlalchemy==2.0.23
alembic==1.12.1
psycopg2-binary==2.9.9
asyncpg==0.29.0

# Redis
redis==5.0.1
hiredis==2.2.3

# AI & LLM
anthropic==0.7.0
openai==1.3.5
langchain==0.0.340
langchain-community==0.0.1
sentence-transformers==2.2.2

# 向量数据库
chromadb==0.4.18

# 文档处理
PyPDF2==3.0.1
python-docx==1.1.0
python-pptx==0.6.23

# 认证
python-jose[cryptography]==3.3.0
passlib[bcrypt]==1.7.4
python-dotenv==1.0.0

# 工具
pydantic==2.5.0
pydantic-settings==2.1.0
```

---

## 开发步骤指引

### 步骤1：初始化项目（首先执行）
```bash
# 创建项目目录结构
# 生成所有必要的文件和文件夹
# 初始化Git仓库
# 创建虚拟环境
```

### 步骤2：后端基础框架
1. 设置FastAPI应用入口（main.py）
2. 配置数据库连接（PostgreSQL）
3. 创建基础数据模型（Agent、Conversation、Message、User）
4. 实现数据库迁移（Alembic）
5. 设置依赖注入（deps.py）

### 步骤3：核心Agent系统
1. 实现BaseAgent基类
2. 实现LLM提供商抽象层（支持Claude/OpenAI）
3. 创建客服Agent（CustomerServiceAgent）
4. 实现Agent工厂模式

### 步骤4：知识库RAG系统
1. 集成向量数据库（ChromaDB）
2. 实现文档处理器（支持PDF、TXT、Word）
3. 实现文本分块器
4. 实现检索器（语义检索）

### 步骤5：API接口开发
1. Agent管理接口（CRUD）
2. 对话接口（同步+WebSocket）
3. 知识库管理接口
4. 用户认证接口

### 步骤6：前端开发
1. 初始化React + Vite项目
2. 设置路由（React Router）
3. 实现布局组件（Sidebar、Header）
4. 实现Agent列表页
5. 实现聊天窗口组件
6. 实现知识库管理页
7. 实现仪表盘

### 步骤7：集成与测试
1. 前后端联调
2. WebSocket实时通信测试
3. 端到端功能测试
4. 性能优化

### 步骤8：Docker化部署
1. 编写Dockerfile（backend、frontend）
2. 编写docker-compose.yml
3. 测试容器化部署

---

## 特别注意事项

### 🔒 安全要求
- [ ] 所有API密钥必须通过环境变量管理，不得硬编码
- [ ] 密码必须使用bcrypt加密存储
- [ ] JWT令牌设置合理的过期时间
- [ ] 实现请求速率限制（Rate Limiting）
- [ ] 输入验证和SQL注入防护

### 🚀 性能优化
- [ ] 数据库查询使用索引
- [ ] LLM响应使用流式输出
- [ ] 对话历史使用分页加载
- [ ] 静态资源CDN加速
- [ ] Redis缓存热点数据

### 📝 代码规范
- [ ] 遵循PEP 8（Python）
- [ ] 使用类型注解（Type Hints）
- [ ] 编写清晰的文档字符串（Docstrings）
- [ ] 前端使用ESLint + Prettier
- [ ] Git提交信息规范（Conventional Commits）

### 🧪 测试要求
- [ ] 核心业务逻辑编写单元测试
- [ ] API接口编写集成测试
- [ ] 测试覆盖率 > 60%

---

## 预期交付成果

### 最终应该实现的功能

1. ✅ **完整的后端API服务**
   - FastAPI应用运行正常
   - 所有CRUD接口可用
   - WebSocket实时通信正常
   - 数据库连接与迁移正常

2. ✅ **功能完善的前端界面**
   - 美观的管理后台
   - 流畅的聊天体验
   - 知识库管理界面
   - 响应式设计

3. ✅ **可工作的Agent系统**
   - 至少2个Agent（客服+销售）
   - Agent能正确理解和回答问题
   - 知识库检索准确
   - 多轮对话上下文正确

4. ✅ **完整的文档**
   - README.md（项目说明、快速开始）
   - API.md（API文档）
   - DEPLOYMENT.md（部署指南）

5. ✅ **可部署的Docker配置**
   - docker-compose一键启动
   - 所有服务正常运行

---

## 开始执行

请按照以上规划，从**步骤1开始逐步实现**这个企业AI Agent平台。

### 具体执行要求：

1. **先创建完整的项目目录结构**
2. **实现后端核心功能**（Agent系统、RAG、API）
3. **实现前端界面**
4. **集成测试**
5. **编写文档**
6. **Docker化**

在实现过程中：
- ✅ 保持代码简洁、可读
- ✅ 添加必要的注释和文档字符串
- ✅ 处理异常情况
- ✅ 实现日志记录
- ✅ 遵循最佳实践

**现在请开始执行，从创建项目目录结构开始！**
