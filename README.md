# EX-NO-10-Diffie-Hellman-Key-Exchange-Algorithm

## AIM:
To Implement Diffie Hellman Key Exchange Algorithm 

## Algorithm:

1. Diffie-Hellman Key Exchange is used for securely sharing a secret key between two parties over an insecure channel.

2. Initialization: Agree on a large prime number \( p \) and a primitive root \( g \) modulo \( p \) (both are public values).

3. Key Exchange Process: 
   - Each party selects a private key and calculates their public key using the formula \( g^{\text{private key}} \mod p \).
   - Each party then shares their public key with the other.

4. Secret Key Computation: 
   - Each party computes the shared secret key using the received public key and their own private key.

5. Security: The difficulty of computing discrete logarithms ensures that the shared key remains secure even if public values are intercepted.

## Program:
```
#include <stdio.h>

// Function to calculate power modulo p
int power(int a, int b, int p)
{
    int result = 1;
    int i;

    for (i = 1; i <= b; i++)
    {
        result = (result * a) % p;
    }

    return result;
}

int main()
{
    int p = 23, g = 5;
    int a = 6, b = 15;
    int A, B;
    int key1, key2;

    // Calculate public keys
    A = power(g, a, p);
    B = power(g, b, p);

    // Calculate shared secret keys
    key1 = power(B, a, p);
    key2 = power(A, b, p);

    // Display results
    printf("Public Prime (p): %d\n", p);
    printf("Primitive Root (g): %d\n", g);

    printf("\nAlice's Private Key: %d\n", a);
    printf("Bob's Private Key: %d\n", b);

    printf("\nAlice's Public Key: %d\n", A);
    printf("Bob's Public Key: %d\n", B);

    printf("\nAlice's Shared Secret Key: %d\n", key1);
    printf("Bob's Shared Secret Key: %d\n", key2);

    if (key1 == key2)
        printf("\nShared Secret Key Established Successfully!\n");
    else
        printf("\nKey Exchange Failed!\n");

    return 0;
}

```

## Output:
<img width="586" height="495" alt="Screenshot 2026-11-30 091058" src="https://github.com/user-attachments/assets/6991deaa-3a71-4bb6-a868-f21694e6305b" />


## Result:
  The program is executed successfully

