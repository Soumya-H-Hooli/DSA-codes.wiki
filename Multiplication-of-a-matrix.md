#include<stdio.h>

void read(int row, int col, int a[row][col])

{

    printf("\nEnter the elements of %d x %d matrix\n",row, col);

    for (int i=0;i<row;i++)

    {

        for (int j=0;j<col;j++)

        {

            scanf("%d",&a[i][j]);

        }

    }

}



void print(int row, int col, int a[row][col])

{

    printf("Matrix contains .......\n");

    for (int i=0;i<row;i++)

    {

        for (int j=0;j<col;j++)

        {

            printf("%d\t",a[i][j]);

        }

        printf("\n");

    }

}



void mul(int rows1,int rows2,int cols1,int cols2, int mat1[rows1][cols1],int mat2[rows2][cols2])

{

    int rows_mul=rows1;

    int cols_mul=cols2;

    int mul[rows_mul][cols_mul];

    printf("\nMULTIPLIED MATRIX-----\n");

  for(int i=0;i<rows_mul;i++)

    {

        int j=0;

        for(j=0;j<cols_mul;j++)

        {

            mul[i][j]=0;

           for(int k=0;k<cols_mul;k++)

           {

               mul[i][j]+=mat1[i][k]*mat2[k][j];

           }

        }

    }

    print(rows_mul,cols_mul,mul);

    FILE *file= fopen("file4.txt","w");

    if (file == NULL) {

        printf("Error opening file.\n");

        return;

    }

    fprintf(file, "\nThe multiplied matrix is----\n");

     for(int i=0;i<rows_mul;i++)

    {

        for(int j=0;j<cols_mul;j++)

        {

             fprintf(file, "%d\t",mul[i][j]);

        }

       fprintf(file, "\n");

    }

}



void main()

{

    int rows1,cols1,rows2,cols2;

    printf("Enter the row of the matrix 1=\n");

    scanf("%d",&rows1);

    printf("Enter the column of the matrix 1=\n");

    scanf("%d",&cols1);

    int first[rows1][cols1];

    read(rows1, cols1, first);

    print(rows1,cols1, first);

    printf("Enter the row of the matrix 2= \n");

    scanf("%d",&rows2);

    printf("Enter the column of the matrix 2= \n");

    scanf("%d",&cols2);

    int second[rows2][cols2];

    read(rows2, cols2, second);

    print(rows2,cols2, second);

    if(cols1 != rows2)

    {

        printf("\nNumber of columns of matrix 1 and rows of matrix 2 must be equal");

        getch();

        exit(0);

    }

    printf("\nMatrix can be formed\n");

    mul(rows1,rows2,cols1,cols2, first, second);

}






