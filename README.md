# STUDENT_MANAGEMENT_SYSTEM_CODE
C++ student management system

#include <iostream>
#include <fstream>
#include <vector>
#include <string>
using namespace std;

struct Student {
    int rollNo;
    string name;
    int age;
    string course;
};

// Add Student
void addStudent() {
    Student s;
    ofstream file("students.txt", ios::app);

    cout << "\nEnter Roll Number: ";
    cin >> s.rollNo;

    cout << "Enter Name: ";
    cin.ignore();
    getline(cin, s.name);

    cout << "Enter Age: ";
    cin >> s.age;

    cout << "Enter Course: ";
    cin.ignore();
    getline(cin, s.course);

    file << s.rollNo << "|"
         << s.name << "|"
         << s.age << "|"
         << s.course << endl;

    file.close();

    cout << "\nStudent added successfully!\n";
}

// Display All Students
void displayStudents() {
    ifstream file("students.txt");
    Student s;
    string line;

    if (!file) {
        cout << "\nNo student records found!\n";
        return;
    }

    cout << "\n----- STUDENT RECORDS -----\n";

    while (getline(file, line)) {
        size_t p1 = line.find('|');
        size_t p2 = line.find('|', p1 + 1);
        size_t p3 = line.find('|', p2 + 1);

        if (p1 == string::npos ||
            p2 == string::npos ||
            p3 == string::npos)
            continue;

        s.rollNo = stoi(line.substr(0, p1));
        s.name = line.substr(p1 + 1, p2 - p1 - 1);
        s.age = stoi(line.substr(p2 + 1, p3 - p2 - 1));
        s.course = line.substr(p3 + 1);

        cout << "\nRoll Number: " << s.rollNo;
        cout << "\nName: " << s.name;
        cout << "\nAge: " << s.age;
        cout << "\nCourse: " << s.course << endl;
    }

    file.close();
}

// Search and Update Student
void updateStudent() {
    vector<Student> students;
    ifstream file("students.txt");
    string line;
    int roll, found = 0;

    while (getline(file, line)) {
        size_t p1 = line.find('|');
        size_t p2 = line.find('|', p1 + 1);
        size_t p3 = line.find('|', p2 + 1);

        if (p1 == string::npos ||
            p2 == string::npos ||
            p3 == string::npos)
            continue;

        Student s;
        s.rollNo = stoi(line.substr(0, p1));
        s.name = line.substr(p1 + 1, p2 - p1 - 1);
        s.age = stoi(line.substr(p2 + 1, p3 - p2 - 1));
        s.course = line.substr(p3 + 1);

        students.push_back(s);
    }
    file.close();

    cout << "\nEnter Roll Number to Update: ";
    cin >> roll;

    for (auto &s : students) {
        if (s.rollNo == roll) {
            cout << "Enter New Name: ";
            cin.ignore();
            getline(cin, s.name);

            cout << "Enter New Age: ";
            cin >> s.age;

            cout << "Enter New Course: ";
            cin.ignore();
            getline(cin, s.course);

            found = 1;
            break;
        }
    }

    if (found) {
        ofstream out("students.txt");

        for (auto s : students) {
            out << s.rollNo << "|"
                << s.name << "|"
                << s.age << "|"
                << s.course << endl;
        }

        out.close();
        cout << "\nStudent updated successfully!\n";
    }
    else {
        cout << "\nStudent not found!\n";
    }
}

// Delete Student
void deleteStudent() {
    vector<Student> students;
    ifstream file("students.txt");
    string line;
    int roll, found = 0;

    while (getline(file, line)) {
        size_t p1 = line.find('|');
        size_t p2 = line.find('|', p1 + 1);
        size_t p3 = line.find('|', p2 + 1);

        if (p1 == string::npos ||
            p2 == string::npos ||
            p3 == string::npos)
            continue;

        Student s;
        s.rollNo = stoi(line.substr(0, p1));
        s.name = line.substr(p1 + 1, p2 - p1 - 1);
        s.age = stoi(line.substr(p2 + 1, p3 - p2 - 1));
        s.course = line.substr(p3 + 1);

        students.push_back(s);
    }
    file.close();

    cout << "\nEnter Roll Number to Delete: ";
    cin >> roll;

    ofstream out("students.txt");

    for (auto s : students) {
        if (s.rollNo == roll) {
            found = 1;
            continue;
        }

        out << s.rollNo << "|"
            << s.name << "|"
            << s.age << "|"
            << s.course << endl;
    }

    out.close();

    if (found)
        cout << "\nStudent deleted successfully!\n";
    else
        cout << "\nStudent not found!\n";
}

// Main Function
int main() {
    int choice;

    do {
        cout << "\n==============================";
        cout << "\n     STUDENT MANAGEMENT SYSTEM";
        cout << "\n==============================";
        cout << "\n1. Add Student";
        cout << "\n2. Display Students";
        cout << "\n3. Update Student";
        cout << "\n4. Delete Student";
        cout << "\n5. Exit";
        cout << "\nEnter your choice: ";

        cin >> choice;

        switch (choice) {
            case 1:
                addStudent();
                break;

            case 2:
                displayStudents();
                break;

            case 3:
                updateStudent();
                break;

            case 4:
                deleteStudent();
                break;

            case 5:
                cout << "\nThank you for using the system!\n";
                break;

            default:
                cout << "\nInvalid choice! Try again.\n";
        }

    } while (choice != 5);

    return 0;
}
