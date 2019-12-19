# Generate the baselines

## Create the baseline cases
```bash
asdf
```

## Change compiler flags to -O0

```bash
cd sp1vfast2d_baseline
```

Now change `Macros.cmake` from:

```cmake
 70 if("${COMPILER}" STREQUAL "gnu")
 71   set(LDFLAGS "${LDFLAGS} -L$ENV{NETCDF_C_PATH}/lib -lnetcdf -L$ENV{NETCDF_FORTRAN_PATH}/lib -lnetcdff -L$ENV{ESSL_PATH}/lib64 -lessl -L$ENV{NETLIB_LAPACK_PATH}/lib -llapack")
 72   set(CPPDEFS "${CPPDEFS}  -DFORTRANUNDERSCORE -DNO_R16 -DCPRGNU")
 73   if("${compile_threaded}" STREQUAL "TRUE")
 74     set(CFLAGS "${CFLAGS}  -fopenmp")
 75   endif()
 76   if("${MODEL}" STREQUAL "csm_share")
 77     set(CFLAGS "${CFLAGS}  -std=c99")
 78   endif()
 79   if("${compile_threaded}" STREQUAL "TRUE")
 80     set(FFLAGS "${FFLAGS}  -fopenmp")
 81   endif()
 82   if("${DEBUG}" STREQUAL "TRUE")
 83     set(FFLAGS "${FFLAGS}  -g -Wall -Og -fbacktrace -fcheck=bounds -ffpe-trap=invalid,zero,overflow")
 84     set(CFLAGS "${CFLAGS}  -g -Wall -Og -fbacktrace -fcheck=bounds -ffpe-trap=invalid,zero,overflow")
 85   endif()
 86   if("${DEBUG}" STREQUAL "FALSE")
 87     set(FFLAGS "${FFLAGS}  -O")
 88     set(FFLAGS "${FFLAGS}  -O2")
 89     set(CFLAGS "${CFLAGS}  -O")
 90     set(CFLAGS "${CFLAGS}  -O2")
 91   endif()
 92   if("${MODEL}" STREQUAL "cism")
 93     set(CMAKE_OPTS "${CMAKE_OPTS}  -D CISM_GNU=ON")
 94   endif()
 95   if("${compile_threaded}" STREQUAL "TRUE")
 96     set(LDFLAGS "${LDFLAGS}  -fopenmp")
 97   endif()
 98   if("${MPILIB}" STREQUAL "!mpi-serial")
 99     set(LDFLAGS "${LDFLAGS}  -L$ENV{PNETCDF_PATH}/lib -lpnetcdf -L$ENV{HDF5_PATH}/lib -lhdf5_hl -lhdf5")
100   endif()
101 endif()
```

To:

```cmake
 70 if("${COMPILER}" STREQUAL "gnu")
 71   set(LDFLAGS "${LDFLAGS} -L$ENV{NETCDF_C_PATH}/lib -lnetcdf -L$ENV{NETCDF_FORTRAN_PATH}/lib -lnetcdff -L$ENV{ESSL_PATH}/lib64 -lessl -L$ENV{NETLIB_LAPACK_PATH}/lib -llapack")
 72   set(CPPDEFS "${CPPDEFS}  -DFORTRANUNDERSCORE -DNO_R16 -DCPRGNU")
 73   if("${compile_threaded}" STREQUAL "TRUE")
 74     set(CFLAGS "${CFLAGS}  -fopenmp")
 75   endif()
 76   if("${MODEL}" STREQUAL "csm_share")
 77     set(CFLAGS "${CFLAGS}  -std=c99")
 78   endif()
 79   if("${compile_threaded}" STREQUAL "TRUE")
 80     set(FFLAGS "${FFLAGS}  -fopenmp")
 81   endif()
 82   if("${DEBUG}" STREQUAL "TRUE")
 83     set(FFLAGS "${FFLAGS}  -g -Wall -Og -fbacktrace -fcheck=bounds -ffpe-trap=invalid,zero,overflow")
 84     set(CFLAGS "${CFLAGS}  -g -Wall -Og -fbacktrace -fcheck=bounds -ffpe-trap=invalid,zero,overflow")
 85   endif()
 86   if("${DEBUG}" STREQUAL "FALSE")
 87     set(FFLAGS "${FFLAGS}  -O0")
 88     set(FFLAGS "${FFLAGS}  -O0")
 89     set(CFLAGS "${CFLAGS}  -O0")
 90     set(CFLAGS "${CFLAGS}  -O0")
 91   endif()
 92   if("${MODEL}" STREQUAL "cism")
 93     set(CMAKE_OPTS "${CMAKE_OPTS}  -D CISM_GNU=ON")
 94   endif()
 95   if("${compile_threaded}" STREQUAL "TRUE")
 96     set(LDFLAGS "${LDFLAGS}  -fopenmp")
 97   endif()
 98   if("${MPILIB}" STREQUAL "!mpi-serial")
 99     set(LDFLAGS "${LDFLAGS}  -L$ENV{PNETCDF_PATH}/lib -lpnetcdf -L$ENV{HDF5_PATH}/lib -lhdf5_hl -lhdf5")
100   endif()
101 endif()
```

