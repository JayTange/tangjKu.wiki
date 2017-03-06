
- 将byte数组转成16进制字符串
~~~
    StringBuffer hexValue = new StringBuffer();
    for (int i = 0; i < md5Bytes.length; i++) {
    int val = ((int) md5Bytes[i]) & 0xff;
        if (val < 16) { 
              hexValue.append("0");
            }
              hexValue.append(Integer.toHexString(val));
            }
        return hexValue.toString();
~~~

