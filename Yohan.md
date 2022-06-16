#### 없는숫자더하기

##### 출처: (https://programmers.co.kr/learn/courses/30/lessons/86051)
##### 난이도 : Level 1
##### 유형 : 기본
##### 풀이 방법
```python
def solution(numbers):
    answer = 0
    index = 0
    numbers.sort()
    tempList = [0 for i in range(10)]
    for i in numbers :
        tempList[i] = 1
    for i in tempList:
        if i == 0 :
            answer += index
        index += 1
    return answer
```
##### 다른 사람의 풀이 방법:
```python
def solution(numbers):
    return 45 - sum(numbers)
```

ㅋ


