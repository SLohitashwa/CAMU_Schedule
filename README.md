# Ex08 CAMU Schedule using Bootstrap
## Date:2/12/2026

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
newtable.html
```
<html>
    <head>
        <title>Time Table</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        <h3 align="center">SLOT TIME TABLE-LOHITASHWA S(26015531)</h3>
        <table class="table table-bordered table-hover">
            <tr class="bg-primary">
                <th class="bg-primary">Day/Time</th>
                <th>Monday</th>
                <th>Tuesday</th>
                <th>Wednesday</th>
                <th>Thursday</th>
                <th>Friday</th>
                <th>Saturday</th>
            </tr>
            <tr class="bg-Success">
                <td class="bg-primary">8:00-9:30</td>
                <td>PY</td>
                <td>MAT</td>
                <td>FWAD</td>
                <td>PY</td>
                <td>PY</td>
                <td>PS</td>
            </tr>
            <tr class="bg-danger">
                <td class="bg-primary">9:45-11:15</td>
                <td>FWAD</td>
                <td>MAT</td>
                <td colspan="4" align="center">FREE SLOT</td>
            </tr>
            <tr class="bg-Success">
                <td class="bg-primary">11:30-1:00</td>
                <td colspan="6" align="center"> LUNCH - MENTOR MEET</td>
            </tr>
            <tr class="bg-danger">
                <td class="bg-primary">1:15-2:45</td>
                <td>FREE SLOT</td>
                <td>FWAD</td>
                <td>FREE SLOT</td>
                <td>PS</td>
                <td>FREE SLOT</td>
                <td>FREE SLOT</td>
            </tr>
            <tr class="bg-Success">
                <td class="bg-primary">3:00-4:30</td>
                <td>EDM</td>
                <td>FREE SLOT</td>
                <td>CDS</td>
                <td>BEEE</td>
                <td>EDM</td>
                <td>FREE SLOT</td>
            </tr>
        </table><br><br><br>
        <table class="table table-striped table-hover table-bordered" >
            <tr>
                <th>S.NO</th>
                <th>Subject Code</th>
                <th>Subject Name</th>
            </tr>
            <tr>
                <td>1</td>
                <td>19AI414</td>
                <td>Fundamendals of Web Application Development</td>
            </tr>
            <tr>
                <td>2</td>
                <td>19AI301</td>
                <td>Python Programming</td>
            </tr>
            <tr>
                <td>3</td>
                <td>19AI302</td>
                <td>Engineering Design and Modelling</td>
            </tr>
            <tr>
                <td>4</td>
                <td>19EY708</td>
                <td>Career Development Skills</td>
            </tr>
            <tr>
                <td>5</td>
                <td>19MA201</td>
                <td>Calculus and Matrix Algebra</td>
            </tr>
            <tr>
                <td>6</td>
                <td>19EN105</td>
                <td>Public Speaking</td>
            </tr>
            <tr>
                <td>7</td>
                <td>19EE305</td>
                <td>Basic Electrical,Electronics and Measurement Engineering</td>
            </tr>
            <tr>
                <td>8</td>
                <td>ECA-SCOFT-M</td>
                <td>SCOFT Mentor Meet</td>
            </tr>
        </table>
    </body>
</html>
```
## OUTPUT:
![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
