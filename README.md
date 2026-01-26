# Guessing Game

A simple command-line guessing game written in Rust. This project was completed as part of the **Turbine Pre-builders course**.

## Overview

The guessing game generates a random number between 1 and 100, and prompts the user to guess it. The game provides feedback on whether the guess is too small, too big, or correct, and continues until the player guesses the correct number.

## How It Works

The game follows this flow:

1. **Random Number Generation**: A secret number is randomly generated between 1 and 100 (inclusive) using the `rand` crate.
2. **User Input Loop**: The game enters a loop that:
   - Prompts the user to input their guess
   - Reads the input from standard input
   - Parses the input as an unsigned 32-bit integer
   - Compares the guess to the secret number
3. **Feedback**: Based on the comparison:
   - If the guess is **less than** the secret number: displays "Too small!"
   - If the guess is **greater than** the secret number: displays "Too big!"
   - If the guess is **equal** to the secret number: displays "You win!" and exits the loop

## Code Structure

The main functionality is contained in `src/main.rs`:

- Uses `rand::Rng` trait to generate random numbers
- Uses `std::io` for reading user input
- Uses `std::cmp::Ordering` for comparing values
- Implements error handling with `expect()` for input parsing and reading

## Running the Game

To run the game, use Cargo:

```bash
cargo run
```

## Dependencies

- `rand` (v0.8.5): Used for generating random numbers

---

*This project was completed as part of the Turbine Pre-builders course.*
