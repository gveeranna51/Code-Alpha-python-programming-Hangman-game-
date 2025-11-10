# Code-Alpha-python-programming-Hangman-game-
My first task in code alpha python programming internship 
import random

# List of predefined words
words = ["python", "hangman", "coding", "program", "challenge"]

# Randomly choose a word
word = random.choice(words)
word_letters = list(word)
guessed_letters = []
attempts = 6

print("🎯 Welcome to Hangman!")
print("_ " * len(word))

while attempts > 0:
    guess = input("\nEnter a letter: ").lower()

    # Check if input is valid
    if len(guess) != 1 or not guess.isalpha():
        print("❗ Please enter a single valid letter.")
        continue

    # Check if letter already guessed
    if guess in guessed_letters:
        print("⚠️ You already guessed that letter.")
        continue

    guessed_letters.append(guess)

    # If guess is correct
    if guess in word_letters:
        print("✅ Good guess!")
    else:
        attempts -= 1
        print(f"❌ Wrong guess! Attempts left: {attempts}")

    # Display current progress
    display_word = ""
    for letter in word_letters:
        if letter in guessed_letters:
            display_word += letter + " "
        else:
            display_word += "_ "
    print("\nWord: ", display_word.strip())

    # Check if word is guessed
    if all(letter in guessed_letters for letter in word_letters):
        print("\n🎉 Congratulations! You guessed the word:", word.upper())
        break
else:
    print("\n💀 Out of attempts! The word was:", word.upper())
