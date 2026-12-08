# EX-NO-11-ELLIPTIC-CURVE-CRYPTOGRAPHY-ECC

## Aim:
To Implement ELLIPTIC CURVE CRYPTOGRAPHY(ECC)


## ALGORITHM:

1. Elliptic Curve Cryptography (ECC) is a public-key cryptography technique based on the algebraic structure of elliptic curves over finite fields.

2. Initialization:
   - Select an elliptic curve equation \( y^2 = x^3 + ax + b \) with parameters \( a \) and \( b \), along with a large prime \( p \) (defining the finite field).
   - Choose a base point \( G \) on the curve, which will be used for generating public keys.

3. Key Generation:
   - Each party selects a private key \( d \) (a random integer).
   - Calculate the public key as \( Q = d \times G \) (using elliptic curve point multiplication).

4. Encryption and Decryption:
   - Encryption: The sender uses the recipient’s public key and the base point \( G \) to encode the message.
   - Decryption: The recipient uses their private key to decode the message and retrieve the original plaintext.

5. Security: ECC’s security relies on the Elliptic Curve Discrete Logarithm Problem (ECDLP), making it highly secure with shorter key lengths compared to traditional methods like RSA.

## Program:
```
#include <stdio.h>

#define P 17
#define A 2

typedef struct {
    int x, y;
} Point;

int mod(int n) {
    return (n % P + P) % P;
}

int inverse(int n) {
    for (int i = 1; i < P; i++)
        if (mod(n * i) == 1)
            return i;
    return -1;
}

Point add(Point p, Point q) {
    if (p.x == -1)
        return q;
    if (q.x == -1)
        return p;

    if (p.x == q.x && mod(p.y + q.y) == 0)
        return (Point){-1, -1};

    int m;

    if (p.x == q.x && p.y == q.y)
        m = mod((3 * p.x * p.x + A) * inverse(2 * p.y));
    else
        m = mod((q.y - p.y) * inverse(q.x - p.x));

    Point r;
    r.x = mod(m * m - p.x - q.x);
    r.y = mod(m * (p.x - r.x) - p.y);

    return r;
}

Point multiply(int k, Point p) {
    Point r = {-1, -1};

    for (int i = 0; i < k; i++)
        r = add(r, p);

    return r;
}

int main() {
    Point G = {5, 1};
    Point M = {6, 3};
    int d = 7, k = 3;

    Point Q = multiply(d, G);

    Point C1 = multiply(k, G);
    Point C2 = add(M, multiply(k, Q));

    Point S = multiply(d, C1);
    S.y = mod(-S.y);

    Point D = add(C2, S);

    printf("Private Key: %d\n", d);
    printf("Public Key: (%d, %d)\n", Q.x, Q.y);
    printf("Original Message: (%d, %d)\n", M.x, M.y);
    printf("Encrypted Message: (%d, %d), (%d, %d)\n",
           C1.x, C1.y, C2.x, C2.y);
    printf("Decrypted Message: (%d, %d)\n", D.x, D.y);

    return 0;
}
```



## Output:
<img width="327" height="115" alt="image" src="https://github.com/user-attachments/assets/0fc69b46-ce10-4ebd-8bf9-fa1aa993a16e" />



## Result:
The program is executed successfully

