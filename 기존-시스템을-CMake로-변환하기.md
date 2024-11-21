많은 사람들에게 CMake를 사용하는 첫 번째 작업은 기존 프로젝트를 이전 빌드 시스템에서 CMake로 변환하는 것입니다. 이는 상당히 쉬운 프로세스가 될 수 있지만 고려해야 할 몇 가지 문제가 있습니다. 이 섹션에서는 이러한 문제를 다루고 프로젝트를 CMake로 효과적으로 변환하기 위한 몇 가지 제안을 제공합니다. CMake로 변환할 때 고려해야 할 첫 번째 문제는 프로젝트의 디렉토리 구조입니다.


# 소스 코드 디렉토리 구조

대부분의 소규모 프로젝트는 최상위 디렉토리나 src 또는 source라는 디렉토리에 소스 코드를 보관합니다. 모든 소스 코드가 하위 디렉토리에 있더라도 최상위 디렉토리에 CMakeLists 파일을 만드는 것이 좋습니다. 여기에는 두 가지 이유가 있습니다. 첫째, 일부 사람들은 메인 디렉토리 대신 프로젝트의 하위 디렉토리에서 CMake를 실행해야 한다는 점이 혼란스러울 수 있습니다. 둘째, 다른 디렉토리에서 설명서나 다른 지원 파일을 설치하고 싶을 수 있습니다. 프로젝트 맨 위에 CMakeLists 파일이 있으면 add_subdirectory 명령을 사용하여 설명서 디렉토리로 내려가 CMakeLists 파일이 설명서를 설치할 수 있습니다(대상이나 소스 코드가 없는 설명서 디렉토리에 CMakeLists 파일을 보관할 수 있음).

여러 디렉토리에 소스 코드가 있는 프로젝트의 경우 몇 가지 옵션이 있습니다. 많은 Makefile 기반 프로젝트에서 사용하는 한 가지 옵션은 최상위 디렉토리에 단일 Makefile을 두고 하위 디렉토리에서 컴파일할 모든 소스 파일을 나열하는 것입니다. 예를 들어:

```
SOURCES=\
  subdir1/foo.cxx \
  subdir1/foo2.cxx \
  subdir2/gah.cxx \
  subdir2/bar.cxx
```

이 접근 방식은 비슷한 구문을 사용하는 CMake에서도 마찬가지로 잘 작동합니다.

```cmake
set(SOURCES
  subdir1/foo.cxx
  subdir1/foo2.cxx
  subdir1/gah.cxx
  subdir2/bar.cxx
  )
```

또 다른 옵션은 각 하위 디렉토리가 실행 파일에 링크할 수 있는 라이브러리를 빌드하는 것입니다. 이 경우 각 하위 디렉토리는 자체 소스 파일 목록을 정의하고 적절한 대상을 추가합니다. 세 번째 옵션은 처음 두 가지를 혼합하는 것입니다. 각 하위 디렉토리는 소스를 나열하는 CMakeLists 파일을 가질 수 있지만 최상위 CMakeLists 파일은 add_subdirectory 명령을 사용하여 하위 디렉토리로 이동하지 않습니다. 대신 최상위 CMakeLists 파일은 include 명령을 사용하여 각 하위 디렉토리의 CMakeLists 파일을 포함합니다. 예를 들어, 최상위 CMakeLists 파일에는 다음 코드가 포함될 수 있습니다.

```cmake
# collect the files for subdir1
include(subdir1/CMakeLists.txt)
foreach(FILE ${FILES})
  set(subdir1Files ${subdir1Files} subdir1/${FILE})
endforeach()

# collect the files for subdir2
include(subdir2/CMakeLists.txt)
foreach(FILE ${FILES})
  set(subdir2Files ${subdir2Files} subdir2/${FILE})
endforeach()

# add the source files to the executable
add_executable(foo ${subdir1Files} ${subdir2Files})
```

하위 디렉토리의 CMakeLists 파일은 다음과 같습니다.

```cmake
# list the source files for this directory
set(FILES
  foo1.cxx
  foo2.cxx
  )
````

사용하는 접근 방식은 전적으로 귀하에게 달려 있습니다. 대규모 프로젝트의 경우 여러 공유 라이브러리를 사용하면 변경 사항이 적용될 때 빌드 시간을 확실히 개선할 수 있습니다. 소규모 프로젝트의 경우 다른 두 가지 접근 방식에는 장점이 있습니다. 여기서 가장 중요한 제안은 전략을 선택하고 고수하는 것입니다.


# 빌드 디렉터리

고려해야 할 다음 문제는 결과 객체 파일, 라이브러리 및 실행 파일을 어디에 둘 것인가 입니다. 일반적으로 사용되는 몇 가지 다른 접근 방식이 있으며 일부는 다른 방식보다 CMake에서 더 잘 작동합니다. 권장되는 전략은 바이너리 파일을 소스 트리와 동일한 구조를 가진 별도의 트리에 넣는 것입니다. 예를 들어, 소스 트리가 다음과 같다면:

```
foo/
  subdir1
  subdir2
```

바이너리 트리는 다음과 같습니다.

```
foobin/
  subdir1
  subdir2
```

Visual Studio와 같은 일부 Windows 생성기의 경우, 빌드 파일은 실제로 선택한 구성과 일치하는 하위 디렉터리(예: debug, release 등)에 보관됩니다.

하나의 소스 트리에서 여러 아키텍처를 지원해야 하는 경우 다음과 같은 디렉토리 구조를 적극 권장합니다.

```
projectfoo/
  foo/
    subdir1
    subdir2
  foo-linux/
    subdir1
    subdir2
  foo-osx/
    subdir1
    subdir2
  foo-solaris/
    subdir1
    subdir2
```

이런 식으로 각 아키텍처는 자체 빌드 디렉토리를 가지며 다른 아키텍처를 방해하지 않습니다. 개체 파일이 바이너리 디렉토리에 보관될 뿐만 아니라 일반적으로 바이너리 트리에 기록되는 모든 구성된 파일도 보관된다는 점을 기억하세요. UNIX 프로젝트에서 주로 발견되는 또 다른 트리 구조는 다양한 아키텍처의 바이너리 파일이 소스 트리의 하위 디렉토리에 보관되는 구조입니다(아래 참조). CMake는 이 구조와 잘 맞지 않으므로 위에 표시된 별도의 빌드 트리 구조로 전환하는 것이 좋습니다.

```
foo/
  subdir1/
    linux
    solaris
    hpux
  subdir2/
    linux
    solaris
    hpux
```

CMake는 바이너리 타겟이 작성되는 위치를 제어하기 위한 세 가지 변수를 제공합니다. CMAKE_RUNTIME_OUTPUT_DIRECTORY, CMAKE_LIBRARY_OUTPUT_DIRECTORY, CMAKE_ARCHIVE_OUTPUT_DIRECTORY 변수입니다. 이러한 변수는 라이브러리와 실행 파일의 속성을 초기화하여 작성 위치를 제어하는 ​​데 사용됩니다. 이를 설정하면 프로젝트에서 모든 라이브러리와 실행 파일을 단일 디렉토리에 배치할 수 있습니다. 하위 디렉토리가 많은 프로젝트의 경우 이는 시간을 크게 절약할 수 있습니다. 일반적인 구현은 아래와 같습니다.

```
# Setup output directories.
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${PROJECT_BINARY_DIR}/bin)
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${PROJECT_BINARY_DIR}/lib)
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${PROJECT_BINARY_DIR}/lib)
```

이 예에서 모든 "런타임" 바이너리는 모든 플랫폼의 실행 파일과 Windows의 DLL을 포함하여 프로젝트의 바이너리 트리의 bin 하위 디렉토리에 기록됩니다. 다른 바이너리는 lib 디렉토리에 기록됩니다. 이 접근 방식은 모든 공유 라이브러리를 하나의 디렉토리에 수집하기 때문에 공유 라이브러리(DLL)를 사용하는 프로젝트에 매우 유용합니다. 실행 파일이 동일한 디렉토리에 배치되면 Windows에서 실행할 때 필요한 공유 라이브러리를 더 쉽게 찾을 수 있습니다.

디렉토리 구조에 대한 마지막 참고 사항: CMake에서는 프로젝트 내에 프로젝트가 있는 것이 완벽하게 허용됩니다. 예를 들어, Visualization Toolkit의 소스 트리 내에는 zlib 압축 라이브러리의 전체 사본이 포함된 디렉토리가 있습니다. 해당 라이브러리에 대한 CMakeLists 파일을 작성할 때 project 명령을 사용하여 VTK 소스 트리와 프로젝트 내에 있음에도 불구하고 VTKZLIB라는 이름의 프로젝트를 만듭니다. 이는 VTK에 실제적인 영향을 미치지 않지만 CMakeLists 파일을 수정하지 않고도 VTK와 독립적으로 zlib을 빌드할 수 있습니다.


# 프로젝트 변환 시 유용한 CMake 명령

기존 프로젝트를 더 쉽고 빠르게 변환할 수 있는 몇 가지 CMake 명령이 있습니다. GLOB 인수가 있는 file 명령을 사용하면 glob 표현식과 일치하는 모든 파일 목록이 포함된 변수를 빠르게 설정할 수 있습니다. 예:

```cmake
# collect up the source files
file(GLOB SRC_FILES "*.cxx")

# create the executable
add_executable(foo ${SRC_FILES})
```

SRC_FILES 변수를 현재 소스 디렉터리의 모든 .cxx 파일 목록으로 설정합니다. 그런 다음 해당 소스 파일을 사용하여 실행 파일을 생성합니다. Windows 개발자는 glob 일치가 대소문자를 구분한다는 것을 알고 있어야 합니다.


# UNIX Makefiles 변환

프로젝트가 현재 표준 UNIX Makefiles에 기반을 두고 있다면 CMake로의 변환은 상당히 간단할 것입니다. 기본적으로 Makefile이 있는 프로젝트의 모든 디렉토리에 대해 일치하는 CMakeLists 파일을 만듭니다. 디렉토리에서 여러 Makefiles를 처리하는 방법은 해당 기능에 따라 달라집니다. 추가 Makefiles(또는 Makefile 유형 파일)가 단순히 메인 Makefile에 포함되는 경우, 일치하는 CMake 입력(.cmake) 파일을 만들어서 비슷한 방식으로 메인 CMakeLists 파일에 포함할 수 있습니다. 서로 다른 Makefiles를 다른 상황에서 명령줄에서 호출하려는 경우, CMake 옵션에 따라 어떤 Makefiles를 include 할지 선택하는 논리를 사용하는 메인 CMakeLists 파일을 만드는 것을 고려하세요.

Makefiles에는 컴파일할 개체 파일 목록이 있는 경우가 많습니다. 다음과 같이 CMake 변수로 변환할 수 있습니다.

```
OBJS= \
  foo1.o \
  foo2.o \
  foo3.o
```

는 다음과 같이 변경됩니다.

```
set(SOURCES
  foo1.c
  foo2.c
  foo3.c
)
```

일반적으로 개체 파일은 Makefile에 나열되지만 CMake에서는 소스 파일에 초점을 맞춥니다. Makefile에서 조건문을 사용한 경우 CMake if 명령으로 변환할 수 있습니다. CMake는 종속성 생성을 처리하므로 종속성을 생성하는 대부분의 종속성이나 규칙을 제거할 수 있습니다. 라이브러리나 실행 파일을 빌드하는 규칙이 있는 경우 add_library 또는 add_executable 명령으로 바꾸세요.

일부 UNIX 빌드 시스템(및 소스 코드)은 시스템 아키텍처를 많이 사용하여 컴파일할 파일이나 사용할 플래그를 결정합니다. 일반적으로 이 정보는 ARCH 또는 UNAME이라는 Makefile 변수에 저장됩니다. 이러한 경우 첫 번째 선택은 아키텍처별 코드를 보다 일반적인 테스트로 바꾸는 것입니다. 일부 소프트웨어 패키지의 경우 이러한 변경이 합리적이지 않을 정도로 아키텍처별 코드가 너무 많거나 다른 이유로 아키텍처에 따라 결정을 내리고 싶을 수 있습니다. 이러한 경우 CMAKE_SYSTEM_NAME 및 CMAKE_SYSTEM_VERSION 변수를 사용할 수 있습니다. 이들은 호스트 컴퓨터의 운영체제와 버전에 대한 매우 자세한 정보를 제공합니다.


# Autoconf 기반 프로젝트 변환

Autoconf 기반 프로젝트는 주로 세 가지 핵심 부분으로 구성됩니다. 첫 번째는 프로세스를 구동하는 configure.in 파일입니다. 두 번째는 결과 Makefile이 되는 Makefile.in이고, 세 번째 부분은 configure를 실행하여 생성된 나머지 구성된 파일입니다. autoconf 기반 프로젝트를 CMake로 변환할 때는 configure.in 및 Makefile.in 파일부터 시작합니다.

Makefile.in 파일은 UNIX Makefile 변환에 대한 이전 섹션에서 설명한 대로 CMake 구문으로 변환할 수 있습니다. 이 작업이 완료되면 configure.in 파일을 CMake 구문으로 변환합니다. autoconf의 대부분 함수(매크로)는 CMake에 해당 명령이 있습니다. 몇 가지 기본 변환에 대한 간단한 표는 다음과 같습니다.

* AC_ARG_WITH<br>
option 명령을 사용합니다.

* AC_CHECK_HEADER<br>
CheckIncludeFile 모듈의 check_include_file 매크로를 사용합니다.

* AC_MSG_CHECKING<br>
STATUS 인수와 함께 message 명령을 사용합니다.

* AC_SUBST<br>
configure_file 명령을 사용할 때 자동으로 수행됩니다.

* AC_CHECK_LIB<br>
CheckLibraryExists 모듈의 check_libary_exists 매크로를 사용합니다.

* AC_CONFIG_SUBDIRS<br>
add_subdirectory 명령을 사용합니다.

* AC_OUTPUT<br>
configure_file 명령을 사용합니다.

* AC_TRY_COMPILE<br>
try_compile 명령을 사용합니다.

configure 스크립트가 AC_TRY_COMPILE을 사용하여 테스트 컴파일을 수행하는 경우 CMake에 동일한 코드를 사용할 수 있습니다. 짧은 경우 CMakeLists 파일에 직접 넣거나 프로젝트의 소스 코드 파일에 넣는 것이 좋습니다. 일반적으로 이러한 테스트가 필요한 대규모 프로젝트의 경우 이러한 파일을 CMake 하위 디렉터리에 넣습니다.

autoconf를 사용하여 파일을 구성하는 경우 CMake의 configure_file 명령을 사용할 수 있습니다. 기본적인 접근 방식은 동일하며 일반적으로 autoconf와 마찬가지로 구성할 입력 파일의 이름을 .in 확장자로 지정합니다. 이 명령은 ${VAR} 또는 @VAR@로 참조되는 입력 파일의 모든 변수를 CMake에서 결정한 값으로 바꿉니다. 변수가 정의되지 않은 경우 아무것도 대체되지 않습니다. 선택적으로 @VAR@ 형식의 변수만 대체되고 ${VAR}는 무시됩니다. 이는 ${VAR}를 변수 평가 구문으로 사용하는 언어의 파일을 구성하는 데 유용합니다. #cmakedefine VAR을 사용하여 C 사전 프로세서를 사용하여 변수를 조건부로 정의할 수도 있습니다. 변수가 정의된 경우 configure_file은 #cmakedefine을 #define으로 변환합니다. 정의되지 않은 경우 주석 처리된 #undef가 됩니다. 예를 들어:

```cpp
/* what byte order is this system */
#cmakedefine CMAKE_WORDS_BIGENDIAN

/* what size is an INT */
#cmakedefine SIZEOF_INT @SIZEOF_INT@
```


# Windows 기반 작업 공간 변환

Visual Studio 솔루션을 CMake로 변환하려면 몇 단계가 필요합니다. 먼저 소스 코드 디렉터리 맨 위에 CMakeLists 파일을 만들어야 합니다. 항상 그렇듯이 이 파일은 cmake_minimum_required로 시작하고 CMake 프로젝트의 이름을 정의하는 project 명령이어야 합니다. 이는 결과 Visual Studio 솔루션의 이름이 됩니다. 그런 다음 모든 소스 파일을 CMake 변수에 추가합니다. 여러 디렉터리가 있는 대규모 프로젝트의 경우 이 장의 시작 부분에 있는 소스 디렉터리 구조 섹션에 설명된 대로 각 디렉터리에 CMakeLists 파일을 만듭니다. 그런 다음 add_library와 add_executable을 사용하여 라이브러리와 실행 파일을 추가합니다. 기본적으로 add_executable은 실행 파일이 콘솔 애플리케이션이라고 가정합니다. add_executable에 WIN32 인수를 추가하면 Windows 애플리케이션임을 나타냅니다(main 대신 WinMain 사용).

Visual Studio에서 지원하고 CMake에서 활용할 수 있는 몇 가지 좋은 기능이 있습니다. 그 중 하나는 클래스 탐색 지원입니다. 일반적으로 CMake에서는 헤더 파일이 아닌 소스 파일만 대상에 추가됩니다. 대상에 헤더 파일을 추가하면 작업 공간에 표시되고 평소처럼 찾아볼 수 있습니다. Visual Studio는 파일 그룹 개념도 지원합니다. 기본적으로 CMake는 소스 파일과 헤더 파일에 대한 그룹을 만듭니다. source_group 명령을 사용하면 고유한 그룹을 만들고 파일을 할당할 수 있습니다. 작업 공간에 사용자 지정 빌드 단계가 있는 경우 add_custom_command 명령을 사용하여 CMakeLists 파일에 추가할 수 있습니다. Visual Studio의 사용자 지정 대상(유틸리티 대상)은 add_custom_target 명령으로 추가할 수 있습니다.
