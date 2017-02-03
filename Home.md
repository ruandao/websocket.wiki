疑问：为什么客户端发送信息给服务端的时候，需要对内容进行掩码操作  
掩码的算法：   result-octet-i = source-octet-i xor mask-key-octet-j   ( j = i % 4)  
说是可以防止恶意攻击，但是，掩码和内容是放在一起的，这样和明文有什么区别？