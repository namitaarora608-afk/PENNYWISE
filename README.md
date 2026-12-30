# PENNYWISE
A Student Finance Tracker developed using C programming.
#include <stdio.h>

int main() {
    const char *categories[5] = { "Food", "Transport", "Shopping", "Books", "Entertainment"};//string has been declared instead of declaring five different variables
    double expenses[5];//another array is declared to store expenses
    double budget, total = 0.0;
    int highest = 0;
printf(" ### PennyWise: Student Finance Tracker ###\n");
    printf("Enter your monthly budget (in Rs.): ");
    if (scanf("%lf", &budget) != 1 || budget <= 0) {
        printf("Please enter a valid positive budget.\n");
        return 0;
    }

    for (int i = 0; i < 5; i++) {//initiating  a loop to enter spendings
        printf("Enter spending on %s (Rs.): ", categories[i]);
        if (scanf("%lf", &expenses[i]) != 1 || expenses[i] < 0) {
            printf("Please enter a valid non-negative expense.\n");
            return 0;
        }
        total += expenses[i];
        if (expenses[i] > expenses[highest]) {
            highest = i;
        }
    }

    printf("### Monthly Expense Summary ###\n");
    for (int i = 0; i < 5; i++) {//give us a idea where our expenses were 
        printf("%-15s Rs. %.2f\n", categories[i], expenses[i]);//-15s means string has reserved 15 spaces along with it . morever '-' represents that we have reveresed spaces from left.
    }
    printf("Total expenses:  Rs. %.2f\n", total);
    printf("Remaining amount: Rs. %.2f\n", budget - total);
    printf("Budget used:     %.2f%%\n", total / budget * 100);
    printf("Highest spending category: %s\n", categories[highest]);

    if (total > budget) {
        printf("Alert: You have exceeded your budget!\n");
    } else if (total == budget) {
        printf("You have used your entire budget.\n");
    } else {
        printf("Good! Your spending is within budget.\n");
    }
    return 0;
}
