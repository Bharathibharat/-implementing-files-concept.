# -implementing-files-concept.
file_name = "sample.txt"
with open(file_name, "w") as f:
    f.write("Python is easy to learn.\n")
    f.write("File handling is important.\n")
    f.write("Practice makes perfect.\n")
with open(file_name, "a") as f:
    f.write("This line is appended.\n")
    f.write("End of file.\n")
with open(file_name, "r") as f:
    content = f.read()
    print("File Content:\n", content)
lines = len(content.splitlines())
words = len(content.split())
characters = len(content)

print(f"Lines: {lines}, Words: {words}, Characters: {characters}")
word = "Python"
count = content.count(word)
print(f"The word '{word}' occurred {count} time(s)")

output:
File Content:
 Python is easy to learn.
File handling is important.
Practice makes perfect.
This line is appended.
End of file.

Lines: 5, Words: 19, Characters: 113
The word 'Python' occurred 1 time(s)
