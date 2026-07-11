# 🌐 HTTP Server From Scratch

A simple HTTP server built from scratch in Python using the `socket` module. This project demonstrates how web servers work internally by handling HTTP requests and sending responses without using any web frameworks.

## 🚀 Features

* Built using Python sockets
* Handles HTTP GET requests
* Serves HTML and JSON files
* Supports multiple routes (`/` and `/book`)
* Returns appropriate HTTP responses
* Demonstrates client-server communication

## 🛠️ Technologies Used

* Python
* Socket Programming
* HTTP Protocol
* HTML
* JSON

## 📂 Project Structure

* `main.py` – HTTP server implementation
* `index.html` – Homepage
* `book.json` – Sample JSON response

## 📖 Concepts I Learned

* Socket programming
* Client-server architecture
* TCP connections
* IP addresses and ports
* HTTP request and response structure
* HTTP methods (GET)
* HTTP status codes
* Serving HTML and JSON files
* Request parsing and routing
* Network communication fundamentals

## ▶️ How to Run

1. Clone the repository.
2. Run the server:

```bash
python main.py
```

3. Open your browser and visit:

```
http://localhost:8080/
```

For the JSON response:

```
http://localhost:8080/book
```

## 📚 Learning Outcome

This project helped me understand how web servers work internally, how browsers communicate with servers using the HTTP protocol, and how sockets enable network communication. It also strengthened my understanding of request handling, routing, and serving different types of content.
