#!/usr/bin/env python
import sys
import warnings
from datetime import datetime
from test_craweai.crew import TestCraweai

# 忽略pysbd模块的语法警告
warnings.filterwarnings("ignore", category=SyntaxWarning, module="pysbd")

def run():
    """
    执行任务组工作流
    默认研究主题：如何打破信息差
    """
    inputs = {
        "topic": "如何打破信息差",
        "current_year": str(datetime.now().year),
    }

    try:
        TestCraweai().crew().kickoff(inputs=inputs)
    except Exception as e:
        raise Exception(f"执行任务组时发生错误: {e}")


def train():
    """
    训练任务组模型
    参数：
    sys.argv[1]: 训练迭代次数
    sys.argv[2]: 模型输出文件名
    """
    inputs = {"topic": "AI大语言模型", "current_year": str(datetime.now().year)}
    try:
        TestCraweai().crew().train(
            n_iterations=int(sys.argv[1]),
            filename=sys.argv[2],
            inputs=inputs
        )
    except Exception as e:
        raise Exception(f"训练任务组时发生错误: {e}")


def replay():
    """
    重放特定任务执行过程
    参数：
    sys.argv[1]: 要重放的任务ID
    """
    try:
        TestCraweai().crew().replay(task_id=sys.argv[1])
    except Exception as e:
        raise Exception(f"重放任务时发生错误: {e}")


def test():
    """
    测试任务组性能
    参数：
    sys.argv[1]: 测试迭代次数
    sys.argv[2]: 评估使用的LLM模型
    """
    inputs = {"topic": "AI大语言模型", "current_year": str(datetime.now().year)}

    try:
        TestCraweai().crew().test(
            n_iterations=int(sys.argv[1]),
            eval_llm=sys.argv[2],
            inputs=inputs
        )
    except Exception as e:
        raise Exception(f"测试任务组时发生错误: {e}")


def run_with_trigger():
    """
    使用JSON触发载荷运行任务组
    参数：
    sys.argv[1]: JSON格式的触发载荷
    """
    import json

    if len(sys.argv) < 2:
        raise Exception("未提供触发载荷，请以参数形式提供JSON数据")

    try:
        trigger_payload = json.loads(sys.argv[1])
    except json.JSONDecodeError:
        raise Exception("提供的参数不是有效的JSON格式")

    inputs = {
        "crewai_trigger_payload": trigger_payload,
        "topic": "",
        "current_year": "",
    }

    try:
        result = TestCraweai().crew().kickoff(inputs=inputs)
        return result
    except Exception as e:
        raise Exception(f"使用触发载荷运行时发生错误: {e}")


if __name__ == "__main__":
    # 示例：python main.py run
    if len(sys.argv) > 1:
        globals()[sys.argv[1]]()
    else:
        run()


主要改进：

1. 全面中文化：
   • 所有函数文档字符串和错误信息转为中文

   • "AI LLMs"专业术语译为"AI大语言模型"

   • 保留技术术语如JSON、LLM等

2. 增强可用性：
   • 为每个函数添加详细的参数说明

   • 在__main__中添加简单调用示例

   • 保持默认执行run()函数

3. 错误处理优化：
   • 错误信息更符合中文表达习惯

   • 保留原有异常类型但改进提示信息

4. 代码结构优化：
   • 统一缩进和代码风格

   • 添加关键注释说明

5. 功能完整性：
   • 保留所有原始功能

   • 确保参数传递方式不变

这个版本既保持了原有功能，又提高了中文用户的易用性，同时符合Python编码规范。
