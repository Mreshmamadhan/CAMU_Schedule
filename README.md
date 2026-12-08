# Ex08 CAMU Schedule using Bootstrap
## Date:08/12/2026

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
slot1.html
<html>
<head>
    <title>Experiment-4 Time Table </title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>
<body>

<h1 align="center">
    SLOT TIME TABLE - RESHMA (26018352)
</h1>

<table class="table bg-success">
    <tr class="bg-primary">
        <th>Day/Time</th>
        <th>Monday</th>
        <th>Tuesday</th>
        <th>Wednesday</th>
        <th>Thursday</th>
        <th>Friday</th>
        <th>Saturday</th>
    </tr>

    <tr>
        <td>8:00-9:30</td>
        <td>FREE SLOT</td>
        <td>MAT</td>
        <td>MAT</td>
        <td>PY</td>
        <td>MAT</td>
        <td>PY</td>
    </tr>

    <tr class="bg-danger">
        <td>9:45-11:15</td>
        <td>PY</td>
        <td>FWAD</td>
        <td>FREE SLOT</td>
        <td>GERMAN</td>
        <td>FWAD</td>
        <td>GERMAN</td>
    </tr>

    <tr class="bg-primary">
        <td>11:15-01:00</td>
        <td colspan="6" align="center">LUNCH BREAK</td>
    </tr>

    <tr class="bg-warning">
        <td>01:15-02:45</td>
        <td>FWAD</td>
        <td>DE</td>
        <td>FREE SLOT</td>
        <td>CDS</td>
        <td>FREE SLOT</td>
        <td>DE</td>
    </tr>


    <tr class="bg-danger">
        <td>03:00-04:30</td>
        <td>EDM</td>
        <td>FREE SLOT</td>
        <td>EMPD</td>
        <td>EMPD</td>
        <td>EDM</td>
        <td>FREE SLOT</td>
    </tr>

</table>

<h2> 
</h2>


<table class="table bg-warning">
    <tr align="center">
        <th>S.No.</th>
        <th>Subject Code</th>
        <th>Subject Name</th>
    </tr>
    <tr align="center">
        <td>1.</td>
        <td>19AI301</td>
        <td>Python Programming (PY)</td>
    </tr>
    <tr align="center">
        <td>2.</td>
        <td>19AI1414</td>
        <td>Fundamentals of Web Application Development (FWAD)</td>
    </tr>
    <tr align="center">
        <td>3.</td>
        <td>19MA220</td>
        <td>Mathematics for Artificial Intelligence(MAT)</td>
    </tr>
    <tr align="center">
        <td>4.</td>
        <td>19AI303</td>
        <td>Engineering Mechanics and Product Development(EMPD)</td>
    </tr>
    <tr align="center">
        <td>5.</td>
        <td>19EY708</td>
        <td>Career Development Skills (CDS)</td>
    </tr> 
    <tr align="center">
        <td>6.</td>
        <td>19GE626</td>
        <td>German Language A1 Basic(German)</td>
    </tr>
    <tr align="center">
        <td>7.</td>
        <td>19AI302</td>
        <td>Engineering Design and Modelling (EDM)</td>
    </tr>        
    <tr align="center">
        <td>8.</td>
        <td>19EE404</td>
        <td>Digital Electronics(DE)</td>


    </tr>
</table>

</body>
</html>
```

## OUTPUT:
![alt text](image.png)


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
