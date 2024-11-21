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

