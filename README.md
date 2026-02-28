n Python, a lambda refers to an anonymous function—meaning a function without a formal name. It’s often used for short, throwaway functions where defining a full def function would feel excessive.

lambda arguments: expression

names = ["Alice", "Bob", "Charlie"]
names.sort(key=lambda x: len(x))
print(names)  # ['Bob', 'Alice', 'Charlie']
