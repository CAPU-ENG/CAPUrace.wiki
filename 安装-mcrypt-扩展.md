我们都知道 php 有很多很多扩展，比如 gd 什么的，它们丰富了 php 的功能。  
扩展有两种安装方式，动态和静态，和动态链接静态链接相对应，动态安装的好处是灵活，可以随时启用或禁用扩展，但是效率会低一点。比如装一个 mcrypt，我们希望不要重新编译 php，就用动态方式安装了。  

## 准备工作
安装 Xcode。  
准备好 php 的开发文件，这可以通过在命令行里输入 `xcode-select --install` 做到。
下载 [libmcrypt](http://sourceforge.net/projects/mcrypt/files/Libmcrypt/2.5.8/libmcrypt-2.5.8.tar.gz/download) 并解压 。下载 [php](http://www.opensource.apple.com/tarballs/apache_mod_php/apache_mod_php-93.tar.gz)并解压。

## 安装
先安装 libmcrypt

    $ cd libmcrypt-2.5.8
    $ ./configure
    $ make
    $ sudo make install

然后安装 mcrypt 扩展

    $ cd apache_mod_php-93
    $ tar xjf php-5.5.14.tar.bz2  //有点慢
    $ cd php-5.5.14
    $ for f in MacOSX_build.patch iconv.patch pear.patch phar.patch; do patch -lp1 &lt; ../patches/$f; done;
    $ cd ext/mcrypt/
    $ phpize
    $ ./configure
    $ make
    $ sudo make install

编辑 php.ini，加入下面一行 `extension=/usr/lib/php/extensions/no-debug-non-zts-20121212/mcrypt.so`。
重启 apache。应该就好了。