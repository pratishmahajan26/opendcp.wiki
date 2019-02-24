opendcp install:

Step 1--> make below Changes:

diff --git a/CMakeLists.txt b/CMakeLists.txt
index 9b31a0e..0805d15 100644
--- a/CMakeLists.txt
+++ b/CMakeLists.txt
@@ -31,11 +31,7 @@ OPTION(DEB             "Create DEB package" OFF)
 #-------------------------------------------------------------------------------
 
 #--check 32 or 64-bit-----------------------------------------------------------
-IF(CMAKE_SIZEOF_VOID_P MATCHES "8")
     SET(HOST_ARCH x86_64)
-ELSE()
-    SET(HOST_ARCH i686)
-ENDIF()
 SET(TARGET_ARCH ${HOST_ARCH})
 #-------------------------------------------------------------------------------
 
@@ -84,13 +80,7 @@ SET(PREFIX_ARG --prefix=${PREFIX})
 #-------------------------------------------------------------------------------
 
 #--inlcude os specific----------------------------------------------------------
-IF (APPLE)
     INCLUDE("toolchains/osx.cmake")
-ELSEIF(WIN32)
-    INCLUDE("toolchains/win32.cmake")
-ELSE()
-    INCLUDE("toolchains/linux.cmake")
-ENDIF()
 #-------------------------------------------------------------------------------
 
 MESSAGE(STATUS)
diff --git a/contrib/CMakeLists.txt b/contrib/CMakeLists.txt
index 9163b43..496964d 100644
--- a/contrib/CMakeLists.txt
+++ b/contrib/CMakeLists.txt
@@ -168,7 +168,7 @@ IF(COMPILE_TIFF)
         PATCH_COMMAND patch -d <SOURCE_DIR> -p0 -t -N < ${PROJECT_SOURCE_DIR}/contrib/libtiff-4.0.0.patch
         CONFIGURE_COMMAND ${CONFIGURE} ${PREFIX_ARG} ${AUTO_CFLAGS} ${AUTO_CXXFLAGS} ${AUTO_LDFLAGS}
                           --disable-dependency-tracking --enable-static=yes --enable-shared=no
-                          --enable-jpeg=no
+                          --enable-jpeg=no --disable-zstd
         BUILD_COMMAND ${MAKE} -f <SOURCE_DIR>/Makefile
         INSTALL_COMMAND ${INSTALL} -f <SOURCE_DIR>/Makefile install ${INSTALL_DIR}
 )


Step 2-->
---->app.c:17:10: fatal error: 'openssl/evp.h' file not found
brew install openssl
$ cd /usr/local/include 
$ ln -s ../opt/openssl/include/openssl .

fatal error: 'openssl/aes.h' file not found
sudo env LDFLAGS="-L$(brew --prefix openssl)/lib" CFLAGS="-I$(brew --prefix openssl)/include" pip install cryptography

Step 3-->
git clone https://github.com/matthewharvey/opendcp.git
git pull https://github.com/tmeiczin/opendcp.git
merge if it asks

brew install libtiff

Step 4-->
--->Way worked at my end:
cd /opendcp/libasdcp
ln -s /usr/local/opt/openssl/include/openssl/ .
----openssl directory softlink will be created inside libascp and it will work like a charm after running make again
export this in the terminal before make in order to get rid of below error
export LIBRARY_PATH=$LIBRARY_PATH:/usr/local/opt/openssl/lib/ :

[ 88%] Linking CXX executable opendcp_extract
ld: library not found for -lssl
clang: error: linker command failed with exit code 1 (use -v to see invocation)

Step 5-->
cmake -DENABLE_GUI=OFF ../opendcp/

Step 5-->
make

Step 6-->
make install


For below error create dir doc in /usr/loc/ and sudo chmod -R 777 doc :
CMake Error at packages/cmake_install.cmake:36 (file):
  file INSTALL cannot make directory "/usr/local/doc/licenses": No such file

