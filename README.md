#include <iostream>
#include <iomanip>

using namespace std;

int main() {
    int n;
    double gradePoint, credit;
    double totalWeightedPoints = 0;
    double totalCredits = 0;

    cout << "===== CGPA Calculator =====" << endl;
    cout << "Enter number of subjects: ";
    cin >> n;

    for (int i = 1; i <= n; i++) {
        cout << "\nSubject " << i << endl;

        cout << "Enter Grade Point (0-10): ";
        cin >> gradePoint;

        cout << "Enter Credit Hours: ";
        cin >> credit;

        totalWeightedPoints += gradePoint * credit;
        totalCredits += credit;
    }

    if (totalCredits == 0) {
        cout << "Error: Total credits cannot be zero." << endl;
        return 1;
    }

    double cgpa = totalWeightedPoints / totalCredits;

    cout << fixed << setprecision(2);
    cout << "\nYour CGPA is: " << cgpa << endl;

    return 0;
}
