# Лабораторная работа 06

## Цель работы
Изучение средств пакетирования на примере CPack

## Ход выполнения

### Часть 1. Tutorial

#### 1. Подготовка репозитория

Репозиторий lab06 создан на основе lab05:

```bash
git clone https://github.com/chukchaaa/lab05.git projects/lab06
cd projects/lab06
git remote remove origin
git remote add origin https://github.com/chukchaaa/lab06.git
```
#### 2. Добавление версионирования
В CMakeLists.txt добавлены переменные версии:
```cmake
set(PRINT_VERSION_MAJOR 0)
set(PRINT_VERSION_MINOR 1)
set(PRINT_VERSION_PATCH 0)
set(PRINT_VERSION_TWEAK 0)
set(PRINT_VERSION ${PRINT_VERSION_MAJOR}.${PRINT_VERSION_MINOR}.${PRINT_VERSION_PATCH}.${PRINT_VERSION_TWEAK})
set(PRINT_VERSION_STRING "v${PRINT_VERSION}")
```
#### 3. Создание файлов описанияD
ESCRIPTION – краткое описание пакета
ChangeLog.md – журнал изменений для RPM-пакета
```bush
cat > DESCRIPTION <<EOF
This package provides a static C++ library for printing text to console or file. 
EOF
export DATE="$(LANG=en_US date +'%a %b %d %Y')"
cat > ChangeLog.md <<EOF
* ${DATE} ${GITHUB_USERNAME} <${GITHUB_EMAIL}> 0.1.0.0
- Initial RPM release
EOF
```
#### 4. Конфигурация CPack (CPackConfig.cmake)
Файл настроен для генерации пакетов TGZ, DEB, RPM:
```cmake
include(InstallRequiredSystemLibraries)
set(CPACK_PACKAGE_CONTACT ${GITHUB_EMAIL})
set(CPACK_PACKAGE_VERSION ${PRINT_VERSION})
set(CPACK_RPM_PACKAGE_NAME "print-devel")
set(CPACK_DEBIAN_PACKAGE_NAME "libprint-dev")
include(CPack)
```
#### 5. Сборка и упаковка
```bash
cmake -H. -B_build
cd _build
cpack -G "TGZ"
```
Cоздан архив print-0.1.0.0-Linux.tar.gz
#### 6. Отправка на GitHub
```bash
git add .
git commit -m "added cpack config"
git tag v0.1.0.0
git push origin main —tags
```

### Часть 2. Homework: Создание и упаковка приложения solver
#### 1. Структура проекта
```text
solver/
├── app/
│   ├── CMakeLists.txt
│   └── main.cpp
├── formatter_ex/
│   ├── CMakeLists.txt
│   ├── formatter.hpp
│   └── formatter.cpp
├── solver_lib/
│   ├── CMakeLists.txt
│   ├── solver.hpp
│   └── solver.cpp
├── CMakeLists.txt
└── CpackConfig.cmake
```
#### 2. Библиотека formatter_ex
Обеспечивает форматирование строк:
```cpp
// formatter.hpp
std::string format(const std::string& text);

// formatter.cpp
std::string format(const std::string& text) {
    return "Formatted: " + text;
}
```
#### 3. Библиотека solver_lib
Решает квадратное уравнение:
```cpp
std::vector<double> solve(double a, double b, double c) {
    double d = b*b - 4*a*c;
    if (d < 0) return {};
    if (d == 0) return {-b / (2*a)};
    return {(-b + sqrt(d)) / (2*a), (-b - sqrt(d)) / (2*a)};
}
```
#### 4. CMakeLists.txt для приложения
```cmake
add_subdirectory(../formatter_ex formatter_ex_build)
add_subdirectory(../solver_lib solver_lib_build)
add_executable(solver main.cpp)
target_link_libraries(solver formatter solver_lib)
```
#### 5. Настройка CPack для solver
```cmake
set(CPACK_GENERATOR "TGZ;DEB")
set(CPACK_PACKAGE_NAME "solver-app")
set(CPACK_PACKAGE_VERSION "1.0.0")
include(CPack)
```
#### 6. Сборка и упаковка приложения
```bash
mkdir build && cd build
cmake ../app -DBUILD_TESTS=OFF
cmake --build .
cpack -G "TGZ"
cpack -G "DEB"
```
Cозданы пакеты solver-app-1.0.0-Linux.tar.gz и .deb
