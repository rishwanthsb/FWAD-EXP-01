# EX01 Developing a Simple Webserver
## Date: 24.11.2026

## AIM:
To develop a simple webserver to serve html pages and display the Windows Specifications of your Laptop.

## DESIGN STEPS:
### Step 1: 
HTML content creation.
Create an HTML page to display the laptop's system information in a structured format

### Step 2:
Design of webserver workflow.
Design the workflow to receive browser requests and return the required HTML content

### Step 3:
Implementation using Python code.
Implement the webserver using python program

### Step 4:
Import the necessary modules.

### Step 5:
Define a custom request handler.
create a custom request handler to process browser requests and generate the HTML response

### Step 6:
Start an HTTP server on a specific port 8000.

### Step 7:
Run the Python script to serve web pages.

### Step 8:
Serve the HTML pages.

### Step 9:
Start the server script and check for errors.

### Step 10:
Open a browser and navigate to http://127.0.0.1:8000 (or the assigned port).

## PROGRAM:
from http.server import HTTPServer, BaseHTTPRequestHandler
import platform

class MyServer(BaseHTTPRequestHandler):

    def do_GET(self):
        self.send_response(200)
        self.send_header("Content-type", "text/html")
        self.end_headers()

        html = "<html><body>"
        html += "<h1>My Laptop Specifications</h1>"
        html += "<p>System: " + platform.system() + "</p>"
        html += "<p>Processor: " + platform.processor() + "</p>"
        html += "<p>Machine: " + platform.machine() + "</p>"
        html += "<p>Version: " + platform.version() + "</p>"
        html += "</body></html>"

        self.wfile.write(html.encode())

server = HTTPServer(("localhost", 8000), MyServer)

print("Server started successfully!")
print("Open http://localhost:8000")

server.serve_forever()


## OUTPUT:
<img width="742" height="547" alt="Screenshot 2026-11-24 172348" src="https://github.com/user-attachments/assets/25ada2d0-573b-47d9-b469-406fbcfbb895" />



## RESULT:
The program for implementing simple webserver is executed successfully.
