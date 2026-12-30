CMAKE_MINIMUM_REQUIRED(VERSION 3.18 FATAL_ERROR)

# nvcc writes wrong paths into its dependency files for includes given by a macro
# (#include THC_GENERIC_FILE), and make then recompiles every .cu file on every run.
# So let CMake work out the dependencies of the makefile generators itself.
# This has to be set before the languages are enabled.
SET(CMAKE_DEPENDS_USE_COMPILER FALSE)

PROJECT(cutorch C CXX CUDA)

# CUDA backend for Torch: needs the NVIDIA CUDA toolkit to build and an NVIDIA GPU to run.

SET(CMAKE_CXX_STANDARD 14)
SET(CMAKE_CUDA_STANDARD 14)
SET(CMAKE_POSITION_INDEPENDENT_CODE ON)
IF(NOT CMAKE_BUILD_TYPE)
  SET(CMAKE_BUILD_TYPE Release)
ENDIF()

INCLUDE(${CMAKE_INSTALL_PREFIX}/share/cmake/torch/TorchConfig.cmake)
INCLUDE(${CMAKE_INSTALL_PREFIX}/cmake/lua-config.cmake)

INCLUDE_DIRECTORIES("${LUA_INCDIR}")
LINK_DIRECTORIES("${LUA_LIBDIR}")

# half precision tensors (torch.CudaHalfTensor)
ADD_DEFINITIONS(-DTH_GENERIC_USE_HALF=1 -DCUDA_HAS_FP16=1 -D__CUDA_NO_HALF_OPERATORS__)

IF(MSVC)
  ADD_DEFINITIONS(-D_CRT_SECURE_NO_DEPRECATE=1)
ELSE()
  SET(CMAKE_C_FLAGS "-std=c99 -Werror=implicit-function-declaration ${CMAKE_C_FLAGS}")
ENDIF()

ADD_SUBDIRECTORY(lib/THC)

INCLUDE_DIRECTORIES(BEFORE "${CMAKE_CURRENT_BINARY_DIR}/lib/THC")
INCLUDE_DIRECTORIES("${CMAKE_CURRENT_SOURCE_DIR}/lib/THC")
INCLUDE_DIRECTORIES("${CMAKE_CURRENT_SOURCE_DIR}/torch")
INCLUDE_DIRECTORIES(${CUDAToolkit_INCLUDE_DIRS})

SET(src Storage.c init.c Tensor.c TensorMath.c TensorOperator.c torch/utils.c)
SET(luasrc init.lua Tensor.lua FFI.lua test/test.lua)

ADD_DEFINITIONS(-DHAS_LUAL_SETFUNCS)

ADD_TORCH_WRAP(cudatensormathwrap TensorMath.lua)

ADD_TORCH_PACKAGE(cutorch "${src}" "${luasrc}")
TARGET_LINK_LIBRARIES(cutorch luaT THC TH ${LUALIB})
