```py
from collections.abc import Iterable
import os

# 列表截取
L = list(range(0,10))
print(L[0:3])

# 每两个取一个
print(L[::2])

# 复制
print(L[:])

# 字符串和tuple同理

# for循环迭代
d = {'a': 1, 'b': 2, 'c': 3}

for key in d:
    print(key)

for value in d.values():
    print(value)

for key, value in d.items():
    print(f'{key} = {value}')

print(isinstance(d, Iterable))

# for循环带下标
for index, value in enumerate(L):
    print(f'{index} = {value}')

# 快速创建列表
print([m + n for m in 'ABC' for n in 'XYZ'])
print([x * x for x in range(1, 11) if x % 2 == 0])

# 列出文件
print([d for d in os.listdir('.')])

# 生成器
dirs = (d for d in os.listdir('.'))

# 循环结束后再next会报错 StopIteration
print(next(dirs))

for dir in dirs:
    print(dir)


# 生成器函数，yield
def fib(max):
    n, a, b = 0, 0, 1
    while n < max:
        yield b
        a, b = b, a + b
        n = n + 1

a = fib(10)

print(next(a))

# 杨辉三角
def triangles():
    yield [1]
    yield [1, 1]
    arr = [1, 1]
    while True:
        copy = arr[:]
        arr.insert(1, 1)
        for index, value in enumerate(arr):
            if (index == 0 or index == len(arr) -1):
                continue
            arr[index] = copy[index] + copy[index - 1]
        yield arr[:]
        
        
n = 0
results = []
for t in triangles():
    results.append(t)
    n = n + 1
    if n == 10:
        break

for t in results:
    print(t)

if results == [
    [1],
    [1, 1],
    [1, 2, 1],
    [1, 3, 3, 1],
    [1, 4, 6, 4, 1],
    [1, 5, 10, 10, 5, 1],
    [1, 6, 15, 20, 15, 6, 1],
    [1, 7, 21, 35, 35, 21, 7, 1],
    [1, 8, 28, 56, 70, 56, 28, 8, 1],
    [1, 9, 36, 84, 126, 126, 84, 36, 9, 1]
]:
    print('测试通过!')
else:
    print('测试失败!')
    
```