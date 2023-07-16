
#include <stdio.h>

#include <stdlib.h>

 

// Link list node

struct Node

{

    int data;

    struct Node* next;

};

 

// Function prototypes

struct Node* SortedMerge(struct Node* a,

                         struct Node* b);

void FrontBackSplit(struct Node* source,

                    struct Node** frontRef,

                    struct Node** backRef);

 

// Sorts the linked list by changing

// next pointers (not data)

void MergeSort(struct Node** headRef)

{

    struct Node* head = *headRef;

    struct Node* a;

    struct Node* b;

 

    // Base case -- length 0 or 1

    if ((head == NULL) ||

        (head->next == NULL))

    {

        return;

    }

 

    // Split head into 'a' and 'b' sublists

    FrontBackSplit(head, &a, &b);

 

    // Recursively sort the sublists

    MergeSort(&a);

    MergeSort(&b);

 


    *headRef = SortedMerge(a, b);

}

 




struct Node* SortedMerge(struct Node* a,

                         struct Node* b)

{

    struct Node* result = NULL;

 

   
 // Base cases



    if (a == NULL)

        return (b);

    else if (b == NULL)

        return (a);

 

    // Pick either a or b, and recur

    if (a->data <= b->data)

    {

        result = a;

        result->next =

                SortedMerge(a->next, b);

    }

    else

    {

        result = b;

        result->next = SortedMerge(a, b->next);

    }

    return (result);

}

 

// UTILITY FUNCTIONS



void FrontBackSplit(struct Node* source,

                    struct Node** frontRef,

                    struct Node** backRef)

{

    struct Node* fast;

    struct Node* slow;

    slow = source;

    fast = source->next;


    while (fast != NULL)

 
   {



        fast = fast->next;

        if (fast != NULL)

        {

            slow = slow->next;

            fast = fast->next;

        }

    }

 


    *frontRef = source;

    *backRef = slow->next;

    slow->next = NULL;

}



 




void printList(struct Node* node)

{

    while (node != NULL)

    {

        printf("%d ", node->data);

        node = node->next;

    }
}
 

/* Function to insert a node at the

   beginning of the linked list */

void push(struct Node** head_ref,

          int new_data)

{

    // Allocate node

    struct Node* new_node =

           (struct Node*)malloc(sizeof(struct Node));

 

    // Put in the data

    new_node->data = new_data;

 

    // Link the old list of the new node

    new_node->next = (*head_ref);

 

    // Move the head to point to the new node

    (*head_ref) = new_node;

}

 

// Driver code


int main()

{

    // Start with the empty list

    struct Node* res = NULL;


    struct Node* a = NULL;

    push(&a, 15);

    push(&a, 10);

    push(&a, 5);

    push(&a, 20);

    push(&a, 3);

    push(&a, 2);


 
    // Sort the above created Linked List

    MergeSort(&a);


 

    printf("Sorted Linked List is: \n");

    printList(a);

 

    getchar();

    return 0;

}
