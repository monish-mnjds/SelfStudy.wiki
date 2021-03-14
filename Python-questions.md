1. Write a program to find the length of the string without using inbuilt function (len).

def _len(iterable):
    _count = 0
    for item in iterable:
        _count += 1
    return _count

>>> _len('Hello')
5
>>> _len([1, 2, 3, 4])
4
>>> 
>>> _len({1, 2, 3})
3
>>> _len((1, 2, 3, 4))
4
>>> 