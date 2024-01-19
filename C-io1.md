```py
"""
    文件读写
"""
try:
    f = open('./names.txt', 'r')
    print(f.read())
finally:
    f.close()


with open('./names.txt', 'r') as file:
    # print(file.read())
    print(file.read(3))
    print(file.readline())
    print(file.readlines())

"""
    二进制文件读写
"""
# f = open('./pic1.jpg', 'rb')
# print(f.read())

"""
    写文件
"""
with open('./names.txt', 'w') as f:
    f.write('hello world\n')

"""
追加
"""
with open('./names.txt', 'a') as f:
    f.write('hello world\n')

```