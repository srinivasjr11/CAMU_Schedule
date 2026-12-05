# Ex08 CAMU Schedule using Bootstrap
## Date: 05-12-2026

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
<html>
    <head>  
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
<body>
    <center>
       
        <h1>SLOT TIME TABLE - Srinivas R (26013799)</h1>
    </center>
    <center>
    <table class="table table-dark">
    <tr class="bg-success">
        <th>Day/Time</th>
        <th>Monday</th>
        <th>Tuesday</th>
        <th>Wednesday</th>
        <th>Thrusday</th>
        <th>Friday</th>
        <th>Saturday</th>
    </tr>
    <tr class="bg-primary" >
        <td>8:00-9:29</td>
        <td align="center">CA</td>
        <td align="center">EDM</td>
        <td align="center">-</td>
        <td align="center">PY</td>
        <td align="center">CA</td>
        <td align="center">PY</td>
    </tr>
    <tr class="bg-danger">
        <td align="center">9:45-11:15</td>
        <td align="center">MATH</td>
        <td align="center">EMD</td>
        <td align="center">-</td>
        <td align="center">-</td>
        <td align="center">-</td>
        <td align="center">FWA</td>
    </tr>
    <tr class="bg-warning">
        <td align="center" >11:15-12:15</td>
        <td align="center" colspan="6">LUNCH BREAK</td>
    </tr>
    <tr class="bg-secondary">
        <td align="center" >12:15-12:59</td>
        <td align="center" colspan="6">MENTOR MEET</td>
      
    </tr>

      <tr class="bg-primary">
        <td align="center" >1:00-2:45</td>
        <td align="center">-</td>
        <td align="center">MATH</td>
        <td align="center">-</td>
        <td align="center">-</td>
        <td align="center">FWA</td>
        <td align="center">FWA</td>
    </tr>
      <tr class="bg-info">
        <td align="center">2.45:4:29</td>
        <td align="center">-</td>
        <td align="center">PY</td>
        <td align="center">EMPD</td>
        <td align="center">EMPD</td>
        <td align="center">-</td>
        <td align="center">-</td>
    </tr>
    </table>
    </center>

    <br>

<center>
   
</html>

```
## OUTPUT:
![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
