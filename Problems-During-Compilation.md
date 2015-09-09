This page collects information about errors during compilation of Impala,
along with their solutions.

You can minimize issues by following the instructions in:
- [Build-prerequisites](https://github.com/cloudera/Impala/wiki/Build-prerequisites)
- [How to build Impala](https://github.com/cloudera/Impala/wiki/How-to-build-Impala)

This page is here to allow users find through search engines when looking up compilation errors.

Issue: Compilation error

    db_berkeley.c:106:8: error: too few arguments to function '(*mbdb)->open'
      ret = (*mbdb)->open(*mbdb, path, NULL, DB_HASH, flags, 0660);

Summary:
thirdparty/cyrus-sasl required depends on berkeley db version 4,
but doesn't verify the version if another (v5) is installed.

Solution: 
install the db4 dependencies, as described in [Bulding Preqrequisites].

Issue: I've got a system llvm!=3.3 installed, how do I tell Impala to use another location.
Solution:
Edit `cmake_modules/FindLlvm.cmake` and set LLVM_ROOT to of your llvm-3.3 install, with:

 set(LLVM_ROOT /path/to/installed/llvm.3.3) 

Issue: Compilation error about missing symbols

    undefined reference to `_Ux86_64_getcontext'
    undefined reference to `_ULx86_64_init_local'
    undefined reference to `_ULx86_64_step'
    undefined reference to `_ULx86_64_get_reg'

Summary:
The static version of the Impala libaries link (also statically) against glog, without
linking the libunwond, which is a private dependency of glog. See https://github.com/google/glog/issues/57
(related but seperat issuee, because Impala doesn't make use of the .pc file provided by glog)

Solution:
Edit `be/CMakeLists.txt` and add "unwind" as a linked library after the "glogstatic" entry 
to the `IMPALA_LINK_LIBS` variable.

# issue: Compilation Error

    CMakeFiles/instruction-counter-test.dir/instruction-counter-test.cc.o: In function `testing::AssertionResult testing::internal::CmpHelperEQ<int, int>(char const*, char const*, int const&, int const&)':
    Impala/thirdparty/gtest-1.6.0/include/gtest/gtest.h:1328: undefined reference to `testing::internal::EqFailure(char const*, char const*, testing::internal::String const&, testing::internal::String const&, bool)'

Summary: 
Impala vendors thirdparty/gtest-1.6.0 but part of it make use of API calls introduced in gtest-1.7.0.
If your system has gtest-1.7.0 installed, you may not see this.

Solution:
Install gtest-1.7.0 system-wide, clean and build or, replace the contents of the thirdparty/gtest-1.6.0
directory with gtest-1.7.0 (or rename the directory and fix up the Cmake path).
 
Issue: Ompala complains about llvm version being 3.3svn, not 3.3

Summary:
You compiled llvm 3.3 using the cmake system instead of the configure script.

Solution:
use the configure script, as per build instructions. 

Issue: Compilation Error

../../build/debug/codegen/libCodeGen.a(llvm-codegen.cc.o ):( data.rel.ro_ZTIN4llvm18ValueMapCallbackVHIPKNS_5ValueENS_6WeakVHENS_14ValueMapConfigIS3_EEEE[_ZTIN4llvm18ValueMapCallbackVHIPKNS_5ValueENS_6WeakVHENS_14ValueMapConfigIS3_EEEE]+0x10):  undefined reference to `typeinfo for llvm::CallbackVH'

Summary: 
Compiling Impala requires an LLVM compiled with RTTI support, as per instructions.
If you use CMake instead of configure, running make with the WITH_RTTI=1 argument will 
not actually include rtti in the build. 

Solution:
Compile llvm with `make WITH_RTTI=1`. Use configure scriipt and not Cmake.
You can verify whether a library contains typeinfo using (c++filt is c++ name demangler 
available on fedora 22 and others), with:
    nm <some_lib>.a  | cut -b20- | c++filt | grep -i 'typeinfo'

If the output isn't empty, the library has typeinfo information/
 
