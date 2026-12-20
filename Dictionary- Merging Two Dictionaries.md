## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program

def merge(dict1, dict2):

  merged_dict = {**dict1, **dict2}
  
  return merged_dict


dict1 = {'a': 10, 'b': 20}

dict2 = {'b': 30, 'c': 40}

result = merge(dict1, dict2)

print("Merged Dictionary:", result)


## Output
<img width="502" height="31" alt="image" src="https://github.com/user-attachments/assets/b904171a-5ef9-4c4a-bb3d-d52d78477e84" />

## Result
Thus, the Python program to merge two dictionaries and combine their key-value pairs using the ** unpacking operator was written, executed, and the output was verified successfully.
