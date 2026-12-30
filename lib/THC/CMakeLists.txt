# THC: the CUDA tensor library, from PyTorch v0.4.0 (aten/src/THC), built for Lua Torch.
# Expects the parent project to have included TorchConfig.cmake and enabled the CUDA language.

FIND_PACKAGE(CUDAToolkit REQUIRED)
MESSAGE(STATUS "CUDA toolkit version: ${CUDAToolkit_VERSION}")

OPTION(NDEBUG "disable asserts (WARNING: this may result in invalid memory accesses)")
IF(NOT NDEBUG)
  FOREACH(v CMAKE_C_FLAGS_RELEASE CMAKE_CXX_FLAGS_RELEASE CMAKE_CUDA_FLAGS_RELEASE)
    STRING(REPLACE "-DNDEBUG" "" ${v} "${${v}}")
    STRING(REPLACE "/DNDEBUG" "" ${v} "${${v}}")
  ENDFOREACH()
ENDIF()

# MAGMA (GPU LAPACK) is optional: without it gesv, gels, syev and so on raise an error when called.
FIND_PATH(MAGMA_INCLUDE_DIR magma.h HINTS ENV MAGMA_HOME PATH_SUFFIXES include)
FIND_LIBRARY(MAGMA_LIBRARIES magma HINTS ENV MAGMA_HOME PATH_SUFFIXES lib)
IF(MAGMA_INCLUDE_DIR AND MAGMA_LIBRARIES)
  SET(USE_MAGMA 1)
  ADD_DEFINITIONS(-DMAGMA_V2)
  INCLUDE_DIRECTORIES(${MAGMA_INCLUDE_DIR})
  MESSAGE(STATUS "Compiling with MAGMA support: ${MAGMA_LIBRARIES}")
ELSE()
  MESSAGE(STATUS "MAGMA not found. Compiling without MAGMA support")
ENDIF()

INCLUDE_DIRECTORIES("${CMAKE_CURRENT_SOURCE_DIR}")
INCLUDE_DIRECTORIES("${CMAKE_CURRENT_BINARY_DIR}")
CONFIGURE_FILE(THCGeneral.h.in "${CMAKE_CURRENT_BINARY_DIR}/THCGeneral.h")

SET(src
  THCCachingAllocator.cpp
  THCCachingHostAllocator.cpp
  THCGeneral.cpp
  THCStorageCopy.cpp
  THCStream.cpp
  THCTensor.cpp
  THCTensorCopy.cpp
  THCTensorRandom.cpp
  THCThreadLocal.cpp
  )

SET(src-cuda
  THCReduceApplyUtils.cu
  THCBlas.cu
  THCSleep.cu
  THCStorage.cu
  THCStorageCopy.cu
  THCTensor.cu
  THCTensorCopy.cu
  THCTensorMath.cu
  THCTensorMathBlas.cu
  THCTensorMathMagma.cu
  THCTensorMathPairwise.cu
  THCTensorMathReduce.cu
  THCTensorMathScan.cu
  THCTensorIndex.cu
  THCTensorConv.cu
  THCTensorRandom.cu
  THCTensorScatterGather.cu
  THCTensorTopK.cu
  THCTensorSort.cu
  THCTensorTypeUtils.cu
  THCSortUtils.cu
  THCTensorMode.cu
  THCHalf.cu
  )

# Files that are split by type because they take long to compile. They are written to the
# build folder and include the sources by their full path.
FOREACH(THC_TYPE Byte Char Short Int Long Half Float Double)
  FOREACH(THC_FILE TensorSort TensorMathCompareT TensorMathPointwise TensorMathCompare TensorMathReduce TensorMasked)
    SET(gen "${CMAKE_CURRENT_BINARY_DIR}/generated/THC${THC_FILE}${THC_TYPE}.cu")
    FILE(WRITE "${gen}.in"
         "#include \"${CMAKE_CURRENT_SOURCE_DIR}/THC${THC_FILE}.cuh\"\n#include \"${CMAKE_CURRENT_SOURCE_DIR}/generic/THC${THC_FILE}.cu\"\n#include \"${CMAKE_CURRENT_SOURCE_DIR}/THCGenerate${THC_TYPE}Type.h\"\n")
    CONFIGURE_FILE("${gen}.in" "${gen}" COPYONLY)
    LIST(APPEND src-cuda "${gen}")
  ENDFOREACH()
ENDFOREACH()

ADD_LIBRARY(THC SHARED ${src} ${src-cuda})
TARGET_LINK_LIBRARIES(THC TH CUDA::cudart CUDA::cublas CUDA::curand CUDA::cusparse)
IF(USE_MAGMA)
  TARGET_LINK_LIBRARIES(THC ${MAGMA_LIBRARIES})
ENDIF()

INSTALL(TARGETS THC
  RUNTIME DESTINATION "${Torch_INSTALL_BIN_SUBDIR}"
  LIBRARY DESTINATION "${Torch_INSTALL_LIB_SUBDIR}"
  ARCHIVE DESTINATION "${Torch_INSTALL_LIB_SUBDIR}")

FILE(GLOB thc_headers *.h *.cuh)
INSTALL(FILES ${thc_headers} ${CMAKE_CURRENT_BINARY_DIR}/THCGeneral.h
        DESTINATION "${Torch_INSTALL_INCLUDE_SUBDIR}/THC")
FILE(GLOB thc_generic generic/*)
INSTALL(FILES ${thc_generic} DESTINATION "${Torch_INSTALL_INCLUDE_SUBDIR}/THC/generic")
