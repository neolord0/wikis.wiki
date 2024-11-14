# CMake 캐시

CMake 캐시는 일종의 구성 파일로 생각할 수 있습니다. 프로젝트에서 CMake를 처음 실행하면, 빌드 트리의 최상위 디렉터리에 CMakeCache.txt 파일이 생성됩니다. CMake는 이 파일을 사용하여 글로벌 캐시 변수 세트를 저장하며, 이러한 변수의 값은 프로젝트 빌드 트리 내에서 여러 번 실행해도 유지됩니다.

이 캐시의 주요 목적은 사용자 선택 및 설정을 저장하는 것입니다. 따라서 CMake를 다시 실행할 때, 사용자는 정보를 재입력할 필요가 없습니다. 예를 들어, option 명령어는 부울 변수를 생성하고 이를 캐시에 저장합니다.

```cmake
option(USE_JPEG "Do you want to use the jpeg library")
```

위의 줄은 USE_JPEG이라는 변수를 생성하고 이를 캐시에 저장합니다. 이렇게 하면 사용자가 해당 변수를 사용자 인터페이스에서 설정할 수 있고, 나중에 CMake를 다시 실행하더라도 값이 유지됩니다. 캐시에 변수를 생성하려면 option, find_file 같은 명령어나 CACHE 옵션을 사용하는 표준 set 명령어를 사용하면 됩니다.

```cmake
set(USE_JPEG ON CACHE BOOL "include jpeg support?")
```

CACHE 옵션을 사용할 때는 변수 유형과 설명 문자열도 제공할 수 있습니다. 변수 유형은 cmake-gui에서 해당 변수를 설정하고 표시하는 방식을 제어하는 데 사용되지만, 값은 항상 캐시 파일에 문자열로 저장됩니다.

캐시의 또 다른 목적은 CMake 자체가 여러 번 실행되는 동안 값들을 지속적으로 저장하는 것입니다. 이러한 항목들은 사용자가 볼 수 없거나 조정할 수 없는 경우가 있습니다. 일반적으로 이러한 값들은 시스템 종속적인 변수로, CMake가 프로그램을 컴파일하고 실행해 그 값을 결정해야 하는 변수들입니다. 일단 값이 결정되면 매번 CMake를 실행할 때마다 이를 다시 계산할 필요가 없도록 캐시에 저장됩니다. CMake는 일반적으로 변경되지 않아야 하는 속성들(예: 현재 사용 중인 머신의 바이트 순서)로 이들 변수를 제한하려고 합니다. 운영 체제를 변경하거나 다른 컴파일러로 전환하는 등 시스템에 큰 변화가 생기면 캐시 파일을 삭제해야 하며, 바이너리 트리의 모든 객체 파일, 라이브러리, 실행 파일도 삭제하는 것이 좋습니다.

일부 프로젝트는 매우 복잡하여 캐시에 하나의 값을 설정하면 다음 번 캐시가 빌드될 때 새로운 옵션이 나타날 수 있습니다. 예를 들어, VTK는 분산 컴퓨팅을 수행하기 위해 MPI를 사용할 수 있습니다. 이를 위해 빌드 프로세스는 MPI 라이브러리와 헤더 파일의 위치를 결정하고, 사용자가 해당 값을 조정할 수 있도록 해야 합니다. 그러나 MPI 옵션은 VTK의 다른 옵션인 VTK_USE_PARALLEL이 먼저 활성화되어야만 사용할 수 있습니다. MPI가 무엇인지 모르는 사용자들이 혼란스럽지 않도록 VTK_USE_PARALLEL이 켜지기 전까지는 해당 옵션들이 숨겨집니다. CMake는 캐시 영역에 VTK_USE_PARALLEL 옵션을 표시하고, 사용자가 이를 켜고 CMake를 다시 구성하면 MPI에 대한 새 옵션들이 나타나 사용자가 설정할 수 있게 됩니다. 기본 규칙은 캐시가 변경되지 않을 때까지 계속 빌드하는 것입니다. 대부분의 프로젝트에서는 한 번이면 충분하지만, 복잡한 프로젝트에서는 두 번 이상일 수 있습니다.

캐시 파일을 직접 수정하거나, 미리 작성된 CMakeCache.txt 파일로 프로젝트를 "초기화"하고 싶은 유혹이 있을 수 있지만, 이는 작동하지 않거나 미래에 추가적인 문제를 일으킬 수 있습니다. 첫째, CMake 캐시의 문법은 변경될 수 있습니다. 둘째, 캐시 파일은 전체 경로를 포함하므로 바이너리 트리 간 이동에 적합하지 않습니다.

일단 변수가 캐시에 저장되면, 일반적으로 CMakeLists 파일에서 해당 변수의 "캐시" 값을 수정할 수 없습니다. 그 이유는 CMake가 변수를 초기 값과 함께 캐시에 넣으면 사용자가 GUI에서 해당 값을 수정할 수 있기 때문입니다. 만약 다음 CMake 호출이 사용자가 수정한 값을 다시 설정 값으로 덮어쓴다면, 사용자는 CMake가 덮어쓰지 않는 변경을 할 수 없게 됩니다. set(FOO ON CACHE BOOL "doc") 명령은 일반적으로 캐시에 변수가 없을 때만 적용되며, 변수가 캐시에 있으면 해당 명령은 아무런 영향을 미치지 않습니다.

캐시에 저장된 변수 값을 정말로 변경해야 하는 드문 경우에는 set 명령의 CACHE 옵션과 함께 FORCE 옵션을 사용하면 됩니다. FORCE 옵션은 set 명령이 변수의 캐시 값을 덮어쓰고 변경하도록 만듭니다.

변수와 캐시 간 상호작용과 관련하여 몇 가지 마지막 사항을 언급하겠습니다. 캐시에 변수가 있을 경우, CACHE 옵션 없이 set 명령을 사용하여 CMakeLists 파일에서 여전히 해당 변수를 재정의할 수 있습니다. 참조된 변수가 현재 스코프에서 정의되지 않은 경우, 캐시 값을 확인하게 됩니다. set 명령은 캐시의 값을 변경하지 않고 현재 스코프에 변수를 정의합니다.


```cmake
# assume that FOO is set to ON in the cache

set(FOO OFF)
# sets foo to OFF for processing this CMakeLists file
# and subdirectories; the value in the cache stays ON
```

캐시에 있는 변수는 고급 여부를 나타내는 속성을 가집니다. 기본적으로 ccmake나 cmake-gui를 실행할 때 고급 캐시 항목은 표시되지 않으며, 이는 사용자가 변경할 가능성이 높은 항목에 집중할 수 있도록 돕습니다. 고급 캐시 항목은 사용자가 변경할 수 있는 기타 옵션이지만, 일반적으로 변경하지 않아도 되는 항목들입니다. 대규모 소프트웨어 프로젝트에서는 50개 이상의 옵션이 있을 수 있으며, 고급 속성은 일반 사용자에게는 중요한 옵션을, 고급 사용자에게는 추가 옵션을 표시하는 데 유용합니다. 프로젝트에 따라 고급이 아닌 캐시 항목이 없을 수도 있습니다. 캐시 항목을 고급으로 설정하려면, mark_as_advanced 명령어를 사용하여 변수(캐시 항목)의 이름을 지정합니다.

일부 경우에는 캐시 항목을 미리 정의된 옵션 집합으로 제한하고 싶을 수 있습니다. 이때는 캐시 항목에 STRINGS 속성을 설정하여 제한된 선택지를 정의할 수 있습니다. 아래 CMakeLists 코드 예제는 일반적으로 CRYPTOBACKEND라는 속성을 생성하고, STRINGS 속성을 설정하여 세 가지 선택지를 제공합니다.

```cmake
set(CRYPTOBACKEND "OpenSSL" CACHE STRING
    "Select a cryptography backend")
set_property(CACHE CRYPTOBACKEND PROPERTY STRINGS
             "OpenSSL" "LibTomCrypt" "LibDES")
```

cmake-gui가 실행되고 사용자가 CRYPTOBACKEND 캐시 항목을 선택하면, 드롭다운 메뉴가 표시되어 원하는 옵션을 선택할 수 있게 됩니다.


# 초기 값 설정하기

때때로 GUI 없이 캐시 항목을 설정해야 할 때가 있습니다. 이는 야간 대시보드를 설정하거나 동일한 캐시 값을 사용해 여러 빌드 트리를 생성해야 할 경우에 흔히 발생합니다. 이러한 경우, CMake 캐시는 두 가지 방법으로 초기화할 수 있습니다. 첫 번째 방법은 CMake 명령줄에서 -DCACHE_VAR:TYPE=VALUE 인수를 사용하여 캐시 값을 전달하는 것입니다. 예를 들어, UNIX 머신에서 야간 대시보드 스크립트는 다음과 같습니다.

```sh
#!/bin/tcsh

cd ${HOME}

# wipe out the old binary tree and then create it again
rm -rf Foo-Linux
mkdir Foo-Linux
cd Foo-Linux

# run cmake to setup the cache
cmake -DBUILD_TESTING:BOOL=ON <etc...> ../Foo

# generate the dashboard
ctest -D Nightly
```

같은 아이디어는 Windows에서 배치 파일을 사용하여도 적용할 수 있습니다.

두 번째 방법은 CMake의 -C 옵션을 사용하여 로드할 파일을 생성하는 것입니다. 이 경우, -D 옵션으로 캐시를 설정하는 대신 CMake가 구문 분석하는 파일을 통해 설정을 수행합니다. 이 파일의 구문은 표준 CMakeLists 구문으로, 일반적으로 일련의 set 명령어로 구성됩니다. 예를 들어:

```cmake
# Build the vtkHybrid kit.
set(VTK_USE_HYBRID ON CACHE BOOL "doc string")
```

경우에 따라 기존의 캐시가 있을 수 있고, 캐시 값이 특정 방식으로 설정되도록 강제하고 싶을 때가 있습니다. 예를 들어, 사용자가 이전에 CMake를 실행하여 Hybrid을 꺼놓았더라도 이를 강제로 켜고 싶다면 다음과 같이 할 수 있습니다.

```cmake
# Build the vtkHybrid kit always.
set(VTK_USE_HYBRID ON CACHE BOOL "doc" FORCE)
```

또 다른 옵션은 사용자가 나중에 해당 값을 조정하지 않도록 설정한 후 숨기고 싶은 경우입니다. 이는 INTERNAL 타입을 사용하여 할 수 있습니다. INTERNAL 캐시 변수는 FORCE를 의미하며, 캐시 편집기에서는 절대 표시되지 않습니다.

```cmake
# Build the vtkHybrid kit always and don't distract
# the user by showing the option.
set(VTK_USE_HYBRID ON CACHE INTERNAL "doc")
```