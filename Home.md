Ubuntu15.10下使用FeelUOwn
-------
安装后我点击图标，并无反应。来到程序目录下
终端里输入：
`python main.py 
`

`Traceback (most recent call last):
  File "main.py", line 7, in <module>
    import asyncio
ImportError: No module named asyncio
`

后输入 `python3.4 main.py` 

`Traceback (most recent call last):
  File "main.py", line 19, in <module>
    from quamash import QEventLoop
ImportError: No module named 'quamash'
`

最后输入 `python3.5 main.py`

终于打开。

> Ubuntu15.10里自带3个python版本，分别是python2.7 3.4 3.5。 可能是因为 `quamash` 库安装到了python3.5中

