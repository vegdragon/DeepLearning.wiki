# MacOS - fashion_mnist.load_data() failed to download the data (CERTIFICATE_VERIFY_FAILED)
Error message:<br>
<urlopen error [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1045)><br><br>
Solution: [link](https://github.com/tensorflow/tensorflow/issues/10779#issuecomment-309134512)
```
Run this cmd in the shell,
/Applications/Python\ 3.7/Install\ Certificates.command
```