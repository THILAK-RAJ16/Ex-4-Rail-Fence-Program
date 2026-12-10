# Experiment 5: Implementation of Rail Fence Transposition Technique

**Date:** 04-11-2026  
**Language:** C

## Aim
To write a C program to implement the Rail Fence transposition technique.

## Description
The Rail Fence cipher writes plaintext characters in a zigzag pattern across a chosen number of rails and reads the characters row by row to form ciphertext. This program also reconstructs and displays the original text.

## Algorithm
1. Read the plaintext and number of rails.
2. Remove spaces from the plaintext.
3. Determine the rail for each character using a down-and-up zigzag pattern.
4. Read characters rail by rail to create ciphertext.
5. Reconstruct the plaintext using the rail positions.
6. Display the ciphertext and decrypted text.

## Program
```c
#include <stdio.h>
#include <string.h>

int main()
{
    char t[200], s[200], c[200], p[200];
    int rail[200], n, len = 0, i, r, k = 0;

    printf("Enter the plain text: ");
    scanf(" %199[^
]", t);
    printf("Enter the number of rails: ");
    scanf("%d", &n);

    for (i = 0; t[i]; i++)
        if (t[i] != ' ') s[len++] = t[i];

    for (i = 0; i < len; i++) {
        int per = 2 * (n - 1), m = per ? i % per : 0;
        rail[i] = m < n ? m : per - m;
    }

    for (r = 0; r < n; r++)
        for (i = 0; i < len; i++)
            if (rail[i] == r) c[k++] = s[i];
    c[k] = '\0';

    for (k = r = 0; r < n; r++)
        for (i = 0; i < len; i++)
            if (rail[i] == r) p[i] = c[k++];
    p[len] = '\0';

    printf("Cipher text      : %s\nDecrypted text : %s\n", c, p);
    return 0;
}
```

## Sample Output
For plaintext `WEAREDISCOVEREDFLEEATONCE` and 3 rails:
```text
Cipher text: WECRLTEERDSOEEFEAOCAIVDEN
Decrypted text: WEAREDISCOVEREDFLEEATONCE
```

![Rail Fence sample output](images/output.svg)

> **Output image note:** The supplied PDF has an empty OUTPUT section. The displayed run is illustrative.

## Result
The implementation of the Rail Fence transposition technique using a C program is successful.
