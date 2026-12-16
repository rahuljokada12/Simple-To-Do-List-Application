# Simple-To-Do-List-Application
asks = []

while True:
    print("\n--- TO-DO LIST ---")
    print("1. Add Task")
    print("2. View Tasks")
    print("3. Remove Task")
    print("4. Mark as Complete")
    print("5. Exit")
  choice = input("Enter your choice: ")
    if choice == "1":
        task = input("Enter task: ")
        tasks.append(task)
        print("Task added successfully!")
    elif choice == "2":
        for i, task in enumerate(tasks, 1):
            print(i, task)
    elif choice == "3":
        num = int(input("Enter task number: "))
        if 1 <= num <= len(tasks):
            tasks.pop(num - 1)
            print("Task removed!")
    elif choice == "4":
        num = int(input("Enter task number: "))
        if 1 <= num <= len(tasks):
            tasks[num - 1] += " - Completed"
            print("Task completed!")
    elif choice == "5":
        print("Thank you!")
        break
    else:
        print("Invalid choice!")
