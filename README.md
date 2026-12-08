# EX-NO-13-MESSAGE-AUTHENTICATION-CODE-MAC

## AIM:
To implement MESSAGE AUTHENTICATION CODE(MAC)

## ALGORITHM:

1. Message Authentication Code (MAC) is a cryptographic technique used to verify the integrity and authenticity of a message by using a secret key.

2. Initialization:
   - Choose a cryptographic hash function \( H \) (e.g., SHA-256) and a secret key \( K \).
   - The message \( M \) to be authenticated is input along with the secret key \( K \).

3. MAC Generation:
   - Compute the MAC by applying the hash function to the combination of the message \( M \) and the secret key \( K \): 
     \[
     \text{MAC}(M, K) = H(K || M)
     \]
     where \( || \) denotes concatenation of \( K \) and \( M \).

4. Verification:
   - The recipient, who knows the secret key \( K \), computes the MAC using the received message \( M \) and the same hash function.
   - The recipient compares the computed MAC with the received MAC. If they match, the message is authentic and unchanged.

5. Security: The security of the MAC relies on the secret key \( K \) and the strength of the hash function \( H \), ensuring that an attacker cannot forge a valid MAC without knowledge of the key.

## Program:
```
#include <stdio.h>
#include <string.h>

unsigned int generateMAC(char message[], char key[])
{
    unsigned int hash = 0;
    char combined[200];

    strcpy(combined, key);
    strcat(combined, message);

    for (int i = 0; combined[i] != '\0'; i++)
        hash = (hash * 31) + combined[i];

    return hash;
}

int main()
{
    char message[100], key[100];
    unsigned int mac, received;

    printf("Enter the message: ");
    fgets(message, sizeof(message), stdin);
    message[strcspn(message, "\n")] = '\0';

    printf("Enter the secret key: ");
    scanf("%99s", key);

    mac = generateMAC(message, key);
    printf("Generated MAC: %u\n", mac);

    printf("Enter received MAC: ");
    scanf("%u", &received);

    if (mac == received)
        printf("Message authenticated successfully.\n");
    else
        printf("Authentication failed.\n");

    return 0;
}
```


## Output:
<img width="309" height="151" alt="image" src="https://github.com/user-attachments/assets/5a8c8701-0a3e-470a-8205-fa8fa9b95c32" />

## Result:
The program is executed successfully.
