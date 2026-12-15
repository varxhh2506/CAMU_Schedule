# Ex08 CAMU Schedule using Bootstrap
## Date:16/12/2026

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
slot.html
<html>
<head>
    <title>Slot Time Table</title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>
<body>

<h1>SLOT TIME TABLE - VARSHIKA T(26019047)</h1>

<table class = "table" >

<tr class = "bg-success">
    <th>Day/Time</th>
    <th>Monday</th>
    <th>Tuesday</th>
    <th>Wednesday</th>
    <th>Thursday</th>
    <th>Friday</th>
    <th>Saturday</th>
</tr>
<tr class = "bg-primary">
    <th>8-10</th>
    <td>CDS</td>
    <td>Python</td>
    <td>Python</td>
    <td>FREE SLOT</td>
    <td>FREE SLOT</td>
    <td>FREE SLOT</td>
</tr>

<tr class = "bg-danger">
    <th>10-12</th>
    <td>Maths</td>
    <td>FWAD</td>
    <td>FREE SLOT</td>
    <td>FWAD</td>
    <td>FREE SLOT</td>
    <td>FREE SLOT</td>

</tr>

<tr class="bg-warning">
    <th >12-1</th>
    <td >L U N C H</td>
    <td>L U N C H</td>
    <td>L U N C H</td>
    <td>L U N C H</td>
    <td>L U N C H</td>
    <td>L U N C H</td>
</tr>

<tr class ="bg-primary">
    <th>1-3</th>
    <td>FWAD</td>
    <td>Maths</td>
    <td>FREE SLOT </td>
    <td>English</td>
    <td>FREE SLOT</td>
    <td>FREE SLOT</td>
</tr>
<tr class ="bg-success">
    <th>3-5</th>
    <td>EDM</td>
    <td> Communicative English</td>
    <td>BEEE</td>
    <td>FREE SLOT</td>
    <td>EDM</td>
    <td>Python</td>
</tr>

</table>
<br><br>

<table class="table">

<tr class ="bg-warning">
    <th>S.No.</th>
    <th>Subject Code</th>
    <th>Subject Name</th>
</tr>
<tr class ="bg-primary">
    <td>1</td>
    <td>19EY708</td>
    <td>Career Development Skills(CDS)</td>
</tr>
<tr class ="bg-danger">
    <td>2</td>
    <td>19AI301</td>
    <td>Python Programming</td>
</tr>
<tr class =" bg-success">
    <td>3</td>
    <td>19AI414</td>
    <td>Fundamentals of Web Application Development(FWAD)</td>
</tr>
<tr class = "bg-primary">
    <td>4</td>
    <td>19MA201</td>
    <td>Calculus and Matrix Algebra</td>
</tr>
<tr class = "bg-danger">
    <td>5</td>
    <td>19EN101</td>
    <td>Communicative English(CE)</td>
</tr>
<tr class = "bg-success">
    <td>6</td>
    <td>19EE305</td>
    <td>Basic Electrical,Electronics and Measurement Engineering(BEEE)</td>
</tr>
<tr class = "bg-warning">
    <td>7</td>
    <td>19AI302</td>
    <td>Engineering Design and Modelling(EDM)</td>
</tr>
</table>
</body>
</html>

```

## OUTPUT:
![alt text](<Screenshot (90).png>)


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
