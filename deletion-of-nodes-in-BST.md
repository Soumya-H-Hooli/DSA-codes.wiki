#include <stdio.h>

#include <stdlib.h>



struct Node {

    int data;

    struct Node* left;

    struct Node* right;

};



struct Node* createNode(int data) {

    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));

    newNode->data = data;

    newNode->left = newNode->right = NULL;

    return newNode;

}



struct Node* insert(struct Node* root, int data) {

    if (root == NULL)

        return createNode(data);

    if (data < root->data)

        root->left = insert(root->left, data);

    else if (data > root->data)

        root->right = insert(root->right, data);

    return root;

}



struct Node* minValueNode(struct Node* node) {

    struct Node* current = node;

    while (current && current->left != NULL)

        current = current->left;

    return current;

}



struct Node* deleteNode(struct Node* root, int data) {

    if (root == NULL)

        return root;



    if (data < root->data)

        root->left = deleteNode(root->left, data);

    else if (data > root->data)

        root->right = deleteNode(root->right, data);

    else {

        if (root->left == NULL) {

            struct Node* temp = root->right;

            free(root);

            return temp;

        }

        else if (root->right == NULL) {

            struct Node* temp = root->left;

            free(root);

            return temp;

        }

        struct Node* temp = minValueNode(root->right);

        root->data = temp->data;

        root->right = deleteNode(root->right, temp->data);

    }

    return root;

}



void inorderTraversal(struct Node* root) {

    if (root != NULL) {

        inorderTraversal(root->left);

        printf("%d ", root->data);

        inorderTraversal(root->right);

    }

}



int main() {

    struct Node* root = NULL;

    int choice, data;



    do {

        printf("\nBinary Search Tree Operations:\n");

        printf("1. Insert\n");

        printf("2. Delete\n");

        printf("3. Exit\n");

        printf("Enter your choice: ");

        scanf("%d", &choice);



        switch (choice) {

            case 1:

                printf("Enter data to insert: ");

                scanf("%d", &data);

                root = insert(root, data);

                printf("Inorder traversal after insertion: ");

                inorderTraversal(root);

                printf("\n");

                break;



            case 2:

                printf("Enter data to delete: ");

                scanf("%d", &data);

                root = deleteNode(root, data);

                printf("Inorder traversal after deletion: ");

                inorderTraversal(root);

                printf("\n");

                break;



            case 3:

                printf("Exiting...\n");

                break;



            default:

                printf("Invalid choice!\n");

        }

    } while (choice != 3);



    return 0;

}


