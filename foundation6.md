```py
from functools import reduce

# map/reduce
# map 传入一个函数和可迭代对象，将每个元素作用于函数中，并用返回值生成一个新可迭代对象
def f(x):
    return x * x

print(list(map(f, (1, 2, 3))))

def fn(x, y):
    return int(x) * 10 + int(y)

print(reduce(fn, '12345'))

# lambda函数
print(reduce(lambda x, y: int(x) * 10 + int(y), '12345'))

# filter
print(list(filter(lambda x: x and x.strip(), ['A', '', 'B', None, 'C', '  '])))

# sorted
print(sorted(['bob', 'about', 'Zoo', 'Credit']))
print(sorted(['bob', 'about', 'Zoo', 'Credit'], key=str.lower, reverse=True))
```