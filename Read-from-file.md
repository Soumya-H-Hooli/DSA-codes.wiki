#include <stdio.h>

#include <stdlib.h>



int main()

{

   int num,i,n;

   FILE *fptr;



   fptr = fopen("file1.txt","w");




   if(fptr == NULL)

   {

      printf("Error!");

      exit(1);

   }

   printf("Enter the total numbers that has to be written to file:\n");

   scanf("%d",&n);

   printf("Enter num: ");

   for(i=0;i<n;i++)

   {

  scanf("%d",&num);

  fprintf(fptr,"%d\n",num);

   }





   fclose(fptr);



   return 0;

}




