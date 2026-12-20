# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
with open("story.txt", "w") as file:

    file.write(
    
        "A rose is red.\n"
        
        "A violet is blue.\n"
        
        "Today is a sunny day.\n"
        
        "There is a playground.\n"
        
        "I love to observe them and this is why.\n"
        
    )

with open("story.txt", "r") as file:

    count = 0
    
    for line in file:
    
        if line and line[0] != 'T':
        
            count += 1

print("Number of lines not starting with 'T':", count)



## Output
<img width="473" height="30" alt="image" src="https://github.com/user-attachments/assets/2ba5711a-78f5-4879-af99-7a9ad034f348" />

## Result
Thus, the Python program to read story.txt and count the number of lines that do not start with the alphabet 'T' was written, executed, and verified successfully.
