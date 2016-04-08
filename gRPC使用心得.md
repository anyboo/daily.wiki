### 编译部分
*  vcproject工程编译
*  boringssl 编译
  1. boringssl vs2013编译遇到X509_NAME定义冲突（wincrypt.h vs x509.h)
`typedef struct X509_name_st X509_NAME;` vs `#define X509_NAME     ((LPCSTR) 7)

  2. use Ninja compiler

     cmake error : no CMAKE_C_COMPILER could be found.

     cmake error : no CMAKE_CXX_COMPILER could be found.

     cmake error : no CMAKE_ASM_NASM_COMPILER could be found.


*  libprotocol依赖库编译