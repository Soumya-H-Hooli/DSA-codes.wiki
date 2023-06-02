#include <stdio.h>

#define BOARD_SIZE 8

// Function to print the chessboard

void printChessboard(char chessboard[][BOARD_SIZE]) {

    printf("   a b c d e f g h\n");

    printf("  -----------------\n");



    for (int row = 0; row < BOARD_SIZE; row++) {

        printf("%d ", BOARD_SIZE - row);

        for (int col = 0; col < BOARD_SIZE; col++) {

            printf("|%c", chessboard[row][col]);

        }

        printf("|\n");

        printf("  -----------------\n");

    }

}



// Function to find the address of a piece on the chessboard

void findPieceAddress(char chessboard[][BOARD_SIZE], char piece) {

    for (int row = 0; row < BOARD_SIZE; row++) {

        for (int col = 0; col < BOARD_SIZE; col++) {

            if (chessboard[row][col] == piece) {

                printf("The address of the piece '%c' is %c%d.\n", piece, 'a' + col, BOARD_SIZE - row);

                return;


            }

        }

    }



    printf("The piece '%c' was not found on the chessboard.\n", piece);

}



int main() {

    // Define and initialize the chessboard

    char chessboard[BOARD_SIZE][BOARD_SIZE] = {

        {'r', 'n', 'b', 'q', 'k', 'b', 'n', 'r'},

        {'p', 'p', 'p', 'p', 'p', 'p', 'p', 'p'},

        {' ', ' ', ' ', ' ', ' ', ' ', ' ', ' '},

        {' ', ' ', ' ', ' ', ' ', ' ', ' ', ' '},

        {' ', ' ', ' ', ' ', ' ', ' ', ' ', ' '},

        {' ', ' ', ' ', ' ', ' ', ' ', ' ', ' '},

        {'P', 'P', 'P', 'P', 'P', 'P', 'P', 'P'},

        {'R', 'N', 'B', 'Q', 'K', 'B', 'N', 'R'}

    };



    // Print the chessboard


    printChessboard(chessboard);



    // Find the address of a piece

    char piece = 'Q'; // Piece to find (Example: 'Q' for Queen)

    findPieceAddress(chessboard, piece);




    return 0;

}



