
#include<stdio.h>

void read(int *,int);

void display(int *,int);

void bubble_sort(int a[],int);

int main()

{

    int a[100], *p; p=a; int i,n;

    printf("Enter the array size= ");

    scanf("%d",&n);

    read(p,n);

    display(p,n);

    bubble_sort(a,n);

    return 0;

}



void read(int *p,int n)

{

    int i;

    printf("\nEnter the %d array elements\n",n);

    for(i=0;i<n;i++)

    {

        scanf("%d",p);

        p++;

    }

}



void display(int *p,int n)

{

    int i;

    printf("\nThe array elements are= \n");

    for(i=0;i<n;i++)

    {

        printf("\nArr[%d]=%d",i,*p);

        p++;

    }

}



void bubble_sort(int a[100],int n)

{

    int i=0,j=0,temp;

    for(i=0;i<n;i++)

    {

        for(j=0;j<n-i-1;j++)

      {

        if(a[j]>=a[j+1])

        {

            temp=a[j];

            a[j]=a[j+1];

            a[j+1]=temp;

        }

      }

    }

    printf("\nAfter bubble sorting, the sorted array=\n");

    for(i=0;i<n;i++)

    {

        printf("%d\n",a[i]);

    }

}




