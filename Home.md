個人メモ置き場

### Cmake

#### pkg-config  
Unixにおいて，ライブラリを利用する際に必要となる各種フラグやパス等を、共通したインターフェースで提供でするための手段．  
Cmakeとは本来関係がないが，これにライブラリを登録すると，cmakeから容易に利用できる．  
##### ライブラリの追加方法  
基本的には/usr/lib/pkgconfigに，pkgname.pcファイルを作成する．  
```
prefix=/usr/local
exec_prefix=${prefix}
libdir=${prefix}/lib
includedir=${prefix}/include

Name: pkgname
Description: pkgname
Version: 1.0.0
Libs: -L${libdir} -lgtest -lpthread
Cflags: -I${includedir}
```
includedirにライブラリのincludeフォルダ内のファイル，libdirに指定した場所に，lib*.aを配置する．  
