Welcome to the coding wiki!
//decimal to binary
#include<stdio.h>
#include<conio.h>
void main()
{
int a[10],i,n;
printf("enter the value");
scanf("%d",&n);
for(i=0;n>0;i++)
{
a[i]=n%2;
//n=n/2;
}
for(i=i-1;i>=0;i--)
{
printf("%d",a[i]);
}
getch();
}