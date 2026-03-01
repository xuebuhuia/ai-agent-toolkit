# 任务编排工作流

复杂任务的分解、调度和执行。

## 任务分解工作流

```yaml
name: "task-decomposition"
description: "将复杂任务分解为可执行子任务"

workflow:
  analyze_task:
    action: "analyze"
    input:
      task: "${user_task}"
      context: "${available_context}"
    output:
      complexity: "${analysis.complexity}"
      dependencies: "${analysis.dependencies}"
      estimated_steps: "${analysis.step_count}"
  
  decompose:
    action: "decompose"
    strategy: "hierarchical"  # 或 "sequential", "parallel"
    config:
      max_depth: 3
      min_granularity: "atomic"
    output:
      subtasks: "${decomposed_tasks}"
      dependency_graph: "${task_dag}"
  
  prioritize:
    action: "prioritize"
    method: "topological_sort"
    constraints:
      - "respect_dependencies"
      - "critical_path_first"
    output:
      execution_order: "${ordered_tasks}"
  
  plan:
    action: "create_plan"
    output:
      plan:
        - task_id: "subtask_1"
          description: "..."
          estimated_time: "5m"
          required_tools: ["tool_a"]
        - task_id: "subtask_2"
          depends_on: ["subtask_1"]
          ...
```

## 并行任务执行

```yaml
name: "parallel-execution"
description: "并行执行多个独立任务"

workflow:
  identify_parallel:
    action: "analyze_dependencies"
    input:
      tasks: "${task_list}"
    output:
      parallel_groups: "${independent_groups}"
      sequential_chain: "${dependent_tasks}"
  
  execute_parallel:
    action: "parallel"
    branches:
      - branch_id: "branch_1"
        tasks: "${parallel_groups[0]}"
        max_concurrent: 3
      - branch_id: "branch_2"
        tasks: "${parallel_groups[1]}"
        max_concurrent: 3
    config:
      fail_fast: false  # 一个失败不影响其他
      timeout_per_task: 60
  
  merge_results:
    action: "merge"
    strategy: "aggregate"
    input:
      results: "${branch_results}"
    output:
      combined_result: "${merged}"
  
  execute_sequential:
    action: "sequential"
    tasks: "${sequential_chain}"
    depends_on: ["execute_parallel"]
```

## 重试与错误恢复

```yaml
name: "error-recovery"
description: "任务执行错误处理与恢复"

workflow:
  execute_with_retry:
    action: "execute"
    task: "${current_task}"
    retry:
      max_attempts: 3
      backoff: "exponential"
      initial_delay: 1
      max_delay: 30
      retry_on:
        - "timeout"
        - "rate_limit"
        - "temporary_failure"
  
  on_failure:
    action: "handle_error"
    strategies:
      - name: "retry_with_different_params"
        condition: "${error.type == 'parameter_error'}"
        action: "adjust_and_retry"
      
      - name: "use_fallback"
        condition: "${error.type == 'service_unavailable'}"
        action: "switch_to_backup"
      
      - name: "simplify_task"
        condition: "${error.type == 'complexity_exceeded'}"
        action: "decompose_further"
      
      - name: "ask_human"
        condition: "${error.recoverable == false}"
        action: "request_human_intervention"
  
  checkpoint:
    action: "save_checkpoint"
    trigger: "after_each_step"
    config:
      save_state: true
      save_context: true
      ttl: 3600  # 1小时
  
  resume:
    action: "restore_from_checkpoint"
    trigger: "on_restart"
    config:
      validate_state: true
      resume_from: "${last_successful_step}"
```

## 条件分支工作流

```yaml
name: "conditional-branching"
description: "基于条件动态选择执行路径"

workflow:
  evaluate_conditions:
    action: "evaluate"
    input:
      context: "${current_context}"
      rules: "${branching_rules}"
  
  branch:
    action: "route"
    conditions:
      - id: "branch_a"
        if: "${result.confidence > 0.9}"
        workflow: "high_confidence_flow"
      
      - id: "branch_b"
        if: "${result.confidence > 0.6 && result.confidence <= 0.9}"
        workflow: "medium_confidence_flow"
      
      - id: "branch_c"
        if: "${result.needs_clarification}"
        workflow: "clarification_flow"
      
      - id: "default"
        workflow: "fallback_flow"
  
  high_confidence_flow:
    steps:
      - action: "execute_directly"
      - action: "return_result"
  
  medium_confidence_flow:
    steps:
      - action: "verify_with_user"
      - action: "execute_if_confirmed"
  
  clarification_flow:
    steps:
      - action: "ask_clarifying_questions"
      - action: "update_understanding"
      - action: "re_evaluate"
```

## 工作流编排示例

```yaml
name: "research-assistant"
description: "研究助手完整工作流"

workflow:
  # 阶段1: 理解需求
  understand:
    action: "understand_request"
    steps:
      - parse_query
      - identify_research_scope
      - determine_output_format
  
  # 阶段2: 信息收集（并行）
  gather:
    action: "parallel_gather"
    branches:
      - web_search
      - knowledge_base_lookup
      - document_retrieval
    config:
      merge_strategy: "deduplicate"
  
  # 阶段3: 分析整合
  analyze:
    action: "analyze"
    depends_on: ["gather"]
    steps:
      - extract_key_points
      - identify_patterns
      - fact_check
      - synthesize_findings
  
  # 阶段4: 生成输出
  generate:
    action: "generate_output"
    depends_on: ["analyze"]
    format: "${output_format}"
    steps:
      - structure_content
      - add_citations
      - format_final_output
  
  # 阶段5: 质量检查
  review:
    action: "quality_check"
    depends_on: ["generate"]
    checks:
      - completeness
      - accuracy
      - clarity
    on_failure: "regenerate_with_feedback"
```
