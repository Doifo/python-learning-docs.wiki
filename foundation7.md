```py
import functools

# 闭包
def inc():
    x = 0
    def fn():
        nonlocal x
        x = x + 1
        return x
    return fn

f = inc()
print(f())
print(f())

# 装饰器
def log(func):
    # 切换__name__
    @functools.wraps(func)
    def wrapper(*args, **kw):
        print('call %s()' % func.__name__)
        return func(*args, **kw)
    return wrapper

# 等于 now = log(now)
@log
def now():
    print('2023-5-10')

now()
print(now.__name__)

# 带参数装饰器
def log(text):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kw):
            print('%s %s()' % (text, func.__name__))
            return func(*args, **kw)
        return wrapper
    return decorator

@log('execute')
def now():
    print('2023-5-10')
    
now()

# 偏函数
int2 = functools.partial(int, base=2)
print(int2('10001101', base=10))

```