# 숫자 자료형

```jsx
print(1) # 1
print(3.14) # 3.14
print(1+2) # 3
```

# 문자열 자료형

```jsx
print('balloon') # balloon
print("butterfly")  # butterfly
print("test "*9) # test test test test test test test test test
```

# boolean 자료형

```jsx
print(5>10) # False
print(5<10) # True
print(True) # True
print(False) # False
print(not True) # False
print(not False) # True
print(not (5>10)) # True
```

# type casting

```jsx
age = 4
print("my age is " + str(age))
```

python의 변수는 저장되는 data에 따라 자동으로 type이 결정된다.

# 변수형

```jsx
animal = "강아지"
name = "연탄이"
age = 4
hobby = "낮잠"
is_adult = age >= 3

str_age = str(age)
print("연탄이는 " +str(age) + "살이며, "  + hobby + "를 아주 좋아해요")

str_num = "5"
num2 = 25
print(int(str_num) + num2) # 30

str_num2 = "5.5"
print(float(str_num2)+ num2) # 30.5

str_num2 = "5.51234123412341234123412312341241234123412341234123412341234123412344"
print(float(str_num2)+ num2) # 30.51234123412341 14자리? 더 긴 자리는 표현 못하나??

str_num2 = "1234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890"
print(int(str_num2)*20) # 긴 정수형은 길어도 표현가능
```



```jsx
print(1+1) # 2
print(3-2) # 1
print(5*2) # 10
print(6/3) # 2

print(2**3) # 2^3 = 8
print(5%3) # 2
print(10%3) # 1
print(5//3) # share 1

print(10>3) # True
print(4 >= 7) # False
print(1 != 3) # True
print(not(1 != 3) # False

print((3>0) and (3<5)) # True
print((3>0) & (3<5)) # True
print((3>0) or (3>5)) # True
print((3>0) | (3>5)) # True
```

# Number Handling
# Basic method

```python
abs(-5) # 5
pow(4,2) # 4^2 = 16
max(5,12) # 12
min(5,12) # 5
round(3.14) # 3
round(4.99) # 5
```

# Math library

```python
from math import *
floor(4.99) # 4
ceil(4.11) # 5
sqrt(16) # 4
```

# Random library

```python
from random import *
print(random()) # 0.0 ~ 1.0 random digit
print(random()*10) # 0.0 ~ 10.0
print(int(random()*10)) # 0 ~ 10
print(int(random() * 10) + 1) # 1 ~ 10

print(int(random() *45) + 1) # 1 ~ 45
print(randrange(1,46)) # 1 ~ 45
print(randint(1,45)) # 1 ~ 45
```

# String
# 문자열 저장

```python
sentense1 = '나는 소년입니다'
sentense2 = "파이썬은 쉬워요"
sentense3 = """
나는 소년이고, 
파이썬은 쉬워요
"""
```

# String 배열 참조

```python
jumin = "990120-1234567"
jumin = [9][9][0][1][2][0][][][][][][][][][][][][][][]
print("성별: " + jumin[7])
print("연 : " + jumin[0:2]) # 0부터 2 직전까지
print("월 : " + Jumin[2:4])
print("일 : " + jimin[4:6])
print("생년월일 : " + jumin[:6]) # 처음부터 6직전까지
print("뒤7자리 : " + jumin[7:]) # 7자리부터 끝까지
print("뒤7자리를 뒤에서부터 : " + jumin[-7:]) # 1234567
```

# 문자열 처리함수

```python
python = "Python is Amazing"
print(python.lower()) # python is amazing
print(python.upper()) # PYTHON IS AMAZING
print(python[0].isupper()) # True
print(len(python)) # 문자열 길이; 17
print(python.replace("Python", "Java") # 찾은 문자열을 다른 문자열로 대체
print(python.index("n")) # 문자열의 위치
index = python.index("n") # 5 
print(python.index("n", index+1) # 두번째 n의 위치
print(python.find("n")) # 5
print(python.find("Java")) # -1 (찾는 문자열이 없다는것을 확인할수 있음)
print(python.index("Java")) # 오류 발생
print(python.count("n")) # count
```

# 문자열 합치기 등

```jsx
print("a" + "b")
print("a", "b")
print("나는 %d살입니다." % 20)
print("나는 %s를 좋아해요." % "파이썬")
print("Apple 은 %c로 시작해요." % "A")
print("나는 %s색과 %s색을 좋아해요." % ("파란", "빨간"))
print("나는 {}살입니다".format(20))
print("나는 {}색과 {}색을 좋아해요".format("파란", "빨간")) # 순서대로
print("나는 {0}색과 {1}색을 좋아해요.".format("파란", "빨간"))
print("나는 {1}색과 {0}색을 좋아해요.".format("파란", "빨간")) # 번호 순서대로 
print("나는 {age}살이며, {color}색을 좋아해요".format(age=20, color="빨간")) # 순서 상관없어짐

age=20
color="빨간"
print(f"나는 {age}살이며, {color}색을 좋아해요.")
```

# 탈출문자

```jsx
print("백문이 불여일견 백견이 불여일타")
print("백문이 불여일견\n백견이 불여일타")
print("저는 "이건수"입니다.") # error
print("저는 '이건수'입니다.")
print('저는 "이건수"입니다.')
print("저는 \"이건수\"입니다.")
print("c:\\users\\path")
# \r : 커서를 맨 앞으로 이동
print("Red Apple\rPine") # PineApple
# \b : 백스페이스 역할
print("Redd\bApple") # RedApple
# \t : 탭 역할
print("Red\tApple") # Red    Apple
```

# list
```jsx
subway = [10, 20, 30]
print(subway) # [10, 20, 30]

subway = ["유재석", "조세호", "박명수"]
print(subway) # ['유재석', '조세호', '박명수']
print(subway.index("조세호")) # 1
subway.append("하하")
subway.insert(1, "정형돈")
print(subway.pop()) # 맨뒤에서부터 제거, 꺼낸 아이템 표시
print(subway.count("유재석")) # 아이템 count

num_list = [5,2,3,4,1]
num_list.sort()
print(num_list) # [1,2,3,4,5]

num_list.reverse()
print(num_list) # [5,4,3,2,1]
head[1,4,3,2,5]
temp 3 

num_list.clear()
print(num_list) # []

# 다양한 자료형 함께 사용 가능
mix_list = ["조세호", 20, True]
num_list = [5,2,4,3,1]
num_list.extend(mix_list)
print(num_list) # [5,2,4,3,1,"조세호",20,True]
```

# dictionary

```python
cabinet = {3:"유재석", 100:"김태호"}
print(cabinet[3])
print(cabinet[100])
print(cabinet[5]) # 5번이 없으므로 error 
print(cabinet.get(5)) # error 없이 None 출력
print(cabinet.get(5, "사용가능")) # 5가 없으면 "사용가능"이 출력됨

print(3 in cabinet) # 3이 있으므로 True 
print(5 in cabinet) # 5가 없으므로 False

cabinet[50] = "조세호" # 50번 키에 "조세호"가 추가됨
cabinet[50] = "김중국" # 50번이 이미 있으므로 "김중국"으로 업데이트됨.

del cabinet[50] # 50번 키 삭제 
print(cabinet.keys()) # 키만 출력
print(cabinet.values()) # 값만 출력
print(cabinet.items()) # 쌍으로 출력
cabinet.clear() # 전체 삭제

```

# tuple
```python
menu = ("돈까스, "치즈까스")
print(menu[0]) #돈까스
print(menu[1]) #치즈까스

menu.add("생선까스") #error 발생, add 안됨!
```
# set

```python
my_set = {1,2,3,3,3}
print(my_set) #{1,2,3} 중복안됨

java = {"유재석", "김태호", "양세형"}
python = set(["유재석", "박명수"])

#교집합
print(java&python)
print(java.intersection(python))

#합집합
print(java | python)
print(java.union(python))

#차집합
print(java - python)
print(java.difference(python))

#추가
python.add("김태호")

#제거
java.remove("김태호")
```

# 자료 구조의 변경
```python
menu = {"커피", "우유", "주스"}
print(menu, type(menu)) #{"커피", "우유", "주스"} <class 'set'>

menu = list(menu)
print(menu, type(menu)) #["커피", "우유", "주스"] <class 'list'>

menu = tuple(menu)
print(menu, type(menu)) #("커피", "우유", "주스") <class 'tuple'>

menu = set(menu)
print(menu, type(menu)) #{"커피", "우유", "주스"} <class 'set'>

```

# 분기
```python
# if 조건:
#		분기명령
# weather = "미세먼지"
weather = input("오늘 날씨?")
if weather == "비" or weather == "눈":
	print("우산")
elif weather == "미세먼지":
	print("마스크")
else:
	print("준비물이 필요 없어요.")
```

# loop
## for loop, range

```python
for waiting_num in [0,1,2,3,4]:
		print("대기번호 : {0}".format(waiting_num))

for waiting_num in range(10):
		print("대기번호 : {0}".format(waiting_num))

for waiting_num in range(1,6): # 1,2,3,4,5
		print("대기번호 : {0}".format(waiting_num))

starbucks = ["아이언맨", "토르", "아엠그루트"]
for customer in starbucks:
		print("{0}, 커피가 준비되었습니다.".format(customer))	
```

## while loop

```python
# while (조건):
customer = "토르"
index = 5
while index >= 1:
		print("{0}, 커피가 준비 되었습니다. {1} 번 남았어요.".format(customer, index))
		index -= 1
		if index == 0:
				print("커피가 폐기처분되었습니다")

customer = "아이언맨"
index = 1
while True: # 무한루트
		print("{0}, 커피가 준비 되었습니다. {1} 번 남았어요.".format(customer, index))
```

## continue, break

```python
absent = [2,5]
no_book = [7]
for student in range(1, 11): 1~10
		if student in absent:
				continue
		elif student in no_book:
				print("no book!")
				break
		print("{0}, 책읽어봐".format(student))

```

# function

# 함수 매개변수, 반환값

```python
def open_account():
		print("새로운 계좌가 개설되었습니다")

def deposit(balance, money):
		print("입금이 완료되었습니다. 잔액은 {0} 원입니다".format(balance + money))
		return balance+money

def withdraw(balance, money):
		if balance >= money: 
				print("출금이 완료되었습니다. 잔액은 {0}입니다.".format(balance-money))
				return balance-money
		else:
				print("출금이 완료되지 않았습니다. 잔액은 {0}원입니다.".format(balance))
				return balance

open_account()

balance = 0
balance = deposit(balance, 1000)
print(balance)

balance = withdraw(balance, 2000)
balance = withdraw (balace, 500)
```

# 기본값

```python
def profile(name, age=17, main_lang="파이썬"):
		print("이름 : {0}\t나이 : {1}\t주 사용 언어: {2}" \
				.format(name, age, main_lang))

profile("유재석") # 이름만 적용되고 나머지는 default값이 그대로 사용된다.
```

# 키워드값 전달

```python
def profile(name, age, main_lang):
		pring(name, age, main_lang)

profile(name="유재석", main_lang="파이썬", age=20)
# 매개변수의 키워드를 이용해 값을 전달하면 함수 매개변수의 순서와 다르더라도 값이 잘 전달됨.
```

# 가변 인자

```python
def profile(name, age, lang1, lang2, lang3, lang4, lang5):
		print("이름 : {0}\t나이 : {1}]\t".format(name, age), end=" ") #end=" " 개행 안되도록
		print(lang1, lang2, lang3, lang4, lang5)

profile("유재석", 20, "Python", "Java", "C", "C++", "C#")
profile("김태호", 25, "Kotlin", "Swift", "", "", "")
# 이런식으로 인자가 바뀌거나 늘거나.. 할경우

def profile(name, age, *language):
		print("이름 : {0}\t나이 : {1}]\t".format(name, age), end=" ") #end=" " 개행 안되도록
		for lang in language:
				print(lang, end =" ")
		print()

profile("유재석", 20, "Python", "Java", "C", "C++", "C#")
profile("김태호", 25, "Kotlin", "Swift")
```

```python
total = f(시작번호, 끝번호)
print(total) # 5050
```

# 전역변수, 지연변수 차이

```python
gun = 10 # 전역변수

def checkpoint(soldiers):
		# gun = 10
		global gun # 전역 공간에 있는 gun 사용
		gun = gun -soldiers # 지역변수 (gun을 먼저 선언해서 초기화지 않으면 Error)
		print("[함수 내] 남은 총 : {0}".form(gun))

print("전체 총 : {0}".format(gun))
checkpoint(2) 
print("남은 총 : {0}".format(gun))
```

# 지역변수 & 전역변수 (local variable, global variable)


# 매개변수, 리턴값을 이용한 전역변수 관리

```python
gun = 10

def checkpoint_ret(gun, soldier):
		gun = gun-soldiers
		print("[함수 내] 남은 총 : {0}".format(gun))
		return gun

gun = checkpoint_ret(gun, 2)
# 전역변수 gun이 checkpoint_ret안의 지역변수로 계산한 값을 리턴받아 저장

```


# Class
# 기본, 멤버변수

```python
cass Unit:
		def __init__(self, name, hp, damage): # 생성자
				self.name = name # 멤버 변수
				self.hp = hp
				self.damage = damage
				print("{0} 유닛이 생성되었습니다.".format(self.name))
				print("체력 {0}, 공격력 {1}".format(self.hp, self.damage))

marine1 = Unit("마린", 40, 5)
marine2 = Unit("마린", 40, 10)
tank = Unit("탱크", 150, 35)
wraith1 = Unit("레이스", 80, 5)
print("유닛이름 : {0}, 공격력 : {1}".format(wraith1.name, wraith1.damage)) # 멤버변수 접근

wraith2 = Unit("빼앗은 레이스", 80, 5)
wraith2.clocking = True # Class안에 선언되지 않은 멤버 변수도 추가 선언가능
												# wraith2에서만 사용 가능

if wraith2.clocking == True:
		print("{0} 는 현재 클로킹 상태입니다.".format(wraith2.name))
```

# 메소드

```python
Class Unit:
		def __init__(self, name, hp, damage): # 생성자
				self.name = name # 멤버 변수
				self.hp = hp
				self.damage = damage
				print("{0} 유닛이 생성되었습니다.".format(self.name))
				print("체력 {0}, 공격력 {1}".format(self.hp, self.damage))

class AttackUnit:
		def __init__(self, name, hp, damage):
				self.name = name
				self.hp = hp
				self.damage = damage

		def attack(self, location):
				print("{0} : {1} 방향으로 적군을 공격 합니다. [공격력 {2}]" \
							.format(self.name, location, self.damage))

		def damaged(self, damage):
				print("{0} : {1} 데미지를 입었습니다.".format(self.name, damage))
				self.hp -= damage
				print("{0} : 현재 체력은 {1} 입니다.".foramt(self.name, self.hp))
				if self.hp <= 0:
						print("{0} : 파괴되었습니다.".format(self.name))

firebat1 = AttackUnit("파이어뱃", 50, 16)
firebat1.attack("5시")
firebat1.damaged(25)
firebat1.damaged(25)

#
파이어뱃 : 5시 방향으로 적군을 공격 합니다. [공격력 16]
파이어뱃 : 25 데미지를 입었습니다.
파이어뱃 : 현재 체력은 25 입니다.
파이어뱃 : 25 데미지를 입었습니다.
파이어뱃 : 현재 체력은 0 입니다.
파이어뱃 : 파괴되었습니다.
#
```




