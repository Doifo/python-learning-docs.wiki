```py
class Student():
    name = 'Default'
    
    def __init__(self, name, score):
        # print('init: ', self.__name)
        self.__name = name
        self.__score = score
        
    def print_score(self):
        print(f'the score of {self.__name} is {self.__score}')
        
stu = Student('lyk', 100)
stu.print_score()

# __name 双下划线开头为私有变量，表示不能直接访问
# _name 单下划线开头表示声明为私有变量，不希望直接访问

# 一种访问私有变量的方法
print(stu._Student__name)

# 相当于添加成员变量
stu.name = 'Arthur'
print(stu.name)
stu.print_score()

print(dir(stu))
setattr(stu, 'name', 'Dach')
print(stu.name)

print(Student.name)
```