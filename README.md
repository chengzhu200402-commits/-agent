# 健身教练 Agent

一个基于 LangGraph + 通义千问 的智能健身教练，能够根据用户情况提供个性化建议。

## 功能
- BMI 计算与分析
- 每日热量需求计算
- 个性化训练计划制定
- 个性化饮食计划制定
- 搜索最新运动科学资讯
- 多轮对话记忆

## 技术栈
- LangGraph
- LangChain
- 通义千问 API（qwen-turbo）
- DuckDuckGo Search

## 使用方法
1. 安装依赖
pip install langchain langchain-community langgraph duckduckgo-search dashscope

2. 设置 API Key
将代码中的 DASHSCOPE_API_KEY 替换为你的通义千问 API Key

3. 运行
python agent.py
