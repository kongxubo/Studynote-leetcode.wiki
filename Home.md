#### leetcode知识点总结：

1.  

```
strs.substring(0, i);   从strs中截取第0位到第i位。
```



2. 

```
 str.charAt(i);   
 例如有String str = "leetcode"; 则str.charAt(0) 为"l"，str.charAt(1) 为"e"。
```



3. int型范围最小和最大值可用Integer.MAX_VALUE和Integer.MIN_VALUE。



4. 

```
toCharArray() 将一个字符串内容转换为字符数组。
```

```
for(char c:s.toCharArray())写成for( ; ;)形式为 

char[] cs = s.toCharArray();

  for(int i=0;i<cs.length;i++){

  char c = cs[i];

  }       使用for (char c : s)时会复制一个s字符串再进行遍历操作
```



5. 链表合并或者删除时，可以先在前面添加一个哨兵。dummyHead，方便合并和删除使用。

   

6. java中equals以及==得用法

   “==”比较两个变量本身的值，即两个对象在内存中的首地址。

   “equals()”比较字符串中所包含的内容是否相同。



7. String为字符串常量，而StringBuilder和StringBuffer均为字符串变量

   执行速度，在这方面运行速度快慢为：StringBuilder > StringBuffer > String