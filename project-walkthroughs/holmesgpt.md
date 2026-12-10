# HolmesGPT
### 背景信息
**项目介绍：** HolmesGPT 是一个**开源的 SRE 故障排查 AI Agent（AIOps）**，它可以从一条告警或一个排障问题出发，调用工具查询日志、监控指标和集群状态，把分散的线索汇总成诊断结论和排查建议。  
**Github：** https://github.com/HolmesGPT/holmesgpt  
**项目主页：** https://www.cncf.io/projects/holmesgpt/  
**学习目的：** 以 HolmesGPT 为案例，学习工具调用型 LLM Agent 的架构与搭建方式，并动手实现一个最小版本。

### 工程调用链
```mermaid
flowchart TD
    A("holmes/main.py<br/><b>CLI 入口</b><br/>解析用户问题、模型参数和配置")
    B("holmes/config.py<br><b>Config</b><br />创建 LLM、ToolExecutor、ToolCallingLLM?")
    C("holmes/core/prompt.py<br><b>Prompt Builder</b><br />构建初始 messages")
    D("holmes/core/tool_calling_llm.py<br><b>ToolCallingLLM.call()</b><br/>进入 Agent 执行流程")
    E("holmes/core/tool_calling_llm.py<br><b>_call_stream()</b><br/>驱动 Agent Loop")
    F("holmes/core/tool_calling_llm.py<br><b>_invoke_llm_tool_call()</b><br/>处理模型发起的工具调用")
    G("holmes/core/tools_utils/tool_executor.py<br><b>ToolExecutor</b><br/>查找并执行对应工具")
    H("holmes/plugins/toolsets/<br><b>Tool / Toolset</b><br/>查询真实的外部数据")
    I(🔄)
    J("<b>工具结果返回 Agent Loop </b><br/>继续推理，直到输出结果")


    A --> B --> C --> D --> E --> F --> G --> H  --- I --- J
```

### CLI 入口
main.py 是 HolmesGPT 的命令行入口，负责用 Typer 注册和分发命令，并把用户输入或外部告警交给 Agent 分析，再处理输出。包含命令：  

- 排查问题：holmes ask（默认命令）
```shell
holmes ask '分析这段日志'
```
- 调查命令组：holmes investigate [二级子命令]  
子命令包含alertmanager、jira、ticket、github、pagerdty、opsgenie
- 生成告警测试数据：holmes generate alertmanager-tests
- 系统健康检查的命令组：holmes checks
- 获取当前版本号：holmes version

### Config
