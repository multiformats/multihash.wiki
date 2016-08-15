Is the goal to collect every hash? Or just the common useful ones?

Should it include error detection hashes such as crc32 and checksums?

What about [password hashing functions](https://en.wikipedia.org/wiki/Key_derivation_function)? [Argon2](https://en.wikipedia.org/wiki/Argon2), scrypt, bscrypt, crypt, DES, PBKDF2? They need rounds/salts, how should that be dealt with?

Are 'keyed' hash functions (message authentication code) wanted? [Poly1305](https://en.wikipedia.org/wiki/Poly1305) for example.

Some hashes such as MD6 can be both keyed and non-keyed. Should those be separate variants?

Crypto-currency hashes? [Dagger](http://www.hashcash.org/papers/dagger.html), [Ethash](https://github.com/ethereum/wiki/wiki/Ethash).

#Some Useful Links#

[smhasher list](https://github.com/rurban/smhasher)

[List of hash functions](https://en.wikipedia.org/wiki/List_of_hash_functions)

[Hash function security summary.](https://en.wikipedia.org/wiki/Hash_function_security_summary)

[Benchmarks of some Java hash functions.](https://jpountz.github.io/lz4-java/1.2.0/xxhash-benchmark/)

[eBACS: ECRYPT Benchmarking of Cryptographic Systems](https://bench.cr.yp.to/results-hash.html)

#Table#

| code | name         | digest size   | security | notes |
|------|--------------|---------------|----------|-------|
| 0x11 | sha1         | 160           |insecure crypto|
| 0x12 | sha2-256     | 256           |secure|
| 0x13 | sha2-512     | 512           |secure|
| 0x14 | sha3-512     | 512           |secure|
| 0x15 | sha3-384     | 384           |secure|
| 0x16 | sha3-256     | 256           |secure|
| 0x17 | sha3-224     | 224           |secure|
| 0x18 | shake-128    | 128           |secure|
| 0x19 | shake-256    | 256           |secure|
|0x40 | blake2b | 1 to 512|secure|
|0x41 | blake2s | 1 to 256|secure|
||[blake2bp](https://en.wikipedia.org/wiki/BLAKE_(hash_function)#BLAKE2)||
||blake2sp||
||[blake](https://en.wikipedia.org/wiki/BLAKE_(hash_function))-224||secure|
||blake-256||secure|
||blake-384||secure|
||blake-512||secure|
|| [SHA-0](https://en.wikipedia.org/wiki/Secure_Hash_Algorithm) | 160 | insecure |
|0x52 | MD2 | 128|insecure crypto|
|0x54 | MD4 | 128|insecure crypto|
|0x55 | MD5 | 128|insecure crypto|
|0x56 | MD6 | 0-512|secure|
|0x5A | xxHash32 | 32|non-crypto|
|0x5B | xxHash64 | 64|non-crypto|
|0x5C | Spooky32 | 32|non-crypto|
|0x5D | Spooky64 | 64|non-crypto|
|0x5E | Spooky128 | 128|non-crypto|
|0x70 | Murmur1||non-crypto|
|0x71 | Murmur2||non-crypto|
|0x72 | Murmur2A||non-crypto|
|0x73 | Murmur2B||non-crypto|
|0x74 | Murmur2C||non-crypto|
|0x75 | MurmurNeutral2||non-crypto|
|0x76 | MurmurAligned2||non-crypto|
|0x77 | Murmur3A||non-crypto|
|0x78 | Murmur3C||non-crypto|
|0x79 | Murmur3F||non-crypto|
|0x80 | Adler-32|32|non-crypto|
|0x85 | CRC-32|32|non-crypto|
|0x86 | CRC-32C|32|non-crypto|
|0x87 | CRC-64-ECMA|64|non-crypto|
|0x88 | CRC-64-ISO|64|non-crypto|
|0x90 | Whirlpool-0|512|secure|
|0x92 | Whirlpool|512|secure|
|0x93 | Whirlpool-T|512|secure|
|0x94 | tiger-192||[insecure](https://en.wikipedia.org/wiki/Hash_function_security_summary#Preimage_resistance_2)|
|0x95 | tiger-128||insecure|
|0x96 | tiger-160||insecure|
|0x97 | tiger2-192||insecure|
|0x98 | tiger2-128||insecure|
|0x99 | tiger2-160||insecure|
|0xA0 | City-32 ||non-cryptographic|
|0xA1 | City-64 ||non-cryptographic|
|0xA2 | City-128 ||non-cryptographic|
|0xA3 | City-256 ||non-cryptographic|
|0xB0 | RIPEMD | 128 | insecure crypto |
|0xB1 | RIPEMD-160 || secure |
|0xB2 | RIPEMD-128 || secure |
|0xB3 | RIPEMD-256 || secure |
|0xB4 | RIPEMD-320 || secure |
|0xD1 | GOST |256|insecure crypto|
|0xD2 | Streebog-256 || [insecure](https://en.wikipedia.org/wiki/Hash_function_security_summary#Preimage_resistance_2) |
|0xD3 | Streebog-512 || [insecure](https://en.wikipedia.org/wiki/Hash_function_security_summary#Preimage_resistance_2) |
|0xD4 | [Grøstl](https://en.wikipedia.org/wiki/Gr%C3%B8stl) |8 to 512 bits in 8-bit steps| secure | Is unicode in the name ok? |
|| [FNV](https://en.wikipedia.org/wiki/Fowler%E2%80%93Noll%E2%80%93Vo_hash_function)-32 |32|non-cryptographic|
|| FNV-64 |64|non-cryptographic|
|| FNV-128 ||non-cryptographic|
|| FNV-256 ||non-cryptographic|
|| FNV-512 ||non-cryptographic|
|| FNV-1024 ||non-cryptographic|
|| [FNV-1a-32](https://en.wikipedia.org/wiki/Fowler%E2%80%93Noll%E2%80%93Vo_hash_function#FNV-1a_hash) ||non-cryptographic|
|| FNV-1a-64 ||non-cryptographic|
|| FNV-1a-128 ||non-cryptographic|
|| FNV-1a-256 ||non-cryptographic|
|| FNV-1a-512 ||non-cryptographic|
|| FNV-1a-1024 ||non-cryptographic|
|| [SYSV](https://en.wikipedia.org/wiki/SYSV_checksum) |16|non-crypto|
|| [BSD](https://en.wikipedia.org/wiki/SYSV_checksum) |16|non-crypto|
|| [MetroHash-*](http://www.jandrewrogers.com/2015/05/27/metrohash/)|64-bit, 128-bit, and 128-bit |non-cryptographic| TODO: The variants, the different sizes and CRC variants|

Should probably be categorised into cryptographic/non-cryptographic, checksum, CRC.

Should probably separate security from just being 'insecure', into broken and weakened.
