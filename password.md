#include <stdio.h>
#include <conio.h>
#include <string.h>

void main()
{
    char pass[30] = "admin123";
    char pass1[30];
    int i = 0;
    char ch;

    clrscr();

    printf("Enter the password: ");

    do
    {
        ch = getch();

        if(ch != '\r')
        {
            printf("*");
            pass1[i++] = ch;
        }
    }
    while(ch != '\r');

    pass1[i] = '\0';

    if(strcmp(pass, pass1) == 0)
    {
        printf("\nWelcome...");
    }
    else
    {
        printf("\nWrong Password!");
    }

    getch();
}
