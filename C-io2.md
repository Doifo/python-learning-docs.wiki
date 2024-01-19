```py
from io import StringIO, BytesIO


f = StringIO()
f.write('hello world')
print(f.getvalue())

"""
像文件一样读取
"""
f = StringIO('hello\nhi\nworld')
while True:
    s = f.readline()
    if s == '':
        break
    print(s.strip())

```