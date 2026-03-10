# Qwen-Agent API Reference Documentation

Complete API reference documentation for the Qwen-Agent project, generated from actual source code.

## Created Files

### Core Classes (4 files)
- `agent.mdx` - Base Agent class
- `base-chat-model.mdx` - Base LLM model class
- `base-tool.mdx` - Base tool class
- `multi-agent-hub.mdx` - Multi-agent management base class

### Agent Classes (7 files in api/agents/)
- `assistant.mdx` - RAG-enabled agent with function calling
- `fncall-agent.mdx` - Function calling agent
- `react-chat.mdx` - ReAct format agent
- `basic-doc-qa.mdx` - Simple document Q&A
- `parallel-doc-qa.mdx` - Parallel document processing
- `group-chat.mdx` - Multi-agent conversation
- `router.mdx` - Agent routing

### LLM Models (4 files in api/llm/)
- `dashscope.mdx` - Qwen models via DashScope
- `openai.mdx` - OpenAI compatible models
- `qwen-vl.mdx` - Multimodal vision-language models
- `function-calling.mdx` - Function calling implementation

### Tools (5 files in api/tools/)
- `code-interpreter.mdx` - Python code execution
- `retrieval.mdx` - RAG retrieval tool
- `doc-parser.mdx` - Document parsing
- `web-extractor.mdx` - Web content extraction
- `mcp-manager.mdx` - Model Context Protocol integration

## Total: 20 Documentation Files

All documentation files include:
- Real class signatures from source code
- Actual method signatures and parameters
- Type hints from the source
- ParamField/ResponseField components for parameters
- Multiple usage examples
- Cross-references to related documentation
- No invented API signatures - all verified against source

## Source Code Location
All documentation was generated from: `~/workspace/source/qwen_agent/`
