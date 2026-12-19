# student-management-system
 
class Student:
    def __init__(self, name, student_id, marks):
        self.name = name
        self.student_id = student_id
        self.__marks = marks

    # Get marks
    def get_marks(self):
        return self.__marks

    # Update marks
    def update_marks(self, new_marks):
        if new_marks and all(0 <= mark <= 100 for mark in new_marks):
            self.__marks = new_marks
            print("Marks updated successfully!")
        else:
            print("Invalid marks!")

    # Calculate average
    def calculate_average(self):
        if not self.__marks:
            return 0
        return sum(self.__marks) / len(self.__marks)

    # Display student
    def display(self):
        print("\nName:", self.name)
        print("Student ID:", self.student_id)
        print("Marks:", self.__marks)
        print("Average:", round(self.calculate_average(), 2))


class StudentManagement:

    def __init__(self):
        self.student_list = []

    # Add student
    def add_student(self, student):
        for s in self.student_list:
            if s.student_id == student.student_id:
                print("Student ID already exists!")
                return

        self.student_list.append(student)
        print("Student added successfully!")

    # Search student
    def search_student(self, student_id):
        for student in self.student_list:
            if student.student_id == student_id:
                return student
        return None

    # Display all students
    def display_all_students(self):
        if not self.student_list:
            print("No students available!")
            return

        for student in self.student_list:
            student.display()
            print("----------------------")

    # Update student name
    def update_student(self, student_id, new_name):
        student = self.search_student(student_id)

        if student:
            student.name = new_name
            print("Student updated successfully!")
        else:
            print("Student not found!")

    # Update student marks
    def update_student_marks(self, student_id, new_marks):
        student = self.search_student(student_id)

        if student:
            student.update_marks(new_marks)
        else:
            print("Student not found!")

    # Delete student
    def delete_student(self, student_id):
        student = self.search_student(student_id)

        if student:
            self.student_list.remove(student)
            print("Student deleted successfully!")
        else:
            print("Student not found!")

    # Calculate class average
    def calculate_class_average(self):
        all_marks = []

        for student in self.student_list:
            all_marks.extend(student.get_marks())

        if not all_marks:
            return 0

        return sum(all_marks) / len(all_marks)


# Main program
management = StudentManagement()

while True:

    print("\n===== STUDENT MANAGEMENT SYSTEM =====")
    print("1. Add Student")
    print("2. Display All Students")
    print("3. Search Student")
    print("4. Update Student Name")
    print("5. Update Student Marks")
    print("6. Delete Student")
    print("7. Calculate Class Average")
    print("8. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        name = input("Enter student name: ")
        student_id = input("Enter student ID: ")

        try:
            marks = list(map(float, input(
                "Enter marks separated by spaces: "
            ).split()))

            student = Student(name, student_id, marks)
            management.add_student(student)

        except ValueError:
            print("Please enter valid marks!")

    elif choice == "2":
        management.display_all_students()

    elif choice == "3":
        student_id = input("Enter student ID: ")
        student = management.search_student(student_id)

        if student:
            student.display()
        else:
            print("Student not found!")

    elif choice == "4":
        student_id = input("Enter student ID: ")
        new_name = input("Enter new name: ")
        management.update_student(student_id, new_name)

    elif choice == "5":
        student_id = input("Enter student ID: ")

        try:
            new_marks = list(map(float, input(
                "Enter new marks separated by spaces: "
            ).split()))

            management.update_student_marks(student_id, new_marks)

        except ValueError:
            print("Please enter valid marks!")

    elif choice == "6":
        student_id = input("Enter student ID: ")
        management.delete_student(student_id)

    elif choice == "7":
        average = management.calculate_class_average()
        print("Class Average:", round(average, 2))

    elif choice == "8":
        print("Thank you for using Student Management System!")
        break

    else:
        print("Invalid choice! Please try again.")
