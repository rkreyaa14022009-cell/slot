# Ex04 Time Table
## Date:08/12/2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<html>
<head>
<title>Slot Timetable</title>
</head>
<body>
    <center>
        <img src="/static/logo.png" height="100" width="540">
    </center>
    <br>
    <table align="center" width="540" cellspacing="2" cellpadding="4" border="5" bgcolor="cyan">
    <caption><b>SLOT TIME TABLE-REYAA RK(212226230134)</b></caption>
    <tr  align="center">
    <th bgcolor="pink">Day/Time</th>
    <th bgcolor="pink">Monday</th>
    <th bgcolor="pink">Tuesday</th>
    <th bgcolor="pink">Wednesday</th>
    <th bgcolor="pink">Thursday</th>
    <th bgcolor="pink">Friday</th>
    <th bgcolor="pink">Saturday</th>
    </tr>
    <tr align="center">
    <th  bgcolor="pink">8-10</th>
        <td>Computer architecture</td>
        <td>Free class</td>
        <td>Python programming</td>
        <td>Python programming</td>
        <td>Career development skills</td>
        <td>Empd</td>


    </tr>
    <tr align="center">
        <th  bgcolor="pink">10-12</th>
            <td>Python programming</td>
            <td>Free class</td>
            <td>Free class</td>
            <td>Web development</td>
            <td>Free class</td>
           <td>Empd</td>
    
        </tr>
        <tr align="center">
            <th bgcolor="pink">12-1</th>
            <td colspan="5" style="text-align:center;">Lunch Hour</td>

        </tr>
        <tr align="center">
            <th  bgcolor="pink">1-3</th>
                <td>Web development</td>
                <td>Free class</td>
                <td>Free class</td>
                <td>Free class</td>
                <td>Web development</td>
                <td>Free class</td>
        
        </tr>                                                                                                                                                                                                                                   <tr align="center">
                <th  bgcolor="pink">3-5</th>
                <td>Digital electronics</td>
                <td>Free class</td>
                <td>Beee</td>
                <td>Computer architecture</td>
                <td>Digital electronics</td>
                <td>Free class</td>                                                                                                                                                                                </tr>
        <br>
        
        <table align="center" cellspacing="2" cellpadding="4" border="2" style="margin-top:20;">
        <tr align="center">
        <th>S.No.</th>
        <th>Subject Code</th>
        <th>Subject Name</th>


        </tr>
        <tr>
        <td align="center">1.</td>
        <td align="center">19AI414</td>
        <td align="center">Fundamentals of web development</td>
       </tr>
       <tr>
        <td align="center">3.</td>
        <td align="center">19EE404</td>
        <td align="center">Digital electronics</td>
       </tr>
       <tr>
        <td align="center">4.</td>
        <td align="center">19AI303</td>
        <td align="center">Empd</td>
       </tr>
       <tr>
        <td align="center">5.</td>
        <td align="center">19CS305</td>
        <td align="center">Computer architecture </td>
       </tr>
       <tr>
        <td align="center">6.</td>
        <td align="center">19AI301</td>
        <td align="center">Python programming</td>
       </tr>
       <tr>
        <td align="center">7.</td>
        <td align="center">19EE305</td>
        <td align="center">Beee</td>
       </tr>
       <tr>
        <td align="center">8.</td>
        <td align="center">19EY708</td>
        <td align="center">CDS</td>
       </tr>
        </table>
    
    </table>
</body>
</html>
```


## OUTPUT
<img width="1245" height="727" alt="WhatsApp Image 2026-12-12 at 10 56 32 AM" src="https://github.com/user-attachments/assets/9e3d2167-6fcc-482a-bd46-f82bc3a403e7" />


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
