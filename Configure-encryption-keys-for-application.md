## Prerequisites 

As we don't store encryption keys in properties (which is obviously considered insecure) we know support a possibility to configure encryption keys using command line args. 

Proceed to topics below to configure that correctly.

## Encryption key

When you are running the application you need to pass a command line argument `-Dencryption.key=<enc_key>`.

In IDEA you can Edit Configuration of the Spring application by adding a VM option to the launch.

## JWT Encryption key

When you are running the application you need to pass a command line argument `-Dsecurity.encryptionKeyJwt=<enc_key>`.

In IDEA you can Edit Configuration of the Spring application by adding a VM option to the launch.

![](https://eignatik.space/wp-content/uploads/2019/08/Screenshot-2019-08-06-at-21.05.52.png)

![](https://eignatik.space/wp-content/uploads/2019/08/Screenshot-2019-08-06-at-21.06.05.png)