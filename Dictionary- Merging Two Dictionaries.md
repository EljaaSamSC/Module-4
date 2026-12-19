## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
~~~
dict1 = {
    "a": 10,
    "b": 20,
    "c": 30
}

dict2 = {
    "b": 200,
    "d": 40,
    "e": 50
}

def merge(d1, d2):
    merged_dict = {**d1, **d2}
    return merged_dict


result = merge(dict1, dict2)

print("Merged Dictionary:", result)
~~~
## Output

<img width="707" height="58" alt="image" src="https://github.com/user-attachments/assets/dd67aedc-f411-4129-93e1-d6fa5875c89a" />

## Result
Thus,the python program has been executed successfully.
