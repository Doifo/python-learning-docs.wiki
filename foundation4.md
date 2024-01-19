```py
from my_abs import my_abs
import math

# 函数
print(abs(-10))

# 数据类型转换函数
int('123')
int(12.34)
float('12.34')
str(1.23)
str(100)
bool(1)
bool('')

print(my_abs(-99))

# pass：什么都不做


def nop():
    print('hello')
    pass

# 函数返回多个值(tuple)，参数设置默认值


def move(x, y, step, angle=0):
    nx = x + step * math.cos(angle)
    ny = y - step * math.sin(angle)
    return nx, ny


print(move(100, 100, 60, math.pi / 6))

x, y = move(100, 100, 60, math.pi / 6)
print(x, y)

# 函数的默认参数


def enroll(name, gender, age=6, city='Beijing'):
    print('name:', name)
    print('gender:', gender)
    print('age:', age)
    print('city:', city)


enroll('LYK', 'Female', 7)
enroll('LYK', 'Male', city='Shanxi')

# 数量可变的参数，numbers为一个tuple


def calc(*numbers):
    for n in numbers:
        print(n)


calc(1, 2, 3)
nums = [1, 2, 3]
calc(*nums)


# **kw表示接收dict
def person(name, age, **kw):
    print('name:', name, 'age:', age, 'other:', kw)

extra = {'city': 'Beijing', 'job': 'Engineer'}
person('LYK', 20, **extra)

# *:限制关键子名字
def person(name, age, *, city, job):
    print(name, age, city, job)
    
person('Jack', 24, city='Beijing', job='Engineer')

def person(name, age, *args, city, job):
    print(name, age, args, city, job)

person('Jack', 20, city=1, job=2)
```