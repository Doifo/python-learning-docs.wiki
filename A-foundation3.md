```py
# 条件判断
# 输入结果为str，输入数字需要转换成整数再与整数比较：int()
s = input('birth: ')
birth = int(s)
if birth < 2000:
    print('00前')
else:
    print('00后')

# 循环
names = ['Arthur', 'John', 'Sean']
for name in names:
    print('name of names: ', name)


# 生成序列, range(5)表示0-5
print(list(range(1, 100)))

# while循环
sum = 0
n = 99
while n > 0:
    sum = sum + n
    n = n - 2
print(sum)

# continue跳过 break跳出

```