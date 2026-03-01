# 工具调用工作流

AI Agent 工具选择、调用和结果处理的工作流配置。

## 工具选择工作流

```yaml
name: "tool-selection"
description: "智能选择合适的工具完成任务"

config:
  max_tools_per_task: 5
  tool_timeout_seconds: 30

workflow:
  analyze_task:
    action: "analyze"
    input:
      task: "${user_request}"
      available_tools: "${tool_registry}"
    output:
      required_capabilities: "${analysis.needs}"
      constraints: "${analysis.constraints}"
  
  match_tools:
    action: "match"
    input:
      capabilities: "${required_capabilities}"
      tools: "${available_tools}"
    scoring:
      - dimension: "capability_match"
        weight: 0.4
      - dimension: "reliability"
        weight: 0.3
      - dimension: "speed"
        weight: 0.2
      - dimension: "cost"
        weight: 0.1
    output:
      ranked_tools: "${scored_tools}"
  
  select_tools:
    action: "select"
    strategy: "best_fit"
    config:
      min_score: 0.6
      allow_fallback: true
    output:
      selected_tools: "${tools_to_use}"
      execution_plan: "${tool_sequence}"
```

## 工具调用执行

```yaml
name: "tool-execution"
description: "执行工具调用并处理结果"

workflow:
  prepare_call:
    action: "prepare"
    input:
      tool: "${selected_tool}"
      task: "${current_task}"
    steps:
      - validate_parameters
      - transform_input
      - check_preconditions
    output:
      call_params: "${prepared_params}"
  
  execute:
    action: "call_tool"
    input:
      tool_name: "${tool.name}"
      parameters: "${call_params}"
    config:
      timeout: "${tool.timeout || 30}"
      retry_count: 2
    output:
      raw_result: "${tool_output}"
      status: "${execution_status}"
      metadata: "${execution_metadata}"
  
  process_result:
    action: "process"
    input:
      result: "${raw_result}"
      tool: "${tool}"
    steps:
      - validate_output
      - transform_to_standard_format
      - extract_relevant_info
    output:
      processed_result: "${usable_result}"
  
  handle_error:
    action: "error_handler"
    trigger: "on_failure"
    strategies:
      - if: "${error.type == 'timeout'}"
        then:
          action: "retry"
          config:
            timeout_multiplier: 2
      
      - if: "${error.type == 'invalid_params'}"
        then:
          action: "adjust_params"
      
      - if: "${error.type == 'rate_limit'}"
        then:
          action: "wait_and_retry"
          config:
            wait_seconds: "${error.retry_after || 60}"
      
      - else:
          action: "fallback_tool"
```

## 工具链编排

```yaml
name: "tool-chain"
description: "多个工具串联执行"

workflow:
  define_chain:
    action: "define"
    chain:
      - id: "step1"
        tool: "search_engine"
        input_mapping:
          query: "${user_query}"
        output_key: "search_results"
      
      - id: "step2"
        tool: "content_extractor"
        depends_on: ["step1"]
        input_mapping:
          urls: "${step1.results[*].url}"
        output_key: "extracted_content"
      
      - id: "step3"
        tool: "summarizer"
        depends_on: ["step2"]
        input_mapping:
          content: "${step2.content}"
        output_key: "summary"
  
  execute_chain:
    action: "execute_pipeline"
    chain: "${defined_chain}"
    config:
      fail_fast: false
      parallel_when_possible: true
      pass_context_between_steps: true
  
  aggregate_results:
    action: "aggregate"
    input:
      chain_results: "${all_step_results}"
    output:
      final_result: "${aggregated_output}"
      execution_trace: "${trace_log}"
```

## 工具结果缓存

```yaml
name: "tool-caching"
description: "缓存工具调用结果提升效率"

config:
  cache:
    enabled: true
    ttl: 3600
    max_size: 1000

workflow:
  check_cache:
    action: "lookup_cache"
    input:
      tool: "${tool_name}"
      params: "${call_params}"
    cache_key:
      generator: "hash_params"
      include: ["tool_name", "normalized_params"]
    output:
      cached: "${cache_hit}"
      result: "${cached_result}"
  
  execute_or_cache:
    action: "conditional"
    branches:
      - if: "${cache_hit}"
        then: "return_cached"
      - else: "execute_and_cache"
  
  execute_and_cache:
    action: "sequence"
    steps:
      - action: "call_tool"
        output: "${fresh_result}"
      - action: "store_cache"
        input:
          key: "${cache_key}"
          value: "${fresh_result}"
          ttl: "${cache.ttl}"
  
  invalidate:
    action: "invalidate_cache"
    triggers:
      - "explicit_invalidation"
      - "ttl_expired"
      - "source_data_changed"
```

## 工具使用示例配置

```yaml
# 示例：代码助手工具配置
tools:
  code_generator:
    name: "Code Generator"
    description: "根据需求生成代码"
    capabilities:
      - code_generation
      - multi_language_support
    input_schema:
      type: object
      properties:
        language:
          type: string
          enum: [python, javascript, go, rust]
        requirement:
          type: string
        style:
          type: string
          default: "clean"
    output_schema:
      type: object
      properties:
        code:
          type: string
        explanation:
          type: string
    timeout: 60
    rate_limit:
      requests_per_minute: 20

  web_search:
    name: "Web Search"
    description: "搜索互联网获取信息"
    capabilities:
      - information_retrieval
      - real_time_data
    input_schema:
      type: object
      properties:
        query:
          type: string
        count:
          type: integer
          default: 10
    timeout: 15

  file_operations:
    name: "File Operations"
    description: "文件读写操作"
    capabilities:
      - file_read
      - file_write
      - file_search
    security:
      allowed_paths:
        - "${workspace_path}"
      max_file_size: 10MB
    timeout: 30
```
