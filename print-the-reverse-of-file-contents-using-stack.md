#include <stdio.h>

#include <stdlib.h>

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



int main() {

  // Open the file for reading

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



  // Print the numbers in reverse order by popping them from the stack

  printf("Numbers in reverse order:\n");

  while (!isStackEmpty(&s)) {

    int number = s.items[s.top];

    printf("%d\n", number);

    s.top--;

  }



  return 0;

}






