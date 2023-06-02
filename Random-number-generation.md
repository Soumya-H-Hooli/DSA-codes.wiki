#include<stdlib.h>

#include<stdio.h>

#include<conio.h>

int main()

{

    int i,n,RandNo;

    printf("Enter the number of random number you want to generate= \n");

    scanf("%d",&n);

    int arr[n];

    for(i=0;i<n;i++)

    {

        RandNo= rand()%n;

        arr[i]=RandNo;

    }

    printf("Elements are= ");

    for(i=0;i<n;i++)

    {

        printf("\nArr[%d]= %d\t",i,arr[i]);

    }

    getch();

    FILE *file= fopen("file3.txt","w");

    if (file == NULL) {

        printf("Error opening file.\n");

        return;

    }

    fprintf(file, "\nThe total random numbers are= %d----\n",n);

     for(i=0;i<n;i++)

    {

        fprintf(file, "arr[i]= %d\n",arr[i]);

    }

    return 0;

}



