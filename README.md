# STUDENT_MANAGEMENT_SYSTEM_CODE
C++ student management system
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
