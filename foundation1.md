```py
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
# 第一行注释是为了告诉Linux/OS X系统，这是一个Python可执行程序，Windows系统会忽略这个注释；
# 第二行注释是为了告诉Python解释器，按照UTF-8编码读取源代码，否则，你在源代码中写的中文输出可能会有乱码

# 输出
print('hello world')
print('It is my first python project.')

# 输入
name = input('please input your name (default: master) : ')
if not name:
    name = 'master'
print('hello: ', name)

# 缩进最好默认4格

# 转义
print('I\'m OK')

# 一些数据类型
bool
int
float
str
object
list
dict
tuple
set

# 布尔：True/False
# 布尔运算：and/or/not
# 空值：None

print()
# 除法
print('10 / 3 = ', 10 / 3 )
print('9 / 3 = ', 9 / 3 )
print('10 // 3 = ', 10 // 3)
print('10 % 3 = ', 10 % 3) 


# 字符 -- 整数
print('order of A: ', ord('A'))
print('order of 好: ', ord('好'))

print('char of 66: ', chr(66))

# bytes类型
x = b'ABC'
print(x)

# 字符串通过encode() 编码为bytes, 反向使用 decode()
print('ABC'.encode('ascii'))
print('ABC'.encode('utf-8'))
print('你好'.encode('utf-8'))

print(b'\xe4\xb8\xad\xe6\x96\x87'.decode('utf-8'))
print(b'\xe4\xb8\xad\xff'.decode('utf-8', errors='ignore'))

print('length of str: ', len('str'))


# 格式化方法
# %d 整数
# %f 浮点数
# %s 字符串
# %x 十六进制整数
print('format method, %s %d %%' %('give me', 5))
print('Hello, {0}, 成绩提升了 {1:.1f}%'.format('小明', 17.125))

r = 2.5
s = 3.14 * r ** 2
print(f'The area of a circle with radius {r} is {s:.2f}')
```