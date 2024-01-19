```py
import types

# 继承
class Animal(object):
    __slots__ = ('ages')  # 限制可绑定的属性名称
    
    def run(self):
        print('animal is running.')

class Dog(Animal):
    
    def run(self):
        print('Dog is running.')

dog = Dog()
dog.run() 

print(isinstance(dog, Animal))

print(type(abs) == types.BuiltinFunctionType)

def set_age(self, age):
    self.age = age

# 直接给实例绑定方法
dog.set_age = types.MethodType(set_age, dog)
dog.set_age(25)

print(dog.age)

# 给类绑定方法
Dog.set_age = set_age

class Student(object):

    @property
    def score(self):
        return self.__score
    
    @score.setter
    def score(self, value):
        print('the score: ', value)
        self.__score = value
        
        
s = Student()
s.score = 100


```