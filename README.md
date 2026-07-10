# My-First-Python-Project
This is my first python project, it took me 3 hours to finally get it running

#Student Marks Report System

#Ask for the Student Name
student_name = input("Enter the Student Name: ").strip().title()

#store the five subjects marks in a list
subjects = ['Maths', 'Science', 'English', 'History', 'Computer_Science']

#create an empty dictinoary to store subjects and marks
marks_dict = {}

#Ask the user to input the marks for each subject
for subject in subjects:
    while True:
        try:
            marks = float(input(f"Enter the marks for {subject}: "))
            if 0 <= marks <= 100:
                marks_dict[subject] = marks
                break
            else:
                print("Please enter a valid mark between 0 and 100.")
        except ValueError:
            print("Invalid input. Please enter a numeric value.")

#Calculate the total, average, highest, and lowest marks
total_marks = sum(marks_dict.values())
average_mark = total_marks / len (marks_dict)
highest_mark = max(marks_dict.values())
lowest_mark =  min(marks_dict.values())

#Determine the final grade using the avaerage mark
if average_mark >= 80:
    grade = "A"
elif average_mark >= 70:
        grade = "B"
elif average_mark >= 60:
       grade = "C"
elif average_mark >= 50:
       grade = "D"
else:
    grade = "F"

#Display the Student Marks Report
print("\nStudent Marks Report")
print(f"Student Name: {student_name}")
print(f"Total Marks: {total_marks}")
print(f"Average Mark: {average_mark:.2f}")
print(f"Highest Mark: {highest_mark}")
print(f"Lowest Mark: {lowest_mark}")
print(f"Final Grade: {grade}")

#check whether any mark is below 40
if any(mark < 40 for mark in marks_dict.values()):
     print("\nWarning : One or more marks are below 40. The student has failed in one or more subjects.")

     print("\nSubjects with marks below 40:")
     print("================================")
