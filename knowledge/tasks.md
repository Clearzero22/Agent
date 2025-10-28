**英文原文：**
```yaml
research_task:
  description: >
    Conduct a thorough research about {topic}
    Make sure you find any interesting and relevant information given
    the current year is {current_year}.
  expected_output: >
    A list with 30 bullet points of the most relevant information about {topic}
  agent: researcher

reporting_task:
  description: >
    Review the context you got and expand each topic into a full section for a report.
    Make sure the report is detailed and contains any and all relevant information.
  expected_output: >
    A fully fledged report with the main topics, each with a full section of information.
    Formatted as markdown without '```'
  agent: reporting_analyst
```

**中文翻译：**
```yaml
research_task:
  description: >
    围绕{topic}开展全面调研
    确保收集当前年份({current_year})所有有价值的相关信息
  expected_output: >
    包含30个要点的{topic}最相关信息列表
  agent: researcher

reporting_task:
  description: >
    审阅获得的研究内容，将每个主题扩展为完整的报告章节
    确保报告内容详尽，涵盖所有相关信息
  expected_output: >
    结构完整的报告，每个主要主题都有完整的信息章节
    使用Markdown格式（不包含'```'代码块标记）
  agent: reporting_analyst
```

**对比分析：**

1. **任务描述 (description)：**
   - 英文："Conduct a thorough research" → 中文："开展全面调研"（更正式）
   - 英文："interesting and relevant information" → 中文："有价值的相关信息"（更实用导向）
   - 英文："expand each topic" → 中文："将每个主题扩展"（动词更具体）

2. **预期输出 (expected_output)：**
   - 英文："30 bullet points" → 中文："30个要点"（保持技术术语一致性）
   - 英文："fully fledged report" → 中文："结构完整的报告"（更准确描述报告特性）
   - 格式说明单独成句，提高可读性

3. **语言风格调整：**
   - 中文版使用更简洁的动词短语
   - 技术术语（Markdown、代码块）保留英文但添加中文说明
   - 句式结构调整为中文习惯的短句组合

4. **专业度保持：**
   - 调研、审阅、章节等术语保持专业语境
   - 在准确传达原意的基础上优化中文表达流畅度

这个翻译在保持技术准确性的同时，使内容更符合中文技术文档的表达习惯。
