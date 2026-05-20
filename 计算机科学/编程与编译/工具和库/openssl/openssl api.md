# 1. 哈希

1. `EVP_MD_CTX_new` 是 OpenSSL 库中的一个函数，用于创建并初始化一个哈希函数上下文 `EVP_MD_CTX` 对象。

   该函数的声明如下：

   ```c
   EVP_MD_CTX *EVP_MD_CTX_new(void);
   ```

   它不接受任何参数，返回一个指向 `EVP_MD_CTX` 结构体对象的指针。

   `EVP_MD_CTX` 是 OpenSSL 中用于保存哈希函数上下文信息的结构体。它包含了执行哈希计算所需的各种状态、缓冲区和上下文信息。

   调用 `EVP_MD_CTX_new` 函数会分配内存，并对 `EVP_MD_CTX` 结构体对象进行初始化。之后，可以将该对象传递给其他 OpenSSL 哈希函数相关的函数，以在其中进行进一步的处理和计算。

   示例代码如下所示：

   ```c
   #include <openssl/evp.h>
   
   int main() {
       EVP_MD_CTX *mdctx;
   
       // 创建并初始化哈希函数上下文
       mdctx = EVP_MD_CTX_new();
   
       // 使用 mdctx 进行哈希计算等操作
   
       // 最后记得释放内存
       EVP_MD_CTX_free(mdctx);
   
       return 0;
   }
   ```

   注意，在使用 `EVP_MD_CTX` 结构体时，你需要合理地管理其生命周期。创建它时需要调用 `EVP_MD_CTX_new` 进行初始化，并在不再需要时使用 `EVP_MD_CTX_free` 函数释放所分配的内存。

   确保在哈希计算结束后释放 `EVP_MD_CTX` 对象非常重要，以避免内存泄漏问题。

2. `EVP_DigestInit_ex` 是 OpenSSL 库中的一个函数，用于初始化哈希（散列）函数的上下文，以便进行消息摘要计算。

   Digest：摘要，哈希的别名

   该函数的声明如下：

   ```c
   int EVP_DigestInit_ex(EVP_MD_CTX *ctx, const EVP_MD *type, ENGINE *impl);
   ```

   它接受三个参数：

   - `ctx`：指向要初始化的 `EVP_MD_CTX` 结构体指针，该结构体用于保存哈希函数的上下文信息。
   - `type`：指向 `EVP_MD` 函数指针，表示要使用的哈希函数的类型。可以使用 OpenSSL 提供的各种哈希函数类型，如 SHA256、SHA512、MD5 等。
   - `impl`：可选参数，指定在初始化哈希函数上下文时要使用的加密引擎（如果有）。

   返回值的含义如下：

   - 如果函数执行成功，则返回1。
   - 如果发生错误，则返回0。

   使用 `EVP_DigestInit_ex` 函数可以完成以下步骤：

   1. 创建并初始化 `EVP_MD_CTX` 结构体对象。
   2. 确定要使用的哈希算法类型，通过将合适的 `EVP_MD` 结构体指针传递给 `type` 参数。
   3. 此函数会将哈希函数的上下文与特定的哈希算法相关联，以便在后续进行消息摘要计算时使用。

3. `EVP_DigestUpdate` 是 OpenSSL 库中的一个函数，用于更新哈希函数的上下文，处理要计算摘要的数据。

   可以一次性添加所有数据，也可以分批次进行添加

   函数定义如下：

   ```c
   int EVP_DigestUpdate(EVP_MD_CTX *ctx, const void *data, size_t count);
   ```

   参数解释如下：

   - `ctx`：指向哈希函数的上下文对象的指针。
   - `data`：指向要计算摘要的数据的指针。
   - `count`：要处理的数据的字节数。

   返回值的含义如下：

   - 如果函数执行成功，则返回1。
   - 如果发生错误，则返回0。

   `EVP_DigestUpdate` 函数将 `data` 指向的数据添加到哈希函数的上下文中，并在计算摘要时使用这些数据。可以多次调用此函数以处理连续的数据块。

4. `EVP_DigestFinal_ex` 是 OpenSSL 库中的一个函数，用于计算哈希函数的最终摘要，并将结果存储在指定的缓冲区中。

   函数定义如下：

   ```c
   int EVP_DigestFinal_ex(EVP_MD_CTX *ctx, unsigned char *md, unsigned int *s);
   ```

   参数解释如下：

   - `ctx`：指向哈希函数的上下文对象的指针。
   - `md`：指向存储摘要结果的缓冲区的指针。
   - `s`：指向用于存储摘要结果长度的变量的指针。

   返回值的含义如下：

   - 如果函数执行成功，则返回1。
   - 如果发生错误，则返回0。

   `EVP_DigestFinal_ex` 函数将哈希函数上下文中尚未处理的数据进行最终的摘要计算，并将结果存储在 `md` 指向的缓冲区中。函数还将计算得到的摘要结果的长度存储在 `s` 指向的变量中。

   计算出的哈希值是二进制格式的

   以下是一个示例，演示如何使用 `EVP_DigestFinal_ex` 函数计算字符串 "Hello, World!" 的 SHA256 哈希值：

   ```c
   #include <openssl/evp.h>
   
   int main() {
       EVP_MD_CTX *mdctx;
       const EVP_MD *md;
      
       unsigned char message[] = "Hello, World!";
       unsigned char digest[EVP_MAX_MD_SIZE];
       unsigned int digest_len;
   
       // 创建并初始化哈希函数上下文
       mdctx = EVP_MD_CTX_new();
   
       // 获取 SHA256 哈希函数的类型
       md = EVP_sha256();
   
       // 初始化哈希函数上下文
       EVP_Init_ex(mdctx, md, NULL);
       
       // 处理要计算摘要的数据
       EVP_DigestUpdate(mdctx, message, sizeof(message) - 1);
   
       // 计算摘要
       EVP_DigestFinal_ex(mdctx, digest, &digest_len);
       
       // 清除并释放哈希函数上下文
       EVP_MD_CTX_free(mdctx);
   
       // 打印摘要结果
       // digest是uchar类型
       for (int i = 0; i < digest_len; i++) {
           printf("%02x", digest[i]);
       }
       printf("\n");
   
       return 0;
   }
   ```

   在上述示例中，通过调用 `EVP_DigestFinal_ex` 函数，从 SHA256 哈希函数的上下文中计算最终的摘要结果，并将结果存储在 `digest` 数组中。摘要结果的长度将存储在 `digest_len` 变量中。

   最后，通过遍历 `digest` 数组，以16进制形式打印出摘要结果。

   请注意，在调用 `EVP_DigestFinal_ex` 函数之前，必须先调用 `EVP_DigestInit_ex` 和 `EVP_DigestUpdate` 函数，以便初始化哈希函数上下文并处理要计算摘要的数据。

5. `EVP_MD_CTX_free` 是 OpenSSL 库中的一个函数，用于释放哈希函数的上下文对象所占用的内存空间。

   函数定义如下：

   ```c
   void EVP_MD_CTX_free(EVP_MD_CTX *ctx);
   ```

   参数解释如下：

   - `ctx`：指向哈希函数的上下文对象的指针。

   `EVP_MD_CTX_free` 函数将释放由 `ctx` 指针指向的哈希函数上下文对象所占用的内存空间。该函数在执行期间可能会调用其他函数释放与哈希函数上下文对象相关联的其他资源，例如缓冲区和密钥对象等。

# 2. 对称加密

1. `EVP_CIPHER_CTX_new` 是 OpenSSL 库中用于创建对称加密算法上下文对象的函数。

   函数定义如下：

   ```c
   EVP_CIPHER_CTX *EVP_CIPHER_CTX_new(void);
   ```

   该函数用于创建一个新的对称加密算法上下文对象，并返回指向该对象的指针。对称加密算法上下文对象包含了进行加密和解密所需的状态和数据结构。

2. `EVP_CipherInit_ex` 是 OpenSSL 库中使用对称加密算法进行加密或解密的函数之一。此函数用于初始化加密或解密操作的上下文，以便您可以在其上调用 `EVP_CipherUpdate` 和 `EVP_CipherFinal_ex` 等函数。

   函数声明如下：

   ```c
   int EVP_CipherInit_ex(EVP_CIPHER_CTX *ctx, 
             const EVP_CIPHER *cipher,              // 函数指针
             ENGINE *impl, const unsigned char *key,
             const unsigned char *iv, int enc);
   ```

   参数解释如下：

   - `ctx`：指向对称加密算法上下文的指针，用于保存对称加密算法参数、上下文和密钥等信息；
   - `cipher`：表示对称加密算法的算法类型，可以使用 `EVP_aes_256_cbc()` 或其他支持的算法；
   - `impl`：用于提供加密算法实现的引擎，若为空，则使用 OpenSSL 默认实现；
   - `key`：表示对称加密算法所使用的密钥；
   - `iv`：表示对称加密算法所使用的初始向量，它是用于增强加密强度的可选参数，可以为空；
   - `enc`：指示操作类型，取值为 0 或 1，分别表示解密操作或加密操作。

   返回值的含义如下：

   - 如果函数执行成功，则返回1。
   - 如果发生错误，则返回0。

3. `EVP_CipherUpdate` 是 OpenSSL 库中使用对称加密算法进行加密或解密的函数之一。它用于对数据进行分块处理，并在每个块的加密或解密过程中更新输出缓冲区。

   函数声明如下：

   ```c
   int EVP_CipherUpdate(EVP_CIPHER_CTX *ctx, 
              unsigned char *out,int *outl, 
              const unsigned char *in, int inl);
   ```

   - 参数解释：
     - `ctx`：指向已初始化的 `EVP_CIPHER_CTX` 上下文的指针。
     - `out`：指向存储加密或解密输出结果的缓冲区的指针。数据可能经过了分组
     - `outl`：指向表示输出缓冲区大小的整数的指针。函数返回后，将更新为实际输出结果的字节数。
     - `in`：指向要进行加密或解密的输入数据的指针。
     - `inl`：表示输入数据的字节数。
   - 返回值：
     - 1：成功地处理输入数据，并将输出结果存储在 `out` 缓冲区中。
     - 0：处理失败。
     - -1：需要更多的数据或出现了错误。

4. `EVP_CipherFinal_ex` 是 OpenSSL 中用于对称加密或解密进行最后一次处理的函数之一。它用于处理最后一个数据块，并输出加密或解密的最终结果。

   以下是 `EVP_CipherFinal_ex` 函数的示例使用方式：

   ```c
   int EVP_CipherFinal_ex(EVP_CIPHER_CTX *ctx, unsigned char *out, int *outl);
   ```

   - 参数解释：

     - `ctx`：指向已初始化的 `EVP_CIPHER_CTX` 上下文的指针。

     - `out`：指向存储加密或解密输出结果的缓冲区的指针。

     - `outl`：指向表示输出缓冲区大小的整数的指针。函数返回后，将更新为实际输出结果的字节数。


   - 返回值：

     - 1：成功地处理最后一个数据块，并且输出结果已存储在 `out` 缓冲区中。

     - 0：处理失败。

     - -1：需要更多的数据或出现了错误。

5. `EVP_CIPHER_CTX_free` 是 OpenSSL 中用于释放对称加密上下文的函数之一。该函数释放由 `EVP_CIPHER_CTX_new` 函数创建的上下文。

   以下是 `EVP_CIPHER_CTX_free` 函数的示例使用方式：

   ```c
   void EVP_CIPHER_CTX_free(EVP_CIPHER_CTX *ctx);
   ```

   参数解释：
   - `ctx`：指向要释放的 `EVP_CIPHER_CTX` 上下文的指针。


# 3. 非对称加密

## 3.1 生成密钥对

1. `EVP_PKEY_CTX_new_id` 是 OpenSSL 中用于创建密钥上下文的函数之一。它基于给定的公钥算法标识符创建一个新的密钥上下文。

   以下是 `EVP_PKEY_CTX_new_id` 函数的示例使用方式：

   ```c
   EVP_PKEY_CTX *EVP_PKEY_CTX_new_id(int id, ENGINE *e);
   ```

   参数解释：
   - `id`：公钥算法的标识符，用于指定要使用的加密算法。可以使用 `EVP_PKEY_XXX` 常量（例如 `EVP_PKEY_RSA`、`EVP_PKEY_EC`）指定所需的算法。
   - `e`：可选参数，指定要使用的加密引擎。如果为 NULL，则使用默认的加密引擎。

   返回值：
   - 成功：返回指向新创建的 `EVP_PKEY_CTX` 对象的指针。
   - 失败：返回 NULL。

2. `EVP_PKEY_keygen_init` 是 OpenSSL 中用于初始化密钥对生成操作的函数之一。它用于设置密钥生成操作的参数和上下文。

   以下是 `EVP_PKEY_keygen_init` 函数的示例使用方式：

   ```c
   int EVP_PKEY_keygen_init(EVP_PKEY_CTX *ctx);
   ```

   参数解释：
   - `ctx`：指向要初始化的密钥对上下文的指针。

   返回值：
   - 1：成功初始化密钥对生成操作。
   - 0 或者 负数：初始化失败。

3. `EVP_PKEY_CTX_set_rsa_keygen_bits` 是 OpenSSL 中用于设置 RSA 密钥对生成位数的函数之一。它指定生成的 RSA 密钥对的位数。

   以下是 `EVP_PKEY_CTX_set_rsa_keygen_bits` 函数的示例使用方式：

   ```c
   int EVP_PKEY_CTX_set_rsa_keygen_bits(EVP_PKEY_CTX *ctx, int bits);
   ```

   参数解释：
   - `ctx`：指向要设置 RSA 密钥对位数的密钥对上下文的指针。
   - `bits`：要生成的 RSA 密钥对的位数。

   返回值：
   - 1：成功设置 RSA 密钥生成位数。
   - 0 或者 负数：设置失败。

4. `EVP_PKEY_generate` 是 OpenSSL 中用于生成密钥对的函数之一。它根据提供的密钥对上下文对象，生成一个新的密钥对。

   以下是 `EVP_PKEY_generate` 函数的示例使用方式：

   ```c
   int EVP_PKEY_generate(EVP_PKEY_CTX *ctx, EVP_PKEY **ppkey);
   ```

   参数解释：
   - `ctx`：指向已初始化的密钥对上下文的指针。
   - `ppkey`：指向接收生成的密钥对的指针。

   返回值：
   - 1：成功生成密钥对。
   - 0 或者 负数：生成失败。

5. `EVP_PKEY_CTX_free` 是 OpenSSL 中用于释放密钥对上下文对象内存的函数之一。通过调用此函数，可以释放密钥对上下文对象所占用的内存。

   以下是 `EVP_PKEY_CTX_free` 函数的示例使用方式：

   ```c
   void EVP_PKEY_CTX_free(EVP_PKEY_CTX *ctx);
   ```

   参数解释：
   - `ctx`：指向要释放内存的密钥对上下文对象的指针。

## 3.2 读写秘钥

1. `BIO_new_file` 是 OpenSSL 中用于创建适用于文件 I/O 的 `BIO` 对象的函数之一。它允许将文件与 `BIO` 抽象接口结合使用，以便进行读取或写入文件的操作。

   以下是 `BIO_new_file` 函数的示例使用方式：

   ```c
   BIO *BIO_new_file(const char *filename, const char *mode);
   ```

   参数解释：
   - `filename`：要进行读取或写入的文件的名称或路径。
   - `mode`：表示文件操作模式的字符串。常见的模式包括：
     - `"r"`：只读模式。
     - `"w"`：写入模式，如果文件不存在则创建，如果文件存在则截断。
     - `"a"`：追加模式，在文件末尾写入数据。
     - `"rb"`：以二进制格式打开文件进行只读操作。
     - `"wb"`：以二进制格式打开文件进行写入操作。
     - `"ab"`：以二进制格式打开文件进行追加操作。

   返回值：
   - 成功：指向新创建的文件 `BIO` 对象的指针。
   - 失败：返回 `NULL`。
     - `BIO_flush` 是 OpenSSL 中用于刷新 `BIO` 对象的函数之一。功能等同于C语言的`fflush`（将内存的数据马上刷到磁盘文件）


   以下是 `BIO_flush` 函数的示例使用方式：

   ```c
   int BIO_flush(BIO *bio);
   ```

   参数解释：

   - `bio`：指向要刷新的 `BIO` 对象的指针。

   返回值：

   - 成功：返回 1。
   - 失败：返回 0。

2. `BIO_free` 是 OpenSSL 中用于释放 `BIO` 对象的函数之一。

   以下是 `BIO_free` 函数的示例使用方式：

   ```c
   void BIO_free(BIO *bio);
   ```

   参数解释：

   - `bio`：指向要释放的 `BIO` 对象的指针。

3. `EVP_PKEY_size` 是 OpenSSL 中用于获取密钥对的长度（以字节为单位）的函数之一。它返回给定密钥对的长度。

   以下是 `EVP_PKEY_size` 函数的示例使用方式：

   ```c
   int EVP_PKEY_size(const EVP_PKEY *pkey);
   ```

   参数解释：

   - `pkey`：指向要查询长度的密钥对的指针。

   返回值：

   - 如果密钥对有效且支持长度查询，则返回密钥对的长度（以字节为单位）。
   - -1：如果密钥对无效或不支持长度查询。

4. `PEM_write_bio_PUBKEY` 是 OpenSSL 中用于将公钥对象写入到 `BIO` 对象中，以 PEM 格式进行编码的函数之一。

   以下是 `PEM_write_bio_PUBKEY` 函数的示例使用方式：

   ```c
   int PEM_write_bio_PUBKEY(BIO *bp, EVP_PKEY *x);
   ```

   参数解释：
   - `bp`：指向要写入的 `BIO` 对象的指针。
   - `x`：指向要写入 `BIO` 对象的公钥对象的指针。

   返回值：
   - 成功：返回写入的字节数。
   - 失败：返回 0。

5. `PEM_read_bio_PUBKEY` 是 OpenSSL 库中的一个函数，用于从一个 BIO 对象（在内存中的数据流）中读取 PEM 编码的公钥。

   在 OpenSSL 中，PEM 编码是一种用 Base64 编码的 ASCII 格式，用于表示加密算法的密钥、证书和其他类型的加密数据。PEM 编码的公钥通常存储在以 ".pem" 或 ".pub" 为后缀的文件中。

   `PEM_read_bio_PUBKEY` 函数的声明如下：

   ```c
   #include <openssl/pem.h>
   
   EVP_PKEY *PEM_read_bio_PUBKEY(BIO *bp, EVP_PKEY **x, pem_password_cb *cb, void *u);
   ```

   该函数接受以下参数：

   - `bp`：指向 BIO 对象的指针，可用于读取 PEM 文件中的数据或从其他数据源读取 PEM 格式的数据。
   - `x`：指向 EVP_PKEY 指针的指针，用于接收读取的公钥。
   - `cb`：一个回调函数，用于处理密码（如果 PEM 文件有密码保护）。
   - `u`：用户自定义数据，在回调函数中可以使用。

   返回值：

   - 成功，返回 EVP_PKEY 指针，与参数中EVP_PKEY **x相关的一级指针指向的地址是同一块
   - 失败，返回 NULL。

   `PEM_read_bio_PUBKEY` 函数读取 PEM 编码的公钥，并将结果存储在 EVP_PKEY 结构体中。

   

6. `PEM_write_bio_PrivateKey` 是 OpenSSL 中用于将私钥对象写入到 `BIO` 对象中，以 PEM 格式进行编码的函数之一。

   以下是 `PEM_write_bio_PrivateKey` 函数的示例使用方式：

   ```c
   int PEM_write_bio_PrivateKey(BIO *bp, EVP_PKEY *x, 
       const EVP_CIPHER *enc, unsigned char *kstr, 
       int klen, pem_password_cb *cb, void *u);
   ```

   参数解释：
   - `bp`：指向要写入的 `BIO` 对象的指针。
   - `x`：指向要写入 `BIO` 对象的私钥对象的指针。
   - `enc`：表示私钥加密算法的对称密码的 `EVP_CIPHER` 对象指针。如果不需要加密私钥，可以将其设为 `NULL`。
   - `kstr`：表示用于加密私钥的密钥的指针。
   - `klen`：表示用于加密私钥的密钥的长度。
   - `cb`：是一个回调函数，用于提供加密密钥的密码。当私钥加密使用了密码时，需要提供回调函数来输入密码，如果不需要密码，则可以将其设为 `NULL`。
   - `u`：是传递给回调函数的用户数据指针。

   返回值：
   - 成功：返回写入的字节数。
   - 失败：返回 0。

7. `PEM_read_bio_PrivateKey` 是 OpenSSL 库中的一个函数，用于从一个 BIO 对象（在内存中的数据流）中读取 PEM 编码的私钥。

   在 OpenSSL 中，PEM 编码是一种用 Base64 编码的 ASCII 格式，用于表示加密算法的密钥、证书和其他类型的加密数据。PEM 编码的私钥通常存储在以 ".pem" 或 ".key" 为后缀的文件中。

   `PEM_read_bio_PrivateKey` 函数的声明如下：

   ```c
   #include <openssl/pem.h>
   
   EVP_PKEY *PEM_read_bio_PrivateKey(BIO *bp, EVP_PKEY **x, pem_password_cb *cb, void *u);
   ```

   该函数接受以下参数：

   - `bp`：指向 BIO 对象的指针，可用于读取 PEM 文件中的数据或从其他数据源读取 PEM 格式的数据。
   - `x`：指向 EVP_PKEY 指针的指针，用于接收读取的私钥。
   - `cb`：一个回调函数，用于处理密码（如果 PEM 文件有密码保护）。
   - `u`：用户自定义数据，在回调函数中可以使用。

   返回值：

   - 成功，返回 EVP_PKEY 指针
   - 失败，返回 NULL。

   

8. `PEM_write_PUBKEY`是OpenSSL中用于将公钥对象以PEM格式编码并写入文件中的函数之一。

   以下是`PEM_write_PUBKEY`函数的示例使用方式：

   ```c
   int PEM_write_PUBKEY(FILE *fp, EVP_PKEY *x);
   ```

   参数解释：
   - `fp`：指向要写入的`FILE`对象的指针。这通常是打开的文件指针。
   - `x`：指向要写入`FILE`对象的公钥对象的指针。

   返回值：
   - 成功：返回1。
   - 失败：返回0。

9. `PEM_read_PUBKEY` 是 OpenSSL 库中的一个函数，用于从一个 PEM 文件或内存中读取 PEM 编码的公钥。

   在 OpenSSL 中，PEM 编码是一种用 Base64 编码的 ASCII 格式，用于表示加密算法的密钥、证书和其他类型的加密数据。PEM 编码的公钥通常存储在以 ".pem" 或 ".pub" 为后缀的文件中。

   `PEM_read_PUBKEY` 函数的声明如下：

   ```c
   #include <openssl/pem.h>
   
   EVP_PKEY *PEM_read_PUBKEY(FILE *fp, EVP_PKEY **x, pem_password_cb *cb, void *u);
   EVP_PKEY *PEM_read_PUBKEY_bio(BIO *bp, EVP_PKEY **x, pem_password_cb *cb, void *u);
   ```

   这两个函数分别接受不同的参数来源：

   - `PEM_read_PUBKEY`：从一个文件中读取 PEM 格式的公钥。
   - `PEM_read_PUBKEY_bio`：从一个 BIO 对象中读取 PEM 格式的公钥。

   这两个函数接受的其他参数相同：

   - `fp` 或 `bp`：一个指向文件或 BIO 对象的指针，用于读取 PEM 格式的数据。
   - `x`：指向 EVP_PKEY 指针的指针，用于接收读取的公钥。
   - `cb`：一个回调函数，用于处理密码（如果 PEM 文件有密码保护）。
   - `u`：用户自定义数据，在回调函数中可以使用。

   这两个函数的使用方式和 `PEM_read_bio_PrivateKey` 类似，只是它们用于读取公钥而不是私钥。

   

11. `PEM_write_PrivateKey` 是 OpenSSL 中用于将私钥对象以 PEM 格式编码并写入文件的函数之一。

    以下是 `PEM_write_PrivateKey` 函数的示例使用方式：

    ```c
    int PEM_write_PrivateKey(FILE *fp, EVP_PKEY *x, 
                             const EVP_CIPHER *enc,
                            unsigned char *kstr, int klen,
                            pem_password_cb *cb, void *u);
    ```

    参数解释：
    - `fp`：指向要写入的 `FILE` 对象的指针，通常是一个打开的文件指针。
    - `x`：指向要写入 `FILE` 对象的私钥对象的指针。
    - `enc`：一个指向 `EVP_CIPHER` 结构的指针，用于加密私钥。如果不需要加密，则传入 `NULL`。
    - `kstr`：一个指向密钥字符串的指针，用于提供加密私钥所需的密码。可以为 `NULL`。
    - `klen`：密钥字符串的长度，如果为 0，则默认为字符串的长度。
    - `cb`：一个指向密码回调函数的指针，用于提供加密私钥所需的密码。可以为 `NULL`。
    - `u`：一个指向自定义数据的指针，通过回调函数传递给密码回调函数。

    返回值：
    - 成功：返回 1。
    - 失败：返回 0。

12. `PEM_read_PrivateKey` 是 OpenSSL 库中的一个函数，用于从一个 PEM 文件或内存中读取 PEM 编码的私钥。

    在 OpenSSL 中，PEM 编码是一种用 Base64 编码的 ASCII 格式，用于表示加密算法的密钥、证书和其他类型的加密数据。PEM 编码的私钥通常存储在以 ".pem" 为后缀的文件中。

    `PEM_read_PrivateKey` 函数的声明如下：

    ```c
    #include <openssl/pem.h>
    
    EVP_PKEY *PEM_read_PrivateKey(FILE *fp, EVP_PKEY **x, pem_password_cb *cb, void *u);
    EVP_PKEY *PEM_read_PrivateKey_bio(BIO *bp, EVP_PKEY **x, pem_password_cb *cb, void *u);
    ```

    这两个函数分别接受不同的参数来源：

    - `PEM_read_PrivateKey`：从一个文件中读取 PEM 格式的私钥。
    - `PEM_read_PrivateKey_bio`：从一个 BIO 对象中读取 PEM 格式的私钥。

    这两个函数接受的其他参数相同：

    - `fp` 或 `bp`：一个指向文件或 BIO 对象的指针，用于读取 PEM 格式的数据。
    - `x`：指向 EVP_PKEY 指针的指针，用于接收读取的私钥。
    - `cb`：一个回调函数，用于处理密码（如果 PEM 文件有密码保护）。
    - `u`：用户自定义数据，在回调函数中可以使用。

    


## 3.3 加解密

1. `EVP_PKEY_CTX_new` 是 OpenSSL 库中用于创建密钥上下文（Key Context）的函数之一。该函数用于创建与给定密钥对象（`EVP_PKEY`）相关联的密钥上下文（`EVP_PKEY_CTX`）。

   函数原型如下：
   ```c
   EVP_PKEY_CTX *EVP_PKEY_CTX_new(EVP_PKEY *pkey, ENGINE *e);
   ```

   该函数的参数包括：

   - `pkey`：与上下文关联的密钥对象。这可以是一个公钥、私钥或对称密钥对象，具体取决于使用场景。
   - `e`：可选参数，与上下文关联的引擎（Engine）。如果不需要使用特定引擎，可以传入 `NULL`。

   函数返回值为 `EVP_PKEY_CTX` 类型的指针，即新创建的密钥上下文对象。

   

   密钥上下文是 OpenSSL 中用于管理密钥操作的结构。它提供了密钥算法相关的一些功能和选项，例如密钥生成、签名、验证等。通过创建密钥上下文，可以在这个上下文中设置一些特定的参数和属性，以便后续的密钥操作能够进行。创建密钥上下文后，可以使用其他函数进一步配置和使用该上下文。

   示例代码：
   ```c
   #include <openssl/evp.h>
   
   // 创建密钥上下文
   EVP_PKEY_CTX *ctx = EVP_PKEY_CTX_new(pkey, NULL);
   if (ctx == NULL) 
   {
       // 处理创建失败的情况
       // ...
   } 
   else 
   {
       // 在上下文中进行密钥操作
       // ...
       // 最后记得释放上下文资源
       EVP_PKEY_CTX_free(ctx);
   }
   ```

   需要注意的是，使用完密钥上下文后应该调用 `EVP_PKEY_CTX_free` 函数来释放相应的资源，以避免内存泄漏。

2. `EVP_PKEY_encrypt_init` 是 OpenSSL 库中用于初始化使用非对称密钥进行加密操作的函数。

   函数原型如下：
   ```c
   int EVP_PKEY_encrypt_init(EVP_PKEY_CTX *ctx);
   ```

   该函数的参数为 `EVP_PKEY_CTX` 类型的指针，表示要进行加密操作的密钥上下文。

   需要注意，`EVP_PKEY_encrypt_init` 函数仅用于初始化加密操作的上下文，并不进行实际的加密操作。在初始化之后，还需要通过其他函数来设置和执行实际的加密操作，具体函数和步骤因实际需求而异。

3. `EVP_PKEY_CTX_set_rsa_padding` 是 OpenSSL 库中用于设置 RSA 非对称加密填充方式的函数之一。可用于设置 RSA 加密或解密操作的填充方式。非对称加密不需要分组，填充是为了提高安全等级。

   函数原型如下：
   ```c
   int EVP_PKEY_CTX_set_rsa_padding(EVP_PKEY_CTX *ctx, int pad);
   ```

   该函数的参数包括：

   - `ctx`：RSA 加密或解密操作的上下文（`EVP_PKEY_CTX`）。
   - `pad`：要设置的加密填充（padding）方式，可以是以下值之一：
     - `RSA_PKCS1_PADDING`：PKCS#1 填充方式，是最常见的 RSA 填充方式。
     - `RSA_PKCS1_OAEP_PADDING`：PKCS#1 OAEP 填充方式，带有随机性质的填充方式，安全性更高。
     - `RSA_NO_PADDING`：不进行填充操作，仅加密或解密数据。

   该函数设置的 RSA 填充方式会对整个上下文生效，并且之后进行的所有 RSA 加密或解密操作都将使用该填充方式。

   需要注意的是，RSA 加密填充方式的选择对安全性和性能影响较大。在选择填充方式时应根据具体的需求进行评估，选择适当的填充方式。

   可加密的最大数据长度 = 密钥位数bits/8 - 11，11是填充

4. `EVP_PKEY_encrypt` 是 OpenSSL 库中用于使用非对称密钥进行加密操作的函数之一。

   函数原型如下：

   ```c
   int EVP_PKEY_encrypt(EVP_PKEY_CTX *ctx,
            unsigned char *out, size_t *outlen,
            const unsigned char *in, size_t inlen);
   ```

   该函数的参数包括：

   - `ctx`：指向 EVP_PKEY_CTX 对象的指针，用于进行加密操作的上下文。
   - `out`：指向输出缓冲区的指针，用于存储加密后的数据。
   - `outlen`：指向保存输出数据长度的变量的指针，同时也作为输入来指定输出缓冲区的大小。
   - `in`：指向输入缓冲区的指针，包含需要加密的数据。
   - `inlen`：输入数据的长度。

5. `EVP_PKEY_decrypt` 是 OpenSSL 库中用于使用非对称密钥进行解密操作的函数之一。

   函数原型如下：
   ```c
   int EVP_PKEY_decrypt(EVP_PKEY_CTX *ctx, 
             unsigned char *out, size_t *outlen,
             const unsigned char *in, size_t inlen);
   ```

   该函数的参数包括：

   - `ctx`：指向 `EVP_PKEY_CTX` 对象的指针，用于进行解密操作的上下文。
   - `out`：指向输出缓冲区的指针，用于存储解密后的数据。
   - `outlen`：指向保存输出数据长度的变量的指针，同时也作为输入来指定输出缓冲区的大小。
   - `in`：指向输入缓冲区的指针，包含需要解密的数据。
   - `inlen`：输入数据的长度。
   

## 3.4 签名和校验

签名和校验时不要使用带OAEP的填充，这会使生成的数据长度不可控

1. `EVP_PKEY_sign_init` 是 OpenSSL 库中用于初始化使用非对称密钥进行签名操作的函数之一。

   函数原型如下：
   ```c
   int EVP_PKEY_sign_init(EVP_PKEY_CTX *ctx);
   ```

   该函数的参数是一个指向 `EVP_PKEY_CTX` 上下文结构的指针，该上下文结构用于保存与密钥相关的状态和参数。

   通过调用 `EVP_PKEY_sign_init` 来初始化签名操作的上下文后，可以通过其他函数设置或修改与签名操作相关的属性和参数，比如设置签名算法、添加要签名的数据等。

2. `EVP_PKEY_CTX_set_signature_md` 是 OpenSSL 库中用于设置签名算法的函数之一。

   函数原型如下：
   ```c
   int EVP_PKEY_CTX_set_signature_md(EVP_PKEY_CTX *ctx, const EVP_MD *md);
   ```

   该函数的参数包括：

   - `ctx`：指向 `EVP_PKEY_CTX` 上下文结构的指针，用于设置签名算法。
   - `md`：指向 `EVP_MD` 结构的指针，表示要使用的签名算法。

   通过调用 `EVP_PKEY_CTX_set_signature_md`，可以设置签名操作上下文使用的签名算法。签名算法由 OpenSSL 中的 `EVP_MD` 结构表示，其中包含有关算法的信息，如名称、摘要长度等。

3. `EVP_PKEY_sign` 是 OpenSSL 库中用于使用非对称密钥进行签名操作的函数之一。

   函数原型如下：
   ```c
   int EVP_PKEY_sign(EVP_PKEY_CTX *ctx, 
           unsigned char *sig, size_t *siglen,
           const unsigned char *tbs, size_t tbslen);
   ```

   该函数的参数包括：

   - `ctx`：指向 `EVP_PKEY_CTX` 上下文结构的指针，表示签名操作的上下文。
   - `sig`：指向缓冲区的指针，用于存储签名结果。
   - `siglen`：指向 `sig` 缓冲区长度的指针，表示输入时表示 `sig` 缓冲区的长度，输出时表示实际写入 `sig` 的字节数。
   - `tbs`：指向要签名的数据的指针。
   - `tbslen`：要签名的数据的长度。

   在调用 `EVP_PKEY_sign` 函数之前，需要先使用 `EVP_PKEY_sign_init` 和其他相关函数对 `EVP_PKEY_CTX` 上下文结构进行初始化和设置。

4. `EVP_PKEY_verify_init` 是 OpenSSL 库中用于使用非对称密钥进行验签操作的函数之一。

   函数原型如下：
   ```c
   int EVP_PKEY_verify_init(EVP_PKEY_CTX *ctx);
   ```

   该函数的参数包括：

   - `ctx`：指向 `EVP_PKEY_CTX` 上下文结构的指针，表示验签操作的上下文。

   在调用 `EVP_PKEY_verify_init` 函数之后，还需要调用 `EVP_PKEY_CTX_set_signature_md` 函数设置验签操作使用的签名算法，并通过调用 `EVP_PKEY_CTX_set_rsa_padding` 等其他函数设置验签时使用的其他参数和属性。然后，使用 `EVP_PKEY_verify` 函数进行验签操作。

5. `EVP_PKEY_verify` 是 OpenSSL 库中使用非对称密钥进行验签操作的函数之一。

   函数原型如下：
   ```c
   int EVP_PKEY_verify(EVP_PKEY_CTX *ctx, 
          const unsigned char *sig, size_t siglen,
          const unsigned char *tbs, size_t tbslen);
   ```
   
   该函数的参数包括：
   
   - `ctx`：指向 `EVP_PKEY_CTX` 上下文结构的指针，表示验签操作的上下文。
   - `sig`：指向签名的缓冲区。
   - `siglen`：签名缓冲区的长度。
   - `tbs`：指向待验签数据的缓冲区。哈希值
   - `tbslen`：待验签数据缓冲区的长度。
   
   `EVP_PKEY_verify` 函数用于对给定的签名和待验签数据进行验签操作，并返回验签结果。
   
   函数返回值：
   
   - 返回 1 表示验签成功
   - 返回值为 0 表示验签失败
   - 返回值为 -1 表示验签操作出现错误

# 4. Base64

使用字符表示二进制数据：A-Z,a-z,0-9,+,/，共64个字符

- 二进制数据直接在网络环境中进行传输，在解析时可能出现问题
- 二进制数据在本地显示时，如果遇到''\0'后面的可能不显示
- 不支持中文的工具存储带有中文的数据块，可以先用Base64进行编码，解决中文乱码。

`BIO`（I/O 缓冲区对象）是 OpenSSL 中与 I/O 操作相关的抽象概念，它可以用于读取和写入数据。`BIO_new` 函数根据指定的 `method` 创建一个新的 `BIO` 对象，并返回指向该对象的指针。

1. `BIO_new` 是 OpenSSL 库中用于创建 `BIO` 对象的函数之一。

   函数原型如下：
   ```c
   BIO *BIO_new(const BIO_METHOD *method);
   ```

   该函数的参数为 `BIO_METHOD` 结构体指针 `method`，表示要使用的 BIO 方法。

   要获取一个 `BIO_METHOD*` 指针，你可以使用 OpenSSL 库中一组已经定义好的 `BIO_METHOD` 对象。这些 `BIO_METHOD` 对象通常以 `BIO_s_` 开头，表示特定类型的 `BIO` 操作方法。

   以下是几个常用的 `BIO_METHOD` 对象及其对应的函数：

   - `BIO_s_file()`：用于文件 I/O 操作。
   - `BIO_s_mem()`：用于内存缓冲区的读写操作。
   - `BIO_s_socket()`：用于套接字 I/O 操作。

   你可以直接通过调用这些函数来获取对应的 `BIO_METHOD*` 指针。例如，要获取一个文件 `BIO_METHOD*`，可以使用 `BIO_s_file()` 函数，如下所示：
   ```c
   #include <openssl/bio.h>
   BIO_METHOD *biom = BIO_s_file();
   ```

   获取到 `BIO_METHOD*` 指针后，你就可以将其传递给 `BIO_new()` 函数来创建具有指定方法的 `BIO` 对象。

   需要注意的是，不同的 `BIO_METHOD` 对象具有不同的特性和用途，你应根据自己的需求选择适合的方法。可以参考 OpenSSL 文档或相关文献以获取更多关于不同 `BIO_METHOD` 对象的详细信息。

2. `BIO_push` 是 OpenSSL 库中用于将两个 `BIO` 对象连接起来的函数。

   函数原型如下：
   ```c
   BIO *BIO_push(BIO *bio, BIO *next);
   ```

   该函数的参数为要连接的两个 `BIO` 对象，其中 `bio` 是当前使用的 `BIO` 对象，`next` 是要连接的下一个 `BIO` 对象。该函数将 `next` 对象串联在 `bio` 对象之后，形成一个 `BIO` 对象链。

   需要注意的是，当连接多个 `BIO` 对象时，应将它们以正确的顺序连接起来，确保数据可以按照正确的顺序流经整个 `BIO` 对象链。例如，如果需要在内存缓冲区和文件之间进行数据传输，应该先将内存缓冲区 `BIO` 对象链接到文件 `BIO` 对象之后，这样在写入数据时，数据会先写入内存缓冲区，然后再写入文件。

3. `BIO_write` 是 OpenSSL 库用于在 `BIO` 对象中写入数据的函数，其函数原型如下：

   ```c
   int BIO_write(BIO *bio, const void *buf, int len);
   ```
   该函数的三个参数分别为：

   - 要写入数据的 `BIO` 对象指针 `bio`
   - 要写入的数据缓冲区指针 `buf`
   - 要写入的数据长度 `len`。

   函数返回一个整数，表示实际写入的数据长度。

4. `BIO_read` 是 OpenSSL 库用于从 `BIO` 对象中读取数据的函数，其函数原型如下：

   ```c
   int BIO_read(BIO *bio, void *buf, int len);
   ```
   该函数的三个参数分别为：

   - 要读取数据的 `BIO` 对象指针 `bio`
   - 用于存储读取数据的缓冲区指针 `buf`
   - 要读取的最大数据长度 `len`

   函数返回一个整数，表示实际读取的数据长度。

   需要注意的是，`BIO_read` 函数可能会返回 0，表示已经没有更多数据可供读取。此外，如果返回的读取数据长度小于预期的长度 `len`，应当根据实际需求进行处理。

5. `BIO_get_mem_ptr` 是 OpenSSL 库中一个用于获取内存 `BIO` 对象中的数据指针和数据长度的函数。该函数会返回一个 `BIO_MEM_PTR` 结构体，包含了指向数据的指针和数据的长度。

   函数原型如下：
   ```c
   int BIO_get_mem_ptr(BIO *bio, char **pp);
   ```

   需要注意的是，获取到的数据指针 `ptr` 指向的数据是内存 BIO 对象中的数据，因此在使用数据时需要保证内存 BIO 对象的有效性，避免发生悬空指针的问题。

6. `BIO_free_all` 是 OpenSSL 库用于释放 `BIO` 对象以及其关联资源的函数。该函数会递归地释放与 `BIO` 对象相关联的所有资源，包括底层的文件描述符、内存缓冲区等。

   函数原型如下：

   ```c
   void BIO_free_all(BIO *bio);
   ```

   需要注意的是，当调用 `BIO_free_all` 时，函数会自动递归释放 `bio` 对象的所有子 `BIO` 对象，以及其他相关资源。因此，无需手动释放子 `BIO` 对象或者其他关联资源。

   使用 `BIO_free_all` 函数可以确保在程序结束或者不再需要使用 `BIO` 对象时，及时释放相关资源，避免内存泄漏的问题。

