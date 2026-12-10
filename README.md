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

```c
#include <stdio.h>

typedef struct {
    int x, y, inf;
} Point;

const int P = 17, A = 2, ORDER = 19;

int mod(int x)
{
    return ((x % P) + P) % P;
}

int inverse(int x)
{
    x = mod(x);
    for (int i = 1; i < P; i++)
        if (mod(x * i) == 1)
            return i;
    return -1;
}

Point pointAdd(Point u, Point v)
{
    Point r;
    int slope;

    if (u.inf) return v;
    if (v.inf) return u;

    if (u.x == v.x && mod(u.y + v.y) == 0) {
        r.inf = 1;
        r.x = r.y = 0;
        return r;
    }

    if (u.x == v.x && u.y == v.y)
        slope = mod((3 * u.x * u.x + A) * inverse(2 * u.y));
    else
        slope = mod((v.y - u.y) * inverse(v.x - u.x));

    r.x = mod(slope * slope - u.x - v.x);
    r.y = mod(slope * (u.x - r.x) - u.y);
    r.inf = 0;
    return r;
}

Point pointMul(int k, Point g)
{
    Point result = {0, 0, 1};

    while (k > 0) {
        if (k % 2)
            result = pointAdd(result, g);

        g = pointAdd(g, g);
        k /= 2;
    }
    return result;
}

Point pointNeg(Point q)
{
    if (!q.inf)
        q.y = mod(-q.y);
    return q;
}

int samePoint(Point u, Point v)
{
    return u.inf == v.inf &&
           (u.inf || (u.x == v.x && u.y == v.y));
}

void printPoint(Point q)
{
    if (q.inf)
        printf("Infinity");
    else
        printf("(%d, %d)", q.x, q.y);
}

int main()
{
    Point G = {5, 1, 0};
    Point publicKey, c1, c2, recovered;
    Point shared;
    int privateKey, k, message, decoded = -1;

    printf("Enter recipient private key (1-18): ");
    scanf("%d", &privateKey);

    printf("Enter sender ephemeral key (1-18): ");
    scanf("%d", &k);

    printf("Enter message number (0-18): ");
    scanf("%d", &message);

    if (privateKey < 1 || privateKey >= ORDER ||
        k < 1 || k >= ORDER ||
        message < 0 || message >= ORDER) {
        printf("Invalid input\n");
        return 1;
    }

    publicKey = pointMul(privateKey, G);
    c1 = pointMul(k, G);
    shared = pointMul(k, publicKey);
    c2 = pointAdd(pointMul(message, G), shared);

    recovered = pointAdd(c2, pointNeg(pointMul(privateKey, c1)));

    for (int i = 0; i < ORDER; i++) {
        if (samePoint(pointMul(i, G), recovered)) {
            decoded = i;
            break;
        }
    }

    printf("\nBase point G: ");
    printPoint(G);
    printf("\nRecipient public key: ");
    printPoint(publicKey);
    printf("\nCiphertext C1: ");
    printPoint(c1);
    printf("\nCiphertext C2: ");
    printPoint(c2);
    printf("\nDecrypted message: %d\n", decoded);

    return 0;
}
```

## Output:

![Program output](images/output.svg)

## Result:
The program is executed successfully
