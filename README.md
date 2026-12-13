# Ex08 CAMU Schedule using Bootstrap
## Date:
8-12-2026
## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>CAMU Schedule</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="d-flex flex-column min-vh-100 bg-light">
  <nav class="navbar navbar-dark bg-primary">
    <div class="container">
      <span class="navbar-brand fw-bold mb-0 h1">CAMU Schedule</span>
      <span class="navbar-text">SRIHARIVARSHAN</span>
    </div>
  </nav>

  <main class="container my-4 flex-grow-1">
    <h2 class="text-center mb-4">Class Timetable</h2>
    <div class="table-responsive shadow-sm">
      <table class="table table-bordered table-striped table-hover text-center align-middle mb-0">
        <thead class="table-dark">
          <tr>
            <th scope="col">Day</th>
            <th scope="col">9:00 - 9:50</th>
            <th scope="col">9:50 - 10:40</th>
            <th scope="col">11:00 - 11:50</th>
            <th scope="col">11:50 - 12:40</th>
            <th scope="col">1:30 - 2:20</th>
            <th scope="col">2:20 - 3:10</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th scope="row">Monday</th>
            <td>Web Technology</td>
            <td>Mathematics</td>
            <td>Data Structures</td>
            <td>Python Lab</td>
            <td>Python Lab</td>
            <td>English</td>
          </tr>
          <tr>
            <th scope="row">Tuesday</th>
            <td>Data Structures</td>
            <td>Web Technology</td>
            <td>Digital Electronics</td>
            <td>Mathematics</td>
            <td>Library</td>
            <td>Sports</td>
          </tr>
          <tr>
            <th scope="row">Wednesday</th>
            <td>Mathematics</td>
            <td>English</td>
            <td>Web Lab</td>
            <td>Web Lab</td>
            <td>Data Structures</td>
            <td>Digital Electronics</td>
          </tr>
          <tr>
            <th scope="row">Thursday</th>
            <td>Digital Electronics</td>
            <td>Data Structures</td>
            <td>Mathematics</td>
            <td>Web Technology</td>
            <td>Seminar</td>
            <td>Mentoring</td>
          </tr>
          <tr>
            <th scope="row">Friday</th>
            <td>English</td>
            <td>Digital Electronics</td>
            <td>Web Technology</td>
            <td>Data Structures Lab</td>
            <td>Data Structures Lab</td>
            <td>Mathematics</td>
          </tr>
        </tbody>
      </table>
    </div>
    <p class="text-muted small mt-2">Break: 10:40 - 11:00 | Lunch: 12:40 - 1:30</p>
  </main>

  <footer class="bg-dark text-white text-center py-3">
    Designed by SRIHARIVARSHAN
  </footer>
</body>
</html>


```


## OUTPUT:
<img width="1917" height="1066" alt="Screenshot 2026-12-13 205653" src="https://github.com/user-attachments/assets/663f733e-438d-4e88-baa2-aa401669ff87" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
