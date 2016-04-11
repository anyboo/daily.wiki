### 编译部分
-  **vcproject工程编译**  
-  **boringssl 编译**     
 Q1. boringssl vs2013编译遇到X509_NAME定义冲突（wincrypt.h vs x509.h) 

```cpp
typedef struct X509_name_st X509_NAME; vs #define X509_NAME     ((LPCSTR) 7)
```  

SOLUTION: 
  1. 增加工程的WIN32_LEAN_AND_MEAN预定义，避免include wincrypt.h   
  2. X509_CERT_AUX声明C编译器无法编译过，提取声明到函数头部。
```cpp
index fb7172b..dd90fb1 100644
--- a/crypto/x509/x_x509a.c
+++ b/crypto/x509/x_x509a.c
@@ -133,10 +133,11 @@ unsigned char *X509_keyid_get0(X509 *x, int *len)
 
 int X509_add1_trust_object(X509 *x, ASN1_OBJECT *obj)
 {
+	X509_CERT_AUX *aux = NULL;
 	ASN1_OBJECT *objtmp = OBJ_dup(obj);
 	if (objtmp == NULL)
 		goto err;
-	X509_CERT_AUX *aux = aux_get(x);
+	aux = aux_get(x);
 	if (aux->trust == NULL)
 		{
 		aux->trust = sk_ASN1_OBJECT_new_null();
@@ -154,10 +155,11 @@ err:
 
 int X509_add1_reject_object(X509 *x, ASN1_OBJECT *obj)
 {
+	X509_CERT_AUX *aux = NULL;
 	ASN1_OBJECT *objtmp = OBJ_dup(obj);
 	if (objtmp == NULL)
 		goto err;
-	X509_CERT_AUX *aux = aux_get(x);
+	aux = aux_get(x);
 	if (aux->reject == NULL)
 		{
 		aux->reject = sk_ASN1_OBJECT_new_null();
```

 2. use Ninja compiler  
`1. error at configure and generate makefile `  
cmake error : no CMAKE_C_COMPILER could be found.      
cmake error : no CMAKE_CXX_COMPILER could be found.  
`set the path of compiler's execution.`   
cmake error : no CMAKE_ASM_NASM_COMPILER could be found.  

| compiler | configure | makefile |  
| --- | --- | --- |  
| ninja | ninja makefile| makefile.ninja |



[github](http://github.com)
*  z library compilation
```
Question:
error C4996: 'write': The POSIX name for this item is deprecated. Instead, use the ISO C++ conformant name: _write. See online help for details.
1>          c:\program files (x86)\microsoft visual studio 12.0\vc\include\io.h(342) : see declaration of 'write'
```
add _CRT_SECURE_NO_WARNINGS on preprocessor definitions tab
*  libprotocol依赖库编译