# 对话式工作流

处理多轮对话的工作流配置。

## 基础对话流程

```yaml
name: "conversation-basic"
description: "基础多轮对话工作流"

config:
  max_turns: 20
  context_window: 4000
  timeout_seconds: 60

workflow:
  1_init:
    action: "initialize"
    tasks:
      - load_context
      - check_session_state
  
  2_understand:
    action: "nlu"
    tasks:
      - intent_detection
      - entity_extraction
      - sentiment_analysis
    output:
      intent: "${nlu.intent}"
      entities: "${nlu.entities}"
      sentiment: "${nlu.sentiment}"
  
  3_process:
    action: "route"
    conditions:
      - if: "${intent} == 'question'"
        then: "answer_question"
      - if: "${intent} == 'task'"
        then: "execute_task"
      - if: "${intent} == 'chat'"
        then: "casual_chat"
      - else: "fallback"
  
  4_respond:
    action: "generate_response"
    input:
      context: "${context}"
      intent: "${intent}"
      task_result: "${task_result}"
    output:
      response: "${generated_text}"
  
  5_update:
    action: "update_state"
    tasks:
      - save_to_history
      - update_context
```

## 上下文管理工作流

```yaml
name: "context-management"
description: "智能上下文管理"

workflow:
  analyze_context:
    action: "analyze"
    input:
      history: "${conversation_history}"
      current_query: "${user_input}"
    tasks:
      - calculate_relevance_scores
      - identify_key_entities
      - detect_topic_shift
  
  prune_context:
    action: "prune"
    strategy: "relevance_based"
    config:
      keep_recent: 3  # 保留最近3轮
      keep_important: true  # 保留重要信息
      max_tokens: 2000
  
  augment_context:
    action: "augment"
    conditions:
      - if: "${need_external_info}"
        then: "search_knowledge_base"
      - if: "${need_memory}"
        then: "retrieve_long_term_memory"
```

## 对话状态机

```yaml
name: "conversation-statemachine"
description: "基于状态机的对话控制"

states:
  idle:
    transitions:
      - to: "listening"
        trigger: "user_input"
  
  listening:
    action: "process_input"
    transitions:
      - to: "clarifying"
        trigger: "ambiguous"
      - to: "executing"
        trigger: "clear_intent"
      - to: "idle"
        trigger: "timeout"
  
  clarifying:
    action: "ask_clarification"
    transitions:
      - to: "executing"
        trigger: "clarified"
      - to: "idle"
        trigger: "max_attempts"
  
  executing:
    action: "execute_task"
    transitions:
      - to: "responding"
        trigger: "success"
      - to: "error_handling"
        trigger: "failure"
  
  responding:
    action: "generate_response"
    transitions:
      - to: "idle"
        trigger: "complete"
  
  error_handling:
    action: "handle_error"
    transitions:
      - to: "responding"
        trigger: "recovered"
      - to: "idle"
        trigger: "unrecoverable"
```

## 情感感知对话

```yaml
name: "sentiment-aware-conversation"
description: "根据用户情感调整对话策略"

workflow:
  detect_sentiment:
    action: "sentiment_analysis"
    model: "emotion_detector"
    output:
      emotion: "${result.primary_emotion}"
      intensity: "${result.intensity}"
  
  adjust_strategy:
    action: "select_strategy"
    mapping:
      frustration:
        tone: "empathetic"
        style: "direct_and_helpful"
        priority: "quick_resolution"
      confusion:
        tone: "patient"
        style: "step_by_step"
        priority: "clarity"
      satisfaction:
        tone: "friendly"
        style: "proactive"
        priority: "enhancement"
      neutral:
        tone: "professional"
        style: "balanced"
        priority: "efficiency"
  
  generate_response:
    action: "generate"
    input:
      strategy: "${selected_strategy}"
      context: "${conversation_context}"
```
