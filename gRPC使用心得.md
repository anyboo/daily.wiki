### 编译部分
*  vcproject工程编译
*  boringssl 编译
  1. boringssl vs2013编译遇到X509_NAME定义冲突（wincrypt.h vs x509.h)
`typedef struct X509_name_st X509_NAME;` vs `#define X509_NAME     ((LPCSTR) 7)

  解决：

*  libprotocol依赖库编译