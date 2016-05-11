1.str(immutable: 변경되지 않는 문자열)  
print('hello world!')  
print("hello world!")  
print('''hello  
         world''')  
' '," " 은 둘다 문자열 사용 가능 단 '로 시작 하면 '로 끝내고, "로  시작 하면 "로 끝내야 한다.   
' '안에 " "를 쓸수 있고 " " 안에 ' '를 쓸수 있다.    
''' ''',""" """ 은 docstring 으로 프로그램 안에서 여러열을 표현 할 수 있으며, 프로그램 설명에 쓰인다.  
주석과 비슷한 성격이다.   

str_val = str('hello world!')  
print(str_val)  
type(str_val)  
 
str_val_1 = 'hello world!'  
if str_val == str_val_1:  
...print('same')  

if str_val is str_val_1:  
...print('same')  

== 두 변수가 참조 하는 객체의 값이 같냐(값이 같냐)  
is 두 변수가 같은 객체를 바로 보느냐(주소가 같냐)  
help(str)  

2.bytearray(mutable: 변경 가능한 바이트 배열)  
ba_val = bytearray(b'hello world')  
print(ba_val)  
type(ba_val) 
help(ba_val)   
ba_val_1 = bytearray([119,105,107,105])  

3.bytes(immutable : 변경되지 않는 바이트 배열)  
b_val = b'hello world'  
b_val_1 = bytes([119,105,107,105])  

4.list(mutable: 변경 가능한 리스트, 혼합 데이터 가능)  
l_val =[]  
l_val = list()  
l_val = ['hello','world','!']  
l_val_1 = [4.0,'string',True]  
l_val_2 = [x for x in range(0,4,1)]  

5.tuple(immutable : 변경되지 않는 리스트, 혼합 데이터 가능)  
t_val = ()  
t_val = tuple()  
t_val = ('hello','world','!')  
t_val_1 = (4.0,'string',True)  

6.set(mutable : 변경 가능한 집합, 순서가 정해지지 않은 집합. 중복 허용 안 함)  
s_val={4.0, 'string', True}  

7.frozenset(immutable: 변경되지 않는 집합, 순서가 정해지지 않은 집합. 중복 허용 안 함)  
s_val=frozenset([4.0, 'string', True])  

8.dict(mutable : 변경 가능한 키/값 쌍)  
d_val = {}  
d_val = dict()  
d_val = {'key1': 1.0, 3: False}  
d_val['key1']  
d_val.get(3)  

9.int(immutable: 변경되지 않는 정수, 크기는 무제한)  
i_val = 42  

10.float(immutable: 변경되지 않는 부동소수점 수)  
f_val=3.14

참고: 가. python 3 에서 반올림이 우리가 알고 있는 것과 다름  
half to even : 끝 자리 수가 5일때 적용  
반올림 될때 짝수면 올림하고, 홀수면 버림한다.  
1.5 반올림 2, 2.5 반올림 2  
나.float 연산 할때 오류 발생(이건 컴퓨터 자체의 문제:모든 언어가 가지고 있는 문제)  
이런 문제를 해결하기 위해서 Decimal 모듈을 사용,Decimal 모듈 사용하면 반올림도 설정 가능  
단,Decimal 모듈 사용 시 성능 저하 발생  

11.complex(immutable: 변경되지 않는 복소수)  
c_val = 3+_2.7j

12.bool(immutable: 변경되지 않는 진리값)  
b_val = True  
b_val_1 = False       