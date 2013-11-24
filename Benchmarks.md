Software protection is inevitably linked with increased code size and slower performances. On this page, we publish benchmarks for various combinations of compilation flags.

## OpenSSL

[OpenSSL](http://www.openssl.org) is the most widely deployed open-source cryptographic toolkit. 

* OpenSSL 1.0.1e, compiled with no obfuscation and standard compilation flags, C-only 64-bit implementations, run on an Intel Core i7 clocked @ 2.4 GHz under Mac OS X 10.8.5. 

  * Size of `libcrypto.a`: 3'371'184 bytes
  * Size of `libssl.a`   :   592'336 bytes 

```
OpenSSL 1.0.1e 11 Feb 2013
built on: Sun Nov 24 14:05:43 CET 2013
options:bn(64,64) rc4(ptr,char) des(idx,cisc,16,int) aes(partial) idea(int) blowfish(idx) 
compiler: obfuscator-llvm/working_branch/obfuscator-llvm/build/bin/Release/clang -DOPENSSL_THREADS -D_REENTRANT -DDSO_DLFCN -DHAVE_DLFCN_H -arch x86_64 -O3 -DL_ENDIAN -Wall
The 'numbers' are in 1000s of bytes per second processed.
type             16 bytes     64 bytes    256 bytes   1024 bytes   8192 bytes
mdc2             10450.82k    12748.52k    13755.33k    14005.93k    14203.12k
md4              27248.45k    96638.50k   279214.93k   519984.13k   700391.42k
md5              23552.89k    78022.21k   202613.08k   337656.15k   412469.93k
hmac(md5)        37069.81k   111016.13k   251370.41k   362646.87k   420926.81k
sha1             21413.18k    66064.49k   148607.83k   235136.09k   290766.85k
rmd160           21309.08k    67215.81k   164454.49k   247258.45k   292099.41k
rc4             332297.13k   351840.43k   365429.42k   357199.19k   357253.12k
des cbc          64811.63k    66126.78k    67803.31k    67692.20k    66671.96k
des ede3         24516.60k    24958.23k    25100.03k    25250.47k    25171.29k
idea cbc         73158.38k    74576.09k    75967.66k    77267.09k    77381.63k
seed cbc         71983.39k    72445.91k    73584.21k    73431.38k    72663.04k
rc2 cbc          37102.64k    37653.50k    37897.73k    38077.44k    38180.18k
blowfish cbc    101456.64k   106090.73k   107352.06k   108227.93k   109370.05k
cast cbc        104081.62k   107719.83k   108543.74k   110250.33k   110968.83k
aes-128 cbc     166374.77k   170936.25k   172209.66k   174535.00k   172725.59k
aes-192 cbc     142979.93k   145100.86k   147934.55k   148022.27k   147606.19k
aes-256 cbc     125551.18k   129374.66k   132039.51k   126946.65k   131402.41k
camellia-128 cbc   130709.78k   132506.03k   130935.47k   132316.16k   132169.73k
camellia-192 cbc   101994.55k   103848.41k   102466.70k   102450.86k   101749.54k
camellia-256 cbc   100849.56k   102087.04k   102309.84k   103865.34k   103563.26k
sha256           20026.40k    48390.78k    85548.71k   106697.39k   113885.18k
sha512           16267.34k    64235.24k   112194.30k   167185.07k   190887.25k
whirlpool        24057.77k    50450.56k    81417.47k    96423.59k   102064.13k
aes-128 ige     161647.38k   170119.85k   169633.88k   171347.63k   169571.67k
aes-192 ige     140363.04k   143451.52k   145919.66k   143633.41k   144673.45k
aes-256 ige     121747.67k   124857.30k   126876.67k   128619.52k   132461.91k
ghash           177742.12k   185119.59k   186870.33k   187124.05k   189964.29k
                  sign    verify    sign/s verify/s
rsa  512 bits 0.000182s 0.000014s   5493.4  70164.1
rsa 1024 bits 0.000886s 0.000039s   1129.0  25898.6
rsa 2048 bits 0.005149s 0.000122s    194.2   8182.1
rsa 4096 bits 0.032712s 0.000440s     30.6   2272.5
                  sign    verify    sign/s verify/s
dsa  512 bits 0.000170s 0.000162s   5873.6   6159.2
dsa 1024 bits 0.000437s 0.000481s   2290.4   2079.4
dsa 2048 bits 0.001388s 0.001623s    720.7    616.3
                              sign    verify    sign/s verify/s
 160 bit ecdsa (secp160r1)   0.0001s   0.0006s   7518.7   1807.3
 192 bit ecdsa (nistp192)   0.0001s   0.0005s   7684.5   1967.0
 224 bit ecdsa (nistp224)   0.0002s   0.0008s   5680.4   1277.1
 256 bit ecdsa (nistp256)   0.0002s   0.0008s   5232.3   1260.6
 384 bit ecdsa (nistp384)   0.0004s   0.0016s   2776.4    610.6
 521 bit ecdsa (nistp521)   0.0006s   0.0031s   1602.5    319.6
 163 bit ecdsa (nistk163)   0.0002s   0.0010s   4134.3    981.4
 233 bit ecdsa (nistk233)   0.0004s   0.0015s   2271.4    689.6
 283 bit ecdsa (nistk283)   0.0007s   0.0033s   1482.8    306.8
 409 bit ecdsa (nistk409)   0.0015s   0.0070s    664.6    143.8
 571 bit ecdsa (nistk571)   0.0031s   0.0151s    319.3     66.1
 163 bit ecdsa (nistb163)   0.0002s   0.0011s   4098.4    913.2
 233 bit ecdsa (nistb233)   0.0004s   0.0016s   2277.8    640.4
 283 bit ecdsa (nistb283)   0.0007s   0.0035s   1458.4    286.9
 409 bit ecdsa (nistb409)   0.0015s   0.0078s    659.0    128.6
 571 bit ecdsa (nistb571)   0.0032s   0.0169s    314.2     59.2
                              op      op/s
 160 bit ecdh (secp160r1)   0.0004s   2250.7
 192 bit ecdh (nistp192)   0.0004s   2445.7
 224 bit ecdh (nistp224)   0.0006s   1597.5
 256 bit ecdh (nistp256)   0.0007s   1516.1
 384 bit ecdh (nistp384)   0.0014s    718.7
 521 bit ecdh (nistp521)   0.0026s    388.0
 163 bit ecdh (nistk163)   0.0005s   1962.5
 233 bit ecdh (nistk233)   0.0007s   1379.7
 283 bit ecdh (nistk283)   0.0016s    623.0
 409 bit ecdh (nistk409)   0.0035s    285.9
 571 bit ecdh (nistk571)   0.0074s    135.3
 163 bit ecdh (nistb163)   0.0005s   1840.5
 233 bit ecdh (nistb233)   0.0008s   1291.0
 283 bit ecdh (nistb283)   0.0018s    571.1
 409 bit ecdh (nistb409)   0.0038s    261.6
 571 bit ecdh (nistb571)   0.0084s    118.7
```

* OpenSSL 1.0.1e, compiled with `-mllvm -sub` and standard compilation flags, C-only 64-bit implementations, run on an Intel Core i7 clocked @ 2.4 GHz.

  * Size of `libcrypto.a`: 3'382'600 bytes
  * Size of `libssl.a`   :   594'128 bytes 

```
OpenSSL 1.0.1e 11 Feb 2013
built on: Sun Nov 24 14:37:49 CET 2013
options:bn(64,64) rc4(ptr,char) des(idx,cisc,16,int) aes(partial) idea(int) blowfish(idx) 
compiler: obfuscator-llvm/working_branch/obfuscator-llvm/build/bin/Release/clang -mllvm -sub -DOPENSSL_THREADS -D_REENTRANT -DDSO_DLFCN -DHAVE_DLFCN_H -arch x86_64 -O3 -DL_ENDIAN -Wall
The 'numbers' are in 1000s of bytes per second processed.
type             16 bytes     64 bytes    256 bytes   1024 bytes   8192 bytes
mdc2             10079.43k    12281.02k    13002.58k    13241.69k    13202.77k
md4              25757.02k    88290.47k   247721.64k   474028.78k   646687.40k
md5              20147.98k    65221.23k   182223.70k   297061.38k   373598.89k
hmac(md5)        32945.88k    99261.72k   223352.23k   326418.77k   376141.14k
sha1             20874.20k    63700.71k   149144.32k   225432.92k   267168.43k
rmd160           19813.39k    60037.33k   139963.56k   210720.09k   247209.98k
rc4             332247.90k   356907.56k   371004.76k   376913.51k   373718.50k
des cbc          58760.95k    60434.09k    60455.94k    60237.48k    60730.03k
des ede3         23278.94k    23559.45k    23335.51k    23723.01k    23713.11k
idea cbc         68512.19k    70147.20k    70692.10k    71877.95k    71660.89k
seed cbc         70163.64k    70548.01k    70321.41k    70718.33k    70462.12k
rc2 cbc          35668.01k    35865.09k    36363.18k    36760.92k    36691.97k
blowfish cbc     98102.20k   102211.75k   104066.05k   104230.91k   104090.28k
cast cbc         86433.79k    90988.69k    91086.68k    91380.74k    92072.62k
aes-128 cbc     156821.19k   161432.51k   163689.48k   163353.94k   164645.55k
aes-192 cbc     135056.43k   140828.20k   140690.18k   139946.67k   139378.69k
aes-256 cbc     119601.82k   122727.00k   124001.45k   122870.44k   124248.06k
camellia-128 cbc   124126.27k   125675.67k   126702.34k   123909.80k   125550.59k
camellia-192 cbc    95002.64k    96644.69k    96728.41k    96873.13k    97984.51k
camellia-256 cbc    94947.01k    97460.10k    96943.36k    97002.84k    97752.41k
sha256           19108.26k    44928.41k    78770.94k    99937.96k   105537.54k
sha512           14304.69k    56231.81k    95766.36k   140968.96k   160869.03k
whirlpool        22066.05k    45570.07k    75723.95k    91325.44k    96048.47k
aes-128 ige     150417.87k   158847.17k   162078.29k   162871.30k   161314.13k
aes-192 ige     131627.32k   135542.55k   137612.80k   137676.12k   136915.63k
aes-256 ige     115674.07k   121130.15k   120194.90k   121600.00k   121101.87k
ghash           167145.96k   179007.57k   181323.18k   180864.68k   182435.84k
                  sign    verify    sign/s verify/s
rsa  512 bits 0.000191s 0.000015s   5234.6  67866.9
rsa 1024 bits 0.000910s 0.000041s   1098.5  24574.0
rsa 2048 bits 0.005333s 0.000130s    187.5   7691.9
rsa 4096 bits 0.034364s 0.000469s     29.1   2132.5
                  sign    verify    sign/s verify/s
dsa  512 bits 0.000174s 0.000163s   5741.4   6117.7
dsa 1024 bits 0.000458s 0.000498s   2181.8   2008.6
dsa 2048 bits 0.001441s 0.001680s    694.2    595.1
                              sign    verify    sign/s verify/s
 160 bit ecdsa (secp160r1)   0.0001s   0.0005s   7362.9   1828.0
 192 bit ecdsa (nistp192)   0.0001s   0.0005s   7493.8   1951.7
 224 bit ecdsa (nistp224)   0.0002s   0.0007s   5760.8   1333.5
 256 bit ecdsa (nistp256)   0.0002s   0.0008s   5021.1   1194.8
 384 bit ecdsa (nistp384)   0.0004s   0.0017s   2709.9    587.3
 521 bit ecdsa (nistp521)   0.0006s   0.0033s   1585.9    307.6
 163 bit ecdsa (nistk163)   0.0003s   0.0011s   3968.4    888.6
 233 bit ecdsa (nistk233)   0.0005s   0.0016s   2184.0    631.5
 283 bit ecdsa (nistk283)   0.0007s   0.0035s   1406.5    285.0
 409 bit ecdsa (nistk409)   0.0016s   0.0076s    629.0    131.0
 571 bit ecdsa (nistk571)   0.0033s   0.0165s    301.8     60.8
 163 bit ecdsa (nistb163)   0.0003s   0.0012s   3918.5    836.5
 233 bit ecdsa (nistb233)   0.0005s   0.0017s   2163.5    589.5
 283 bit ecdsa (nistb283)   0.0007s   0.0039s   1389.1    259.6
 409 bit ecdsa (nistb409)   0.0016s   0.0089s    624.6    112.1
 571 bit ecdsa (nistb571)   0.0034s   0.0187s    293.6     53.5
                              op      op/s
 160 bit ecdh (secp160r1)   0.0005s   2100.4
 192 bit ecdh (nistp192)   0.0004s   2306.8
 224 bit ecdh (nistp224)   0.0007s   1500.9
 256 bit ecdh (nistp256)   0.0007s   1358.6
 384 bit ecdh (nistp384)   0.0015s    688.4
 521 bit ecdh (nistp521)   0.0028s    359.2
 163 bit ecdh (nistk163)   0.0006s   1712.8
 233 bit ecdh (nistk233)   0.0008s   1257.1
 283 bit ecdh (nistk283)   0.0018s    558.8
 409 bit ecdh (nistk409)   0.0040s    249.3
 571 bit ecdh (nistk571)   0.0086s    116.0
 163 bit ecdh (nistb163)   0.0006s   1624.2
 233 bit ecdh (nistb233)   0.0008s   1191.0
 283 bit ecdh (nistb283)   0.0019s    525.7
 409 bit ecdh (nistb409)   0.0043s    232.0
 571 bit ecdh (nistb571)   0.0093s    107.2
```


* OpenSSL 1.0.1e, compiled with `-mllvm -bcf` and standard compilation flags, C-only 64-bit implementations, run on an Intel Core i7 clocked @ 2.4 GHz.

  * Size of `libcrypto.a`:  3'395'424 bytes
  * Size of `libssl.a`   :    593'936 bytes 
```
OpenSSL 1.0.1e 11 Feb 2013
built on: Sun Nov 24 15:17:04 CET 2013
options:bn(64,64) rc4(ptr,char) des(idx,cisc,16,int) aes(partial) idea(int) blowfish(idx) 
compiler: obfuscator-llvm/working_branch/obfuscator-llvm/build/bin/Release/clang -mllvm -bcf -DOPENSSL_THREADS -D_REENTRANT -DDSO_DLFCN -DHAVE_DLFCN_H -arch x86_64 -O3 -DL_ENDIAN -Wall
The 'numbers' are in 1000s of bytes per second processed.
type             16 bytes     64 bytes    256 bytes   1024 bytes   8192 bytes
md2                  0.00         0.00         0.00         0.00         0.00 
mdc2             10612.21k    13122.42k    13659.48k    13918.21k    13724.33k
md4              25621.31k    90288.81k   252939.78k   484878.34k   658847.06k
md5              21961.77k    75055.73k   191669.76k   322189.99k   405228.20k
hmac(md5)        34735.02k   105532.37k   239851.95k   352890.88k   411843.90k
sha1             20610.31k    63571.35k   156400.81k   249779.20k   289767.42k
rmd160           20729.90k    65090.65k   154279.94k   233007.79k   272566.95k
rc4             321758.29k   325898.11k   328069.03k   334864.73k   331767.81k
des cbc          60896.67k    62534.55k    62963.63k    63565.48k    62627.84k
des ede3         23366.71k    23747.99k    23638.70k    23388.50k    24109.06k
idea cbc         69217.97k    71003.93k    73387.52k    73095.85k    72747.15k
seed cbc         69935.84k    70428.27k    70619.14k    70560.77k    70606.85k
rc2 cbc          35648.29k    36311.14k    36555.95k    36668.76k    36702.89k
rc5-32/12 cbc        0.00         0.00         0.00         0.00         0.00 
blowfish cbc     96673.09k   101865.05k   102402.56k   101336.75k   102241.62k
cast cbc         96373.29k   100780.93k   102187.69k   101858.99k   101837.48k
aes-128 cbc     154403.95k   155915.35k   156914.43k   161041.41k   161565.35k
aes-192 cbc     132488.71k   137608.63k   136174.17k   136039.08k   138313.73k
aes-256 cbc     117503.94k   123003.22k   122394.88k   120332.29k   123035.65k
camellia-128 cbc   122288.40k   125174.08k   126067.88k   125377.88k   127754.24k
camellia-192 cbc    96817.45k    97873.58k    97796.01k    98523.48k    98721.79k
camellia-256 cbc    94917.81k    97640.48k    98211.50k    96875.86k    97998.17k
sha256           18801.96k    44188.59k    78658.39k    95478.44k   102978.90k
sha512           15192.15k    58753.58k   103328.60k   152055.47k   174394.03k
whirlpool        22042.75k    44625.24k    75363.07k    88005.78k    94466.55k
aes-128 ige     147977.49k   157197.63k   161205.59k   159274.81k   162015.91k
aes-192 ige     131193.27k   134307.82k   136038.83k   136323.75k   138354.69k
aes-256 ige     115042.03k   118545.19k   118186.81k   116543.83k   116929.88k
ghash           165518.28k   178037.21k   179970.56k   180103.85k   179885.40k
                  sign    verify    sign/s verify/s
rsa  512 bits 0.000196s 0.000015s   5100.1  65740.7
rsa 1024 bits 0.000938s 0.000042s   1066.5  23674.0
rsa 2048 bits 0.005550s 0.000134s    180.2   7465.9
rsa 4096 bits 0.035461s 0.000481s     28.2   2078.8
                  sign    verify    sign/s verify/s
dsa  512 bits 0.000183s 0.000175s   5454.7   5713.4
dsa 1024 bits 0.000467s 0.000512s   2140.8   1953.2
dsa 2048 bits 0.001489s 0.001716s    671.5    582.7
                              sign    verify    sign/s verify/s
 160 bit ecdsa (secp160r1)   0.0001s   0.0006s   7131.2   1689.3
 192 bit ecdsa (nistp192)   0.0001s   0.0005s   7184.0   1836.8
 224 bit ecdsa (nistp224)   0.0002s   0.0008s   5189.7   1193.4
 256 bit ecdsa (nistp256)   0.0002s   0.0009s   4846.5   1115.5
 384 bit ecdsa (nistp384)   0.0004s   0.0018s   2582.6    564.3
 521 bit ecdsa (nistp521)   0.0007s   0.0035s   1510.6    286.6
 163 bit ecdsa (nistk163)   0.0003s   0.0011s   3881.3    915.1
 233 bit ecdsa (nistk233)   0.0005s   0.0016s   2071.9    618.0
 283 bit ecdsa (nistk283)   0.0007s   0.0035s   1359.5    288.7
 409 bit ecdsa (nistk409)   0.0017s   0.0075s    605.9    134.2
 571 bit ecdsa (nistk571)   0.0035s   0.0161s    286.1     62.1
 163 bit ecdsa (nistb163)   0.0003s   0.0012s   3820.5    833.3
 233 bit ecdsa (nistb233)   0.0005s   0.0018s   2101.8    569.8
 283 bit ecdsa (nistb283)   0.0008s   0.0040s   1308.4    248.0
 409 bit ecdsa (nistb409)   0.0017s   0.0087s    588.2    115.6
 571 bit ecdsa (nistb571)   0.0035s   0.0190s    281.9     52.7
                              op      op/s
 160 bit ecdh (secp160r1)   0.0005s   1938.3
 192 bit ecdh (nistp192)   0.0005s   2146.5
 224 bit ecdh (nistp224)   0.0007s   1426.9
 256 bit ecdh (nistp256)   0.0008s   1274.8
 384 bit ecdh (nistp384)   0.0016s    624.0
 521 bit ecdh (nistp521)   0.0029s    341.0
 163 bit ecdh (nistk163)   0.0006s   1713.1
 233 bit ecdh (nistk233)   0.0008s   1269.1
 283 bit ecdh (nistk283)   0.0018s    562.2
 409 bit ecdh (nistk409)   0.0038s    260.1
 571 bit ecdh (nistk571)   0.0080s    124.6
 163 bit ecdh (nistb163)   0.0006s   1598.8
 233 bit ecdh (nistb233)   0.0009s   1149.0
 283 bit ecdh (nistb283)   0.0019s    520.2
 409 bit ecdh (nistb409)   0.0041s    241.2
 571 bit ecdh (nistb571)   0.0093s    107.3
```

* OpenSSL 1.0.1e, compiled with `-mllvm -fla` and standard compilation flags, C-only 64-bit implementations, run on an Intel Core i7 clocked @ 2.4 GHz.

  * Size of `libcrypto.a`: 4'388'912 bytes
  * Size of `libssl.a`   :   867'456 bytes 

```
OpenSSL 1.0.1e 11 Feb 2013
built on: Sun Nov 24 14:48:40 CET 2013
options:bn(64,64) rc4(ptr,char) des(idx,cisc,16,int) aes(partial) idea(int) blowfish(idx) 
compiler: obfuscator-llvm/working_branch/obfuscator-llvm/build/bin/Release/clang -mllvm -fla -DOPENSSL_THREADS -D_REENTRANT -DDSO_DLFCN -DHAVE_DLFCN_H -arch x86_64 -O3 -DL_ENDIAN -Wall
The 'numbers' are in 1000s of bytes per second processed.
type             16 bytes     64 bytes    256 bytes   1024 bytes   8192 bytes
mdc2              3147.92k     5458.60k     6628.44k     7112.70k     7208.96k
md4               5270.57k    19013.69k    76678.14k   227155.63k   554146.33k
md5               4626.06k    17899.95k    63085.57k   175522.13k   357381.46k
hmac(md5)        18593.96k    59368.79k   166442.24k   303795.54k   399447.38k
sha1              5295.80k    19771.07k    63066.11k   151979.07k   251972.27k
rmd160            5320.31k    19637.99k    64942.85k   154044.07k   257329.83k
rc4             158282.67k   243777.07k   294796.97k   311411.03k   317041.32k
des cbc          53353.97k    59928.38k    62774.54k    61767.00k    62272.85k
des ede3         22366.79k    23386.33k    23551.83k    23786.84k    23786.84k
idea cbc         30553.26k    34631.66k    35675.22k    36117.16k    35995.65k
seed cbc         55056.38k    58866.22k    62876.50k    63363.07k    63709.18k
rc2 cbc          28771.61k    30533.89k    30707.37k    30971.56k    30801.92k
blowfish cbc     80185.83k    94998.36k    99342.68k    99886.08k   100898.13k
cast cbc         79391.55k    92747.71k    96983.47k    98133.33k    98344.96k
aes-128 cbc      91738.17k   100095.27k   107063.47k   109550.25k   109202.09k
aes-192 cbc      78510.10k    87663.06k    94199.30k    96413.01k    96343.38k
aes-256 cbc      74427.27k    81741.65k    85364.31k    85644.63k    86201.69k
camellia-128 cbc    61714.94k    64085.55k    68229.12k    67995.31k    67843.41k
camellia-192 cbc    47599.07k    53539.50k    56563.33k    57370.28k    57661.82k
camellia-256 cbc    52983.96k    55252.99k    57102.68k    57638.57k    57554.26k
sha256            6693.25k    15545.51k    28149.16k    35052.20k    38032.73k
sha512            4058.90k    16660.07k    27805.70k    40517.63k    46282.07k
whirlpool        11716.12k    28506.20k    52885.08k    66890.07k    72723.11k
aes-128 ige      52744.46k    71490.65k    81655.38k    83492.86k    83435.52k
aes-192 ige      47672.85k    65313.05k    73157.63k    74373.46k    76346.71k
aes-256 ige      46832.80k    60755.22k    67142.74k    69747.03k    69798.57k
ghash            81151.40k    93627.78k    99240.11k    98703.70k   100321.96k
                  sign    verify    sign/s verify/s
rsa  512 bits 0.001960s 0.000160s    510.2   6266.2
rsa 1024 bits 0.009891s 0.000421s    101.1   2377.3
rsa 2048 bits 0.054645s 0.001368s     18.3    730.7
rsa 4096 bits 0.328710s 0.004602s      3.0    217.3
                  sign    verify    sign/s verify/s
dsa  512 bits 0.001745s 0.001921s    573.2    520.6
dsa 1024 bits 0.004500s 0.005285s    222.2    189.2
dsa 2048 bits 0.013680s 0.016529s     73.1     60.5
                              sign    verify    sign/s verify/s
 160 bit ecdsa (secp160r1)   0.0012s   0.0062s    831.1    160.1
 192 bit ecdsa (nistp192)   0.0012s   0.0062s    834.3    162.0
 224 bit ecdsa (nistp224)   0.0016s   0.0086s    617.0    116.3
 256 bit ecdsa (nistp256)   0.0018s   0.0094s    557.9    105.9
 384 bit ecdsa (nistp384)   0.0034s   0.0192s    293.3     52.1
 521 bit ecdsa (nistp521)   0.0060s   0.0348s    167.6     28.7
 163 bit ecdsa (nistk163)   0.0017s   0.0059s    592.7    170.4
 233 bit ecdsa (nistk233)   0.0031s   0.0078s    319.2    127.4
 283 bit ecdsa (nistk283)   0.0045s   0.0147s    221.0     68.2
 409 bit ecdsa (nistk409)   0.0098s   0.0271s    102.3     36.9
 571 bit ecdsa (nistk571)   0.0198s   0.0552s     50.4     18.1
 163 bit ecdsa (nistb163)   0.0017s   0.0063s    593.3    159.8
 233 bit ecdsa (nistb233)   0.0031s   0.0083s    325.3    120.8
 283 bit ecdsa (nistb283)   0.0046s   0.0161s    219.7     62.2
 409 bit ecdsa (nistb409)   0.0101s   0.0302s     99.0     33.1
 571 bit ecdsa (nistb571)   0.0203s   0.0626s     49.3     16.0
                              op      op/s
 160 bit ecdh (secp160r1)   0.0055s    181.9
 192 bit ecdh (nistp192)   0.0055s    180.6
 224 bit ecdh (nistp224)   0.0076s    132.1
 256 bit ecdh (nistp256)   0.0082s    121.5
 384 bit ecdh (nistp384)   0.0169s     59.1
 521 bit ecdh (nistp521)   0.0297s     33.7
 163 bit ecdh (nistk163)   0.0029s    340.1
 233 bit ecdh (nistk233)   0.0040s    251.7
 283 bit ecdh (nistk283)   0.0075s    132.7
 409 bit ecdh (nistk409)   0.0135s     73.9
 571 bit ecdh (nistk571)   0.0283s     35.4
 163 bit ecdh (nistb163)   0.0031s    323.2
 233 bit ecdh (nistb233)   0.0041s    243.9
 283 bit ecdh (nistb283)   0.0080s    125.5
 409 bit ecdh (nistb409)   0.0144s     69.6
 571 bit ecdh (nistb571)   0.0289s     34.6
```

* OpenSSL 1.0.1e, compiled with `-mllvm -fla -mllvm -bcf` and standard compilation flags, C-only 64-bit implementations, run on an Intel Core i7 clocked @ 2.4 GHz.

  * Size of `libcrypto.a`:  5'704'064 bytes
  * Size of `libssl.a`   :  1'191'376 bytes 
```
OpenSSL 1.0.1e 11 Feb 2013
built on: Sun Nov 24 15:18:01 CET 2013
options:bn(64,64) rc4(ptr,char) des(idx,cisc,16,int) aes(partial) idea(int) blowfish(idx) 
compiler: obfuscator-llvm/working_branch/obfuscator-llvm/build/bin/Release/clang -mllvm -fla -mllvm -bcf -DOPENSSL_THREADS -D_REENTRANT -DDSO_DLFCN -DHAVE_DLFCN_H -arch x86_64 -O3 -DL_ENDIAN -Wall
The 'numbers' are in 1000s of bytes per second processed.
type             16 bytes     64 bytes    256 bytes   1024 bytes   8192 bytes
md2                  0.00         0.00         0.00         0.00         0.00 
mdc2              1607.71k     2507.20k     2914.82k     2878.12k     2960.04k
md4               2898.98k    10879.49k    36362.19k    86066.52k   141926.40k
md5               2426.18k     8767.02k    27689.22k    60316.67k    92009.81k
hmac(md5)         5833.37k    18734.31k    46791.17k    76858.71k    96802.13k
sha1              3048.55k    11535.64k    40148.99k   112261.12k   230954.33k
rmd160            2197.83k     6964.12k    17419.78k    27948.03k    33926.94k
rc4              48026.05k    62871.53k    68690.18k    69835.43k    69784.92k
des cbc          24424.99k    25876.57k    26308.78k    26657.11k    26438.31k
des ede3         20152.11k    21227.11k    21931.84k    21745.66k    21905.41k
idea cbc          9529.43k    10382.71k    10754.47k    10853.38k    10865.32k
seed cbc         51284.60k    56245.35k    58530.16k    59684.52k    59604.99k
rc2 cbc          24369.58k    26518.21k    27434.92k    27708.42k    27526.76k
rc5-32/12 cbc        0.00         0.00         0.00         0.00         0.00 
blowfish cbc     71039.83k    85987.67k    92509.27k    93574.14k    95240.90k
cast cbc         26928.91k    29254.23k    29714.77k    30338.73k    30126.83k
aes-128 cbc      83415.48k    95679.62k   102994.86k   106767.36k   105622.00k
aes-192 cbc      73629.13k    85322.22k    90612.22k    92548.44k    91709.44k
aes-256 cbc      67426.68k    78451.80k    81380.27k    80547.50k    83547.48k
camellia-128 cbc    56638.98k    66326.70k    70556.07k    71086.76k    72043.18k
camellia-192 cbc    50469.20k    55427.53k    57122.05k    58329.77k    58556.42k
camellia-256 cbc    47180.18k    55259.67k    58482.09k    58161.49k    59604.99k
sha256            3201.69k     7557.16k    13747.37k    17148.25k    19147.43k
sha512            1968.08k     8033.96k    13190.49k    19611.65k    22921.22k
whirlpool        10057.21k    26570.54k    53864.45k    72407.76k    79121.07k
aes-128 ige      44990.88k    58596.29k    64347.99k    65127.43k    66708.63k
aes-192 ige      40550.19k    53260.93k    58982.83k    60085.25k    60912.98k
aes-256 ige      41952.81k    52095.17k    55015.51k    56196.37k    58133.16k
ghash            64891.38k    72613.08k    77495.64k    77919.91k    78711.47k
                  sign    verify    sign/s verify/s
rsa  512 bits 0.003262s 0.000276s    306.6   3623.0
rsa 1024 bits 0.017409s 0.000705s     57.4   1419.0
rsa 2048 bits 0.091091s 0.002152s     11.0    464.7
rsa 4096 bits 0.521000s 0.006899s      1.9    145.0
                  sign    verify    sign/s verify/s
dsa  512 bits 0.003078s 0.003273s    324.9    305.5
dsa 1024 bits 0.007564s 0.008445s    132.2    118.4
dsa 2048 bits 0.021552s 0.026316s     46.4     38.0
                              sign    verify    sign/s verify/s
 160 bit ecdsa (secp160r1)   0.0020s   0.0100s    509.5     99.6
 192 bit ecdsa (nistp192)   0.0020s   0.0107s    491.8     93.7
 224 bit ecdsa (nistp224)   0.0026s   0.0139s    392.0     72.2
 256 bit ecdsa (nistp256)   0.0028s   0.0151s    361.0     66.1
 384 bit ecdsa (nistp384)   0.0054s   0.0309s    184.7     32.3
 521 bit ecdsa (nistp521)   0.0091s   0.0528s    110.4     18.9
 163 bit ecdsa (nistk163)   0.0022s   0.0099s    453.0    101.5
 233 bit ecdsa (nistk233)   0.0039s   0.0144s    255.7     69.6
 283 bit ecdsa (nistk283)   0.0057s   0.0230s    174.9     43.4
 409 bit ecdsa (nistk409)   0.0124s   0.0419s     80.5     23.9
 571 bit ecdsa (nistk571)   0.0252s   0.0814s     39.7     12.3
 163 bit ecdsa (nistb163)   0.0022s   0.0107s    449.6     93.4
 233 bit ecdsa (nistb233)   0.0040s   0.0154s    250.4     64.8
 283 bit ecdsa (nistb283)   0.0060s   0.0249s    165.5     40.2
 409 bit ecdsa (nistb409)   0.0125s   0.0478s     80.3     20.9
 571 bit ecdsa (nistb571)   0.0259s   0.0924s     38.6     10.8
                              op      op/s
 160 bit ecdh (secp160r1)   0.0093s    108.1
 192 bit ecdh (nistp192)   0.0092s    108.9
 224 bit ecdh (nistp224)   0.0121s     82.8
 256 bit ecdh (nistp256)   0.0137s     73.2
 384 bit ecdh (nistp384)   0.0268s     37.3
 521 bit ecdh (nistp521)   0.0471s     21.2
 163 bit ecdh (nistk163)   0.0051s    196.7
 233 bit ecdh (nistk233)   0.0072s    139.6
 283 bit ecdh (nistk283)   0.0117s     85.7
 409 bit ecdh (nistk409)   0.0213s     47.0
 571 bit ecdh (nistk571)   0.0414s     24.2
 163 bit ecdh (nistb163)   0.0054s    186.0
 233 bit ecdh (nistb233)   0.0075s    133.6
 283 bit ecdh (nistb283)   0.0125s     80.1
 409 bit ecdh (nistb409)   0.0238s     42.0
 571 bit ecdh (nistb571)   0.0429s     23.3
```

* OpenSSL 1.0.1e, compiled with `-mllvm -sub -mllvm -fla -mllvm -bcf -mllvm -boguscf-loop=2 -mllvm -boguscf-prob=100` and standard compilation flags, C-only 64-bit implementations, run on an Intel Core i7 clocked @ 2.4 GHz.

  * Size of `libcrypto.a`: 21'441'280 bytes
  * Size of `libssl.a`   :  5'003'640 bytes 
```
OpenSSL 1.0.1e 11 Feb 2013
built on: Sun Nov 24 15:22:55 CET 2013
options:bn(64,64) rc4(ptr,char) des(idx,cisc,16,int) aes(partial) idea(int) blowfish(idx) 
compiler: obfuscator-llvm/working_branch/obfuscator-llvm/build/bin/Release/clang -mllvm -sub -mllvm -fla -mllvm -bcf -mllvm -boguscf-loop=2 -mllvm -boguscf-prob=100  -DOPENSSL_THREADS -D_REENTRANT -DDSO_DLFCN -DHAVE_DLFCN_H -arch x86_64 -O3 -DL_ENDIAN -Wall
The 'numbers' are in 1000s of bytes per second processed.
type             16 bytes     64 bytes    256 bytes   1024 bytes   8192 bytes
md2                  0.00         0.00         0.00         0.00         0.00 
mdc2               275.30k      592.83k      844.80k      939.35k      980.31k
md4                370.11k     1472.38k     5720.06k    20774.53k    84631.55k
md5                334.18k     1335.83k     5155.75k    17650.01k    59845.29k
hmac(md5)          972.14k     3805.63k    13798.14k    37707.78k    78670.51k
sha1               365.52k     1407.87k     5203.03k    16359.00k    47151.95k
rmd160             355.29k     1352.03k     4883.11k    13665.28k    28939.61k
rc4              16499.79k    35132.57k    50120.35k    55209.35k    57155.58k
des cbc           8716.75k    12732.10k    14444.71k    15195.14k    14985.90k
des ede3          4827.62k     5900.07k     6351.19k     6586.03k     6640.98k
idea cbc          1121.39k     1193.03k     1216.51k     1213.10k     1215.15k
seed cbc          9110.80k    18579.39k    24969.98k    27464.36k    28117.67k
rc2 cbc           4751.49k     5856.23k     6177.28k     6302.04k     6425.26k
rc5-32/12 cbc        0.00         0.00         0.00         0.00         0.00 
blowfish cbc     14607.46k    26964.42k    34604.03k    37319.68k    37513.90k
cast cbc          9846.67k    14213.85k    16542.81k    17193.30k    17255.08k
aes-128 cbc       7595.90k    14215.59k    17965.82k    19381.93k    19415.04k
aes-192 cbc       7661.31k    13696.79k    16991.32k    17717.59k    18776.06k
aes-256 cbc       7310.53k    13081.26k    16501.85k    17780.39k    18101.59k
camellia-128 cbc     3343.80k     4383.30k     4716.20k     4822.70k     4882.43k
camellia-192 cbc     2897.35k     3621.25k     3834.88k     3900.42k     3893.93k
camellia-256 cbc     2912.21k     3633.94k     3788.20k     3830.44k     3902.12k
sha256             391.79k      881.39k     1559.81k     1902.59k     2050.73k
sha512             289.59k     1162.75k     1818.71k     2561.02k     2894.51k
whirlpool         1559.34k     5141.46k    13296.38k    22611.97k    27598.85k
aes-128 ige       4362.46k     9022.84k    12148.74k    13316.10k    14016.51k
aes-192 ige       4349.44k     8804.12k    11736.92k    12555.61k    13383.00k
aes-256 ige       4140.41k     8452.01k    11378.94k    12532.87k    12924.25k
ghash             7867.92k    14180.95k    17754.97k    19547.14k    19098.28k
                  sign    verify    sign/s verify/s
rsa  512 bits 0.025747s 0.001751s     38.8    571.0
rsa 1024 bits 0.111889s 0.004744s      8.9    210.8
rsa 2048 bits 0.605294s 0.015321s      1.7     65.3
rsa 4096 bits 3.710000s 0.052083s      0.3     19.2
                  sign    verify    sign/s verify/s
dsa  512 bits 0.020346s 0.021856s     49.2     45.8
dsa 1024 bits 0.051173s 0.060301s     19.5     16.6
dsa 2048 bits 0.156000s 0.185091s      6.4      5.4
                              sign    verify    sign/s verify/s
 160 bit ecdsa (secp160r1)   0.0154s   0.0775s     64.9     12.9
 192 bit ecdsa (nistp192)   0.0152s   0.0746s     66.0     13.4
 224 bit ecdsa (nistp224)   0.0208s   0.1046s     48.1      9.6
 256 bit ecdsa (nistp256)   0.0220s   0.1116s     45.4      9.0
 384 bit ecdsa (nistp384)   0.0410s   0.2170s     24.4      4.6
 521 bit ecdsa (nistp521)   0.0722s   0.4040s     13.9      2.5
 163 bit ecdsa (nistk163)   0.0165s   0.0694s     60.5     14.4
 233 bit ecdsa (nistk233)   0.0298s   0.0997s     33.6     10.0
 283 bit ecdsa (nistk283)   0.0437s   0.1570s     22.9      6.4
 409 bit ecdsa (nistk409)   0.0971s   0.2814s     10.3      3.6
 571 bit ecdsa (nistk571)   0.2006s   0.5447s      5.0      1.8
 163 bit ecdsa (nistb163)   0.0166s   0.0751s     60.3     13.3
 233 bit ecdsa (nistb233)   0.0305s   0.1050s     32.8      9.5
 283 bit ecdsa (nistb283)   0.0451s   0.1729s     22.2      5.8
 409 bit ecdsa (nistb409)   0.0969s   0.3200s     10.3      3.1
 571 bit ecdsa (nistb571)   0.2004s   0.6206s      5.0      1.6
                              op      op/s
 160 bit ecdh (secp160r1)   0.0687s     14.6
 192 bit ecdh (nistp192)   0.0658s     15.2
 224 bit ecdh (nistp224)   0.0922s     10.8
 256 bit ecdh (nistp256)   0.0970s     10.3
 384 bit ecdh (nistp384)   0.1872s      5.3
 521 bit ecdh (nistp521)   0.3393s      2.9
 163 bit ecdh (nistk163)   0.0349s     28.6
 233 bit ecdh (nistk233)   0.0503s     19.9
 283 bit ecdh (nistk283)   0.0774s     12.9
 409 bit ecdh (nistk409)   0.1408s      7.1
 571 bit ecdh (nistk571)   0.2746s      3.6
 163 bit ecdh (nistb163)   0.0354s     28.2
 233 bit ecdh (nistb233)   0.0484s     20.7
 283 bit ecdh (nistb283)   0.0761s     13.1
 409 bit ecdh (nistb409)   0.1397s      7.2
 571 bit ecdh (nistb571)   0.2741s      3.6
```
