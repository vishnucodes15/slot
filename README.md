# Ex03 Time Table
## Date:29/11/2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```html
<!DOCTYPE html> 
<html>  
<head> 
    <title>Timetable</title> 
</head>             
<title>Google <div class="Timetable"></div></title> 
    <body>  
     <center>  
     <img src="logo.png" height="150" width="800"> 
     </center> 
      <h3 align="center">  SLOT TIME TABLE - STUDENT NAME ( ROLL NO. ) </h3> 
        <table align="center" border="5" cellpadding="6" cellspacing="2" bgcolor="cyan"> 
        <tr>
                <th>Day</th>
                <th>8-9.30</th>
                <th>9.45-11.15</th>
                <th>11.15-1.15</th>
                <th>1.15-2.45</th>
                <th>3-4.30</th>
            </tr>
            <tr>
                <td>Monday</td>
                <td></td>
                <td>Python</td>
                <td rowspan="5">Lunch and Mentor Meet</td>
                <td>Web dev</td>
                <td>EDM</td>
            </tr>
            <tr>
                <td>Tuesday</td>
                <td rowspan="2">Maths for AI</td>
                <td>German</td>
                
                <td>Digital Electronics</td>
                <td></td>
            </tr>
            <tr>
                <td>Wednesday</td>
                <td></td>
                <td></td>
                <td>EMPD</td>
            </tr>
            <tr>
                <td>Thursday</td>
                <td>Python</td>
                <td>Web Dev</td>
                
                <td></td>
                <td>EMPD</td>
            </tr>
            <tr>
                <td>Friday</td>
                <td>Maths for AI</td>
                <td></td>
                
                <td>Web dev</td>
                <td>EDM</td>
            </tr>
            <tr>
                <td>Saturday</td>
                <td>Python</td>
                <td>Digital Electronics</td>
                <td>Lunch</td>
                <td>German</td>
                <td></td>
            </tr>
         </table>

         <br>  
    <table border="5" cellpadding="7" cellspacing="2" align="center"> 
        <tr> 
           <th><h4>S.NO</h4></th>     
           <th><h4>SUBJECT CODE </h4></th> 
           <th><h4>SUBJECT NAME </h4></th> 
        </tr> 
        <tr> 
            <th>1.</th> 
            <td>26ODJ076</td> 
            <td>Mathematics for Artificial Intelligence</td> 
        </tr> 
        <tr> 
             <th>2.</th> 
             <td>26ODJ052</td> 
             <td>Engineering Mechanics and Product Development</td> 
        </tr>  
        <tr> 
             <th>3.</th> 
             <td>26ODJ085</td>
             <td>Python Programming</td> 
        </tr>  
        <tr> 
             <th>4.</th> 
             <td>26ODJ125</td> 
             <td>Fundamentals of Web Application Development</td> 
        </tr> 
        <tr>
             <th>5.</th> 
             <td>26ODJ015</td> 
             <td>Engineering Design and Modelling</td> 
        </tr> 
        <tr> 
             <th>6.</th> 
             <td>26ODJ090</td> 
             <td>Digital Electronics </td> 
        </tr>
        <tr>
            <th>7.</th>
            <td>26ODJ050</td>
            <td>German Language A1 Basic</td>
        </tr>
        </table>    
    </body> 
</html>
```

## OUTPUT
![alt text](image-1.png)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
