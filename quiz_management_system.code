/*
 * ============================================================
 *            QUIZ MANAGEMENT SYSTEM  (C Mini Project)
 * ============================================================
 * Features:
 *  - Instructions shown first; user must type "I agree"
 *  - Main menu: Start Quiz / Exit (do-while)
 *  - Student name + USN (one attempt per USN while program runs)
 *  - Two sets: Set A and Set B
 *  - 10 questions, 4 options each, questions shuffle every time
 *  - Enter 0 to skip a question, no negative marking
 *  - Result card: score, score bar, correct/wrong/skipped,
 *    grade, time taken and a message
 *  - Review of wrong / skipped answers
 *
 * C concepts used: for, if, else if, else, switch, case,
 * do-while, break, continue, pointers (* and &), arrays,
 * functions, scanf / printf.
 * ============================================================
 */

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>
#include <time.h>

#define TOTAL     10      /* questions per set        */
#define MAX_USERS 50      /* max students per run     */

/* ---------------- QUESTION BANK (arrays) ---------------- */
/* questions[set][question]   set 0 = Set A, set 1 = Set B */
const char *questions[2][TOTAL] = {
    /* ===== SET A ===== */
    {
        "What is the output?\n"
        "     int x=5; int y=x++*2;\n"
        "     printf(\"%d %d\", x, y);",

        "What is the output?\n"
        "     int a=10;\n"
        "     if(a=5) printf(\"Yes\"); else printf(\"No\");",

        "What is the output?\n"
        "     int n=2;\n"
        "     switch(n){ case 1: printf(\"A\");\n"
        "                case 2: printf(\"B\");\n"
        "                case 3: printf(\"C\"); break;\n"
        "                default: printf(\"D\"); }",

        "What is the output?\n"
        "     int i;\n"
        "     for(i=0; i<5; i++);\n"
        "     printf(\"%d\", i);",

        "What is the output?\n"
        "     void change(int x){ x=50; }\n"
        "     main: int a=10; change(a); printf(\"%d\", a);",

        "Which operator accesses the value stored at the address\n"
        "     held by a pointer?",

        "Which statement skips the rest of the loop body and\n"
        "     moves to the next iteration?",

        "What is the difference between = and == ?",

        "Which is the correct declaration of an integer array\n"
        "     of 5 elements?",

        "What does a function with return type void return?"
    },
    /* ===== SET B ===== */
    {
        "Which header file is needed for printf() and scanf()?",

        "Which of these is NOT a valid data type in C?",

        "What is the index of the first element in a C array?",

        "Which loop always runs at least once?",

        "Which symbol gives the address of a variable in\n"
        "     scanf(\"%d\", ___ num)?",

        "What is the output?\n"
        "     printf(\"%d\", 17 % 5);",

        "What is the output?\n"
        "     int a=5, b=2; printf(\"%d\", a/b);",

        "What is the output?\n"
        "     int x=10; x+=5; printf(\"%d\", x);",

        "What is the output?\n"
        "     for(int i=1; i<=3; i++) printf(\"%d \", i);",

        "What is the output?\n"
        "     int a=7;\n"
        "     if(a%2==0) printf(\"Even\"); else printf(\"Odd\");"
    }
};

/* options[set][question][option] */
const char *options[2][TOTAL][4] = {
    /* ===== SET A ===== */
    {
        {"5 10", "6 12", "6 10", "5 12"},
        {"Yes", "No", "Error", "Nothing"},
        {"B", "BC", "BCD", "C"},
        {"0 1 2 3 4", "4", "Error", "5"},
        {"10", "50", "Error", "0"},
        {"&", "#", "%", "*"},
        {"break", "continue", "exit", "return"},
        {"No difference", "= compares, == assigns",
         "= assigns, == compares", "Both compare"},
        {"int arr(5);", "int arr[5];", "array arr[5];", "int[5] arr;"},
        {"0", "Garbage value", "Nothing", "-1"}
    },
    /* ===== SET B ===== */
    {
        {"conio.h", "string.h", "stdio.h", "math.h"},
        {"int", "float", "char", "string"},
        {"1", "0", "-1", "Depends on size"},
        {"for", "while", "do-while", "None of these"},
        {"&", "#", "@", "*"},
        {"3", "2", "3.4", "85"},
        {"2", "2.5", "3", "2.0"},
        {"10", "5", "105", "15"},
        {"0 1 2", "3 2 1", "1 2 3", "1 2 3 4"},
        {"Even", "Odd", "Error", "7"}
    }
};

/* correct option number (1 to 4) for every question */
int answers[2][TOTAL] = {
    {3, 1, 2, 4, 1, 4, 2, 3, 2, 3},   /* Set A */
    {3, 4, 2, 3, 1, 2, 1, 4, 3, 2}    /* Set B */
};

/* USNs that have already attempted (blocked from retrying) */
char usedUSN[MAX_USERS][20];
int  usedCount = 0;

/* ---------------- FUNCTION PROTOTYPES ---------------- */
void clearInput(void);
int  readChoice(int min, int max);
void instructions(void);
int  askAgree(void);
void toUpperStr(char *s);
int  isUsed(const char *usn);
void shuffleOrder(int order[]);
void startQuiz(int set, int order[], int userAns[],
               int *score, int *correct, int *wrong, int *skipped);
void cardLine(const char *text);
void cardBorder(char ch);
void showResult(const char *name, const char *usn, int set,
                int score, int correct, int wrong, int skipped,
                int seconds);
void reviewAnswers(int set, int order[], int userAns[]);
void runQuizSession(void);

/* ======================== MAIN ======================== */
int main(void)
{
    int choice;

    srand((unsigned int)time(NULL));   /* for shuffling */

    printf("\n==============================================\n");
    printf("      WELCOME TO QUIZ MANAGEMENT SYSTEM\n");
    printf("==============================================\n");

    /* Instructions are shown by default */
    instructions();
    if (!askAgree()) {
        printf("\nYou did not agree. Exiting the program. Bye!\n");
        return 0;
    }

    /* Menu keeps repeating until user chooses 2 (Exit) */
    do {
        printf("\n---------------- MAIN MENU ----------------\n");
        printf("  1. Start Quiz\n");
        printf("  2. Exit\n");
        printf("-------------------------------------------\n");
        printf("Enter your choice (1-2): ");
        choice = readChoice(1, 2);

        switch (choice) {
            case 1:
                runQuizSession();
                break;
            case 2:
                printf("\nThank you for using the Quiz System. Goodbye!\n");
                break;
        }
    } while (choice != 2);

    return 0;
}

/* ================= HELPER FUNCTIONS ================= */

/* Throws away leftover characters in the input buffer */
void clearInput(void)
{
    int c;
    while ((c = getchar()) != '\n' && c != EOF)
        ;
}

/* Reads a whole number between min and max, asks again if invalid */
int readChoice(int min, int max)
{
    int n, r;

    while (1) {
        r = scanf("%d", &n);
        if (r == EOF) {            /* input closed: stop safely */
            printf("\nInput ended. Exiting.\n");
            exit(0);
        }
        clearInput();
        if (r == 1 && n >= min && n <= max)
            return n;
        printf("Invalid input! Enter a number from %d to %d: ", min, max);
    }
}

void instructions(void)
{
    printf("\n================ INSTRUCTIONS ================\n");
    printf(" 1. There are two sets: Set A and Set B.\n");
    printf("    Choose one set and try your luck!\n");
    printf(" 2. Each set has %d questions with 4 options.\n", TOTAL);
    printf(" 3. Enter 1, 2, 3 or 4 to choose an option.\n");
    printf(" 4. Enter 0 to skip a question.\n");
    printf(" 5. Each correct answer gives 1 mark.\n");
    printf(" 6. There is NO negative marking.\n");
    printf(" 7. Questions are shuffled every time.\n");
    printf(" 8. One student (USN) can attempt the quiz only\n");
    printf("    ONCE. The USN is blocked after the quiz.\n");
    printf(" 9. The result card is shown after all %d\n", TOTAL);
    printf("    questions are completed.\n");
    printf("==============================================\n");
}

/* Returns 1 if user types "I agree", otherwise 0 */
int askAgree(void)
{
    char text[50];
    int i;

    printf("\nType \"I agree\" to accept and continue: ");
    if (scanf(" %49[^\n]", text) != 1)
        return 0;
    clearInput();

    for (i = 0; text[i] != '\0'; i++)      /* convert to lowercase */
        text[i] = (char)tolower((unsigned char)text[i]);

    if (strcmp(text, "i agree") == 0 || strcmp(text, "agree") == 0)
        return 1;
    return 0;
}

void toUpperStr(char *s)
{
    int i;
    for (i = 0; s[i] != '\0'; i++)
        s[i] = (char)toupper((unsigned char)s[i]);
}

/* Returns 1 if this USN has already attempted the quiz */
int isUsed(const char *usn)
{
    int i;
    for (i = 0; i < usedCount; i++) {
        if (strcmp(usedUSN[i], usn) == 0)
            return 1;
    }
    return 0;
}

/* Shuffles question order (Fisher-Yates method) */
void shuffleOrder(int order[])
{
    int i, j, temp;

    for (i = 0; i < TOTAL; i++)
        order[i] = i;

    for (i = TOTAL - 1; i > 0; i--) {
        j = rand() % (i + 1);
        temp = order[i];
        order[i] = order[j];
        order[j] = temp;
    }
}

/* ================ QUIZ SESSION ================ */

/* Takes student details, lets them pick a set, runs quiz, shows result */
void runQuizSession(void)
{
    char name[50], usn[20];
    int set, choice;
    int order[TOTAL], userAns[TOTAL];
    int score = 0, correct = 0, wrong = 0, skipped = 0;
    int seconds;
    time_t startTime, endTime;

    if (usedCount >= MAX_USERS) {
        printf("\nMaximum number of attempts reached for this run.\n");
        return;
    }

    printf("\nEnter your name: ");
    scanf(" %49[^\n]", name);
    clearInput();

    printf("Enter your USN: ");
    scanf(" %19s", usn);
    clearInput();
    toUpperStr(usn);

    /* Anti-cheating: one attempt per USN */
    if (isUsed(usn)) {
        printf("\n*** ACCESS DENIED ***\n");
        printf("USN %s has already attempted the quiz.\n", usn);
        printf("Only ONE attempt is allowed per student.\n");
        return;
    }

    /* Select the set */
    printf("\nSelect your question set:\n");
    printf("  1. Set A\n");
    printf("  2. Set B\n");
    printf("Enter your choice (1-2): ");
    choice = readChoice(1, 2);

    switch (choice) {
        case 1:
            set = 0;
            printf("\nYou selected Set A. Good luck!\n");
            break;
        default:
            set = 1;
            printf("\nYou selected Set B. Good luck!\n");
            break;
    }

    shuffleOrder(order);

    /* Block this USN right away (it cannot be reused) */
    strcpy(usedUSN[usedCount], usn);
    usedCount++;

    startTime = time(NULL);

    /* &score, &correct... are passed so the function can change them */
    startQuiz(set, order, userAns, &score, &correct, &wrong, &skipped);

    endTime = time(NULL);
    seconds = (int)difftime(endTime, startTime);

    showResult(name, usn, set, score, correct, wrong, skipped, seconds);
    reviewAnswers(set, order, userAns);
}

/* Asks all 10 questions and updates the counts using pointers */
void startQuiz(int set, int order[], int userAns[],
               int *score, int *correct, int *wrong, int *skipped)
{
    int i, j, q, ans;

    for (i = 0; i < TOTAL; i++) {
        q = order[i];                       /* shuffled question index */

        printf("\n----------------------------------------------\n");
        printf("Question %d of %d\n", i + 1, TOTAL);
        printf("  %s\n\n", questions[set][q]);

        for (j = 0; j < 4; j++)
            printf("     %d) %s\n", j + 1, options[set][q][j]);

        printf("\nYour answer (1-4, or 0 to skip): ");
        ans = readChoice(0, 4);
        userAns[i] = ans;

        if (ans == 0) {                     /* skipped question */
            (*skipped)++;
            printf("Skipped.\n");
            continue;
        }

        if (ans == answers[set][q]) {
            (*correct)++;
            (*score)++;
        } else {
            (*wrong)++;
        }
    }
}

/* ================ RESULT CARD ================ */

void cardBorder(char ch)
{
    int i;
    printf("+");
    for (i = 0; i < 46; i++)
        printf("%c", ch);
    printf("+\n");
}

void cardLine(const char *text)
{
    printf("| %-44.44s |\n", text);
}

void showResult(const char *name, const char *usn, int set,
                int score, int correct, int wrong, int skipped,
                int seconds)
{
    char line[100], bar[TOTAL + 3], grade[3], msg[60];
    int i;

    /* Build the score bar like [########--] */
    bar[0] = '[';
    for (i = 0; i < TOTAL; i++) {
        if (i < score)
            bar[i + 1] = '#';
        else
            bar[i + 1] = '-';
    }
    bar[TOTAL + 1] = ']';
    bar[TOTAL + 2] = '\0';

    /* Grade and message using if / else if / else */
    if (score == 10) {
        strcpy(grade, "A+");
        strcpy(msg, "Hooray!! You scored well!");
    } else if (score >= 8) {
        strcpy(grade, "A");
        strcpy(msg, "Excellent work! Keep it up!");
    } else if (score >= 6) {
        strcpy(grade, "B");
        strcpy(msg, "Good job! A little more practice.");
    } else if (score >= 4) {
        strcpy(grade, "C");
        strcpy(msg, "Not bad, but keep practicing.");
    } else {
        strcpy(grade, "D");
        strcpy(msg, "Need to work harder!");
    }

    printf("\n\n");
    cardBorder('=');
    cardLine("        * * *  QUIZ RESULT CARD  * * *");
    cardBorder('=');

    sprintf(line, "Name  : %s", name);
    cardLine(line);
    sprintf(line, "USN   : %s", usn);
    cardLine(line);
    sprintf(line, "Set   : %s", (set == 0) ? "A" : "B");
    cardLine(line);
    cardBorder('-');

    sprintf(line, "SCORE : %d / %d   (%d%%)", score, TOTAL, score * 100 / TOTAL);
    cardLine(line);
    sprintf(line, "        %s", bar);
    cardLine(line);
    cardBorder('-');

    sprintf(line, "Correct : %d", correct);
    cardLine(line);
    sprintf(line, "Wrong   : %d", wrong);
    cardLine(line);
    sprintf(line, "Skipped : %d", skipped);
    cardLine(line);
    sprintf(line, "Time Taken : %d min %d sec", seconds / 60, seconds % 60);
    cardLine(line);
    sprintf(line, "Grade   : %s", grade);
    cardLine(line);
    cardBorder('-');

    cardLine("Remark:");
    sprintf(line, "  %s", msg);
    cardLine(line);
    cardBorder('=');
}

/* Shows the questions that were wrong or skipped with correct answers */
void reviewAnswers(int set, int order[], int userAns[])
{
    int i, q, found = 0;

    printf("\n------------ REVIEW OF MISTAKES ------------\n");

    for (i = 0; i < TOTAL; i++) {
        q = order[i];

        if (userAns[i] == answers[set][q])
            continue;                       /* correct, nothing to review */

        found = 1;
        printf("\nQuestion %d: %s\n", i + 1, questions[set][q]);
        if (userAns[i] == 0)
            printf("  Your answer   : Skipped\n");
        else
            printf("  Your answer   : %d) %s\n", userAns[i],
                   options[set][q][userAns[i] - 1]);
        printf("  Correct answer: %d) %s\n", answers[set][q],
               options[set][q][answers[set][q] - 1]);
    }

    if (!found)
        printf("\nPerfect! No mistakes to review.\n");

    printf("\n--------------------------------------------\n");
}
