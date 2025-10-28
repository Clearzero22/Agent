```python
from crewai.tools import BaseTool
from typing import Type
from pydantic import BaseModel, Field


class MyCustomToolInput(BaseModel):
    """自定义工具的输入参数模型"""
    argument: str = Field(..., description="参数的具体描述信息")

class MyCustomTool(BaseTool):
    name: str = "我的自定义工具名称"
    description: str = (
        "该工具功能的清晰描述，智能体需要根据这些信息来正确使用它"
    )
    args_schema: Type[BaseModel] = MyCustomToolInput

    def _run(self, argument: str) -> str:
        # 工具的具体实现逻辑写在这里
        return "这是一个工具输出示例，请忽略它并继续执行"
```

**关键翻译点说明：**

1. **类名保留**：
   - `MyCustomToolInput` 和 `MyCustomTool` 保持原名（技术规范要求）
   - 通过中文注释说明类用途

2. **参数描述优化**：
   - "Description of the argument" → "参数的具体描述信息"（增加"具体"更准确）
   - 保留`Field`和类型提示等技术元素

3. **工具描述重构**：
   - 英文描述中的"your agent"转换为"智能体"（AI领域术语）
   - "will need this information" → "需要根据这些信息"（更符合中文表达习惯）

4. **方法实现注释**：
   - 添加中文注释说明`_run`方法的用途
   - 输出提示语改为更正式的技术文档语气

5. **技术一致性**：
   - 保留所有Python语法结构（如类型注解`Type[BaseModel]`）
   - 维持原有代码缩进和格式规范

6. **文化适配**：
   - 示例输出从英文的随意语气改为中文技术文档的标准提示
   - "move along"这种口语化表达转换为"继续执行"的专业表述

这个翻译在保持代码功能完整性的同时，使中文说明更符合技术文档规范，既便于理解又不失专业性。
