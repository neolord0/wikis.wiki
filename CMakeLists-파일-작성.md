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

