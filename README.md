# Student-Managment-System-using-OOPs
A Student Management System (SMS) on GitHub is an educational software project designed to automate, track, and streamline administrative student data lifecycle processes


class Student:
    student_Dictionary = {}
    college_name = "SRKIT"

    def __init__(self):
        self.roll_no = input("\n\tEnter the Students Roll Number: ")
        self.roll_no = input("\n\tEnter Student Roll Number: ")
        self.name = input("\n\tEnter Student Name: ")
        self.phone_no = input("\n\tEnter Student Phone Number: ")
        self.address = input("\n\tEnter Student Address: ")
        self.dob = input("\n\tEnter Student Date Of Birth: ")
        student_class = input("\n\tEnter Student Class: ")

        if student_class in StudentClass.classes:
            StudentClass.classes[student_class].studentList.append(self)
        else:
            new_class = StudentClass(student_class)
            new_class.studentList.append(self)

        self.student_class = StudentClass.classes[student_class]

        Student.student_Dictionary[self.roll_no] = self
        print("\nStudent Added Successfully")

    def get_Student(self):
        print("\n\tStudent Roll Number:", self.roll_no)
        print("\tStudent Name:", self.name)
        print("\tStudent Phone Number:", self.phone_no)
        print("\tStudent Address:", self.address)
        print("\tStudent Date Of Birth:", self.dob)
        print("\tStudent Class:", self.student_class.name)
        print("\tCollege Name:", Student.college_name)

    def update_Student(self):
        print("\n\t1) Update Student Name")
        print("\t2) Update Student Phone Number")
        print("\t3) Update Student Address")
        print("\t4) Update Student Class")
        print("\t5) Update Student Date Of Birth")

        option = input("\n\tEnter Option: ")

        if option == "1":
            self.name = input("Enter New Name: ")
            print("Student Name Updated Successfully")

        elif option == "2":
            self.phone_no = input("Enter New Phone Number: ")
            print("Student Phone Number Updated Successfully")

        elif option == "3":
            self.address = input("Enter New Address: ")
            print("Student Address Updated Successfully")

        elif option == "4":
            new_class = input("Enter New Class: ")

            self.student_class.studentList.remove(self)

            if new_class not in StudentClass.classes:
                StudentClass(new_class)

            self.student_class = StudentClass.classes[new_class]
            self.student_class.studentList.append(self)

            print("Student Class Updated Successfully")

        elif option == "5":
            self.dob = input("Enter New DOB: ")
            print("Student DOB Updated Successfully")

        else:
            print("Invalid Option")

    @classmethod
    def updatedCollegeName(cls, new_college_name):
        cls.college_name = new_college_name

    @classmethod
    def getNumberOfStudents(cls):
        return len(cls.student_Dictionary)


class StudentClass:
    classes = {}

    def __init__(self, name):
        self.name = name
        self.studentList = []
        StudentClass.classes[name] = self


def main():
    print(f"\n---- Welcome To {Student.college_name} College ----\n")
    print("1) Get Student Details")
    print("2) Add New Student")
    print("3) Remove Student")
    print("4) Update Student Details")
    print("5) Update College Name")
    print("6) Get Number Of Students")
    print("7) Get All Students Details")
    print("8) Get Students By Class")

    option = input("\nEnter Option: ")

    if option == "1":
        roll_no = input("Enter Roll Number: ")

        if roll_no in Student.student_Dictionary:
            Student.student_Dictionary[roll_no].get_Student()
        else:
            print("Invalid Roll Number")

    elif option == "2":
        Student()

    elif option == "3":
        roll_no = input("Enter Roll Number: ")

        if roll_no in Student.student_Dictionary:
            student = Student.student_Dictionary.pop(roll_no)
            student.student_class.studentList.remove(student)
            print("Student Removed Successfully")
        else:
            print("Student Not Found")

    elif option == "4":
        roll_no = input("Enter Roll Number: ")

        if roll_no in Student.student_Dictionary:
            Student.student_Dictionary[roll_no].update_Student()
        else:
            print("Invalid Roll Number")

    elif option == "5":
        new_name = input("Enter New College Name: ")
        Student.updatedCollegeName(new_name)
        print("College Name Updated Successfully")

    elif option == "6":
        print("Total Students:", Student.getNumberOfStudents())

    elif option == "7":
        if Student.student_Dictionary:
            for i, student in enumerate(Student.student_Dictionary.values(), start=1):
                print(f"\nStudent-{i}")
                student.get_Student()
        else:
            print("No Students Found")

    elif option == "8":
        class_name = input("Enter Class Name: ")

        if class_name in StudentClass.classes:
            cls = StudentClass.classes[class_name]

            print(f"\nStudents of Class {cls.name}")
            print(f"Total Students: {len(cls.studentList)}")

            for i, student in enumerate(cls.studentList, start=1):
                print(f"\nStudent-{i}")
                student.get_Student()
        else:
            print("Invalid Class Name")

    else:
        print("Invalid Option")


if __name__ == "__main__":
    option = "y"

    while option.lower() == "y":
        main()
        option = input("\nDo you want to continue (y/n)? ")
