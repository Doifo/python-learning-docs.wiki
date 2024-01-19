```py
import logging

logging.basicConfig(level=logging.INFO)

# 错误处理
# 异常会向上抛出，直到被捕获
try:
    res = 10 / 0
except ZeroDivisionError as e:
    # logging.info('???')
    print('except:', e)
else:
    print('no error')
finally:
    print('finally')


# 抛出错误
def foo(s, x=1):
    n = int(s)
    if n == 0:
        raise ValueError('invalid value: %s' % s)
    return 10 / n


def bar():
    try:
        foo('0')
    except ValueError as e:
        print('ValueError!')
        # 不带参数则抛出当前错误
        raise


bar()

```