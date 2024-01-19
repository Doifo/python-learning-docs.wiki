```py
# list列表
names = ['Arthur', 'John', 'Sean']
print('names: ', names)
print('len of names: ', len(names))
print('the index 0 of names: ', names[0])
print('the index -1 of names: ', names[-1])

# 列表越界会报错

# 列表添加元素
names.append('Hosea')
names.insert(1, 'Dutch')
print('names: ', names)

# 列表删除元素
names.pop()
names.pop(1)
print('names: ', names)

# 列表元素替换
names[2] = 'Hosea'
print('names: ', names)

# 列表元素可以不同类型

# tuple：元组，初始化后不能修改
classmates = ('Arthur', 'John', 'Sean')
classmates = ('Arthur', 'John')
print("classmates", classmates)
print('classmates: ', classmates[0])


# dict：字典（map）
height = {
    'Arthur': 198,
    'John': 199,
    'Sean': 200
}
print(height)
print('height of Arthur: ', height['Arthur'])

# dict直接放，key不存在会报错，in可以判断key是否存在
height['Dutch'] = 197
print(height)

print('mike is in height map? ', 'mike' in height)

# dict可以用get获取，key不存在返回None
print(height.get('Arthur'))
print(height.get('mike'))
print(height.get('mike', 0))

# dict删除元素：pop(key)
print(height.pop('Dutch'))
print(height)

# set: 集合
s = set([3, 1,2,3,3])
print(s)
s.add(4)
s.remove(3)
print(s)

# 交集：&  并集：|
s1 = set([1, 2, 3])
s2 = set([2, 3, 4])
print('s1 & s2: ', s1 & s2)
print('s1 | s2: ', s1 | s2)

```