# Portfolio Entry — Cinema Ticket Booking System

Copy each value into the matching field in the "New project" form.

---

## Cover image URL
Upload the file `cover-image.png` (in this repository) using the **Choose image** button — the form will fill in the URL automatically.

## Screenshots (one image URL per line)
Take screenshots of the running app on Windows (Home, Seat Selection, Booking Confirmation, Admin Dashboard) and upload them one per line. Example placeholders to replace with your uploads:
```
https://images.../home.png
https://images.../seat-selection.png
https://images.../booking-confirmation.png
https://images.../admin-dashboard.png
```

## Video URL (YouTube or Vimeo)
Leave empty until you record a short demo video, then paste the YouTube/Vimeo link here.

## title
```
Cinema Ticket Booking System
```

## slug
```
cinema-ticket-booking-system
```

## shortDescription
```
A Windows Forms desktop application for browsing movies, selecting seats, and managing cinema bookings — built as a practical demonstration of classic data structures (BST, Dictionary, Queue, Stack, Linked List, and 2D Array) in a real application workflow.
```

## techStack
```
C#, .NET Framework 4.8, Windows Forms, Data Structures (Binary Search Tree, Dictionary, Queue, Stack, Linked List, 2D Array)
```

## fullDescription
```
Cinema Ticket Booking System is a Windows Forms desktop application that lets customers browse movies, search by title or genre, view showtimes, select seats from an interactive seat map, and confirm bookings with a generated electronic ticket. Administrators get a full dashboard to manage movies and review bookings, ticket sales, and available seats.

The project is also a practical demonstration of classic data structures in a real application workflow:
- Binary Search Tree (BST): indexes movies by title and returns them in alphabetical order.
- Dictionary: looks up movies by ID in O(1) time.
- Two-dimensional array: tracks the 5 × 8 seat map for each movie.
- Queue: processes booking requests in FIFO order.
- Linked list: keeps the newest booking at the beginning of booking history.
- Stack: supports undoing the most recent seat selection.

Key features:
- Customer and administrator demo sign-in.
- Movie search by title or genre, with movie details and available showtimes.
- Per-movie seat maps with availability checks and undo for seat selection.
- Booking confirmation with a generated electronic ticket.
- Customer booking history and an administrator overview of movies, bookings, ticket sales, and available seats.
- Movie management for administrators.

Demo accounts (public demonstration credentials, not production authentication):
- Administrator: admin / 1234
- Customer: user / 1234

Accounts, movies, bookings, and seat reservations are held in memory and reset when the application exits.

Team:
This project was developed by a team of six:
- Mohamed Bakr
- Mohamed Refaat
- Mohamed Reda (SROR)
- Mohab Shreif
- Yousef Reda
- Zeyad Mohamed
```

## challenges
```
- Windows blocked the downloaded .resx resources, causing build errors that stopped the project from compiling.
- Designing the seat-selection undo feature so customers could revert their most recent seat choice without breaking the seat map state.
- Keeping the movie index, ID lookup, and booking history consistent while using different data structures for each job.
- Processing booking requests fairly in arrival order while also keeping the newest booking visible at the top of the history.
```

## solutions
```
- Created and ran Fix-BuildErrors.bat to unblock the .resx resources, then rebuilt the solution successfully in Visual Studio.
- Implemented undo with a Stack so the most recent seat selection can be popped and restored cleanly.
- Used a Binary Search Tree for title-ordered movie browsing and a Dictionary for fast O(1) lookup by movie ID.
- Used a Queue for FIFO booking processing and a Linked List so the newest booking always appears first in history.
- Tracked each movie's 5 × 8 seat map with a two-dimensional array for simple, reliable availability checks.
```

## githubUrl
```
https://github.com/karzocode/Cinema-Ticket-Booking-System
```

## liveUrl
```
(Leave empty — this is a Windows desktop application with no live web deployment.)
```

## status
```
PUBLISHED
```
(Change from DRAFT so the project appears on the public page.)

## category
```
DESKTOP
```
(Select DESKTOP if available; otherwise keep WEB.)

## featured
```
☑ Checked
```
