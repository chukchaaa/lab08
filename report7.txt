# Лабораторная работа 07
## Тема
Изучение систем управления пакетами на примере Hunter.

## Ход выполнения
### 1. Подготовка репозитория

Репозиторий lab07 создан на основе lab06:
```bash

export GITHUB_USERNAME=chukchaaa
cd ${GITHUB_USERNAME}/workspace
source scripts/activate
git clone https://github.com/${GITHUB_USERNAME}/lab06 projects/lab07
cd projects/lab07
git remote remove origin
git remote add origin https://github.com/${GITHUB_USERNAME}/lab07
```

### 2. Подключение HunterGate

Создана папка cmake и скачан скрипт HunterGate.cmake:
``` bash

mkdir -p cmake
wget https://raw.githubusercontent.com/cpp-pm/gate/master/cmake/HunterGate.cmake -O cmake/HunterGate.cmake
```
В CMakeLists.txt добавлен вызов HunterGate:
```cmake

include("cmake/HunterGate.cmake")
HunterGate(
    URL "https://github.com/cpp-pm/hunter/archive/v0.23.251.tar.gz"
    SHA1 "5659b15dc0884d4b03dbd95710e6a1fa0fc3258d"
)
```
### 3. Удаление старого GTest (submodule)
```bash

git rm -rf third-party/gtest
```
### 4. Настройка GTest через Hunter

В CMakeLists.txt добавлены строки:
```cmake

hunter_add_package(GTest)
find_package(GTest CONFIG REQUIRED)
```
И заменена линковка:
```cmake
target_link_libraries(check ${PROJECT_NAME} GTest::main GTest::gtest)
```
### 5. Первая попытка сборки с Hunter
```bash

cmake -H. -B_builds -DBUILD_TESTS=ON
```
Проблема: Ошибка компиляции GTest из-за -Werror=maybe-uninitialized.
```text

error: ‘dummy’ may be used uninitialized [-Werror=maybe-uninitialized]
cc1plus: all warnings being treated as errors
```
Cтарая версия GTest (1.10.0) несовместима с GCC 14.2.0.
Hunter был подключён через `HunterGate` для управления зависимостями. 
Для библиотеки GTest возникли проблемы совместимости с компилятором GCC 14, поэтому в итоговой сборке используется 
системный GTest (`find_package(GTest REQUIRED)`).


В CMakeLists.txt добавлено:
```cmake

if(CMAKE_COMPILER_IS_GNUCC OR CMAKE_COMPILER_IS_GNUCXX)
  add_compile_options(-Wno-error)
endif()
```
А также создан файл cmake/Hunter/config.cmake для фиксации версии GTest.
после этих изменений сборка прошла успешно.
### 6. Сборка с Hunter
```bash

cmake -H. -B_builds -DBUILD_TESTS=ON
cmake --build _builds
cmake --build _builds --target test

```
Результат:
```bash
 ...
[ 10%] Building CXX object CMakeFiles/print.dir/sources/print.cpp.o
[ 20%] Linking CXX static library libprint.a
[ 20%] Built target print
[ 30%] Building CXX object CMakeFiles/example1.dir/examples/example1.cpp.o
[ 40%] Linking CXX executable example1
[ 40%] Built target example1
[ 50%] Building CXX object CMakeFiles/example2.dir/examples/example2.cpp.o
[ 60%] Linking CXX executable example2
[ 60%] Built target example2
[ 70%] Building CXX object CMakeFiles/check.dir/tests/test1.cpp.o
[ 80%] Linking CXX executable check
[ 80%] Built target check
[ 90%] Building CXX object CMakeFiles/demo.dir/demo/main.cpp.o
[100%] Linking CXX executable demo
[100%] Built target demo

Running tests...
Test project /home/dima/chukchaaa/workspace/projects/lab07/_builds
    Start 1: check
1/1 Test #1: check ............................   Passed    0.00 sec

100% tests passed, 0 tests failed out of 1

Total Test time (real) =   0.01 sec
```
### 7. Проверка директории Hunter
```bash

ls -la $HOME/.hunter

итого 12
drwxrwxr-x  3 dima dima 4096 мая 20 20:29 .
drwx------ 27 dima dima 4096 мая 20 22:33 ..
drwxrwxr-x  6 dima dima 4096 мая 20 23:01 _Base

```
### 8. Локальная копия Hunter
```bash

git clone https://github.com/cpp-pm/hunter $HOME/projects/hunter
export HUNTER_ROOT=$HOME/projects/hunter
rm -rf _builds
cmake -H. -B_builds -DBUILD_TESTS=ON
cmake --build _builds
cmake --build _builds --target test
```
### 9. Настройка кастомной версии GTest
```bash

mkdir -p cmake/Hunter
cat > cmake/Hunter/config.cmake <<EOF
hunter_config(GTest VERSION 1.7.0-hunter-9)
EOF
```
### 10. Создание demo-приложения
```bash

mkdir demo
cat > demo/main.cpp <<EOF
#include <print.hpp>
#include <cstdlib>
#include <iostream>
#include <fstream>

int main(int argc, char* argv[])
{
  const char* log_path = std::getenv("LOG_PATH");
  if (log_path == nullptr)
  {
    std::cerr << "undefined environment variable: LOG_PATH" << std::endl;
    return 1;
  }
  std::string text;
  while (std::cin >> text)
  {
    std::ofstream out{log_path, std::ios_base::app};
    print(text, out);
    out << std::endl;
  }
}
EOF
```
В CMakeLists.txt добавлена секция для demo:
```cmake

add_executable(demo ${CMAKE_CURRENT_SOURCE_DIR}/demo/main.cpp)
target_link_libraries(demo print)
install(TARGETS demo RUNTIME DESTINATION bin)
```
### 11. Настройка Polly
```bash

mkdir tools
git submodule add https://github.com/ruslo/polly tools/polly
```
Запуск Polly:
```bash

tools/polly/bin/polly.py --test
tools/polly/bin/polly.py --install
tools/polly/bin/polly.py --toolchain clang-cxx14

 ...
Log saved: /home/dima/chukchaaa/workspace/projects/lab07/_logs/polly/clang-cxx14/log.txt
-
Generate: 0:00:00.000119s
Build: 0:00:01.159650s
-
Total: 0:00:01.161319s
-
SUCCESS
```
