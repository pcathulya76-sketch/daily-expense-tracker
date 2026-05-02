#include <iostream>
#include <iomanip>
using namespace std;

const int MAX = 100;

// Function Prototypes
void addExpense(float amount[], string category[], string date[], int &count);
void viewExpenses(float amount[], string category[], string date[], int count);
void totalExpense(float amount[], int count);
void averageExpense(float amount[], int count);
void searchCategory(float amount[], string category[], string date[], int count);
void monthlyExpense(float amount[], string date[], int count);
void hikePercentage(float amount[], string date[], int count);

int main() {
    float amount[MAX];
    string category[MAX];
    string date[MAX];
    int count = 0;
    int choice;

    do {
        cout << "\n===== DAILY EXPENSE TRACKER =====\n";
        cout << "1. Add Expense\n";
        cout << "2. View Expenses\n";
        cout << "3. Total Expense\n";
        cout << "4. Average Expense\n";
        cout << "5. Search by Category\n";
        cout << "6. Monthly Expense\n";
        cout << "7. Expense Hike Percentage\n";
        cout << "8. Exit\n";
        cout << "Enter your choice: ";
        cin >> choice;

        switch(choice) {
            case 1:
                addExpense(amount, category, date, count);
                break;
            case 2:
                viewExpenses(amount, category, date, count);
                break;
            case 3:
                totalExpense(amount, count);
                break;
            case 4:
                averageExpense(amount, count);
                break;
            case 5:
                searchCategory(amount, category, date, count);
                break;
            case 6:
                monthlyExpense(amount, date, count);
                break;
            case 7:
                hikePercentage(amount, date, count);
                break;
            case 8:
                cout << "Exiting program...\n";
                break;
            default:
                cout << "Invalid choice! Try again.\n";
        }

    } while(choice != 8);

    return 0;
}

// Add Expense
void addExpense(float amount[], string category[], string date[], int &count) {
    if(count >= MAX) {
        cout << "Storage full!\n";
        return;
    }

    cout << "Enter amount: ";
    cin >> amount[count];

    cout << "Enter category (Food/Travel/etc): ";
    cin >> category[count];

    cout << "Enter date (DD-MM-YYYY): ";
    cin >> date[count];

    count++;
    cout << "Expense added successfully!\n";
}

// View Expenses
void viewExpenses(float amount[], string category[], string date[], int count) {
    if(count == 0) {
        cout << "No expenses recorded.\n";
        return;
    }

    cout << "\n--- Expense List ---\n";
    cout << setw(10) << "Amount" << setw(15) << "Category" << setw(15) << "Date\n";

    for(int i = 0; i < count; i++) {
        cout << setw(10) << amount[i]
             << setw(15) << category[i]
             << setw(15) << date[i] << endl;
    }
}

// Total Expense
void totalExpense(float amount[], int count) {
    float total = 0;

    for(int i = 0; i < count; i++) {
        total += amount[i];
    }

    cout << "Total Expense: " << total << endl;
}

// Average Expense
void averageExpense(float amount[], int count) {
    if(count == 0) {
        cout << "No data available.\n";
        return;
    }

    float total = 0;
    for(int i = 0; i < count; i++) {
        total += amount[i];
    }

    cout << "Average Expense: " << total / count << endl;
}

// Search by Category
void searchCategory(float amount[], string category[], string date[], int count) {
    string search;
    cout << "Enter category to search: ";
    cin >> search;

    bool found = false;

    for(int i = 0; i < count; i++) {
        if(category[i] == search) {
            cout << amount[i] << " | " << category[i] << " | " << date[i] << endl;
            found = true;
        }
    }

    if(!found) {
        cout << "No records found for this category.\n";
    }
}

// Monthly Expense
void monthlyExpense(float amount[], string date[], int count) {
    int month;
    float total = 0;

    cout << "Enter month (MM): ";
    cin >> month;

    for(int i = 0; i < count; i++) {
        int m = stoi(date[i].substr(3,2));

        if(m == month) {
            total += amount[i];
        }
    }

    cout << "Total expense for month " << month << " = " << total << endl;
}

// Expense Hike Percentage
void hikePercentage(float amount[], string date[], int count) {
    int month1, month2;
    float total1 = 0, total2 = 0;

    cout << "Enter previous month (MM): ";
    cin >> month1;

    cout << "Enter current month (MM): ";
    cin >> month2;

    for(int i = 0; i < count; i++) {
        int m = stoi(date[i].substr(3,2));

        if(m == month1) {
            total1 += amount[i];
        }
        if(m == month2) {
            total2 += amount[i];
        }
    }

    if(total1 == 0) {
        cout << "No data for previous month. Cannot calculate hike.\n";
        return;
    }

    float hike = ((total2 - total1) / total1) * 100;

    cout << "Previous Month Total: " << total1 << endl;
    cout << "Current Month Total: " << total2 << endl;
    cout << "Expense Hike Percentage: " << hike << "%\n";
} 
