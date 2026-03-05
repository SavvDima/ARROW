cmake_minimum_required(VERSION 3.16)
project(ArrowImGui)

set(CMAKE_CXX_STANDARD 17)

# Укажите ПРАВИЛЬНЫЙ п"main.cpp"новке OCCT
# Например: "C:/OCCT/opencascade-7.8.0-vc14-64"
set(OCCT_DIR "ПУТЬ/К/OCCT" CACHE PATH "Path to OpenCASCADE")

# Найти OpenCASCADE. Этот модуль должен быть предоставлен самим OCCT
# или найден в системе. Иногда требуется find_package(OpenCASCADE REQUIRED)
# Вместо этого часто проще указать пути вручную, если стандартный поиск не работает.
# Ниже пример ручного указания:

# Путь к заголовочным файлам OCCT
include_directories(${OCCT_DIR}/inc)

# Путь к библиотекам OCCT
link_directories(${OCCT_DIR}/win64/vc14/lib) # Или ваша архитектура/компилятор

# Найти библиотеки для ImGui, GLFW, spdlog
# (Предполагается, что они лежат в подпапках проекта)
add_subdirectory(glfw)
add_subdirectory(imgui)
# spdlog обычно не требует сборки, достаточно подключить заголовки
include_directories(spdlog/include)

# Ваш файл main.cpp
add_executable(${PROJECT_NAME} main.cpp)

# Связать все библиотеки
# Список библиотек OCCT может быть длинным: TKernel, TKMath, TKG2d, TKG3d, TKGeomBase,
# TKGeomAlgo, TKBRep, TKPrim, TKTopAlgo, TKService, TKV3d, TKOpenGl и т.д.
target_link_libraries(${PROJECT_NAME}
    glfw
    imgui
    ${OCCT_LIBRARIES} # Если find_package сработает
    # Или список вручную:
    # debug TKernel.lib TKMath.lib ... 
    # optimized TKernel.lib TKMath.lib ...
)