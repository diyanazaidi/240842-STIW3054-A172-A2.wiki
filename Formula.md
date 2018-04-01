## `Formula for applied statistic`

1. Find maximum number of words for each line
```java
                if (m>max)
                {
                    lines = ttlline;
                    max = m;
                }
```

2. Find minimum number of words for each line
```java
               if (m<min)
                {
                    lines = ttlline;
                    min = m;
                }
```

3. Find average number of words for each line
```java 
                sum+=m;
                avg=sum/ttlline;
```

4. Find the number of words, charachter from txt file
```java
            while (line != null) {
                ttlline++;
                charCount = charCount + line.length();

                String[] myWords = line.replaceAll("\\s", " ").split(" ");
                
                for (String s : myWords) {
                    charCount2 = charCount2 + s.length();
                   
                }
                count = count + myWords.length;

                line = br.readLine();
            }
```

5. Find the mode of each character
```java
            HashMap<Character, Integer> map = new HashMap<Character, Integer>();
```