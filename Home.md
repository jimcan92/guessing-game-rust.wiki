# Guessing Game in Rust
by ***Jimboy Cantila***

***
This game uses [rand](https://crates.io/crates/rand) to generate random number.

Output:
```console
=============================================
|	    Guess the number game           |
---------------------------------------------
|	You have to guess the randomly	    |
|	generated number.		    |
|	You have a guess limit of 10	    |
|	guesses.			    |
=============================================

Guess:
```
***
### Utility functions

> ***input*** - This function takes an input from the user.
```rust
fn input(prompt: &str) -> String {
    let mut buff = String::new();
    print!("{prompt}");
    stdout().flush().expect("Error in flushing prompt!");
    stdin().read_line(&mut buff).expect("Error reading input!");
    buff.trim().to_string()
}
```

> ***get_number*** - Using the function *input* above, this function converts the user input to a number.
```rust
fn get_number(prompt: &str) -> Option<isize> {
    let r = input(prompt);
    let Some(i) = r.parse().ok() else {
        return None;
    };
    Some(i)
}
```

> ***get_random_number*** - This function uses [rand](https://crates.io/crates/rand) to generate a random number based on the *range* given as argument.
```rust
fn get_random_number(k: Range<u8>) -> u8 {
    let mut tr = thread_rng();
    tr.gen_range(k)
}
```