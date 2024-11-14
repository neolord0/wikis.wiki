# CMakeLists 파일 작성

이 장에서는 소프트웨어를 위한 효과적인 CMakeLists 파일을 작성하는 기본 사항을 다룹니다. 대부분의 프로젝트에서 필요한 기본 명령어와 처리해야 할 문제들을 포함하고 있습니다. CMake는 매우 복잡한 프로젝트도 처리할 수 있지만, 대부분의 경우 이 장의 내용만으로도 충분한 정보를 얻을 수 있을 것입니다. CMake는 소프트웨어 프로젝트를 위해 작성된 CMakeLists.txt 파일에 의해 구동됩니다. CMakeLists 파일은 사용자에게 제공할 옵션부터 컴파일할 소스 파일까지 모든 것을 결정합니다. 이 장에서는 CMakeLists 파일을 작성하는 방법뿐만 아니라, 이를 견고하고 유지 관리가 용이하게 만드는 방법도 다룰 것입니다.


# CMakeLists 파일 편집

CMakeLists 파일은 거의 모든 텍스트 편집기에서 편집할 수 있습니다. Notepad++와 같은 일부 편집기에는 CMake 구문 강조 및 들여쓰기 지원 기능이 내장되어 있습니다. Emacs나 Vim 같은 편집기를 사용하는 경우, CMake는 들여쓰기 및 구문 강조 모드를 제공합니다. 이 모드는 소스 배포판의 Auxiliary 디렉토리에서 찾거나 CMake 다운로드 페이지에서 받을 수 있습니다.

지원되는 모든 생성기(예: Makefiles, Visual Studio 등) 내에서 CMakeLists 파일을 수정하고 다시 빌드하면, CMake가 필요에 따라 자동으로 호출되어 생성된 파일(예: Makefile 또는 프로젝트 파일)을 업데이트하도록 하는 규칙이 있습니다. 이를 통해 생성된 파일이 항상 CMakeLists 파일과 동기화되도록 보장할 수 있습니다.


# CMake 언어

CMake 언어는 주석, 명령어, 변수로 구성됩니다.


## 주석
주석은 # 문자로 시작하며, 줄 끝까지 적용됩니다. 자세한 내용은 cmake 언어 매뉴얼을 참조하십시오.


## 변수
CMakeLists 파일은 대부분의 프로그래밍 언어와 유사하게 변수를 사용합니다. CMake 변수 이름은 대소문자를 구분하며, 영숫자와 밑줄만 포함할 수 있습니다.

CMake에는 자동으로 정의되는 여러 유용한 변수들이 있으며, 이러한 변수들은 cmake-variables 매뉴얼에서 다룹니다. 이 변수들은 CMAKE_로 시작하므로, 프로젝트에만 사용되는 변수의 경우 이 명명 규칙을 피하고(이상적으로는 고유한 규칙을 정하여) 사용하는 것이 좋습니다.

모든 CMake 변수는 내부적으로 문자열로 저장되지만, 때때로 다른 타입으로 해석될 수도 있습니다.

변수 값을 설정하려면 set 명령을 사용합니다. 가장 단순한 형태에서 set의 첫 번째 인수는 변수 이름이고 나머지 인수는 값입니다. 여러 값 인수가 있을 경우 세미콜론으로 구분된 목록으로 변환되어 문자열로 변수에 저장됩니다. 예를 들어:

```cmake
set(Foo "")      # 1 quoted arg -> value is ""
set(Foo a)       # 1 unquoted arg -> value is "a"
set(Foo "a b c") # 1 quoted arg -> value is "a b c"
set(Foo a b c)   # 3 unquoted args -> value is "a;b;c"
```

변수는 ${VAR} 구문을 사용하여 명령어 인수에서 참조할 수 있으며, 여기서 VAR은 변수 이름입니다. 지정된 변수가 정의되지 않은 경우, 참조는 빈 문자열로 대체되고, 정의된 경우 변수 값으로 대체됩니다. 대체 작업은 따옴표로 감싸지 않은 인수 확장 전에 수행되므로, 세미콜론을 포함하는 변수 값은 원래 따옴표 없는 인수를 대신하여 0개 이상의 인수로 분할됩니다. 예를 들어:

```cmake
set(Foo a b c)    # 3 unquoted args -> value is "a;b;c"
command(${Foo})   # unquoted arg replaced by a;b;c
                  # and expands to three arguments
command("${Foo}") # quoted arg value is "a;b;c"
set(Foo "")       # 1 quoted arg -> value is empty string
command(${Foo})   # unquoted arg replaced by empty string
                  # and expands to zero arguments
command("${Foo}") # quoted arg value is empty string
```

시스템 환경 변수와 Windows 레지스트리 값은 CMake에서 직접 접근할 수 있습니다. 시스템 환경 변수에 접근하려면 $ENV{VAR} 구문을 사용하십시오. CMake는 또한 [HKEY_CURRENT_USER\\Software\\path1\\path2;key] 형식의 구문을 사용하여 많은 명령에서 레지스트리 항목을 참조할 수 있으며, 여기서 경로는 레지스트리 트리와 키를 기반으로 작성됩니다.


### 변수 범위

CMake에서 변수의 범위는 대부분의 언어와 약간 다릅니다. 변수를 설정하면 해당 변수는 현재 CMakeLists 파일이나 함수, 그리고 모든 하위 디렉토리의 CMakeLists 파일, 호출된 함수나 매크로, include 명령으로 포함된 파일에서 볼 수 있습니다. 새로운 하위 디렉토리가 처리되거나 함수가 호출될 때, 새로운 변수 범위가 생성되며 호출 범위에서 모든 변수의 현재 값으로 초기화됩니다. 하위 범위에서 생성된 새 변수나 기존 변수의 변경 사항은 부모 범위에 영향을 미치지 않습니다. 다음 예제를 고려하십시오:

```cmake
function(foo)
  message(${test}) # test is 1 here
  set(test 2)
  message(${test}) # test is 2 here, but only in this scope
endfunction()

set(test 1)
foo()
message(${test}) # test will still be 1 here
```

일부 경우, 함수나 하위 디렉토리가 부모 범위에서 변수를 설정하도록 할 수 있습니다. CMake에서 함수에서 값을 반환하는 방법이 있으며, 이는 set 명령에 PARENT_SCOPE 옵션을 사용하여 수행할 수 있습니다. 이전 예제를 수정하여 foo 함수가 부모 범위에서 test의 값을 변경하도록 할 수 있습니다.

```cmake
function(foo)
  message(${test}) # test is 1 here
  set(test 2 PARENT_SCOPE)
  message(${test}) # test still 1 in this scope
endfunction()

set(test 1)
foo()
message(${test}) # test will now be 2 here
```

CMake에서 변수는 set 명령의 실행 순서에 따라 정의됩니다.

다음 예제를 고려하십시오:

```cmake
# FOO is undefined

set(FOO 1)
# FOO is now set to 1

set(FOO 0)
# FOO is now set to 0
```

변수의 범위를 이해하려면 다음 예제를 고려하십시오:

```cmake
set(foo 1)

# process the dir1 subdirectory
add_subdirectory(dir1)

# include and process the commands in file1.cmake
include(file1.cmake)

set(bar 2)
# process the dir2 subdirectory
add_subdirectory(dir2)

# include and process the commands in file2.cmake
include(file2.cmake)
```

이 예제에서, 변수 foo는 처음에 정의되므로 dir1과 dir2를 처리할 때 모두 정의됩니다. 반면, bar는 dir2를 처리할 때만 정의됩니다. 마찬가지로, foo는 file1.cmake와 file2.cmake를 처리할 때 모두 정의되지만, bar는 file2.cmake를 처리할 때만 정의됩니다.


## 명령어

명령어는 명령어 이름, 여는 괄호, 공백으로 구분된 인수들, 그리고 닫는 괄호로 구성됩니다. 각 명령어는 CMakeLists 파일에 나타나는 순서대로 평가됩니다. CMake 명령어의 전체 목록은 cmake-commands 매뉴얼을 참조하십시오.

CMake는 명령어 이름에 대해 더 이상 대소문자를 구분하지 않으므로, command 대신 COMMAND 또는 Command를 사용할 수 있습니다. 그러나 소문자로 명령어를 사용하는 것이 최선의 관행으로 여겨집니다. 모든 공백(공백, 줄 바꿈, 탭)은 인수를 구분하는 데만 사용되며, 그 외의 경우에는 무시됩니다. 따라서 명령어는 명령어 이름과 여는 괄호가 동일한 줄에 있으면 여러 줄에 걸쳐 작성할 수 있습니다.

CMake 명령어 인수는 공백으로 구분되며 대소문자를 구분합니다. 명령어 인수는 따옴표로 묶거나 묶지 않은 형태일 수 있습니다. 따옴표로 묶인 인수는 항상 정확히 하나의 인수를 나타내며, 값 안에 포함된 따옴표는 백슬래시로 이스케이프해야 합니다. 이스케이프가 필요한 인수에는 괄호 인수를 사용하는 것이 좋습니다. 괄호 인수에 대한 자세한 내용은 cmake-language 매뉴얼을 참조하십시오. 따옴표로 묶이지 않은 인수는 따옴표가 아닌 문자로 시작하며(후속 따옴표는 리터럴로 처리됨), 세미콜론을 기준으로 0개 이상의 인수로 자동 확장됩니다. 예를 들어:

```cmake
command("")          # 1 quoted argument
command("a b c")     # 1 quoted argument
command("a;b;c")     # 1 quoted argument
command("a" "b" "c") # 3 quoted arguments
command(a b c)       # 3 unquoted arguments
command(a;b;c)       # 1 unquoted argument expands to 3
```


### 기본 명령어
앞서 본 것처럼, set과 unset 명령어는 변수를 명시적으로 설정하거나 해제합니다. string, list, separate_arguments 명령어는 문자열과 목록을 기본적으로 조작하는 기능을 제공합니다.

add_executable과 add_library 명령어는 실행 파일과 라이브러리를 정의하는 주요 명령어로, 이를 빌드하는 데 사용되는 소스 파일들을 지정합니다. Visual Studio 프로젝트의 경우, 소스 파일은 IDE에서 정상적으로 표시되지만, 프로젝트에서 사용하는 헤더 파일은 표시되지 않습니다. 헤더 파일을 표시하려면, 이를 실행 파일이나 라이브러리의 소스 파일 목록에 추가하면 됩니다. 이는 모든 생성기에서 수행할 수 있으며, 헤더 파일을 직접 사용하지 않는 생성기(예: Makefile 기반 생성기)는 단순히 이를 무시합니다.


### 흐름 제어
CMake 언어는 CMakeLists 파일을 조직화하고 유지 관리하기 쉽게 도와주는 세 가지 흐름 제어 구조를 제공합니다.

* 조건문 (예: if)
* 반복문 (예: foreach와 while)
* 프로시저 정의 (예: macro와 function)


#### 조건문
먼저 if 명령어를 살펴보겠습니다. 많은 면에서, CMake의 if 명령어는 다른 언어의 if 명령어와 유사합니다. if 명령어는 표현식을 평가하고, 이를 사용하여 본문의 코드를 실행하거나 선택적으로 else 절의 코드를 실행합니다. 예를 들어:

```cmake
if(FOO)
  # do something here
else()
  # do something else
endif()
```

CMake는 또한 여러 조건을 순차적으로 테스트할 수 있도록 elseif를 지원합니다. 예를 들어:

```cmake
if(MSVC80)
  # do something here
elseif(MSVC90)
  # do something else
elseif(APPLE)
  # do something else
endif()
```

if 명령어는 테스트할 수 있는 다양한 조건을 문서화하고 있습니다.


#### 반복문
foreach와 while 명령어는 순차적으로 발생하는 반복 작업을 처리할 수 있게 해줍니다. break 명령어는 foreach나 while 반복문에서 일반적으로 종료되기 전에 루프를 종료합니다.

foreach 명령어는 목록의 구성원들에 대해 CMake 명령어 그룹을 반복적으로 실행할 수 있게 해줍니다. 아래 예시는 VTK에서 적응한 예제입니다:

```cmake
foreach(tfile
        TestAnisotropicDiffusion2D
        TestButterworthLowPass
        TestButterworthHighPass
        TestCityBlockDistance
        TestConvolve
        )
  add_test(${tfile}-image ${VTK_EXECUTABLE}
    ${VTK_SOURCE_DIR}/Tests/rtImageTest.tcl
    ${VTK_SOURCE_DIR}/Tests/${tfile}.tcl
    -D ${VTK_DATA_ROOT}
    -V Baseline/Imaging/${tfile}.png
    -A ${VTK_SOURCE_DIR}/Wrapping/Tcl
    )
endforeach()
```

foreach 명령어의 첫 번째 인수는 루프의 각 반복에서 다른 값을 가지게 될 변수의 이름입니다. 나머지 인수들은 반복할 값들의 목록입니다. 이 예제에서 foreach 루프의 본문은 단 하나의 CMake 명령어인 add_test입니다. foreach의 본문에서, 루프 변수(tfile이라는 변수)가 참조될 때마다, 목록에서 현재 값으로 대체됩니다. 첫 번째 반복에서는 ${tfile}이 TestAnisotropicDiffusion2D로 대체됩니다. 다음 반복에서는 ${tfile}이 TestButterworthLowPass로 대체됩니다. foreach 루프는 모든 인수가 처리될 때까지 계속 반복됩니다.

foreach 루프는 중첩할 수 있으며, 루프 변수는 다른 변수 확장 전에 대체된다는 점을 언급할 가치가 있습니다. 이는 foreach 루프 본문 내에서 루프 변수를 사용하여 변수 이름을 구성할 수 있다는 의미입니다. 아래 코드에서, 루프 변수 tfile이 확장된 후 _TEST_RESULT와 결합됩니다. 새로 생성된 변수 이름이 확장된 후, 그 값이 FAILED와 일치하는지 확인됩니다.

```cmake
if(${${tfile}_TEST_RESULT} MATCHES FAILED)
  message("Test ${tfile} failed.")
endif()
```

while 명령어는 테스트 조건을 기반으로 반복을 제공합니다. while 명령어에서 테스트 표현식의 형식은 앞서 설명한 if 명령어와 동일합니다. 아래 예제는 CTest에서 사용되는 예제입니다. CTest는 내부적으로 CTEST_ELAPSED_TIME 값을 업데이트한다는 점에 유의하십시오.

```cmake
#####################################################
# run paraview and ctest test dashboards for 6 hours
#
while(${CTEST_ELAPSED_TIME} LESS 36000)
  set(START_TIME ${CTEST_ELAPSED_TIME})
  ctest_run_script("dash1_ParaView_vs71continuous.cmake")
  ctest_run_script("dash1_cmake_vs71continuous.cmake")
endwhile()
```


### 프로시저 정의
macro와 function 명령어는 CMakeLists 파일 전반에 걸쳐 반복적인 작업을 지원합니다. 매크로 또는 함수가 정의되면, 해당 정의 이후에 처리되는 모든 CMakeLists 파일에서 이를 사용할 수 있습니다.

CMake에서 함수는 C나 C++의 함수와 매우 유사합니다. 인수를 전달할 수 있으며, 전달된 인수는 함수 내에서 변수로 취급됩니다. 또한, ARGC, ARGV, ARGN, ARGV0, ARGV1 등과 같은 일부 표준 변수들이 정의됩니다. 함수 호출은 동적 범위를 가집니다. 함수 내에서는 새로운 변수 범위가 생성되며, 이는 add_subdirectory 명령어를 사용하여 하위 디렉토리로 들어갈 때와 유사합니다. 함수가 호출될 때 정의된 모든 변수들은 그대로 유지되지만, 함수 내에서 이루어진 변수 변경이나 새로 정의된 변수들은 함수 내에서만 유효합니다. 함수가 반환되면 해당 변수들은 사라집니다. 간단히 말하면, 함수를 호출할 때 새로운 변수 범위가 생성되고, 반환될 때 그 범위는 사라집니다.

function 명령어는 새로운 함수를 정의합니다. 첫 번째 인수는 정의할 함수의 이름이며, 그 외의 추가 인수들은 함수의 형식 매개변수들입니다.

```cmake
function(DetermineTime _time)
  # pass the result up to whatever invoked this
  set(${_time} "1:23:45" PARENT_SCOPE)
endfunction()

# now use the function we just defined
DetermineTime(current_time)

if(DEFINED current_time)
  message(STATUS "The time is now: ${current_time}")
endif()
```

이 예제에서, _time은 반환 변수의 이름을 전달하는 데 사용됩니다. set 명령어는 _time의 값을 이용해 current_time을 설정합니다. 마지막으로, set 명령어는 PARENT_SCOPE 옵션을 사용하여 변수를 지역 범위가 아닌 호출자의 범위에서 설정합니다.

매크로는 함수와 동일한 방식으로 정의하고 호출합니다. 주요 차이점은 매크로가 새로운 변수 범위를 생성하거나 종료하지 않으며, 매크로의 인수는 변수로 취급되지 않고 실행 전에 문자열로 대체된다는 점입니다. 이는 C나 C++에서 매크로와 함수의 차이점과 매우 유사합니다. 첫 번째 인수는 생성할 매크로의 이름이며, 그 외의 추가 인수들은 매크로의 형식 매개변수들입니다.

```cmake
# define a simple macro
macro(assert TEST COMMENT)
  if(NOT ${TEST})
    message("Assertion failed: ${COMMENT}")
  endif()
endmacro()

# use the macro
find_library(FOO_LIB foo /usr/local/lib)
assert(${FOO_LIB} "Unable to find library foo")
```

위의 간단한 예제는 assert라는 매크로를 생성합니다. 이 매크로는 두 개의 인수로 정의됩니다. 첫 번째 인수는 테스트할 값이고, 두 번째 인수는 테스트가 실패할 경우 출력할 메시지입니다. 매크로의 본문은 간단한 if 명령어로, 그 안에 message 명령어가 포함되어 있습니다. 매크로 본문은 endmacro 명령어를 만나면 종료됩니다. 매크로는 그 이름을 명령어처럼 사용하여 간단히 호출할 수 있습니다. 위의 예제에서는 FOO_LIB가 발견되지 않으면 에러 조건을 나타내는 메시지가 표시됩니다.

macro 명령어는 또한 가변 인수 목록을 받는 매크로 정의를 지원합니다. 이는 선택적 인수나 여러 시그니처가 있는 매크로를 정의하고 싶을 때 유용합니다. 가변 인수는 형식 매개변수 대신 ARGC, ARGV0, ARGV1 등을 사용하여 참조할 수 있습니다. ARGV0는 매크로의 첫 번째 인수를 나타내고, ARGV1은 그 다음 인수를 나타냅니다. 아래 예제와 같이 형식 매개변수와 가변 인수를 혼합해서 사용할 수도 있습니다.

```cmake
# define a macro that takes at least two arguments
# (the formal arguments) plus an optional third argument
macro(assert TEST COMMENT)
  if(NOT ${TEST})
    message("Assertion failed: ${COMMENT}")

    # if called with three arguments then also write the
    # message to a file specified as the third argument
    if(${ARGC} MATCHES 3)
      file(APPEND ${ARGV2} "Assertion failed: ${COMMENT}")
    endif()

  endif()
endmacro()

# use the macro
find_library(FOO_LIB foo /usr/local/lib)
assert(${FOO_LIB} "Unable to find library foo")
```

이 예제에서 두 개의 필수 인수는 TEST와 COMMENT입니다. 이러한 필수 인수는 이 예제처럼 이름으로 참조할 수 있으며, ARGV0와 ARGV1을 참조하여도 됩니다. 인수들을 목록으로 처리하려면 ARGV와 ARGN 변수를 사용하세요. ARGV(즉, ARGV0, ARGV1 등과 달리)는 매크로에 전달된 모든 인수의 목록이고, ARGN은 형식 매개변수 이후의 모든 인수 목록입니다. 매크로 내에서는 foreach 명령어를 사용하여 ARGV나 ARGN을 반복 처리할 수 있습니다.

return 명령어는 함수, 디렉토리, 또는 파일에서 반환하는 기능을 합니다. 매크로는 함수와 달리 인라인으로 확장되기 때문에 return을 처리할 수 없습니다.

## 정규 표현식

몇몇 CMake 명령어, 예를 들어 if와 string 명령어는 정규 표현식을 사용하거나 정규 표현식을 인수로 받을 수 있습니다. 가장 간단한 형태의 정규 표현식은 정확한 문자 일치를 검색하는 문자들의 연속입니다. 그러나 많은 경우에 찾고자 하는 정확한 문자열 시퀀스가 알려지지 않거나, 문자열의 시작 또는 끝에서만 일치를 원할 수 있습니다. 정규 표현식을 지정하는 방법에 여러 가지 규칙이 있기 때문에, CMake의 표준은 string 명령어 문서에서 설명되어 있습니다. 이 설명은 CMake가 정규 표현식을 파싱할 때 사용하는 Texas Instruments의 오픈 소스 정규 표현식 클래스를 기반으로 합니다.


## 고급 명령어

몇 가지 명령어는 매우 유용하지만, CMakeLists 파일 작성 시 일반적으로 사용되지 않습니다. 이 섹션에서는 이러한 명령어 중 일부와 그 사용 시기를 다룹니다.

먼저, add_dependencies 명령어를 살펴보겠습니다. 이 명령어는 두 타겟 간의 의존성을 생성합니다. CMake는 타겟 간의 의존성을 자동으로 생성할 수 있을 때 이를 처리합니다. 예를 들어, CMake는 라이브러리 타겟에 의존하는 실행 파일 타겟에 대한 의존성을 자동으로 생성합니다. add_dependencies 명령어는 일반적으로 적어도 하나의 타겟이 사용자 정의 타겟인 경우, 타겟 간의 상호 의존성을 지정하는 데 사용됩니다 (자세한 내용은 "Add Custom Command" 섹션 참조).

include_regular_expression 명령어는 의존성과 관련이 있습니다. 이 명령어는 소스 코드 의존성을 추적하는 데 사용되는 정규 표현식을 제어합니다. 기본적으로 CMake는 stdio.h와 같은 시스템 파일을 포함한 소스 파일의 모든 의존성을 추적합니다. include_regular_expression 명령어로 정규 표현식을 지정하면, 그 정규 표현식이 처리할 include 파일을 제한하는 데 사용됩니다. 예를 들어, 소프트웨어 프로젝트의 include 파일들이 모두 foo라는 접두사로 시작한다면 (예: fooMain.c, fooStruct.h 등), 정규 표현식 ^foo.*$를 지정하여 의존성 검사를 프로젝트의 파일로만 제한할 수 있습니다.