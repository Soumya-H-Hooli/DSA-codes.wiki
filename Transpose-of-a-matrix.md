#include<stdio.h>

void read(int row, int col, int a[row][col])

{

    printf("\nEnter the elements of %d x %d matrix",row, col);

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



void transpose(int row, int col, int a[row][col])

{

   printf("Transpose contains .......\n");

    for (int i=0;i<col;i++)

    {

        for (int j=0;j<row;j++)

        {

            printf("%d\t",a[j][i]);

        }

        printf("\n");
    }

}


void writeListToFile(int row,int col,int a[row][col], char* filename) {

    FILE* file = fopen(filename, "w");

    if (file == NULL) {

        printf("Error opening file.\n");

        return;

    }

    fprintf(file, "Transpose contains .......\n");

    for (int i=0;i<col;i++)

    {

        for (int j=0;j<row;j++)

        {

            fprintf(file, "%d\t", a[j][i]);

        }

        fprintf(file,"\n");

    }



    fclose(file);

}




void main()

{

    int row,col;

    printf("Enter the row of the matrix=\n");

    scanf("%d",&row);

    printf("Enter the column of the matrix=\n");

    scanf("%d",&col);

    int a[row][col];

    read(row, col, a);

    print(row,col, a);

    transpose(row,col,a);

    writeListToFile(row,col,a, "transpose.txt");

}

