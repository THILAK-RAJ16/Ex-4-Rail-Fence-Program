# RAIL_FENCE

```text
IMPLEMENTATION OF RAIL FENCE – ROW & COLUMN TRANSFORMATION TECHNIQUE
DATE:4/11/2026
AIM:
To write a C program to implement the rail fence transposition technique.
DESCRIPTION:
In the rail fence cipher, the plaintext is written downwards and diagonally on successive "rails" of an imaginary fence, then moving up when we reach the bottom rail. When we reach the top rail, the message is written downwards again until the whole plaintext is written out. The message is then read off in rows.
ALGORITHM:
STEP-1: Read the Plaintext.
STEP-2: Arrange the plaintext in row columnar matrix format.
STEP-3: Now read the keyword depending on the number of columns of the plaintext.
STEP-4: Arrange the characters of the keyword in sorted order and the corresponding columns of the plaintext.
STEP-5: Read the characters rowwise or columnwise in the former order to get the ciphertext.
PROGRAM:
#include<stdio.h>
#include<string.h>
int main()
{
char t[200],s[200],c[200],p[200];
int rail[200],n,len=0,i,r,k=0;
printf("Enter the plaintext:");
scanf("%199[^\\n]",t);
printf("Enter the number of rails:");
scanf("%d",&n);
for(i=0;t[i];i++)
if(t[i]!=' ')s[len++]=t[i];
for(i=0;i<len;i++){
int per=2*(n-1),m=per?i%per:0;
rail[i]=m<n?m:per-m;
}
for(r=0;r<n;r++)
for(i=0;i<len;i++)
if(rail[i]==r)c[k++]=s[i];
c[k]='\\0';
for(k=r=0;r<n;r++)
for(i=0;i<len;i++)
if(rail[i]==r)p[i]=c[k++];
p[len]='\\0';
printf("Ciphertext :%s\\nDecryptedtext:%s\\n",c,p);
return 0;
}
OUTPUT:
RESULT:
The implementation of rail fence transposition technique using c program is successful.
```

## Sample output

![Sample output](images/output.svg)

*Illustrative sample run; the supplied PDF did not include an output screenshot.*
