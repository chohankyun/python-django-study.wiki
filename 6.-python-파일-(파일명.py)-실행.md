#1. 파일 실행
##module1.py   
def sum(a, b):   
&nbsp;&nbsp;&nbsp;&nbsp;return a+b  

def minus(a, b):  
&nbsp;&nbsp;&nbsp;&nbsp;return a-b  

print(sum(1,2))  
print(minus(3,1))  

#2. 파일 import  
##module2.py   
import module1  
print('module2 : '+ str(module1.sum(1,2)))    
print('module2 : '+str(module1.minus(3,1)))   

결과 : module1 내용 출력 후 module2 출력  

#3. if \__name__ == "\__main__": 의미  
이 문장을 이해하기 위해서는 파이썬의 namespace 라는 개념을 이해해야 한다. namespace 를 얘기하기 이전에 파이썬에서 name(변수명)이 의미하는 것을 생각해보자.  

아래와 같이 파이썬에서는 name 에 값을 줄 수 있다. 그리고 값 뿐 아니라 function 과 같은 형태도 name 을 줄 수 있다. 또한 동일한 name을 재사용할 수 있다.   

i = 12  
s = "Hello World"  
l = [1, 2, 3]  

def foo():  
print("This is a function")  
f = foo  

var = 12  
var = "Hello World"  
var = [1, 2, 3]  

파이썬에서 names는 파이썬 객체 시스템과 함께 간다고 생각하면 된다. 즉 integer, string, list 및 function 도 모두 파이썬에서는 객체형태로 표현되고, name은 그 객체에 접근하기 위해 사용한다.  
(자바의 객체 참조 변수)  

namespace 와 module
namespace 는 names 를 담을 수 있는 공간이라고 생각하면 된다. 파이썬에서 namespace 를 이해하기 위해서 파이썬 모듈에 대한 약간의 이해가 필요하다. 파이썬에서 module 은 파이썬 코드를 담고 있는 파일이다. 해당 파일에는 파이썬 클래스, 함수 또는 단순하게 names 의 리스트가 들어있을 수 있다.

각 모듈은 자신만의 유일한 namespace 를 갖는다.(모듈의 namespace 이름은 보통 모듈의 파일이름과 같다.) 그래서 동일한 모듈내에서 동일한 이름을 가지는 클래스나 함수를 정의할 수 없다. 또한 모듈은 각각 완벽하게 독립적(isolated)이기 때문에(namespace 가 다르기 때문에), 두 모듈은 동일한 이름을 가질 수 있다.  
module == 파일  
namespace == 파일명  

import 와 namespace  
import 명령을 가지고 namespace 에 대해서 조금 더 알아보도록 하자. module 을 import 하는 방법은 여러가지가 있다. 방법에 따라 namespace 가 달라 질 수가 있다.  

-import <module_name>  
모듈을 import 하는 가장 간단한 방법이고, 일반적으로 추천되는 방법이다. 이렇게 import 를 하게 되면 module 의 name 을 prefix 로 사용함으로써 모듈의 namespace 에 접근할 수 있다.  

아래 예제에서 sys 는 모듈 이름이고, path 는 sys 모듈의 namespace 에 담겨있는 name 이다. 따라서 path 에 접근을 하기 위해서는 모듈 이름인 sys 를 prefix 로 붙여서 sys 모듈의 namespace 에 접근한 후에 사용해야 한다.  

import sys  
sys.path  

-from <module_name> import <name,>
모듈의 namespace 에서 import 에서 지정된 name 들을 직접 가져오도록 한다. 이렇게 하게 되면 import 이후에 지정한 name 들은 module 의 name을 prefix 로 지정하지 않고도 접근이 가능하다. 하지만, 이 경우에 module 에서 import 된 이름과 main script 에서 지정된 이름이 동일한 경우, 나중에 정의되는 이름으로 대체되어서 이전 것에 접근이 불가능하게 된다.
단지 몇개의 name 만 필요하다고 명확하게 알고 있는 경우에 사용하는 것이 유용하다.  

from sys import path  
path  

-from <module_name> import *
2 와 동일하지만, module 에 있는 모든 name 을 직접 현재 namespace 로 가져오게 된다. 이렇게 되면 namespace 가 섞이게 되어서 일반적으로 사용을 권장하지 않는다. 차라리 첫번째 타입(1번)의 import 를 사용하는 것이 좋다.  

\__main__ namespace  
import 의 경우에 namespace 가 처리되는 것을 알아보았는데, import 가 아니고 파이썬 인터프리터가 최초로 파일을 읽어서 실행하는 경우를 살펴보자. 파이썬 인터프리터는 소스파일을 읽고, 그 안의 모든 코드를 실행하게 되는데, 코드를 실행하기 전에 특정한 변수값을 정의한다. 그중 하나가 \__name__ 이라는 변수를 \__main__ 으로 세팅을 한다.  

즉 python script.py 와 같이 직접 쉘에서 실행하는 경우에는 파이썬 인터프리터가 해당 script.py 모듈을 script 라는 namespace 가 아닌\__main__ 이라는 namespace 로 간주하여 다루게 된다.  

따라서 처음에 궁금했던 아래 문장은 '만일 이 파일이 인터프리터에 의해서 실행되는 경우라면' 이라는 의미를 갖는다.  

if \__name__ == "\__main__":  

즉 본인이 구현한 코드가 다른 파이썬 코드에 의해서 모듈로 import 될 경우도 있을 수 있고, 파이썬 인터프리터에 의해서 직접 실행될 경우도 있을 수 있는데, 위 코드는 인터프리터에 의해서 직접 실행될 경우에만 실행하도록 하고 싶은 코드 블럭이 있는 경우에 사용한다.  

참고 : http://pinocc.tistory.com/175   

#3. if \__name__ == "\__main__": 에 의한 파일 실행
##module1.py 수정   
def sum(a, b):   
&nbsp;&nbsp;&nbsp;&nbsp;return a+b  

def minus(a, b):  
&nbsp;&nbsp;&nbsp;&nbsp;return a-b  

if \__name__ == "\__main__":   
&nbsp;&nbsp;&nbsp;&nbsp;print(sum(1,2))  
&nbsp;&nbsp;&nbsp;&nbsp;print(minus(3,1))  

##module3.py   
import module1 

if \__name__ == "\__main__":  
&nbsp;&nbsp;&nbsp;&nbsp;print('module3 : '+ str(module1.sum(1,2)))    
&nbsp;&nbsp;&nbsp;&nbsp;print('module3 : '+str(module1.minus(3,1)))   

##module4.py   
if \__name__ == '\__main__':  
&nbsp;&nbsp;&nbsp;&nbsp;print('This program is being run by itself')  
else:  
&nbsp;&nbsp;&nbsp;&nbsp;print('I am being imported from another module')    

python module4.py enter  
python enter  
import  module4.py enter 



