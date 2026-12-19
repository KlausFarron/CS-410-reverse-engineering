# CS-410-reverse-engineering

## About the Original Project
This project comes from CS 410: Reverse Software Engineering. In the course, I was given a compiled program without its original source code. I analyzed the program's assembly code to understand how it worked, then rebuilt it in C++. I also reviewed it for security vulnerabilities.

The program lets an authorized user log in, view a list of clients, and change each client's service type.

## Enhancement Two: Algorithms and Data Structures
As part of my CS 499 Capstone, I enhanced this program to improve how it stores and manages client data.

- `original/Source.cpp`: the CS 410 version. Client names and service types were stored in separate hard-coded variables, which made the program difficult to expand.
- `enhanced/Source.cpp`: the enhanced version. Clients are stored in a `Client` structure inside an `unordered_map` keyed by client ID, allowing fast lookup by ID. I also added features to add, delete, and search for clients by name.
- **Saving clients:** based on instructor feedback, clients are now saved to a text file after every add, change, and delete. If the file does not exist yet, the program starts with five default clients. The file also stores the next client ID, so IDs of deleted clients are never reused.
- **Login:** based on feedback, the hard-coded password was removed. Usernames and passwords are now loaded from `users.txt` into an `unordered_map` keyed by username.

The zip files contain the full Visual Studio projects for both versions.

Before running the program, create a file named `users.txt` in the project folder, next to `Source.cpp`. Add one user per line, with the username and password separated by a space.

Something like: admin YourPassword

## Known Limitations
- Passwords in `users.txt` are stored in plain text. A real system would store hashed passwords instead.
- The client file is plain text and is not encrypted, so anyone with access to the computer can read it.
