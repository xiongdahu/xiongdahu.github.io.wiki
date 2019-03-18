---
title: 'Java的String和数组的常用方法'
date: 2016-10-10
tags: 
  - java
  - code
--- 

下面是常用的String和数组的一些方法，有些技巧在面试笔试题很有用。做个笔记，因为是从onenote拷贝过来的，就不调整格式了。直接看吧
```	
        1. 字符创驻留（String Interning）：
	2. int 变成String ：
	    1.) String s = String.valueOf(i);
	　　 2.) String s = Integer.toString(i);
	　　 3.) String s = "" + i;
	3. string to int：
	第一种方法：i=Integer.parseInt(s);
	第二种方法：i=Integer.valueOf(s).intValue();
	parseInt returns an int primitive while valueOf returns an Integer object.
	4. String变成char数组 toCharArray()
	
	5. char[] 到String ：
	
	String s = String.valueOf(ch);
	
	6. + 还是StringBuilder？ +会被换成StringBuilder，所以在循环中不要使用 +，在循环外创建StringBuilder，在循环内使用sb.append()；
	
	
	7. char[i]=0;//将该位变成一个空格。
	
	8. 反转字符串：
	new StringBuilder(hi).reverse().toString()
	
	来自 <http://stackoverflow.com/questions/7569335/reverse-a-string-in-java> 
	
	9. 删除字符起始的连续0：s.replaceFirst("^0+(?!$)", "")
	
	String[] in = {
    "01234",         // "[1234]"
    "0001234a",      // "[1234a]"
    "101234",        // "[101234]"
    "000002829839",  // "[2829839]"
    "0",             // "[0]"
    "0000000",       // "[0]"
    "0000009",       // "[9]"
    "000000z",       // "[z]"
    "000000.z",      // "[.z]"
};
for (String s : in) {
    System.out.println("[" + s.replaceFirst("^0+(?!$)", "") + "]");
}
	
	来自 <http://stackoverflow.com/questions/2800739/how-to-remove-leading-zeros-from-alphanumeric-text> 
	
	
	10. 构建数组的三种方式：
	String[] aArray = new String[5];
String[] bArray = {"a","b","c", "d", "e"};
String[] cArray = new String[]{"a","b","c","d","e"};
	如果是Object[]则：Object[] oArray = new Object[]{new Object(),};
	
	
	打印 Arrays.toString(array);
	转换成Arraylist：Arrays.asList(array);//不可变长的list
	检查是否包含：boolean b = Arrays.asList(stringArray).contains("a");
	11. 二维数组：  
	        int[][] arr ={{1,2,3},{4,5,6}}; 
	这样也是可以的：
		int a[][] = {{1,2},{3,4,5,6},{7,8,9}} ;//不要这么做，这是语言设计照顾c语言语法 
	检查多少列：    arr[0].length检查多少行：       arr.length
	
	注意：数组是一个对象，所以变量也是保存引用，通过引用的修改数组，会被反映到所有引用中。
	public change(int[] arr){
		arr[0] = 1;//这个会修改传入的数组的内容
	}
	
	数组排序：
	Arrays.sort(array);
	
	数组和collection的相互切换：List list  =Arrays.asList( arr); // Fixed size! 
	Stream<Integer> toStream       = Arrays.stream( arr);
	Integer[]       fromStream     = toStream.toArray( Integer[]::new );
	
	来自 <http://stackoverflow.com/documentation/java/99/arrays#t=201608040330465339134> 
	
	Arrays.fill(array8, "abc");    
	
	Arrays.fill(array8, 1, 2, "aaa");  // Placing "aaa" from index 1 to 2.
	int[] array = new int[5];
	//java8
	Arrays.setAll(array, i -> i); // The array becomes { 0, 1, 2, 3, 4 }.
	
	
	String[] stringArray = new String[] {"foo", "bar", "baz"};
List<String> stringList = Arrays.asList(stringArray);//是array的视图
	
	String[] stringArray = new String[] {"foo", "bar", "baz"};
List<String> stringList = new ArrayList<String>(Arrays.asList(stringArray));
	
	Integer[] integerArray = set.toArray(new Integer[0]);  
	
	//java 8
	String[] strings = list.stream().toArray(String[]::new);
	
	
	12. Java8给String添加了静态方法，join，可以个一个String元素的集合除了最后一个元素的所有添加分隔符：
	Collection<String> names = new ArrayList<>();
			names.add("john");
			names.add("hsiung");
			names.add("wen");
			names.add("gui");
			System.out.println(String.join(",", names));
		
	//john,hsiung,wen,gui,这里很聪明地没有最后一个元素添加逗号。这个方法在js中早有了。
	
	
	13. 检查字符串是否只包含数字：
	if (text.matches("[0-9]+"))
	
	14. ascii排序一个字符串：
	        String s  = "aeiouAEIOUuuu";
	        char[] ch = s.toCharArray();
	        Arrays.sort(ch);
	        String sorted =  new  String(ch);//AEIOUaeiouuuu
	
	将小写字母放前面：
	        StringBuilder sb = new StringBuilder(sorted);
	        for (int i = 0; i < sb.length(); ++i) {
	            if (Character.isLowerCase(sb.charAt(i))) {
	                sb.insert(i++, ' ');
	                break;
	            }
	        }
	        String[] result = sb.toString().split(" ");
	        String res = result[1] + result[0];
	
	来自 <http://stackoverflow.com/questions/14827189/split-based-on-uppercase-in-java> 
	
	
	
	
	15. I have a String such as "thisIsMyString" and I need to convert it to a String[] {"this", "Is", "My", "String"}.
	String s = "thisIsMyString";
String[] r = s.split("(?=\\p{Upper})");
	
	Y(?=X) matches Y followed by X, but doesn't include X into match. So (?=\\p{Upper}) matches an empty sequence followed by a uppercase letter, and split uses it as a delimiter.
	By the way, it doesn't work with thisIsMyÜberString too. For non-ASCII uppercase letters you need a Unicode uppercase character class instead of POSIX one:
	String[] r = s.split("(?=\\p{Lu})");
	
	
	16. 检查字符串是否包含某个字符：
	string.indexOf('a').//char
	If the 'a' is present in string, it returns the index(>=0). If not, it returns -1. So, a non-negative return value means that 'a' is present in the string.
	
	or:
	s.contains("c") //注意，是字符串；
	来自 <http://stackoverflow.com/questions/506105/how-can-i-check-if-a-single-character-appears-in-a-string> 
	
	
	
	17. convert char to String：
	You can use Character.toString(char). Note that this method simply returns a call to String.valueOf(char)// // most efficient, which also works.
	
	or：
	String s = "" + 's';
	But this compiles down to:
	String s = new StringBuilder().append("").append('s').toString();
	which is less efficient because the StringBuilder is backed by a char[] (over-allocated by StringBuilder() to 16), only for that array to be defensively copied by the resulting String.
	String.valueOf(char) "gets in the back door" by wrapping the char in a single-element array and passing it to the package private constructor String(char[], boolean), which avoids the array copy.
	
	18. A List, by definition, always preserves the order of the elements. This is true not only of ArrayList, but LinkedList, Vector, and any other class that implements the java.util.List interface.
	
	
	19. string检查是否包含大小写boolean hasUppercase = !password.equals(password.toLowerCase());
boolean hasLowercase = !password.equals(password.toUpperCase());
	来自 <http://stackoverflow.com/questions/16127923/checking-letter-case-upper-lower-within-a-string-in-java> 
	
	检查是否包含数字：
	str.matches(".*\\d+.*");
	
	来自 <http://stackoverflow.com/questions/18590901/check-if-a-string-contains-numbers-java> 
	
	检查至少含有一个特殊字符（非数字和字母）
	boolean hasSpecial   = !password.matches("[A-Za-z0-9 ]*");//Checks at least one char is not alpha nor numeric
	
	来自 <http://stackoverflow.com/questions/16127923/checking-letter-case-upper-lower-within-a-string-in-java> 
	
```
	
	
	
	
