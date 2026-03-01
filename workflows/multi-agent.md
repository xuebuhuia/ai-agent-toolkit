# 多 Agent 协作工作流

多个 AI Agent 协同工作的配置模式。

## 基础协作模式

```yaml
name: "multi-agent-basic"
description: "基础多Agent协作框架"

agents:
  coordinator:
    role: "协调者"
    responsibilities:
      - 任务分配
      - 进度监控
      - 结果整合
    capabilities:
      - task_decomposition
      - agent_selection
      - conflict_resolution
  
  worker_1:
    role: "执行者A"
    specialization: "信息收集"
    capabilities:
      - web_search
      - data_retrieval
  
  worker_2:
    role: "执行者B"
    specialization: "内容生成"
    capabilities:
      - writing
      - summarization

workflow:
  coordinate:
    agent: "coordinator"
    action: "receive_task"
    output:
      task_analysis: "${analysis}"
  
  assign:
    agent: "coordinator"
    action: "assign_subtasks"
    input:
      workers: ["worker_1", "worker_2"]
      subtasks: "${decomposed_tasks}"
    output:
      assignments: "${task_assignments}"
  
  execute_parallel:
    action: "parallel"
    branches:
      - agent: "worker_1"
        tasks: "${assignments.worker_1}"
      - agent: "worker_2"
        tasks: "${assignments.worker_2}"
  
  integrate:
    agent: "coordinator"
    action: "merge_results"
    input:
      worker_results: "${all_results}"
    output:
      final_output: "${integrated_result}"
```

## 专家会诊模式

```yaml
name: "expert-consultation"
description: "多专家Agent协作解决问题"

agents:
  moderator:
    role: "主持人"
    responsibilities:
      - 问题陈述
      - 引导讨论
      - 总结结论
  
  expert_a:
    role: "技术专家"
    perspective: "技术可行性"
  
  expert_b:
    role: "产品专家"
    perspective: "用户体验"
  
  expert_c:
    role: "安全专家"
    perspective: "安全与合规"

workflow:
  present_problem:
    agent: "moderator"
    action: "present"
    input:
      problem: "${user_problem}"
      context: "${background_info}"
  
  collect_opinions:
    action: "parallel_consult"
    agents: ["expert_a", "expert_b", "expert_c"]
    input:
      question: "${problem_statement}"
    output:
      opinions:
        technical: "${expert_a.opinion}"
        product: "${expert_b.opinion}"
        security: "${expert_c.opinion}"
  
  discuss:
    agent: "moderator"
    action: "facilitate_discussion"
    input:
      opinions: "${collected_opinions}"
    steps:
      - identify_conflicts
      - request_clarifications
      - find_common_ground
  
  conclude:
    agent: "moderator"
    action: "synthesize"
    input:
      discussion: "${discussion_summary}"
    output:
      recommendation: "${final_recommendation}"
      rationale: "${supporting_reasons}"
```

## 层级管理模式

```yaml
name: "hierarchical-management"
description: "层级式Agent管理架构"

hierarchy:
  level_0:
    - agent: "master_controller"
      scope: "全局"
  
  level_1:
    - agent: "research_lead"
      reports_to: "master_controller"
      scope: "研究"
    
    - agent: "development_lead"
      reports_to: "master_controller"
      scope: "开发"
    
    - agent: "qa_lead"
      reports_to: "master_controller"
      scope: "测试"
  
  level_2:
    - agent: "search_specialist"
      reports_to: "research_lead"
    
    - agent: "analyst_specialist"
      reports_to: "research_lead"
    
    - agent: "frontend_dev"
      reports_to: "development_lead"
    
    - agent: "backend_dev"
      reports_to: "development_lead"

workflow:
  delegate:
    agent: "master_controller"
    action: "delegate_to_leads"
    input:
      project: "${project_requirements}"
    output:
      subproject_assignments: "${delegated_tasks}"
  
  execute_by_team:
    action: "parallel"
    teams:
      - lead: "research_lead"
        workers: ["search_specialist", "analyst_specialist"]
        tasks: "${subproject_assignments.research}"
      
      - lead: "development_lead"
        workers: ["frontend_dev", "backend_dev"]
        tasks: "${subproject_assignments.development}"
  
  report_up:
    action: "aggregate_reports"
    direction: "bottom_up"
    steps:
      - specialists_report_to_leads
      - leads_report_to_master
      - master_generates_final_report
```

## Pipeline 流水线模式

```yaml
name: "agent-pipeline"
description: "Agent流水线处理"

pipeline:
  stages:
    - name: "input_processing"
      agent: "input_agent"
      input: "${raw_input}"
      output: "${processed_input}"
    
    - name: "analysis"
      agent: "analysis_agent"
      input: "${processed_input}"
      output: "${analysis_result}"
    
    - name: "generation"
      agent: "generation_agent"
      input: "${analysis_result}"
      output: "${generated_content}"
    
    - name: "review"
      agent: "review_agent"
      input: "${generated_content}"
      output: "${reviewed_content}"
    
    - name: "output_formatting"
      agent: "formatting_agent"
      input: "${reviewed_content}"
      output: "${final_output}"

config:
  parallel_stages: false  # 顺序执行
  pass_full_context: true  # 传递完整上下文
  stage_timeout: 60

workflow:
  run_pipeline:
    action: "execute_stages"
    pipeline: "${defined_pipeline}"
    on_stage_failure:
      strategy: "retry_or_fallback"
      max_retries: 2
```

## 竞争选择模式

```yaml
name: "competitive-selection"
description: "多Agent竞争产生最佳结果"

agents:
  agent_a:
    strategy: "creative"
    temperature: 0.9
  
  agent_b:
    strategy: "analytical"
    temperature: 0.3
  
  agent_c:
    strategy: "balanced"
    temperature: 0.5

workflow:
  parallel_generate:
    action: "parallel"
    agents: ["agent_a", "agent_b", "agent_c"]
    input:
      task: "${same_task}"
      constraints: "${requirements}"
    output:
      candidates: "${all_generated_results}"
  
  evaluate:
    agent: "judge_agent"
    action: "evaluate"
    input:
      candidates: "${candidates}"
      criteria:
        - relevance: 0.3
        - quality: 0.3
        - creativity: 0.2
        - feasibility: 0.2
    output:
      scores: "${evaluation_scores}"
      ranked: "${ranked_candidates}"
  
  select_best:
    action: "select"
    strategy: "highest_score"
    input:
      ranked: "${ranked_candidates}"
    output:
      best_result: "${selected_output}"
  
  optional_refine:
    agent: "refiner_agent"
    action: "refine"
    input:
      selected: "${best_result}"
      feedback: "${evaluation_feedback}"
    output:
      refined_result: "${final_output}"
```

## Agent 通信协议

```yaml
name: "agent-communication"
description: "Agent间通信规范"

message_format:
  header:
    from: "${sender_agent_id}"
    to: "${receiver_agent_id}"
    timestamp: "${iso_timestamp}"
    message_type: "${type}"
    correlation_id: "${request_id}"
  
  body:
    content: "${message_content}"
    context: "${shared_context}"
    metadata: "${additional_info}"

communication_patterns:
  request_response:
    description: "请求-响应模式"
    timeout: 30
    retry: 2
  
  publish_subscribe:
    description: "发布-订阅模式"
    topics:
      - "task_updates"
      - "status_changes"
      - "error_alerts"
  
  broadcast:
    description: "广播模式"
    recipients: "all_agents"
    use_cases:
      - "system_announcements"
      - "emergency_shutdown"

conflict_resolution:
  strategy: "priority_based"
  rules:
    - if: "${conflict.type == 'resource_contention'}"
      then: "coordinate_access"
    - if: "${conflict.type == 'opinion_disagreement'}"
      then: "vote_or_escalate"
    - if: "${conflict.type == 'deadlock'}"
      then: "mediator_intervention"
```
