
#include<stdlib.h>

#include<stdio.h>

#include<conio.h>

#define STACK_SIZE 100

// Structure for the stack

typedef struct {

  int items[STACK_SIZE];

  int top;

} Stack;



// Function to initialize the stack

void initializeStack(Stack *s) {

  s->top = -1;

}



// Function to check if the stack is empty

int isStackEmpty(Stack *s) {

  return (s->top == -1);

}



// Function to check if the stack is full

int isStackFull(Stack *s) {

  return (s->top == STACK_SIZE - 1);

}



// Function to push an item to the stack

void push(Stack *s, int value) {

  if (isStackFull(s)) {

    printf("Error: Stack is full!\n");

    exit(1);

  }

  s->top++;

  s->items[s->top] = value;

}



int pop(Stack *s) {

  if (isStackEmpty(s)) {

    printf("Error: Stack is empty!\n");

    exit(1);

  }

  int item = s->items[s->top];

  s->top--;

  return item;


}



void peek(Stack *s)

{

    printf("\nTop element= %d\n",s->items[s->top]);

    int push_num= s->items[s->top];

}




int main()



{

    int i,n,RandNo,c,push_num,pop_num;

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

    FILE *file= fopen("numbers.txt","w");

    if (file == NULL) {

        printf("Error opening file.\n");


        return;

    }

     for(i=0;i<n;i++)

    {

        fprintf(file, "%d\n",arr[i]);

    }

    fclose(file);

    printf("\nNumbers.txt file closed");

      FILE *fp;

  fp = fopen("numbers.txt", "r");

  if (fp == NULL) {

    printf("Error: Unable to open file!\n");

    exit(1);

  }



  // Initialize the stack

  Stack s;

  initializeStack(&s);






  // Read numbers from the file and push them to the stack



  int number;



  while (fscanf(fp, "%d", &number) != EOF) {



    push(&s, number);

  }



  // Close the file

  fclose(fp);

  while(1)

  {

      printf("\n1--push");

      printf("\n2--pop");

      printf("\n3--peek");

      printf("\nChoice---?\n");

      scanf("%d",&c);



      switch(c)

   {

       case 1:

           push_num=s.items[s.top];

       push(&s,push_num);

        FILE *file2= fopen("log_push.txt","w");

    if (file2 == NULL) {

        printf("Error opening file.\n");

        return;

    }


    fprintf(file2, "%d\n", s.items[s.top]);

    fclose(file2);

       break;



       case 2: pop_num= pop(&s);

       printf("\nThe number popped---%d\n",pop_num);

        FILE *file3= fopen("log_pop.txt","w");

    if (file3 == NULL) {

        printf("Error opening file.\n");

        return;

    }

    fprintf(file3, "%d", pop_num);

    fclose(file3);

       break;



       case 3: peek(&s);

       break;

   }

  }

}



