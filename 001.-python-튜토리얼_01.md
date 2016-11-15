[파이썬 튜토리얼](https://docs.python.org/3.5/tutorial/)  

파이썬은 배우기 쉽고, 상위 레벨 자료 구조, 객체지향 프로그래밍,   
우아한 문법, 인터프리터에 의한 동적 타입, 플랫폼 독립적 언어  

파이썬 인터프러터 와 확장 라이브러리는 오픈소스 이고,  
많은 무료 서드파티 모듈, 프로그램, 툴, 문서 등 제공  

파이썬 인터프리터는 C 또는 C++ 로 구현된 함수, 자료 구조를 사용해서 쉽게 확장 가능  
파이썬은 어플리케션을 확장하는데 좋은 언어  

파이썬 튜코리얼은 비공식적인 파이썬 언어와 시스템의 기본 개념과 특성 소개,  
파이썬 인터프리터를 자체 샘플을 통해서 손쉽게 사용 할 수 있도록 하며,   
오프라인으로도 읽을 수 있다.  

파이썬 표준 라이브러리, 파이썬 언어 참조,  
C 또는 C++ 를 사용한 파이썬 확장 및 임베디드 파이썬 인터프리터 작성,  
파이썬/C API(ex: JNI) 참조 메뉴얼 등을 제공  

파이썬 튜토리얼은 파이썬으 모든 기능을 포함 하지는 않음,  
심지어 일반적으로 자주 사용되는 기능도 모두 포함 하지 않음,   
대신에 가장 주요한 기능을 설명, 그리고 언어의 맛과 스타일에 대한 좋은 생각을 제공,  
파이썬 튜토리얼을 읽고 나면 당신은 파이썬 모듈과 프로그램을 읽고, 쓸수 있으며,   
다양한 파이썬 라이브러리를 배울 수 있는 준비가 된다.  

##1.배움 욕구 자극   
파이썬은 반복작업의 자동화 와 다른 언어(C/C++/Java)를 테스트 하거나 간단하게   
확장 할때 당신에게 도움을 준다.  

파이썬은 사용이 간단한 언어이며 쉡 스크립트(unix) 또는 배치(windows) 가 제공하는    
것보다 더 구조적으로 제공한다.   

파이썬은 고수준언어(very-high-level-language) 이며,  
유연한 자료구조 list, dictionaries, etc. 제공하다.  

파이썬은 자신이 만든 모듈을 다른 파이썬 프로그램에 재사용 할 수 있으며,  
다양한 표준 모듈을 제공한다.  

파이써은 인터프리터 언어라 컴파일 없이 프로그램을 바로  실행 할 수 있이며,   
인터프리터는 개발자와 대화형식(interactively)으로 사용 할 수 있다.  

파이썬은 다른 언어에 비해 작은 양의 코드로 프로그램 코드를 작성 할 수 있다.  
* 고수준의 데이터 타입  
* 중괄호 또는 소괄호가 아닌 들여쓰기(indentation)를 통한 프로그램 코딩
* 동적 프로그램 언어(변수 또는 전달인자 타입을 선언하지 않음)

####파이썬은 확장성  
성능의 극대화를 위해서 C 언어로 프로그램을 작성해서   
새로운 내장 함수 또는 인터프리터 모듈로 추가 할 수 있다.  
또한 바이너리로 존재하는 라이브러리도 링크를 통해서 사용 할 수 있다.  

파이썬 언어 이름은 BBC 쇼 “Monty Python’s Flying Circus” 에서 참조,  
뱀이랑은 관련 없다.  

언어를 가장 잘 배우는 방법은 사용해 보는것이다.  

##2.파이썬 인터프리터 사용  
###2.1.인퍼트리터 호출  
리룩스와 OS X 에는 파이썬 인터프리터가 미리 설치 되어 있다.  
터미널에서 python 이라고 치면 파이썬 대화형 모드가 실행된다.  
윈도우에서는 python 을 다운받은 다음 설치한다.  
그리고 cmd 창에서 python 을 치면 파이썬 대화형 모드가 실행된다.   

파이썬 대화형 모드를 끝내려면 exit() 또는 quit() 함수를 실행 하거나,  
control+d (리눅스), control+z(windows) 키를 사용한다.  

윈도우 시작창에서 파이썬 IDLE 를 클릭하면   
파이썬 IDLE(integrated development environment)  모드로 들어간다.    
IDLE 모드에서는 라인단위 편집, 대화형, 히스토리, 코드 자동완성을 지원한다.  

리눅스 터미널 또는 윈도우 cmd 에서 python file name(ex: find_file.py) 를   
실행하면 리눅스의 shell 또는 윈도우의 bat 처럼 실행된다.   

###2.1.1 아규먼트 전달  
리눅스 터미널 또는 윈도우 cmd 에서 python find_file.py arg1 arg2  
sys.argv 리스트를 통해서 접근 가능 하다.  

    import sys
    
    file_name = sys.argv[0]
    value1 = sys.argv[1]
    value2 = sys.argv[2]

python -h 를 사용하면 여러가지 옵션을 볼 수 있다.  

python 은 import sys 로 아규먼트에 접근 할 수 있다.  

python file_name  
sys.argv[0] 은 file_name  

python  
sys.argv[0] 은 공백  

python -c  
sys.argv[0] 은 -c  

###2.1.2.대화형 모드(interactive mode)  
tty 를 사용해서 명령을 입력하고 내용을 읽을때 사용되는 인터프리터를 대화형 모드라고 한다.  
대화형 모드는">>>" 를 프롬프트로 사용한다.  

    $ python3.5
    Python 3.5 (default, Sep 16 2015, 09:25:04)
    [GCC 4.8.2] on linux
    Type "help", "copyright", "credits" or "license" for more information.
    >>>

그리고 "..." 은 코딩이 계속 이어진다는 것을 의미한다.  
"..." 다음에 코드가 아니라 enter 가 오면 코딩이 끝났다는 것을 의미한다.  

    >>> the_world_is_flat = True
    >>> if the_world_is_flat:
    ...     print("Be careful not to fall off!")
    ...
    Be careful not to fall off!

###2.2 인터프리터 환경  
###2.2.1 소스코드 인코딩  
기본적으로 파이썬 소스는 UTF-8 인코딩을 사용한다.  
만약 소스코드 안에 인코딩을 명시하고 싶으면, 
소스코드 최상위에 다음과 같이 명시한다.  
형식)      

    # -*- coding: encoding -*-

예제)  

    # -*- coding: cp-1252 -*-
    
    # -*- coding: utf-8 -*- 
  
##3.비공식 파이썬 소개  
다음의 예제에서 입력, 출력은 프롬프트(">>>")가 있느냐 없느냐로 구별 할 수 있다.  
프롬프트 이 후에 입력하고 출력에는 프롬프트가 표시 되지 않는다.   
프롬프트에서 공백 라인을 입력하면 다중 라인 명령이 끝났다는걸 의미한다.  

많은 예제에서 대화형 프롬프트와 주석을 포함한다.  
파이썬에서 주석은 "#" 로 시작되며 라인의 끝이 주석의 끝이 된다.  
주석은 라인은 맨 앞에 위치하거나 공백 뒤에 위치하며 문자열 중간에는 위치 하지 않는다.  
문자열 중간에 위치한 "#" 는 그냥 문자로 처리 된다.    
주석은 코드를 명확히 하기 위해서지 파이썬 인터프리터를 위한것이 아닙니다.  
인터프르터는 주석을 코드에서 생각 합니다.   

    # this is the first comment
    spam = 1  # and this is the second comment
              # ... and now a third!
    text = "# This is not a comment because it's inside quotes."

###3.1.파이썬을 계산기로 사용  
파이썬의 간단한 명령어를 사용하자.   
인터프르터를 시작하고 프롬프트 ">>>" 를 기다린다.   

####3.1.1.숫자형 자료(Numbers)   
인터프리터는 단순한 계산기처럼 동작 한다. 인터프리터에 계산식을 입력하면 입력한 것에 대한 값을 출력 한다.  
계산식은 다른 모든 언어에서 사용하듯이 +, -, *, / 을 사용한다.  

    >>> 2 + 2
    4
    >>> 50 - 5*6
    20
    >>> (50 - 5*6) / 4
    5.0
    >>> 8 / 5  # division always returns a floating point number
    1.6

정수형 숫자(ex:2, 4, 20) 은 int 타입이고 소수형 숫자(ex:5.0, 1.6) 은 float 타입이다.  
앞으로 더 다양한 숫자형 타입을 볼 수 있다.  

나누기(/)는 언제나 float 타입을 리턴한다. 정수 리턴 나누기(floor division)은 
가장 가까운 작은 수의 정수를 리턴하고 표현식은(//)을 사용한다.    
(예: 11//4 = 2.75 => 2 리턴, (-11)//4 = -2.75 => -3 리턴)  
나누기의 나머지를 리턴하기 위해서는 나머지(%)을 사용한다.  

    >>> 17 / 3  # classic division returns a float
    5.666666666666667  
    >>>
    >>> 17 // 3  # floor division discards the fractional part
    5
    >>> 17 % 3  # the % operator returns the remainder of the division
    2
    >>> 5 * 3 + 2  # result * divisor + remainder
    17

거듭제곱 연산은 "**" 으로 처리된다.  

    >>> 5 ** 2  # 5 squared
    25
    >>> 2 ** 7  # 2 to the power of 7
    128

"=" 은 대입 연산자로 사용 된다.  

    >>> width = 20
    >>> height = 5 * 9
    >>> width * height
    900

할당되지 않은  변수는 에러를 발생 시킨다.  

    >>> n  # try to access an undefined variable
    Traceback (most recent call last):
      File "<stdin>", line 1, in <module>
    NameError: name 'n' is not defined

부동소수점 연산을 지원하고, 정수 타입과 부동소수점타입을 같이 계산하면   
부동소수점 타입의 결과가 나온다.  

    >>> 3 * 3.75 / 1.5
    7.5 
    >>> 7.0 / 2
    3.5

대화형 모드에서 "_" 를 사용해서 바로 전에 사용된 값을 그래도 사용 할 수 있다.   
그리고 이 값은 읽기전용으로 사용된다.  

    >>> tax = 12.5 / 100
    >>> price = 100.50
    >>> price * tax
    12.5625
    >>> price + _
    113.0625
    >>> round(_, 2)
    113.06

파이써은 int, float 외에 Decimal(십진법), Fraction(분수) 을 지원하며, complex numbers(복소수) 를 지원한다.  

####3.1.2.문자열 자료(Strings)   
파이썬은 숫자형 자료 뿐만 아니라, 여러가지 방법으로 표현이 가능한 문자열을 처리 할 수 있다.  
문자열은 작은 따옴표('...') 또는 큰 따옴표("...") 로 쌓여 있으면 둘은 같은 결과의 문자열을 나타낸다.  
역슬래쉬(\)를 사용해서 작은 따옴표 또는 큰 따옴표를 문자열 안에서 사용 할 수 있다.  

    >>> 'spam eggs'  # single quotes
    'spam eggs'
    >>> 'doesn\'t'  # use \' to escape the single quote...
    "doesn't"
    >>> "doesn't"  # ...or use double quotes instead
    "doesn't"
    >>> '"Yes," he said.'
    '"Yes," he said.'
    >>> "\"Yes,\" he said."
    '"Yes," he said.'
    >>> '"Isn\'t," she said.'
    '"Isn\'t," she said.'





 

  
 



