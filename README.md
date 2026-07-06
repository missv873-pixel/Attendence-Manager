# Attendence-Manager
students = {}

while True:
    print("\n===== Attendance Manager =====")
    print("1. Add Student")
    print("2. Mark Attendance")
    print("3. View Attendance")
    print("4. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        name = input("Enter student name: ")
        students[name] = "Absent"
        print(name, "added successfully!")

    elif choice == "2":
        name = input("Enter student name: ")

        if name in students:
            status = input("Present or Absent (P/A): ").upper()

            if status == "P":
                students[name] = "Present"
            elif status == "A":
                students[name] = "Absent"
            else:
                print("Invalid choice!")

        else:
            print("Student not found!")

    elif choice == "3":
        print("\nAttendance List")
        print("---------------------------")

        if len(students) == 0:
            print("No students added.")
        else:
            for name, status in students.items():
                print(name, ":", status)

    elif choice == "4":
        print("Thank you!")
        break

    else:
        print("Invalid choice!")
