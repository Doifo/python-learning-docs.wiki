```py
# 定制类
class Student(object):
    def __init__(self, name):
        self.name = name
        self.map = {}

    def __str__(self):
        return 'Student ' + self.name

    __repr__ = __str__

    # 迭代
    def __iter__(self):
        return self

    def __next__(self):
        if self.count is not None:
            self.count += 1
        else:
            self.count = 1
        if self.count > 3:
            raise StopIteration()
        return f'{self.name}{self.count}'

    # 下标访问、赋值、删除
    def __getitem__(self, item):
        return self.map[item]

    def __setitem__(self, key, value):
        self.map[key] = value

    def __getattr__(self, item):
        return None

    def __call__(self, *args, **kwargs):
        print('not a function')


stu = Student('LYK')
stu['hello'] = 'world'
print(stu['hello'])
print(stu.kk)
print(stu.name)

stu()
print(callable(stu))

for s in stu:
    print(s)

```
