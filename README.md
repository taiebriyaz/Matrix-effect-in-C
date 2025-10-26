# Matrix-effect-in-C
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <windows.h>  // for Sleep() and system("cls")

#define WIDTH 80
#define HEIGHT 25

int main() {
    srand((unsigned int)time(NULL));
    char matrix[HEIGHT][WIDTH];

    while (1) {
        // Fill the matrix with random binary rain
        for (int i = 0; i < HEIGHT; i++) {
            for (int j = 0; j < WIDTH; j++) {
                if (rand() % 10 == 0)
                    matrix[i][j] = '0' + rand() % 2;
                else
                    matrix[i][j] = ' ';
            }
        }

        // Add random vertical rain drops
        int drops = rand() % 15 + 5;
        for (int i = 0; i < drops; i++) {
            int col = rand() % WIDTH;
            int len = rand() % (HEIGHT / 2) + 3;
            for (int j = 0; j < len && j < HEIGHT; j++) {
                matrix[j][col] = '0' + rand() % 2;
            }
        }

        // Set text color to green
        system("color 0A");

        // Print the matrix
        for (int i = 0; i < HEIGHT; i++) {
            for (int j = 0; j < WIDTH; j++) {
                putchar(matrix[i][j]);
            }
            putchar('\n');
        }

        // Delay and clear the screen
        Sleep(80);          // 80 milliseconds per frame
        system("cls");      // Clear the screen
    }

    return 0;
}
