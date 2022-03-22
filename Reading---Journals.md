[[Networking]]

# Number Systems

## Number Systems - Decimal, Binary, Octal and Hexadecimal

**Base** is the mathematical term for the **number of possible numbers in a specific spot**. As an example, decimals have a base 10 system, which means there are 10 different possible numbers that can be in a single spot.

**Zeroes** are incredibly significant even if they are technically nothing, because without separation, numbers might bleed into each other. 

The idea for the **decimal system** is that the number of spaces from the rightmost number times 10 will equal the actual value of that number. As an example, 24. The 2 in that number is 1 space away from the rightmost number. 1 x 10 is equal to 10, times the 2 means that the 2 in 24 is actually equal to 20 plus the rightmost number, which is 4, leading to 24.

For **binary**, the process is essentially the same, however **each number is the number of spaces from the rightmost number times 2 instead of 10**. As an example, 101. You have the first 1, which is actually 1 x 2, so that is 3. You then have the 0, which times 1 is still 0, after that 1 x 2 is equal to 2. Adding up all of those numbers, you then have 5.

With **octal** and **hexadecimal** the rules apply, however octal is 8 possibilities and hexadecimal is 16, with a combination of letters and numbers (A being equal to 10). 

## Hexadecimal Notation

Similar to what is said above, **hexadecimal has 16 different possible variables** to be put in a single spot, which are 0-9 and A-F, (A being 10, F being 16). Singular hexadecimal digits are written as 0x or 0X, and the letters can be either upper case or lower case. 

## Singed and Unsigned Numbers

Computers use something called **bits** or **binary digits** in order to store information. This can either be a 0 or a 1. 

**Word** is a piece of information with a defined length that CPUs can process quickly? There has been a progression from 32 bit words to 64 bit words as the power of CPUs increase.

The rightmost side of a word is called the **least significant bit** and the leftmost side of a word is called the **most significant bit** (why is that? Is there a particular part of the word that is significant?). Having 32 bits leads to 4,294,967,295 possibilities for what that word could say. With x amount of bits, the number range is 0 to (2^x) - 1.

If the word is complemented, then it is perceived as negative by the computer? If the left side of a word is a 1, then the entire value of the word is negative. 

In order to fill in the space of the word, we add 0s until the word is filled up. In order to make a negative number, you can also just reverse every 1 to a 0 and 0 to a 1? But you have to add a 1 to the end of it?

## Binary Numbers and Base Systems as Fast as Possible

Computers have two states for processing information - they can either turn electricity on or off (binary). Similar to decimal, which has 10 symbols that can be placed in a single part of a number, binary has 2 symbols that can be placed in a single part of a number. **Positional Notation** is the process of using the same symbols in different places to achieve different results. We use base 10 because we have 10 fingers, however other base systems can be considered better for basic math. **Alphanumeric** is the idea of putting in letters to represent digits higher than 9, instead of repeating the same digits. 