---
title: "gradio使用总结" 
date: 2023-10-31
tags: ["gradio", "http", "ui"]
---

官网直达：[官网](https://www.gradio.app/)

简单的gradio使用方法直接看官网描述，这里讲一些复杂的使用场景

# 情形一 复杂的界面元素

如果按照interface方式创建的界面，许多控件固死在内部函数中，不是很灵活。因此如果想让界面元素更复杂，请使用blocks方式创建界面，上代码：[官方示例](https://www.gradio.app/guides/blocks-and-event-listeners)
```python
import gradio as gr


def greet(name):
    return "Hello " + name + "!"


with gr.Blocks() as demo:
    name = gr.Textbox(label="Name")
    output = gr.Textbox(label="Output Box")
    greet_btn = gr.Button("Greet")
    greet_btn.click(fn=greet, inputs=name, outputs=output, api_name="greet")

demo.launch()
```

# 情形二 窗口初始化

有时候我们需要知道用户打开了新窗口，或者刷新了界面，用以初始化服务中的一些数据，因此必须要感知窗口的启动，这时候就可以参照下面的代码

```python
import gradio as gr


def load():
    # 初始化函数
    pass

def greet(name):
    return "Hello " + name + "!"


with gr.Blocks() as demo:
    name = gr.Textbox(label="Name")
    output = gr.Textbox(label="Output Box")
    greet_btn = gr.Button("Greet")
    greet_btn.click(fn=greet, inputs=name, outputs=output, api_name="greet")

# 设置初始化函数【注意：此方法存在多进程问题，后面会讲到】
demo.load(load, inputs=[], outputs=[])
demo.launch()
```

# 情形三 对象信息记录

有时候我们希望在每个窗口开启时，能创建一个为这个窗口服务的对象，用来临时存储或者记录当前窗口对象的数据，这时候我们就只有用gr.state这个控件来存储，当然，如果弄一个全局的队列来保存也行得通，不过看起来很奇怪，所以不推荐，下面是一段简单代码说明，来回传递的session就是本轮会话里保存的临时数据，在窗口关闭或者刷新时自动清除。
```python
import gradio as gr


def greet(session, name):
    # Todo：可以在session中设置各种信息
    return session, "Hello " + name + "!",


with gr.Blocks() as demo:
    session = gr.State()
    name = gr.Textbox(label="Name")
    output = gr.Textbox(label="Output Box")
    greet_btn = gr.Button("Greet")
    greet_btn.click(fn=greet, inputs=[session, name], outputs=[session, output], api_name="greet")

demo.launch()
```

# 情形四 多进程启动

如果我们的gradio启动时绑定了多进程应用，比如fastapi，假设fastapi启动了32个并发，那就意味着后台有32个gradio在运行。另外我们首先要明白一个机制，就是每次在gradio界面上的行为操作都会直接调用代码里的执行函数，但不一定每次调用都在同一个进程上，这里理解可能有点困难，简单形容就是我们代码里的每个触发函数都是一个http接口，界面上的行为会直接调用http接口，而这并没有同一个进程的概念，就是一次性调用，给你输入，返回输出仅此而已。回到上面提到的初始化功能，这在单进程上是没问题的，服务每次请求的进程是同一个，所以初始化以后，你调用点击函数，它会正常传入初始化后的会话内容，但是如果是多进程的，就不一定会落在调用的初始化的那个进程上，因此可能偶尔是对的，偶尔是错的，mark！
