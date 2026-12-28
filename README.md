# Emotion Checker
A small AI project I made as a beginner. It takes in a sentence and guesses
whether it's happy or sad. Built from scratch in Python with no external libraries.

# How it works
It starts with a few example sentences labeled happy or sad.
It counts how many words in your sentence match each mood, and the higher count wins.
If it's wrong or not sure, you tell it which words made the sentence happy or sad,
and it learns them.

# Example
1. Type `pizza is yummy` and it says it's not sure.
2. If you tell it that `yummy` is happy.
3. Then, Type `yummy` and it says happy.

# What's wrong
It doesn't understand that "not" flips the meaning of a sentence. It looks at each
word separately, so "i do not like this" looks happy because of the word "like".

# Next version
- Handle the word "not"
- Test how accurate it is on new sentences
- Turn it into a web app
