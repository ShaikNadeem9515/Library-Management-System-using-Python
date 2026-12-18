
import json
import os

FILE = "library.json"

def load_books():
    if os.path.exists(FILE):
        with open(FILE, "r") as f:
            return json.load(f)
    return {}

def save_books():
    with open(FILE, "w") as f:
        json.dump(books, f, indent=4)

books = load_books()

def add_book():
    book_id = input("Enter Book ID: ")

    if book_id in books:
        print("Book ID already exists!")
        return

    name = input("Enter Book Name: ")
    author = input("Enter Author Name: ")

    books[book_id] = {
        "Name": name,
        "Author": author,
        "Status": "Available"
    }

    save_books()
    print("Book added successfully!")

def view_books():
    if not books:
        print("No books available.")
        return

    for book_id, details in books.items():
        print("\nBook ID:", book_id)
        print("Name:", details["Name"])
        print("Author:", details["Author"])
        print("Status:", details["Status"])

def search_book():
    book_id = input("Enter Book ID: ")

    if book_id in books:
        print(books[book_id])
    else:
        print("Book not found!")

def issue_book():
    book_id = input("Enter Book ID: ")

    if book_id in books:
        if books[book_id]["Status"] == "Available":
            books[book_id]["Status"] = "Issued"
            save_books()
            print("Book issued successfully!")
        else:
            print("Book is already issued!")
    else:
        print("Book not found!")

def return_book():
    book_id = input("Enter Book ID: ")

    if book_id in books:
        if books[book_id]["Status"] == "Issued":
            books[book_id]["Status"] = "Available"
            save_books()
            print("Book returned successfully!")
        else:
            print("Book is already available!")
    else:
        print("Book not found!")

def delete_book():
    book_id = input("Enter Book ID: ")

    if book_id in books:
        del books[book_id]
        save_books()
        print("Book deleted successfully!")
    else:
        print("Book not found!")

while True:
    print("\n===== LIBRARY MANAGEMENT SYSTEM =====")
    print("1. Add Book")
    print("2. View Books")
    print("3. Search Book")
    print("4. Issue Book")
    print("5. Return Book")
    print("6. Delete Book")
    print("7. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        add_book()
    elif choice == "2":
        view_books()
    elif choice == "3":
        search_book()
    elif choice == "4":
        issue_book()
    elif choice == "5":
        return_book()
    elif choice == "6":
        delete_book()
    elif choice == "7":
        print("Thank you!")
        break
    else:
        print("Invalid choice!")
